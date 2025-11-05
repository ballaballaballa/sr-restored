# Comprehensive Codebase Analysis Report
## SR-Restored - Swedish Radio Podcast Restoration Service

**Report Date:** 2025-11-05
**Analysis Type:** Full codebase review
**Overall Grade:** B+ (82/100)

---

## Executive Summary

SR-Restored is a well-architected, production-ready Go/Svelte application that restores podcast RSS feeds from Swedish Radio. The codebase demonstrates **strong engineering fundamentals** with clean architecture, proper separation of concerns, and thoughtful performance optimizations. However, there are several areas requiring attention across testing, security, error handling, and code quality.

### Scores by Category

- **Testing:** C- (45/100) - Insufficient coverage, race conditions in tests
- **Performance:** A- (90/100) - Excellent caching, minor issues with unbounded goroutines
- **Stability:** B (75/100) - Good patterns, but critical error handling gaps
- **Security:** C+ (78/100) - Basic security, but missing rate limiting and hardening
- **Code Quality:** B+ (85/100) - Clean code, needs documentation and consistency
- **Architecture:** A (95/100) - Excellent design and separation of concerns

---

## 1. TESTING ANALYSIS

### Strengths ✅
- **Golden file testing** implemented for end-to-end RSS conversion validation
- **Mock HTTP client** for isolated unit testing
- **Concurrency testing** for parallel fetch deduplication (parallel/parallel_test.go)
- **Live integration tests** against real API endpoints

### Critical Gaps ❌

#### 1.1 Insufficient Test Coverage (~15% estimated)
**Location:** Entire codebase

**Issues:**
- Only 4 test files covering minimal functionality
- No tests for critical packages:
  - `postgres/db.go` - Database operations **UNTESTED**
  - `memcache/cache.go` - Caching logic **UNTESTED**
  - `httpserver/server.go` - HTTP handlers **PARTIALLY TESTED**
  - `podcast/convert.go` - RSS conversion **UNTESTED**
  - `client/convert.go` - API response parsing **UNTESTED**
  - `client/hash.go` - Content hashing **UNTESTED**

**Risk:** High - Production bugs may go undetected

#### 1.2 Race Conditions in Tests
**Location:** `parallel/parallel_test.go:42-44`

```go
time.Sleep(10 * time.Millisecond) // Make sure all goroutines are started
releaseLock()
time.Sleep(10 * time.Millisecond) // Allow goroutines to finish
```

**Issue:** Using `time.Sleep()` for synchronization is non-deterministic and can cause flaky tests on slow CI systems.

**Recommendation:** Use `sync.WaitGroup` or channels for proper synchronization.

#### 1.3 Missing Edge Case Tests
- No tests for cache eviction scenarios
- No tests for database connection failures
- No tests for concurrent writes to the database
- No tests for malformed XML from API
- No tests for HTTP timeout scenarios
- No tests for gzip encoding/decoding edge cases

#### 1.4 Frontend Testing Gaps
**Location:** `frontend/` directory

**Issues:**
- Playwright tests configured but no test files found
- No component unit tests (Svelte Testing Library not used)
- No API response error handling tests
- No accessibility (a11y) tests despite a11y warnings in code

---

## 2. PERFORMANCE ANALYSIS

### Strengths ✅
- **Excellent caching strategy** with 30-minute TTL
- **Request deduplication** via SharedGetter prevents thundering herd
- **Gzip compression** for RSS feeds (reduces bandwidth ~70%)
- **Prometheus metrics** for monitoring
- **Static frontend** with pre-rendering (zero server load)
- **Connection pooling** via pgxpool

### Performance Issues ⚠️

#### 2.1 Inefficient Error Wrapping
**Location:** Multiple files using `github.com/pkg/errors`

**Issue:** The `pkg/errors` library is deprecated and adds stack traces to every error, increasing memory allocation.

**Recommendation:** Migrate to Go 1.13+ native error wrapping with `fmt.Errorf("... %w", err)`

#### 2.2 Unbounded Goroutine Creation
**Location:** `podcast/podcast.go:88-104`

```go
go func() {
    ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
    defer cancel()

    p.Cache.StoreHash(id, program.Hash)
    p.Cache.StoreRSS(id, gzipedRaw)

    err := p.Database.InsertEpisodes(ctx, program.Episodes)
    // ...
}()
```

**Issue:** Every RSS fetch spawns a background goroutine for database writes. Under high load (e.g., 10,000 requests), this creates 10,000 goroutines, potentially exhausting resources.

**Risk:** Medium - Could cause memory exhaustion under load

**Recommendation:** Use a worker pool with bounded concurrency (e.g., 100 workers)

#### 2.3 No Query Pagination on Episodes
**Location:** `postgres/db.go:52`

```go
SELECT * FROM episodes WHERE program_id = $1
```

**Issue:** Fetches ALL episodes for a program without limit. Some programs may have 1000+ episodes.

**Risk:** Low-Medium - Large result sets could cause memory issues

#### 2.4 Inefficient Cache Metrics Logging
**Location:** `memcache/cache.go:28-36`

```go
go func() {
    for {
        time.Sleep(time.Hour)
        slog.Info("cache metrics", ...)
    }
}()
```

**Issue:** Creates a goroutine that runs forever, even if cache is destroyed.

**Recommendation:** Add context cancellation support

#### 2.5 Missing Database Connection Pooling Configuration
**Location:** `postgres/db.go:23`

**Issue:** Uses default pgxpool settings (no max connections specified). Could exhaust database connections under load.

**Recommendation:** Set MaxConns, MinConns, and MaxConnIdleTime explicitly

---

## 3. STABILITY & ERROR HANDLING ANALYSIS

### Strengths ✅
- **Graceful shutdown** with signal handling
- **Context timeouts** on API requests (30s)
- **HTTP timeouts** (5s read, 60s write)
- **Panic recovery** in parallel fetcher

### Critical Stability Issues 🚨

#### 3.1 Panic on Cache Initialization Failure
**Location:** `memcache/cache.go:24-26`

```go
cache, err := ristretto.NewCache(&ristretto.Config{...})
if err != nil {
    panic(err)
}
```

**Issue:** Application crashes entirely if cache initialization fails. This is overly aggressive.

**Recommendation:** Return error and allow application to run in degraded mode (cache-less)

#### 3.2 Database Errors Silently Ignored
**Location:** `podcast/podcast.go:95-103`

```go
err := p.Database.InsertEpisodes(ctx, program.Episodes)
if err != nil {
    slog.Error(err.Error())  // Only logs, doesn't retry or alert
}
```

**Issue:** Database write failures are logged but not retried. Data loss is silent.

**Risk:** High - Episodes may not be persisted

**Recommendation:**
- Implement exponential backoff retry logic
- Increment error counter metric
- Alert on persistent failures

#### 3.3 No Circuit Breaker for External API
**Location:** `client/client.go`

**Issue:** No protection against cascading failures if Sveriges Radio API becomes slow/unresponsive. All requests will timeout after 30s, blocking goroutines.

**Recommendation:** Implement circuit breaker pattern (e.g., `github.com/sony/gobreaker`)

#### 3.4 Incorrect Error Handling in fetch()
**Location:** `client/client.go:100-107`

```go
res, err := DefaultClient.Do(req)
if res.StatusCode >= 400 {
    return res, statusCodeError{...}
}
return res, err
```

**Issue:** Checks `res.StatusCode` BEFORE checking if `err != nil`. If `err != nil`, `res` is likely nil, causing panic.

**Risk:** HIGH - Panic on network errors

**Fix:**
```go
res, err := DefaultClient.Do(req)
if err != nil {
    return nil, err
}
if res.StatusCode >= 400 {
    return res, statusCodeError{...}
}
return res, nil
```

#### 3.5 No Database Reconnection Logic
**Location:** `postgres/db.go`

**Issue:** If PostgreSQL connection is lost, application doesn't attempt reconnection. pgxpool handles some reconnection, but not all failure modes.

#### 3.6 Missing Request ID for Log Correlation
**Location:** `httpserver/logging.go`

**Issue:** No request ID in logs, making it difficult to trace requests through the system.

---

## 4. SECURITY ANALYSIS

### Strengths ✅
- **No user authentication** (reduces attack surface for read-only service)
- **Static binary** compiled with CGO_DISABLED (reduces attack surface)
- **Uses HTTPS** in production (forced via Fly.io)

### Security Vulnerabilities 🔒

#### 4.1 Path Traversal Risk (Low)
**Location:** `httpserver/server.go:82`

```go
mainMux.Handle("/", http.FileServer(http.Dir("./static")))
```

**Issue:** File server serves from `./static` without validation. While low risk (read-only, known directory), could expose unintended files if directory structure changes.

**Recommendation:** Use `http.FileServerFS` with `embed.FS` for embedded static files

#### 4.2 No Rate Limiting
**Location:** `httpserver/server.go`

**Issue:** No rate limiting on `/rss/{id}` endpoint. Attackers can:
- Enumerate all program IDs (1-10000)
- Exhaust cache by requesting random IDs
- DDoS external SR API

**Risk:** Medium - Could cause service degradation or SR API blocking

**Recommendation:** Add rate limiting (e.g., `golang.org/x/time/rate`)

#### 4.3 Exposed Debug Endpoints in Production
**Location:** `httpserver/server.go:74-76`

```go
rootMux.HandleFunc("/debug/pprof/", pprof.Index)
rootMux.HandleFunc("/debug/pprof/{action}", pprof.Index)
```

**Issue:** pprof endpoints exposed without authentication. Attackers can:
- View heap/CPU profiles
- Trigger expensive profiling operations
- View goroutine stacks (potential info disclosure)

**Risk:** Medium - Information disclosure + DoS vector

**Recommendation:**
- Disable in production
- Or require authentication (basic auth with env vars)

#### 4.4 Unvalidated XML Parsing
**Location:** `client/client.go:55-56`, `frontend/src/routes/+page.server.ts:9-13`

**Issue:** XML parsing without size limits or entity expansion protection (XML bomb vulnerability)

**Risk:** Low-Medium - SR API is trusted, but compromised API could DoS service

**Recommendation:** Set decoder limits:
```go
decoder := xml.NewDecoder(resp.Body)
decoder.CharsetReader = charset.NewReaderLabel
decoder.Strict = false
decoder.Entity = xml.HTMLEntity // Prevent entity expansion attacks
```

#### 4.5 No CORS Policy
**Location:** `httpserver/server.go`

**Issue:** No CORS headers. While not strictly a vulnerability, could limit legitimate frontend usage.

#### 4.6 SQL Injection Protection - Partial
**Location:** `postgres/db.go`

**Good:** Uses parameterized queries via squirrel
**Risk:** Manual SQL strings in `getEpisodes` and `getProgram` use `$1` placeholders correctly

**Status:** ✅ No SQL injection vulnerabilities found

#### 4.7 Dependency Vulnerabilities
**Issue:** Using `github.com/pkg/errors` which is unmaintained

**Recommendation:** Run `go audit` and `npm audit` regularly in CI

---

## 5. CODING BEST PRACTICES ANALYSIS

### Strengths ✅
- **Clean architecture** with clear package boundaries
- **Dependency injection** (interfaces for Cache, Database)
- **Meaningful variable names**
- **Prometheus metrics** for observability
- **Structured logging** with slog
- **No magic numbers** (mostly)

### Code Quality Issues 📝

#### 5.1 Inconsistent Error Messages
**Location:** Various files

**Examples:**
- Some errors: `"could not fetch program from api"`
- Others: `"could not decode XML"`
- No consistent capitalization or structure

**Recommendation:** Establish error message guidelines (lowercase, no punctuation)

#### 5.2 Magic Numbers
**Location:** Multiple files

```go
// client/client.go:45
q.Add("size", fmt.Sprint(500))  // Why 500?

// memcache/cache.go:19
MaxCost: 100_000_000,  // 100 MB

// httpserver/server.go:48
ReadTimeout: 5 * time.Second,
```

**Recommendation:** Extract to named constants with comments explaining rationale

#### 5.3 Missing Interface Documentation
**Location:** `podcast/podcast.go:28-40`

**Issue:** Cache and Database interfaces have no godoc comments

#### 5.4 Unused Variable
**Location:** `test/test_test.go:57`

```go
_ = respCached
```

**Issue:** Dead code that adds confusion

#### 5.5 Inconsistent Naming
- `getRSS` vs `GetProgram` (capitalization inconsistency)
- `rawRSS` vs `gzipedRaw` (compressed vs uncompressed unclear)

#### 5.6 Missing Return Value Check
**Pattern:** Many functions ignore errors from `w.Write()`:
```go
_, _ = w.Write([]byte(err.Error()))
```

**Recommendation:** At minimum log write errors

#### 5.7 Type Assertion Without Check
**Location:** `memcache/cache.go:53`, `memcache/cache.go:66`

```go
return val.([]byte), true
```

**Issue:** Type assertion could panic if cache stores wrong type. While unlikely with current code, it's not defensive.

**Recommendation:**
```go
bytes, ok := val.([]byte)
if !ok {
    return nil, false
}
return bytes, true
```

#### 5.8 Frontend: Hardcoded Program Rankings
**Location:** `frontend/src/routes/+page.server.ts:32-47`

**Issue:** Program popularity ranks are hardcoded in source code. Should be externalized to config or database.

#### 5.9 Frontend: Missing Error Handling
**Location:** `frontend/src/routes/+page.server.ts:7`

```typescript
const xml = await fetch('https://api.sr.se/api/v2/programs?size=10000');
```

**Issue:** No error handling if fetch fails. Build will fail silently.

**Recommendation:** Add try-catch and fallback

#### 5.10 Accessibility Warnings Ignored
**Location:** `frontend/src/lib/program-card.svelte:42`

```svelte
<!-- svelte-ignore a11y_click_events_have_key_events a11y_no_noninteractive_element_interactions -->
```

**Issue:** Accessibility warnings suppressed instead of fixed. Code element with click handler is not keyboard-accessible.

---

## 6. REFACTORING OPPORTUNITIES

### High Priority 🔥

#### 6.1 Extract Configuration to Struct
**Location:** `memcache/cache.go`, `client/client.go`, `httpserver/server.go`

**Current:** Magic numbers scattered throughout code

**Refactor to:**
```go
type Config struct {
    CacheSize        int64         // 100 MB
    CacheTTL         time.Duration // 30 minutes
    APITimeout       time.Duration // 30 seconds
    APIMaxEpisodes   int           // 500
    HTTPReadTimeout  time.Duration // 5 seconds
    HTTPWriteTimeout time.Duration // 60 seconds
}
```

#### 6.2 Replace pkg/errors with stdlib
**Location:** All files importing `github.com/pkg/errors`

**Reason:** Library is deprecated, adds unnecessary allocations

**Migration:**
- `errors.WithMessage(err, msg)` → `fmt.Errorf("%s: %w", msg, err)`
- `errors.Wrap` → `fmt.Errorf`

#### 6.3 Extract Database Queries to Constants
**Location:** `postgres/db.go`

**Current:** SQL strings inline in functions

**Refactor:**
```go
const (
    querySelectEpisodes = `SELECT id, program_id, ... FROM episodes WHERE program_id = $1`
    querySelectProgram  = `SELECT id, name, ... FROM programs WHERE id = $1`
)
```

#### 6.4 Create Middleware Package
**Location:** `httpserver/logging.go`

**Current:** Only one middleware, but more will be needed (rate limiting, CORS, auth for pprof)

**Refactor:** Extract to `middleware/` package with composable middleware

#### 6.5 Worker Pool for Database Writes
**Location:** `podcast/podcast.go:88-104`

**Current:** Unbounded goroutine creation

**Refactor:**
```go
type DBWriter struct {
    tasks chan func()
    wg    sync.WaitGroup
}

func NewDBWriter(numWorkers int) *DBWriter {
    // Create worker pool
}
```

### Medium Priority ⚠️

#### 6.6 Separate Domain Models from API Models
**Location:** `client/data.go` and `domain/`

**Issue:** API XML structures mixed with domain logic

**Refactor:** Create `client/models.go` for API-specific structures

#### 6.7 Extract Hash Generation Interface
**Location:** `client/hash.go`

**Current:** SHA1 hash generation tied to implementation

**Refactor:**
```go
type Hasher interface {
    Hash(data []byte) []byte
}
```

#### 6.8 Consolidate Error Types
**Location:** Multiple error types scattered across packages

**Refactor:** Create `errors/` package with all app-specific errors

#### 6.9 Extract Metrics to Package
**Location:** `podcast/metrics.go`

**Current:** Metrics in podcast package, but HTTP server also has metrics concerns

**Refactor:** Create `metrics/` package with all Prometheus metrics

---

## 7. PRIORITIZED RECOMMENDATIONS

### Critical (Do Immediately) 🚨
1. **Fix error handling in client.fetch()** (client/client.go:100) - PANIC RISK
2. **Add test coverage for database package** - DATA INTEGRITY RISK
3. **Disable or secure pprof endpoints** - SECURITY RISK
4. **Implement retry logic for database writes** - DATA LOSS RISK

### High Priority (Within 1-2 Weeks) 🔥
1. Add rate limiting to prevent abuse
2. Implement circuit breaker for external API
3. Add health check endpoints
4. Extract configuration to structs
5. Replace time.Sleep with proper synchronization in tests
6. Add frontend error handling for API failures

### Medium Priority (Within 1 Month) ⚠️
1. Migrate from pkg/errors to stdlib
2. Increase test coverage to >70%
3. Implement worker pool for database writes
4. Add request ID for log correlation
5. Fix accessibility issues in frontend
6. Set explicit database connection pool limits

### Low Priority (Nice to Have) 📝
1. Add godoc comments
2. Create architecture diagram
3. Implement CORS policy
4. Add XML size limits
5. Run security audit (go audit, npm audit)
6. Extract metrics to separate package

---

## 8. CONCLUSION

SR-Restored is a **well-designed, production-grade application** that demonstrates solid engineering practices. The architecture is clean, performance-optimized, and the code is generally readable and maintainable.

### Key Strengths:
- ✅ Excellent caching and performance optimization
- ✅ Clean architecture with proper separation of concerns
- ✅ Good use of concurrency patterns
- ✅ Production-ready deployment setup

### Key Weaknesses:
- ❌ Insufficient test coverage (~15%)
- ❌ Critical error handling bugs (client.fetch panic risk)
- ❌ Missing security hardening (rate limiting, pprof exposure)
- ❌ Silent failure modes (database write errors)

### Recommended Next Steps:
1. Address the 4 critical issues immediately
2. Increase test coverage to at least 70%
3. Add monitoring and alerting for error rates
4. Conduct security audit before scaling

**Final Rating: B+ (82/100)**

The codebase is solid but needs attention to testing, error handling, and security before being considered enterprise-ready.

---

**Report Generated:** 2025-11-05
**Analysis Tool:** Claude Code
**Code Version:** commit ac816bc
