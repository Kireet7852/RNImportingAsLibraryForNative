# AGENTS.md

## Project Purpose
React Native project configured as a **library module** for Android (AAR export), not a standalone app. Can be imported into native Android projects.

## Patch System

### Available Patches (in `patches/`)
- `android_this_repo.patch` - Hardcoded RN version `0.80.2`
- `android_dynamic_RN_Version.patch` - **Recommended** - Reads version from `node_modules/react-native/package.json` dynamically

### Applying Patches
```bash
npm run patch_initial                              # android_this_repo.patch (hardcoded)
npm run patch_RN_Dynamic_No_Top_of_initial         # android_dynamic_RN_Version.patch (dynamic)
npm run patch:Allapply                             # Apply all patches in patches/
```

### Reverting Patches
```bash
git checkout -- android/ app/                     # Revert all Android changes
```

### Documentation (in `Description_on_patch/`)
- `PATCH_PACKAGE_GUIDE.md` - Using `patch-package` for node_modules modifications
- `android_this_repo_README.md` - Explains `android_this_repo.patch`
- `android_dynamic_RN_Version_README.md` - Explains `android_dynamic_RN_Version.patch` (preferred)

## Build Commands
```bash
npm run build_android                              # Clean + bundle JS + assembleRelease AAR
npm run build_ios                                  # Bundle JS + build iOS
```

## Key Android Changes (via patches)
- `com.android.application` → `com.android.library` in `app/build.gradle`
- `applicationId` commented out (libraries have no app ID)
- LAUNCHER intent-filter commented in `AndroidManifest.xml`
- `PackageList` commented in `MainApplication.kt` (auto-generated at build time at `build/generated/rncli/src/main/java/com/facebook/react/PackageList.java`)
- `loadReactNative(this)` commented (host app loads RN)

## Important Notes
- React Native version: `0.80.2` (see `package.json` dependencies)
- Use dynamic version patch to avoid hardcoded version updates
- `node >= 18` required