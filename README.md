# Lemur AdBlock

A Vector / LSPosed (libxposed API 102) module that removes startup and rewarded ads from Lemur Browser (`com.lemurbrowser.exts` 2.7.6.042).

## What it hooks

Lemur Browser's ad gate is `defpackage.ygd.isVerifiedNonMember(Context)`. Returning `false` makes the app treat the user as an ad-free member, skipping app-open ads, rewarded ads, and Adscope/AMPS SDK initialization. Two auxiliary gates in `defpackage.aub` (`a()`, `k()`) are also forced to `false`.

## Notes

- Targets `com.lemurbrowser.exts` only (static scope).
- Obfuscated class names are tied to version 2.7.6.042; a browser update may require new mappings.
- Does not modify the APK, DEX/OAT, signatures, or membership files.
