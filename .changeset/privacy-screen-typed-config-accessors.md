---
"@cap-kit/privacy-screen": patch
---

Read the iOS `color` option through the typed config accessors (`getString`/`getObject`) instead of the deprecated untyped `getConfigValue`, which Capacitor 8 deprecates and Capacitor 9 removes. Behavior is unchanged for both the plain string and the `{ light, dark }` object forms.
