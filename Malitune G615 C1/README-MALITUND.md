# MaliTune G615 — Android CI overlay

This folder contains a GitHub Actions workflow overlay for building the existing
Mesa PanVK Android/kbase project with its `g615-v11-csf` development profile.

## Important status

This is **not a new GPU driver implementation** and it does not contain a
prebuilt `.so`. It automates compilation of the upstream/community PanVK source.
The resulting driver is experimental and is not validated on the Redmi Note 15
Pro 5G, MT6878, Mali-G615 MC2, or GTA V Android Launcher yet.

The user's device reports:
- Android 16 / API 36
- MT6878
- Mali-G615 MC2
- kernel 6.1.138
- `/dev/mali0`
- stock GLES r44p1

The workflow targets Android API 35 because that is the documented build
invocation for the referenced PanVK project. It does not change the device's
Android version.

## Setup using GitHub Actions

1. Fork https://github.com/zenithblue-oss/panvk-kbase-android
2. Extract this overlay ZIP.
3. Copy `.github/workflows/build-android.yml` into the root of your fork.
4. Copy `README-MALITUNE.md` into the root of your fork.
5. Commit and push the files.
6. Open the **Actions** tab in your fork.
7. Select **MaliTune G615 Android build** and choose **Run workflow**.
8. When the run finishes, download the artifact named
   `MaliTune-G615-Android-arm64`.

The workflow:
- fetches the Mesa revision pinned by the upstream repository;
- applies the upstream `g615-v11-csf` patch profile;
- builds `libvulkan_panfrost.so` for Android ARM64;
- runs the upstream binary validation script;
- uploads the `.so` and build metadata.

## Why no custom JSON is fabricated here

The exact runtime manifest/package format depends on the frontend that loads
the driver (for example an AdrenoTools-compatible loader or a launcher-specific
driver manager). A generic Vulkan ICD JSON is not automatically interchangeable
with Android's system Vulkan HAL or every Winlator fork. Do not install a
made-up manifest or replace `/vendor/lib64/hw/vulkan.mali.so`.

After the build, identify the exact GTA V Android Launcher/Winlator fork and
its driver-import format. Then package the binary with the correct manifest
for that loader.

## Device validation still required

Before considering the build usable, collect:
- GPU ID / GPU revision from PanProbe or a trusted Vulkan device query;
- whether the launcher exposes an alternate-driver import option;
- launcher name and version;
- Wine/Box64 or FEX version, and DXVK version if used;
- PanVK logs and game logs.

Test only through the launcher's supported per-app driver selection. Keep the
stock vendor driver as the fallback. Do not overwrite vendor/system libraries,
change SELinux policy, or flash a kernel module for this experiment.

## Upstream build commands

The workflow follows the documented commands:

```sh
./scripts/fetch-mesa.sh
./scripts/apply-patches.sh --profile g615-v11-csf
./scripts/build-android.sh --profile g615-v11-csf --api 35
./scripts/validate-binary.sh --abi android dist/android-g615-v11-csf/libvulkan_panfrost.so
```

Upstream project:
https://github.com/zenithblue-oss/panvk-kbase-android

Profile: `g615-v11-csf`

The upstream project documents tested Mali-G615 MC6 hardware, not this
specific MC2 device. Shared architecture is not proof of identical runtime
compatibility or better game performance.
