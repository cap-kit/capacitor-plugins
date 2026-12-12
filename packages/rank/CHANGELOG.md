# @cap-kit/rank

## 8.2.2

### Patch Changes

- 42a1a0a: chore: Align Capacitor peer range and development toolchain with the latest stable releases

## 8.2.1

### Patch Changes

- 5a926bd: Bump Capacitor Swift PM to 8.6.0
- df11138: Align Android serialization and ESM imports

## 8.2.0

### Minor Changes

- bdd5a6d: Bump minor versions for all published plugins.

## 8.1.3

### Patch Changes

- 6a7a6e2: chore: Update internal and external dependencies to latest stable versions

## 8.1.2

### Patch Changes

- afd5b31: Improve Android In-App Review handling when Play Store is missing or unofficial.
  - Prevents unhandled `ReviewException` when `PLAY_STORE_NOT_FOUND` occurs.
  - Adds a pre-check to detect Play Store availability before requesting review flow.
  - Maps `PLAY_STORE_NOT_FOUND` and similar environment issues to `UNAVAILABLE` instead of `INIT_FAILED`.
  - Ensures the plugin fails gracefully instead of logging noisy Play Core errors.

## 8.1.1

### Patch Changes

- 83aba5a: Fix stability and cross-platform parity for the Rank plugin.
  - Enforce strict layer separation (Bridge-only resolve/reject; Impl Capacitor-free).
  - Align iOS exported methods with the public JS API (parity with TS/README).
  - Improve safety around Activity/UI/Intent execution on Android to prevent crashes.
  - Normalize error codes/messages for more consistent behavior across platforms.
  - Web now reports unsupported methods via explicit `unavailable()` instead of silent warnings.

## 8.1.0

### Minor Changes

- fb1eb22: Hardened Android and iOS implementations with improved thread-safety, concurrency control, and input validation.
  - Added atomic concurrency guard for Android review flow
  - Standardized error propagation across platforms
  - Hardened input validation for packageName, devId, collection name and search terms
  - Moved Android validators to dedicated utils layer
  - Moved iOS App ID validator to Utils layer
  - Ensured main-thread safety for iOS review and product page flows
  - Removed dead iOS legacy fallback code (iOS 15+ target)

## 8.0.3

### Patch Changes

- 04c071c: Fix CJS packaging conflict by renaming the CommonJS bundle to .cjs. This prevents ReferenceError: require is not defined during capacitor sync in ESM environments.

## 8.0.2

### Patch Changes

- 873768a: Refactor package exports for better ESM compatibility and remove deprecated kotlinOptions in build.gradle.

## 8.0.1

### Patch Changes

- cc8d34f: Enhance package metadata and update dependencies:
  - Add `sideEffects: false` to enable tree-shaking in consumer bundlers.
  - Add `funding` information for project sustainability.
  - Define explicit `exports` for ESM and CJS compatibility.
  - Update Capacitor minor dependencies to ensure alignment with v8+ standards.
