# spesn (Xiaomi Redmi Note 11) — HakiOS port notes

Phone: **Redmi Note 11 / Note 11 NFC** (`spes` / `spesn`, models 2201117TG/TI/TL/TY),
SoC **SM6225 "khaje" (Snapdragon 680)**, GPU **Adreno 619** (A6xx family, no GMU),
UFS on `4804000.ufshc`, panel `qcom,mdss_dsi_panel_k7_38_0c_0b_fhdp_video`
(`androidboot.lcmtype=dsi_panel_c3q_45_02_0c_fhdp_video_display`), PMIC PM6125,
touch FocalTech (from the live FDT).

Tracker: https://hackios.appaiproxy.com/device/redmi-note-11

## What was built and how (2026-12-06, on a Windows Server 2022 host, WSL1 Ubuntu 24.04)

Everything below is reproducible; no Apple file is in this repository.

1. **Device package** — from the phone's own live device tree:

   ```
   adb shell cat /sys/firmware/fdt > fdt-spesn.dtb        # from OrangeFox recovery
   dtc -I dtb -O dts fdt-spesn.dtb -o phone-spesn.dts
   tools/hakios-device.py new spesn --soc sm6225 --title "Xiaomi Redmi Note 11 (spesn)" \
        --vendor Xiaomi --maintainer MsD0S2000 --fdt phone-spesn.dts
   ```
   Result: `devices/spesn/` (device.conf, spesn_defconfig, spesn.config, metal.args,
   soc.args, soc/ for sm6225). `tools/hakios-device.py check spesn` holds together.
   10 of 16 `soc_*` values were read from the tree; missing (modem family):
   `soc_ipcc, soc_aoss, soc_rsc, soc_cmd_db, soc_mpss_mem, modem_ipa_fw_at`.

2. **Kernel** (`common` branch tooling, xnu-12377):

   ```
   make spesn_defconfig && make config
   export THEOS=~/theos DSYMUTIL=$(command -v dsymutil)
   kernel/build.sh -j2
   ```
   Produces `hakios-kernel` (Mach-O 64-bit arm64, 18,473,744 bytes) in ~15 min
   on a Core 2 Duo E8400. Toolchain fixes needed on a plain Ubuntu host:

   - theos' Linux toolchain (`iOSToolchain-x86_64.tar.xz` from
     L1ghtmann/llvm-project releases) unpacked into `$THEOS/toolchain/linux/iphone`
     with `$THEOS/sdks/iPhoneOS16.5.sdk` linked from theos/sdks;
   - `xnu-deps/host/bin/xnu-clang` calls **/usr/bin/clang**: symlink it to clang-20;
   - `xnu-deps/setup.sh` needs `uuid-dev` (its stage 2 builds `firehose_kernel`
     and `pthread` only after `exporthdrs` succeeds);
   - `DSYMUTIL` comes from `xcrun` (macOS-only): export llvm's `dsymutil`.

3. **IPSW and loader** — iPhone12,1 iOS 27.2 (24B119), the build the Darwin 27
   tooling pins:

   ```
   darwin/tools/unpack.sh iPhone12,1_27.2_24B119_Restore.ipsw ../ios27
   arch/arm64/boot/build.sh          # loader.efi 94,208 B, real iPhone12,1 identity
   ```
   The unpack yields `rootfs/`, `cryptex/{os,app}/`, `dyld/`, `var.skel`,
   `BuildManifest.plist` and `DeviceTree.bin` (234,920 B) — the last is what
   `xnuloader/mkidentity.sh` reads.

4. **Darwin user space** (`common` branch):

   ```
   darwin/userland/inj26.sh          # 20 libhakios-*.dylib + HakiosAudio (arm64e, signed)
   darwin/userland/root26-darwin.sh  # root26-darwin.apfs, flashboot.apfs, jobs26/
   cc -O2 -o arch/arm64/tools/pacstrip arch/arm64/tools/pacstrip.c -lcrypto
   arch/arm64/tools/pacstrip cache $IOS/dyld-strip $IOS/dyld/dyld_shared_cache_arm64e*
   python3 darwin/tools/fips26.py $IOS/dyld-strip
   LAUNCHDAEMONS=$IOS/jobs26 WORK=$IOS/image-tree-prune \
       python3 darwin/tools/mkimage26.py --prune $IOS/system27-prune.apfs
   ```
   `pacstrip cache` took 10m41s (372,706 page hashes over 80 CodeDirectories).
   `fips26.py` warned "the stored value is not in this cache" — the corecrypto
   FIPS HMAC was not found in the stripped cache; the `fips` boot task may fail
   and this is the first thing to check in a failing boot log.

5. **System image note.** `tools/apfs/mkapfs.py` is already multi-process for
   compression (ProcessPoolExecutor with `cpu_count()` workers). It is
   memory-hungry: on an 8 GB machine with WSL2's default ~4 GB, 6 workers get
   OOM-killed (`BrokenProcessPool`), so this repository carries a one-line fork
   of it in `tools/mkapfs-worker-patch.md` allowing `MKAPFS_WORKERS`; 3 workers
   fit comfortably. The output must stay under **4,294,967,295 bytes** —
   fastboot's download command declares its length in 8 hex digits (a 32-bit
   field in the protocol, implemented by the phone's signed ABL; not patchable
   host-side). HakiOS' loader exists to sidestep it by staging big images itself.

## State

- kernel, loader (real identity), injected libraries, boot image and launchd
  jobs: **built**
- system image: **building**
- boot on the phone: **not attempted yet**