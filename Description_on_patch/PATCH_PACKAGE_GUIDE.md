# Patch-Package Guide

## What is patch-package?

`patch-package` lets you modify dependencies in `node_modules` and save those changes as patch files. This is useful when:
- A library has a bug and you need to fix it before the maintainer releases an update
- You need to customize a third-party library
- You want to track necessary modifications to node_modules in version control

## Installation

```bash
npm install patch-package --save-dev
# or
yarn add patch-package --dev
```

Then add to `postinstall` script in `package.json`:

```json
{
  "scripts": {
    "postinstall": "patch-package"
  }
}
```

## Creating a Patch

### 1. Make your changes to a file in `node_modules`

```bash
# Example: Modify react-native's MainApplication.kt
nano node_modules/react-native/.../MainApplication.kt
```

### 2. Create the patch

```bash
npx patch-package <package-name>

# Example for react-native
npx patch-package react-native
```

This creates a `.patch` file in the `patches/` directory.

### 3. Commit the patch file

```bash
git add patches/react-native.patch
git commit -m "fix: custom react-native modification"
```

## Applying Patches

### Automatic (via postinstall)

When someone runs `npm install` or `yarn`, the `postinstall` script automatically applies all patches in the `patches/` directory.

### Manual Application

```bash
# Apply all patches
npx patch-package

# Apply a specific package's patch
npx patch-package react-native

# Apply with a custom patches directory
npx patch-package --patch-dir=custom-patches
```

## Reversing Patches

### Reverse a single patch (undo changes from a patch)

```bash
npx patch-package --reverse

# Example: Reverse react-native changes
npx patch-package react-native --reverse
```

### Reverse all patches

```bash
npx patch-package --reverse --all
```

### Using git to revert

```bash
# Revert the patched file directly
git checkout node_modules/react-native/.../MainApplication.kt

# Then delete the patch file
rm patches/react-native.patch
```

## Managing Multiple Patches

### Patch file naming

Patches are created as `<package-name>+.patch` or with version info:
```
patches/react-native+0.80.2.patch
patches/react-native+0.80.2-123-abcd.patch  # with diff
```

### List installed patches

```bash
ls patches/
```

### Delete a patch

```bash
rm patches/react-native.patch
git commit -m "chore: remove react-native patch"
```

## Options

| Option | Description |
|--------|-------------|
| `--dir` | Custom patches directory (default: `patches/`) |
| `--reverse` | Reverse (undo) the patch |
| `--all` | Apply/reverse all patches |
| `--patch-extension` | Custom file extension (default: `.patch`) |
| `--exclude` | Exclude certain packages |
| `--case-sensitive` | Use case-sensitive file paths |

## Example Workflow

```bash
# 1. Install patch-package
npm install patch-package --save-dev

# 2. Add postinstall to package.json
npm pkg set scripts.postinstall="patch-package"

# 3. Make changes to node_modules
# Edit: node_modules/some-package/index.js

# 4. Create patch
npx patch-package some-package

# 5. Commit patch
git add patches/some-package.patch
git commit -m "fix: patched some-package for custom behavior"

# On other machines or after fresh install:
npm install  # patches auto-apply via postinstall

# To undo temporarily:
npx patch-package some-package --reverse

# To re-apply:
npx patch-package some-package
```

## Integration with This Project

This project uses patches for React Native Android modifications:

```
Description_on_patch/
├── android_this_repo_README.md          # Explains android_this_repo.patch
├── android_dynamic_RN_Version_README.md # Explains android_dynamic_RN_Version.patch
└── PATCH_PACKAGE_GUIDE.md               # This file - General patch-package usage
```

The `android_this_repo.patch` and `android_dynamic_RN_Version.patch` files in the root `patches/` directory are git-formatted patches (created with `git diff`), not patch-package patches.

For `patches/` directory patches:
```bash
# Apply
npm run patch:apply

# Revert
npm run patch:revert
```