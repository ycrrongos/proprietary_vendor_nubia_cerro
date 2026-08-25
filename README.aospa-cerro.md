# AOSPA cerro delta on proprietary_vendor_nubia_cerro

Base: [`nubia-sm8650-devs/proprietary_vendor_nubia_cerro`](https://github.com/nubia-sm8650-devs/proprietary_vendor_nubia_cerro) `lineage-23.2` (this repo is a fork).

## Our changes (branch `aospa-cerro` / see commits)

- `Android.bp`: `soong_namespace` imports for CAF display (`commonsys-intf/display`)
- `Android.bp`: `check_elf_files: false` on prebuilt shared libs (AOSPA namespaced CAF ELF allowlist gap)

Blobs themselves are unchanged from upstream.

## Author note

Some Android basics; most cerro bringup (including these vendor makefile tweaks) was vibecoded / AI-assisted.
