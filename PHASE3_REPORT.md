# Phase 3 Report: Storage Resilience & Worker Rebuild

## Date: 2026-04-20

## Summary
Implemented the StorageAdapter for degradation-aware persistence, the BlockRegistry for stable ID mapping with palette support, and integrated Worker watchdog for generation timeout detection.

## Changes Made

### 1. StorageAdapter (Line ~5163)
- **Before**: Storage operations were scattered across 3+ locations with inconsistent error handling. `catch(e){}` swallowed QuotaExceededErrors. There was no unified degradation path from localStorage to IndexedDB.
- **After**: `TU.StorageAdapter` provides:
  - `setLS(key, value)` / `getLS(key)` / `removeLS(key)` - localStorage with explicit error returns
  - `write(key, value, opts)` - Automatic localStorage -> IDB degradation with `{ ok, mode, lsOk, idbOk }` result
  - `read(key)` - Read from localStorage first, fall back to IDB
  - `getStatus()` - Diagnostics: current mode, quota exceeded count, availability
  - `storage:quotaExceeded` event emitted on quota errors
  - `storage:allFailed` event emitted when both backends fail
- **Impact**: Storage failures are now visible, not silent. Callers get structured results instead of swallowed errors.

### 2. BlockRegistry with Palette Mapping (Line ~5234)
- **Before**: Block IDs were allocated with `allocId()` which scans from a starting position. If patches load in different order, IDs shift, corrupting existing saves.
- **After**: `TU.BlockRegistry` provides:
  - `register(name, id, def)` - Register name-to-ID mapping
  - `getId(name)` / `getName(id)` - Bidirectional lookup
  - `freeze()` / `unfreeze()` - Lock registry after world load
  - `buildPalette()` - Generate `{ name: id }` mapping for save headers
  - `buildRemapFromPalette(savedPalette)` - Create remap table to fix ID drift between sessions
  - Auto-registers all core BLOCK IDs on load
- **Impact**: Saves can include a palette header. On load, `buildRemapFromPalette()` detects ID changes and creates a remap table to correct the data.

### 3. Logic Block Registration in BlockRegistry (Line ~29585)
- **Before**: Logic blocks (WIRE, SWITCH, LAMP, PUMP, PLATE) used `allocId()` but were never tracked in a persistent registry.
- **After**: After allocation, all 10 logic block IDs are registered in BlockRegistry:
  - WIRE_OFF, WIRE_ON, SWITCH_OFF, SWITCH_ON, LAMP_OFF, LAMP_ON
  - PUMP_IN, PUMP_OUT, PLATE_OFF, PLATE_ON
- **Impact**: Save palette now includes logic block IDs, preventing corruption on ID drift.

### 4. Worker Generation Watchdog (Line ~31436)
- **Before**: `WorldWorkerClient.generate()` created a Promise that could hang indefinitely if the worker crashed or froze. No timeout, no error reporting.
- **After**: Integrated `GlobalErrorBoundary.watchWorker("WorldWorkerClient.generate", 30000)`:
  - 30-second timeout watchdog started when generation begins
  - Watchdog cleared on resolve or reject
  - If worker doesn't respond within 30s, fires fatal error with visible console reporting
- **Impact**: Hung world generation is now detected and surfaced instead of leaving users stuck on a loading screen forever.

## Files Modified
- `part3_game_single (6) (9)(9)(2)(6).html` - Main game file

## Verification Checklist
- [x] StorageAdapter.write() handles localStorage + IDB degradation
- [x] StorageAdapter.getStatus() returns diagnostic info
- [x] BlockRegistry.register() tracks name-to-ID mappings
- [x] BlockRegistry.buildPalette() generates save header data
- [x] BlockRegistry.buildRemapFromPalette() creates remap tables
- [x] All 10 logic block IDs registered in BlockRegistry
- [x] Worker generate has 30s watchdog timeout
- [x] No breaking changes to existing save/load flow
