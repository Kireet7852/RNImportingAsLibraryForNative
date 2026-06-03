# android_this_repo.patch

## Purpose
Converts a React Native Android app into a library module so it can be imported as an AAR into other native Android projects.

## Key Changes

### 1. `android/app/build.gradle`
- **`com.android.application` → `com.android.library`**: Required to build as AAR instead of APK
- **Comments out `applicationId`**: Libraries don't have an application ID
- **Adds `compileOptions` and `kotlinOptions`**: Sets Java 17 compatibility
- **Adds AAR renaming logic**: After `assembleRelease`, renames output with date stamp (e.g., `RN_Combined_Upgrade-04Jun2026.aar`)
- **Node modules AAR renaming**: For each library in `node_modules`, renames its release AAR with npm version (e.g., `react-native-release_0-80-2.aar`)
- **Hardcoded RN version `0.80.2`**: Version is hardcoded in dependencies

### 2. `android/app/src/main/AndroidManifest.xml`
- **Comments out LAUNCHER intent-filter**: Library modules don't have launcher activities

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

### 4. `android/build.gradle`
- **Adds duplicate maven repositories**: Some are redundant since RN already configures them
- **Adds `Dynatrace` gradle plugin**: APM tool (may not be needed)
- **Adds `subprojects` block with `resolutionStrategy`**: Forces all `com.facebook.react` dependencies to use version `0.80.2`
- **Adds `flatDir { dirs("./app/libs") }`**: For local JAR dependencies (not currently used)

### 5. `android/gradle.properties`
- **Adds `kotlin.jvm.target.validation.mode=IGNORE`**: Suppresses Kotlin JVM target validation warnings

## Usage
```bash
git apply android_this_repo.patch
```

## Notes
- This patch has hardcoded React Native version `0.80.2` in several places
- Consider using `android_dynamic_RN_Version.patch` instead for dynamic version handling