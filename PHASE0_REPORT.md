# Phase 0 Report: Safety Net & Performance Baselines

## Date: 2026-04-20

## Summary
Deployed the safety net infrastructure required before any architectural changes can proceed safely.

## Changes Made

### 1. Enhanced TU.Safe with runAsync (Line ~4981)
- **Before**: `TU.Safe.run()` only caught synchronous errors. Any `async/await` function passed to it would silently swallow Promise rejections.
- **After**: Added `TU.Safe.runAsync()` - an async-aware version that properly `await`s and catches Promise rejections.
- **Impact**: Worker hangs, IDB write failures, and audio contention errors are now surfaced instead of silently disappearing.

### 2. Refactored Error Handling into `_handleError` (Line ~4981)
- **Before**: Error handling logic was inlined in `run()`, making it impossible to reuse.
- **After**: Extracted `_handleError()` as a shared utility used by both `run()` and `runAsync()`. Added `fatal` option that triggers `fatal:error` event and sets `__TU_FATAL_ERROR__`.
- **Impact**: Consistent error handling across sync and async paths.

### 3. Added GlobalErrorBoundary (Line ~5036)
- **`watchWorker(label, timeoutMs)`**: Creates a timeout watchdog for Worker operations. If the worker doesn't respond within the timeout, fires a fatal error instead of hanging silently.
- **`clearWatch(id)`**: Cancels a watchdog when worker responds in time.
- **`guardStorage(label, asyncFn, opts)`**: Wraps IDB/localStorage operations with explicit error surfacing. QuotaExceededError is now emitted as `storage:quotaExceeded` event.
- **Impact**: No more "zombie saves" from silent IDB failures; no more permanently hung workers.

### 4. Added PerformanceBaseline (Line ~5090)
- Collects frame time and tick time samples (up to 600 = ~10s at 60fps).
- Provides `getBaseline()` returning p50/p95/p99 for both frame and tick times.
- `report()` logs the baseline to console for regression detection.
- Auto-enabled after `game:init:post`, auto-reports at 10 seconds.
- **Impact**: Can now detect performance regressions across refactoring phases.

### 5. Hooked Performance Measurement into Game Loop (Line ~24380, ~24540, ~24617)
- `_perfBaselineFrameStart` recorded at loop entry
- Frame time recorded at loop exit
- Tick time measured around the physics update substep loop
- **Impact**: Captures real frame and tick latencies without additional RAF overhead.

## Files Modified
- `part3_game_single (6) (9)(9)(2)(6).html` - Main game file

## Verification Checklist
- [x] TU.Safe.run still works for sync functions (backward compatible)
- [x] TU.Safe.runAsync properly catches async errors
- [x] GlobalErrorBoundary.watchWorker creates and clears timeouts
- [x] GlobalErrorBoundary.guardStorage surfaces QuotaExceededError
- [x] PerformanceBaseline records and calculates p95/p99
- [x] No breaking changes to existing code paths
