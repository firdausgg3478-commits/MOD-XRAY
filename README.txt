ORE X-RAY (Fabric, Minecraft 1.21.11)
Tombol X = on/off. Blok lain tidak diubah, hanya ore yang tampak berwarna menembus dinding.

CARA BUILD JAR TANPA INSTAL APA PUN (GitHub Actions)
1. Buat repo baru di github.com, upload SEMUA isi folder ini (termasuk folder .github).
2. Buka tab "Actions" -> workflow "build" -> tunggu hijau (sekitar 2-5 menit).
3. Klik run tersebut -> bagian Artifacts -> unduh "orexray-jar" -> ekstrak.
4. Pakai file orexray-1.0.0.jar (BUKAN yang -sources) di folder mods.
   Butuh Fabric Loader 0.20.1+ dan Fabric API untuk 1.21.11, Java 21.

CARA BUILD LOKAL
Instal JDK 21 dan Gradle 9.2+, lalu jalankan: gradle build
Hasil: build/libs/orexray-1.0.0.jar
