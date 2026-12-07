---
"@uppy/locales": patch
---

Fix `ru_RU` and `cs_CZ` strings that threw "Attempted to use a string with plural forms" at runtime. `addedNumFiles`, `loadedXFiles`, `additionalRestrictionsFailed` and `uploadStalled` (`ru_RU`), and `addedNumFiles`, `loadedXFiles`, `additionalRestrictionsFailed`, `compressedX` and `dataUploadedOfUnknown` (`cs_CZ`) had plural forms, but Uppy translates these keys without `smart_count`. They are single strings now, and a new `plurals` mode of the locales test fails when a locale gives plural forms for a key that `en_US` has as a single string, or lacks a form that its `pluralize` returns.
