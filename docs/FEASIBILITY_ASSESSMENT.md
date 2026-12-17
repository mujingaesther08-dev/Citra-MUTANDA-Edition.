# Feasibility assessment — MUTANDA target

**Assessment date:** 2026-12-17  
**Status:** preliminary; no local build or device benchmark has been performed.

## Reported target

- Android 7.0
- Android userspace ABI reported as 32-bit
- MediaTek MT6735, quad-core up to approximately 1.50 GHz
- ARM Mali-T720
- OpenGL ES 3.1
- Approximately 2.8 GB RAM

## Upstream requirements checked

The current Azahar project documentation lists the following Android minimum requirements:

- Android 10.0 or newer, 64-bit
- Snapdragon 835 SoC or better
- OpenGL ES 3.2 or Vulkan 1.1
- 2 GB RAM minimum; 4 GB recommended

Source: https://github.com/azahar-emu/azahar

The archived Citra FAQ states that Android support requires a 64-bit operating system, Android 9.0 or newer, and OpenGL ES 3.2 or Vulkan 1.1. It also says official 32-bit operating systems are not planned.

Source: https://citra.azahar-emu.org/wiki/faq/

## Preliminary conclusion

The reported MUTANDA configuration falls below the documented Android OS, ABI, and graphics API requirements of current Azahar, and below the documented Android requirements in the archived Citra FAQ.

Therefore, a current official Azahar Android build is not a realistic drop-in target for this tablet. This does **not** prove that no historical or heavily modified experimental build could ever start; it means such a port would be a separate engineering effort with a high likelihood of severe performance and compatibility limits.

No APK should be promised until the exact ABI, driver extensions, source revision, and build toolchain have been verified.

## Required next evidence

1. Exact ABI list from Android (for example, `armeabi-v7a`).
2. Full Citra MMJ version/build identifier.
3. Android logcat captured while reproducing the crash.
4. GPU extension list, not only the OpenGL ES version.
5. A minimal native test build proving that the toolchain can target the device.

## Decision gate

Do not start a full emulator port until the above evidence establishes a plausible route. If the tablet is confirmed to be 32-bit Android 7 with only OpenGL ES 3.1, the recommended project outcome may be a documented feasibility result rather than an unusable APK.
