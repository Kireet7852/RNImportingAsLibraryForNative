# android_dynamic_RN_Version.patch

## Purpose
Same as `android_this_repo.patch` but with **dynamic React Native version** instead of hardcoded `0.80.2`. The version is read from `node_modules/react-native/package.json` at build time.

## Key Differences from `android_this_repo.patch`

### Dynamic Version Declaration
```groovy
def REACT_NATIVE_VERSION = new groovy.json.JsonSlurper().parse(
    file("${rootDir}/../node_modules/react-native/package.json")
).version
```

### Version Usage
Instead of hardcoded `0.80.2`, the patch uses:
- `${REACT_NATIVE_VERSION}` in `android/build.gradle` subprojects resolutionStrategy
- `${RN_VERSION}` in `android/app/build.gradle` dependencies

## Key Changes

### 1. `android/app/build.gradle`
- Same library conversion as `android_this_repo.patch`
- **`def RN_VERSION`**: Dynamically reads version from `node_modules/react-native/package.json`
- Uses `implementation("com.facebook.react:react-android:${RN_VERSION}")` instead of hardcoded

### 2. `android/build.gradle`
- **`def REACT_NATIVE_VERSION`**: JsonSlurper reads version from package.json
- **`resolutionStrategy`**: Uses `${REACT_NATIVE_VERSION}` instead of hardcoded `0.80.2`
- Same subprojects configuration as `android_this_repo.patch`

### 3. `android/app/src/main/java/.../MainApplication.kt`
- **Comments out `PackageList`**: Disabled auto-linking of packages
  - When running the project, `PackageList.java` is auto-generated at build time in `build/generated/rncli/src/main/java/com/facebook/react/PackageList.java`
  - This generated file is created by the React Native CLI during the gradle build process
  - If needed, can be imported from the generated location instead of commenting out:
    ```kotlin
    // Option 1: Use generated PackageList (if autolinking works in your setup)
    import com.facebook.react.core.RnPackageList  // Generated at build time
    ```
- **Comments out `loadReactNative(this)`**: React Native is loaded by the host app instead
- **Sets `isNewArchEnabled = false` and `isHermesEnabled = true`**: Fixed values instead of reading from BuildConfig

### 4. Other files
- Same changes as `android_this_repo.patch` for:
  - `AndroidManifest.xml` (comments LAUNCHER intent-filter)
  - `MainApplication.kt` (disables PackageList and loadReactNative)
  - `gradle.properties` (adds kotlin.jvm.target.validation.mode=IGNORE)

## Usage
```bash
git apply android_dynamic_RN_Version.patch
```

## Benefits
- **No manual version updates** when upgrading React Native
- **Works with any RN version** installed in `node_modules`
- **Single source of truth**: The `react-native` version in `package.json`

## Recommendation
Use this patch over `android_this_repo.patch` since it:
- Reduces maintenance overhead
- Prevents version mismatch issues
- Aligns with the RN version actually installed in the project