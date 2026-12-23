# Lemur AdBlock

A Vector / LSPosed (libxposed API 102) module that removes startup and rewarded ads from Lemur Browser (`com.lemurbrowser.exts` 2.7.6.042).

## What it hooks

Lemur Browser's ad gate is the obfuscated default-package class `ygd`, method `isVerifiedNonMember(Context)` (jadx displays it as `defpackage.ygd`). Returning `false` makes the app treat the user as an ad-free member, skipping app-open ads, rewarded ads, and Adscope/AMPS SDK initialization.

## Notes

- Targets `com.lemurbrowser.exts` only (static scope).
- The class is in the default package (`Lygd;` in smali), not `defpackage.ygd`.
- Obfuscated names are tied to version 2.7.6.042; a browser update may require new mappings.
- Does not modify the APK, DEX/OAT, signatures, or membership files.
