# CHECKPOINT — angler (DumbOS / lineage-22.2 Android 15)

- **Tanggal/Waktu:** 2026-12-04 00:41 WIB (Clean `-user` Build `lineage_angler-bp1a-user` Selesai & Terverifikasi)
- **Build ID / Artifact Terakhir:** `DumbOS-22.2-20261203-UNOFFICIAL-angler.zip` (`911,803,429` bytes / ~869.6 MiB, `-user`, SHA-256: `1916e12113cba24638ab4d8161d3560abb60222df44f8e0b316246e1251a5dd9`) | `boot.img` (`12,730,368` bytes, SHA-256: `779f02a5cf04ee49b3bb4b8172930f148ee51e2173099a673977199fe3e61115`) | `recovery.img` (`24,489,984` bytes, SHA-256: `aebbc31bfe7c6150c39f3e992bf20fea1209792949ff563ccffe6067c6f402a0`)
- **Platform Base:** `DumbOS-ROM/android@lineage-22.2` (`BUILD_ID=BP1A.250505.005`, `frameworks/base@9c6aaeec`, `packages/apps/Settings@93d3b733`, `vendor/lineage@bd9c6e69`, `vendor/dumbos@85c24950`)
- **Device Tree:** `LineageOS-Nexus-6P/android_device_huawei_angler@lineage-22.2`
- **Vendor Blobs:** `LineageOS-Nexus-6P/android_vendor_huawei_angler@lineage-22.2`
- **Kernel:** `eiarf/android_kernel_huawei_angler@lineage-22.2` (Linux 3.10, `angler_defconfig` + `CONFIG_RT_GROUP_SCHED=n`) | **SELinux:** Enforcing
- **Batas Partisi:**
  - `boot` <= `33554432` bytes (aktual `12730368`, `37.94%`)
  - `recovery` <= `33554432` bytes (aktual `24489984`, `72.99%`)
  - `system` <= `3221225472` bytes (aktual `1676423712`, `52.04%`)
  - `vendor` <= `209715200` bytes (aktual `161751132`, `77.13%`)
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
  - `0003-angler-Add-lineage_angler-bp1a-user-lunch-choice.patch` — Menambahkan `lineage_angler-bp1a-user` ke `COMMON_LUNCH_CHOICES` di `AndroidProducts.mk` untuk target build `-user`.
- **DumbOS (`patches/frameworks_base/`, `patches/vendor_partner_gms/`, `patches/vendor_dumbos/`):**
  - `0001-fonts-Disable-installable-on-AOSP-fonts-xml-for-Dumb.patch` — Menyetel `installable: false` pada `fonts.xml` dan `font_fallback.xml` di `frameworks/base/data/fonts/Android.bp` agar tidak bentrok dengan `PRODUCT_COPY_FILES` font milik `vendor/dumbos`.
  - `0001-GmsCore-Fix-zip2zip-glob-pattern-for-Android-15.patch` — Mengubah pola `zip2zip` di `vendor/partner_gms/GmsCore/Android.mk` dari `/**` menjadi `/**/*` agar kompatibel dengan `zip2zip` Android 15.
  - `0001-DumbLauncher-Fix-recents_footer_hint-string-referenc.patch` — Mengubah `@string/recents_hint` menjadi `@string/recents_footer_hint` di `vendor/dumbos/apps/DumbLauncher/res/layout/activity_recents.xml`.

## 3. Issue Terbuka / Keterbatasan Diketahui
- Build **`-user`** (`lineage_angler-bp1a-user`) sudah selesai bersih (`24:12`, 0 error, 0 kontaminasi `bullhead`) dan diunduh ke `"D:\Custom Rom's Stuff\Project Custom Rom Huaweii Nexus 6p\build by me"`; tinggal uji flash/boot di perangkat fisik.
- `CONFIG_SLUB_DEBUG` tidak aktif di `angler_defconfig` (sesuai rekomendasi produksi DumbOS; aktifkan sementara hanya jika terjadi korupsi SLUB saat bring-up).

## 4. Hipotesis yang Sudah Digugurkan (Ruled-Out)
- *Overriding `fonts.xml`/`font_fallback.xml` via `prebuilt_etc` `overrides` di `vendor/dumbos/prebuilt/Android.bp`:* DIGUGURKAN. `installs-lineage_angler.mk` tetap meng-emit target install AOSP sehingga bentrok di Kati; solusinya adalah `installable: false` di `frameworks/base/data/fonts/Android.bp` (tetap menjaga target host/ravenwood).
- *Mengatasi foto hijau kamera depan hanya dengan `persist.camera.CDS=Off` di `build.prop`:* DIGUGURKAN. `logcat` membuktikan `android.hardware.camera.provider@2.4-service` ditolak SELinux (`W libc: Access denied finding property "persist.camera.CDS"`), sehingga wajib mengubah fallback default di `QCamera3HWI.cpp`.

## 5. Bukti Audit Terakhir
- **Audit Clean `-user` Build (2026-12-04 00:41 WIB):**
  - Build bersih (`repo forall` reset + hapus `bullhead` + `mka installclean`) di `waffle.serverhive.in` (`~/dumbos-15`, waktu `24:12`, exit code `0`, 0 error `-user`).
  - `DumbOS-22.2-20261203-UNOFFICIAL-angler.zip` (`-user`): `911,803,429` bytes (~869.6 MiB), SHA-256 lokal terverifikasi 100%: `1916e12113cba24638ab4d8161d3560abb60222df44f8e0b316246e1251a5dd9`
  - `boot.img`: `12,730,368` bytes (`37.94%` dari `33,554,432` bytes), SHA-256: `779f02a5cf04ee49b3bb4b8172930f148ee51e2173099a673977199fe3e61115`
  - `recovery.img`: `24,489,984` bytes (`72.99%` dari `33,554,432` bytes), SHA-256: `aebbc31bfe7c6150c39f3e992bf20fea1209792949ff563ccffe6067c6f402a0`
  - `system.img`: `1,676,423,712` bytes (`52.04%` dari `3,221,225,472` bytes)
  - `vendor.img`: `161,751,132` bytes (`77.13%` dari `209,715,200` bytes)
  - `nexus6p_patches/verify.sh` lulus `30/30` test sebelum patch device diterapkan.
