# CHECKPOINT — angler (DumbOS / lineage-22.2 Android 15)

- **Tanggal/Waktu:** 2026-11-26 03:46 WIB (Rebuild Full ROM dengan Update DumbOS `c57d659cb`)
- **Build ID / Artifact Terakhir:** `DumbOS-22.2-20261125-UNOFFICIAL-angler.zip` (`926,583,625` bytes / ~883.7 MiB, SHA-256: `9c39541cd7618c83e3ccb4aafc01e456bcb89fbdfe36cd1b7b04535506c6ac81`) | `boot.img` (`12,980,224` bytes, SHA-256: `95139e9a0310f5d54f160904471e822ba143a5ac624e77b5495ad660d5bf9895`) | `recovery.img` (`24,571,904` bytes, SHA-256: `94b996929307beaf4f322cd6ebc9601ed0810cc24c7b6ff2fb0610e4c2e1923b`)
- **Platform Base:** `DumbOS-ROM/android@lineage-22.2` (`BUILD_ID=BP1A.250505.005`, `frameworks/base@c57d659cb` microG spoofing + `NavigationBarControllerImpl` fix, `vendor/dumbos@7bc0bdf` `DumbQuickStepService`)
- **Device Tree:** `LineageOS-Nexus-6P/android_device_huawei_angler@lineage-22.2`
- **Vendor Blobs:** `LineageOS-Nexus-6P/android_vendor_huawei_angler@lineage-22.2`
- **Kernel:** `eiarf/android_kernel_huawei_angler@lineage-22.2` (Linux 3.10, `angler_defconfig` + `CONFIG_RT_GROUP_SCHED=n`) | **SELinux:** Enforcing (default device tree, verifikasi saat Fase 2)
- **Batas Partisi:**
  - `boot` <= `33554432` bytes (aktual `12980224`, `38.68%`)
  - `recovery` <= `33554432` bytes (aktual `24571904`, `73.23%`)
  - `system` <= `3221225472` bytes (aktual `1716331040`, `53.28%`)
  - `vendor` <= `209715200` bytes (aktual `163672156`, `78.04%`)
  - `cache` <= `104857600` bytes (aktual `140` used, `0.00%`)

## 1. Do Not Break List (Target Verifikasi Bring-Up)
- [ ] Boot & ADB stabil (`sys.boot_completed=1`, 0 kernel panic / SLUB corruption)
- [ ] Syscall `renameat2` (32-bit compat syscall 382) aktif & Telegram/SharedPreferences tersimpan permanen
- [ ] Display & Touch (`1440x2560`, HWC2/Gralloc1)
- [ ] Audio Speaker & 3.5mm Jack (`wcd9xxx-mbhc` CS mode fix)
- [x] DumbOS UX (`DumbLauncher`, `DumbQuickStepService@7bc0bdf`, `NavigationBarControllerImpl` `supportsTaskbar() == false`, `microG` full spoofing `c57d659cb`)
- [ ] Thermal / CPU / GPU / ZRAM (`CONFIG_ZRAM=y`, `CONFIG_ZRAM_LZ4_COMPRESS=y`)
- [ ] RIL / Modem / Wi-Fi (`bcmdhd`) / Bluetooth (`BCM4358`) / GNSS / SensorHub (`nanohub`) / Camera

## 2. Daftar Patch Aktif (Synced & Idempotent)
- **Kernel (`eiarf/android_kernel_huawei_angler@lineage-22.2`):**
  - `3f321c4d` — `arm64: compat: Wire up sys_renameat2 for 32-bit compat syscalls` (mengubah stub `sys_ni_syscall` menjadi `sys_renameat2` di `arch/arm64/include/asm/unistd32.h:789`)
  - `f0ad3a43` — `ASoC: wcd9xxx-mbhc: Do not reject valid headset voltages in CS mode` (fix deteksi jack 3.5mm di `sound/soc/codecs/wcd9xxx-mbhc.c`)
- **Platform (`LineageOS-Nexus-6P/nexus6p_patches@lineage-22.2`):**
  - Seluruh 19 series patch platform diterapkan bersih di atas `frameworks/base@c57d659cb` & lolos `verify.sh` (30/30 test OK).
- **Device (`patches/device/`):**
  - `0001-angler-Allowlist-READ_PRIVILEGED_PHONE_STATE-for-PhhI.patch` — Menambahkan `READ_PRIVILEGED_PHONE_STATE` ke `privapp-permissions-me.phh.ims.xml`.
  - `0002-angler-camera-Disable-CDS-by-default-to-fix-green-fr.patch` — Menyetel default `CDS` ke `Off` (`CAM_CDS_MODE_OFF`) di `QCamera3HWI.cpp` agar low-light `img_sw_cds` tidak merusak 3/4 chroma foto kamera depan.
- **DumbOS (`patches/frameworks_base/` & `patches/vendor_partner_gms/`):**
  - `0001-fonts-Disable-installable-on-AOSP-fonts-xml-for-Dumb.patch` — Menyetel `installable: false` pada `fonts.xml` dan `font_fallback.xml` di `frameworks/base/data/fonts/Android.bp` agar tidak bentrok dengan `PRODUCT_COPY_FILES` font milik `vendor/dumbos`.
  - `0001-GmsCore-Fix-zip2zip-glob-pattern-for-Android-15.patch` — Mengubah pola `zip2zip` di `vendor/partner_gms/GmsCore/Android.mk` dari `/**` menjadi `/**/*` agar kompatibel dengan `zip2zip` Android 15.

## 3. Issue Terbuka / Keterbatasan Diketahui
- Patch `0002-angler-camera-Disable-CDS-by-default-to-fix-green-fr.patch` sudah tersimpan di `patches/device/` dan `PATCHES.md`, tinggal di-compile ke `camera.msm8994.so` / ROM `.zip` pada build server berikutnya (build `angler-20261126` belum memuat patch ini).
- `CONFIG_SLUB_DEBUG` tidak aktif di `angler_defconfig` (sesuai rekomendasi produksi DumbOS; aktifkan sementara hanya jika terjadi korupsi SLUB saat bring-up).

## 4. Hipotesis yang Sudah Digugurkan (Ruled-Out)
- *Overriding `fonts.xml`/`font_fallback.xml` via `prebuilt_etc` `overrides` di `vendor/dumbos/prebuilt/Android.bp`:* DIGUGURKAN. `installs-lineage_angler.mk` tetap meng-emit target install AOSP sehingga bentrok di Kati; solusinya adalah `installable: false` di `frameworks/base/data/fonts/Android.bp` (tetap menjaga target host/ravenwood).
- *Mengatasi foto hijau kamera depan hanya dengan `persist.camera.CDS=Off` di `build.prop`:* DIGUGURKAN. `logcat` membuktikan `android.hardware.camera.provider@2.4-service` ditolak SELinux (`W libc: Access denied finding property "persist.camera.CDS"`), sehingga wajib mengubah fallback default di `QCamera3HWI.cpp`.

## 5. Bukti Audit Terakhir
- **Audit Rebuild Full ROM (2026-11-26 03:46 WIB):**
  - Build di `waffle.serverhive.in` (`~/dumbos-15`, waktu `25:34`, exit code `0`).
  - `frameworks/base` memuat `c57d659cb` (full microG signature spoofing + `NavigationBarControllerImpl` fix), `vendor/dumbos` pada `7bc0bdf` (`DumbQuickStepService`).
  - `DumbOS-22.2-20261125-UNOFFICIAL-angler.zip`: `926,583,625` bytes (~883.7 MiB), SHA-256 lokal terverifikasi 100%: `9c39541cd7618c83e3ccb4aafc01e456bcb89fbdfe36cd1b7b04535506c6ac81`
  - `boot.img`: `12,980,224` bytes (`38.68%` dari `33,554,432` bytes), SHA-256: `95139e9a0310f5d54f160904471e822ba143a5ac624e77b5495ad660d5bf9895`
  - `recovery.img`: `24,571,904` bytes (`73.23%` dari `33,554,432` bytes), SHA-256: `94b996929307beaf4f322cd6ebc9601ed0810cc24c7b6ff2fb0610e4c2e1923b`
  - `system.img`: `1,716,331,040` bytes (`53.28%` dari `3,221,225,472` bytes)
  - `vendor.img`: `163,672,156` bytes (`78.04%` dari `209,715,200` bytes)
  - `nexus6p_patches/verify.sh` lulus `30/30` test.
  - **GitHub Release:** `https://github.com/DumbOS-ROM/releases/releases/tag/angler-20261126`
