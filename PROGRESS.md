# PROGRESS — Ar Project1

Repo: `yutu77736-ui/New-Game-3D` (branch main), diperbarui tiap tahap kecil.

## Status
- Tahap 0 boot test: APK ter-build resmi Unity+Gradle, terverifikasi isi/signature. Boot HP fisik BELUM terbukti, menunggu tes pengguna (install, buka 3x, tombol, screenshot).
- Nama game resmi: **Ar Project1** (product name di APK terverifikasi).
- Proyek: Unity baru terpisah, proyek lama tidak diubah. Godot tidak dilanjutkan.

## Player Settings
- Unity 6000.3.31f1 LTS, Built-in Render Pipeline.
- Minimum API 25 (Android 7.1), target API 36, package `com.jejak.hunter.baru`, versionCode 1, versionName `0.1.0-tahap0`.
- IL2CPP, ABI armeabi-v7a + arm64-v8a.
- Graphics API: OpenGL ES 3.0 satu-satunya/utama, tanpa fallback ES 2.0, bukan Vulkan.
- Tekstur ETC2, Strip Engine Code ON, Managed Stripping Medium, Minify release/debug ON.
- Preset Rendah nanti: resolusi via Screen.SetResolution/RenderTexture (Built-in RP tidak punya render scale slider), UI tetap tajam.
- RAM aktif target 900 MB–1,2 GB, LOD/chunking/culling/pooling/baked lighting terkunci sesuai ATURAN-WAJIB.

## Rekap aset Blender
- Tahap 0: belum ada aset Blender di game. Scene boot kubus+tanah prosedural Unity, 24 tris, 0 tekstur, 2 material.
- Pipeline Blender 5.3.1 terverifikasi terpisah (contoh GLB/FBX 3.460 tris).
- Anggaran blueprint: Hunter 4.500 tris/1024, NPC 2.000–2.400/512, Goblin 1.600, Raja 2.500, 1 material/objek.

## Verifikasi APK Tahap 0
- File: `jejak-hunter-tahap0-boot.apk`, 22.126.057 byte.
- SHA-256: `28305cb695ecb414d07585b56461c12de79820453e2d9c10fe0e55322fe9e22f`.
- Manifest: minSdk 25, targetSdk 36, label Ar Project1, launchable UnityPlayerGameActivity.
- Isi: classes.dex, AndroidManifest, kedua ABI libunity, libil2cpp, libmain, libgame, libswappywrapper, libc++_shared.
- Signature: apksigner verifies, v2 true, debug signer (belum keystore rilis).
- Build: Unity headless resmi mengekspor proyek Gradle + IL2CPP kedua ABI; Gradle assembleRelease resmi dijalankan terpisah offline dari repo Maven lokal karena proxy sandbox memutus dispatch daemon dan unduhan plugin. Bukan packaging manual aapt2/d8.

## Blocker / Next
- Blocker: boot HP fisik belum terbukti. Tes: install bersih, buka 3x, lihat kubus berputar + teks Ar Project1, tekan TES TOMBOL, tutup-buka lagi, screenshot bila crash.
- Next setelah boot lulus: Tahap 1 dunia kosong chunking + joystick + kamera TPS, gerbang persetujuan pengguna.
- Keamanan: .gitignore melarang keystore/jks/password/API key/token/secret. Jangan commit kredensial apa pun.

## Update Tahap 0 Fix (magenta)
- Tes HP fisik: BOOT LULUS, VISUAL GAGAL magenta, kubus/teks/tombol tidak muncul.
- Diagnosis: material runtime Shader.Find("Standard") ter-strip IL2CPP + OnGUI hilang.
- Perbaikan diterapkan di kode: scene terbake kamera (0,2,-5) kubus (0,1,0), Directional Light, material asset Standard/Mobile-Diffuse/Unlit-Color referensi langsung, Always Included Shaders, Managed Stripping Low, link.xml, TextMesh font LegacyRuntime, versionCode 2 / 0.1.1-tahap0-fix.
- Blocker build ulang: Unity 6000.3.31f1 menolak lisensi ("No valid Unity Editor license found") pada 19 Des 2026, APK fix belum ter-build. Perlu aktivasi/login ulang Unity Personal oleh pengguna, lalu build ulang ar-project1-tahap0-fix.apk.
- Update build ulang: lisensi Unity Personal aktif terverifikasi. Export Gradle Unity resmi BERHASIL setelah Always Included Shaders dipersempit ke Standard/Mobile-Diffuse/Unlit-Color (shader GUI/Internal menyebabkan gagal tulis unity_builtin_extra). Gradle 9.3.1 resmi diunduh, tetapi assembleRelease dari export dan build APK langsung Unity sama-sama gagal di sandbox: "Could not dispatch a message to the daemon" (daemon mati sebelum menerima build, bahkan untuk `gradle help`). APK fix belum terhasil/terverifikasi; bukan kegagalan kode/shader. Langkah berikutnya: jalankan assembleRelease di lingkungan yang daemon Gradle-nya bisa hidup, atau perbaiki dispatch daemon sandbox, lalu verifikasi label/versionCode2/minSdk25/ABI/signature/SHA.
- Update build ulang 19 Desember 2026: assembleRelease GradleExportFix BERHASIL (BUILD SUCCESSFUL 11m31s, 89 tasks) setelah preferIPv4Stack di JVM daemon + proxy init script + truststore CA sandbox untuk unduh AGP 9.1.1 dari Google Maven. APK fix: `ar-project1-tahap0-fix.apk`, 23.158.685 byte, SHA-256 `471b3bb0f246b3612c978689f585305463ff6c3495378c9980f51e63c6e6ceeb`, label Ar Project1, package com.jejak.hunter.baru, versionCode 2, versionName 0.1.1-tahap0-fix, minSdk 25, targetSdk 36, kedua ABI armeabi-v7a+arm64-v8a lengkap libunity/libil2cpp/libmain/libgame/libswappywrapper/libc++_shared, classes.dex, signature v2 verifies. Visual magenta fix BELUM teruji HP fisik, menunggu tes pengguna: kubus berputar, teks, tombol, bukan magenta.

## Update Tahap 1 (revisi peta 600x600 + gunung)
- Tahap 0 LULUS HP fisik pengguna: magenta hilang, kubus oranye normal, OpenGLES3 aktif, tombol 46x tanpa crash.
- Tahap 1: dunia 600x600m, grid 12x12 chunk 50m, aktif 3x3 Rendah / 5x5 Sedang + histeresis 1 chunk (SetActive, bukan Destroy), sungai tengah + 2 jembatan kayu, jalan penghubung, 4 zona warna ground berbeda (Desa NW, Elf NE, Dwarf SW, Goblin SE).
- Gunung besar tengah agak kiri (x=-75 = 37,5% dari kiri, z=0 50% vertikal), tinggi 80m, radius 95m, mesh prosedural LOD0 28 segmen x 8 ring = 448 tris, LOD1 14x4 = 112 tris, puncak salju, collider cincin 12 BoxCollider sederhana di kaki, bisa dikelilingi.
- Pemain kapsul sementara, joystick kiri, swipe kanan kamera TPS spherecast anti-tembus, tombol Sprint/Lompat, HUD mini FPS/zona/preset, preset Rendah Screen.SetResolution 75%, Sedang native.
- Player Settings: Unity 6000.3.31f1, API 25, ARMv7+ARM64, IL2CPP, OpenGL ES 3.0, ETC2, material asset Mobile/Diffuse referensi langsung, tanpa Shader.Find runtime.
- APK: ar-project1-tahap1.apk, 23.298.989 byte, SHA-256 66ef0a6f3fd143d63c8a2d680f73c34bfc658036b1a24c8d7fe191f0106a2625, versionCode 3, versionName 0.2.0-tahap1, minSdk 25 targetSdk 36, kedua ABI lengkap, signature v2 verifies. Build Gradle sukses 11m27s.
- Belum teruji HP fisik Tahap 1. Tes: jalan lintas zona, seberangi jembatan, kelilingi gunung, preset Rendah/Sedang, FPS, screenshot.

## Update Tahap 1.1 (perbaikan kamera/joystick/warna/UI)
- Tes HP Tahap1: performa/dunia LULUS FPS28-30 Rendah, gunung jelas, tidak crash. Bug kamera flicker, joystick lompat, tanah putih, teks terpotong.
- Perbaikan: fingerId ketat joystick kiri vs kamera kanan, TouchPhase.Began reset lastTouchPos delta frame pertama diabaikan, base joystick fixed kiri bawah, kamera free-look orbit GTA tengah-belakang atas gerak relatif yaw360 pitch-15..65 spherecast tombol Jarak Dekat/Sedang/Jauh, material Unlit/Color langsung Desa hijau cerah Elf hijau tua Dwarf abu Goblin cokelat sungai biru, light0.7 ambient0.22, UI tombol lebar teks LOMPAT/SPRINT/Preset tidak terpotong.
- APK ar-project1-tahap1.1.apk 23.300.233 byte SHA-256 13173858f15e7494dcefb33ed31241cebd260556f03961b52ca0b92ba9fea033 versionCode4 versionName0.2.1-tahap1.1 minSdk25 target36 ARMv7+ARM64 lengkap signature v2 verifies. Build Gradle sukses 11m30s.
- Belum teruji HP fisik Tahap1.1.

## Update Tahap 2A (fix kamera multi-touch + Hunter Blender)
- Tes HP 1.1: warna/UI/FPS30 beres; kamera flicker saat joystick/SPRINT/LOMPAT/swipe, dunia primitive polos.
- Tim: Astra arsitektur kamera (game-baru-openworld/astra-kamera-tahap2a.md), GLM review visual 50133 billed + review preview Hunter 19316 billed, Muse eksekusi Blender+Unity.
- Fix kamera: simulateMouseWithTouches=false, hanya Input.touches per fingerId (joystick/sprint/jump/preset/jarak/kamera terpisah), rect UI koordinat y dibalik ToGui, Began delta0, clamp delta +-40px, spherecast exclude layer pemain (8), OnGUI hanya visual (Canvas UGUI tidak ada di manifest, manual touch rect dipakai).
- Blender: Hunter 4616 tris rig humanoid 23 tulang animasi Idle/Walk/Run/Jump, atlas1024 ETC2 1 material; Tree510 House558 Rock328 atlas env1024 bersama. Preview your_files/ar-project1-hunter-blender-preview.png. GLM: siluet6 proporsi7 tudung8 zirah7 TPS6 risiko manikin sedang-tinggi.
- Visual: tanah/jalan/batu/kayu tekstur prosedural512 ETC2, gunung gradasi tekstur, directional hangat, blob shadow pemain/pohon/rumah, rumah+pohon+batu Blender di Desa.
- APK ar-project1-tahap2a.apk 25231093 byte SHA-256 36586a4626aefa863463228c0aabdadc1e0392984ddb672b09dd56bbe5d95b72 versionCode5 versionName0.3.0-tahap2a minSdk25 target36 ARMv7+ARM64 lengkap. Build Gradle sukses 8m21s.
- Belum teruji HP fisik Tahap2A.

## Update Tahap 2B (tegak/skala/kamera dekat/tekstur/UI Canvas)
- Tes HP 2A: kamera flicker hilang, joystick stabil, Hunter tampil, FPS29-30. Bug pohon/rumah tidur, skala/kaki/kamera jauh, tekstur kotak, UI OnGUI.
- Tim: Astra arsitektur UI/skala/kamera 288971 billed (terpotong di max_tokens, keputusan awal dipakai), GLM review referensi unnamed.jpg 40488 billed, Muse eksekusi.
- Fix Y-up: wrapper holder yaw, rotasi root FBX dipertahankan (sebelumnya tertimpa Euler Y), pivot dasar tanah. Pohon semua zona skala tinggi5.1-8.7m, batu0.6-1.6m, rumah tegak, tenda Goblin tegak bertekstur, Hunter skala0.95=1.75m kaki nempel blob.
- Kamera Dekat4m/Sedang6.5m/Jauh10m target1.55m pitch awal8.
- Tekstur seamless value-noise periodik512 ETC2 Bilinear Repeat, ground repeat10x/chunk, sungai toska riak, gunung smooth shared-verts gradasi batu.
- UI Unity Canvas flat matte: minimap+dot, bar HP/stamina/XP, pill zona, preset/jarak, joystick lingkaran, tombol SERANG/SPRINT/LOMPAT/BICARA lingkaran. Paket com.unity.ugui ditambah.
- APK ar-project1-tahap2b.apk 36464517 byte SHA-256 60dd2e20a941f48f9b0bd237a873b319a8ba22d2eb4a61a32d8833b1190b34fc versionCode6 versionName0.3.1-tahap2b minSdk25 target36 ARMv7+ARM64 lengkap signature v2 verifies. Gradle sukses 18m33s.
- Belum teruji HP fisik Tahap2B.

## Update Tahap 2C (UI magenta/normals/collider/skybox)
- Tes HP 2B: pohon/rumah tegak, tekstur mulus, kamera stabil. Bug UI Canvas magenta, aset tembus pandang, karakter/kamera nembus.
- Tim: Astra arsitektur collider/UI shader 198867 billed, GLM review visual 30383 billed, Muse eksekusi Blender+Unity.
- UI: Always Included UI/Default+UI/DefaultETC1+Sprites/Default+Skybox/Procedural, material UIMat asset UI/Default direferensikan langsung ke Image/Text.
- Blender: recalculate normals outside Tree/House/Rock/Hunter, Solidify dinding House, ekspor ulang FBX (klip Hunter idle/walk/run/jump utuh).
- Collider: rumah Box, pohon Capsule batang, batu Sphere, tenda Capsule+pagar Goblin Box, gunung MeshCollider statis non-convex, layer env 9 masuk SphereCast kamera (mask exclude pemain saja).
- Suasana: skybox procedural gradasi biru, fog tipis 90-210m senada langit, directional hangat 1.05, ambient biru lembut.
- APK ar-project1-tahap2c.apk 36507697 byte SHA-256 89dc3c3d3971b7d6ff20fdcb8f06e0521af8f3e2ebd31a46e8e743b89e6f43b8 versionCode7 versionName0.3.2-tahap2c minSdk25 ARMv7+ARM64. Gradle sukses 17m.
- Belum teruji HP fisik Tahap2C.
