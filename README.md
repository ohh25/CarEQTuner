# CarEQTuner

Android project packaged into source-parts/ as Base64 chunks to keep each Git object small. The workflow reassembles the exact original archive and verifies its SHA-256 before building.

## Build

GitHub Actions builds a Debug APK on each push to main or via Actions > Build Debug APK > Run workflow.

Artifact: CarEQTuner-debug-apk (30-day retention).

- Application ID: com.careq.tuner
- Minimum Android: API 26
- Compile / target SDK: 34
- Build: Gradle 8.7, AGP 8.5.2, Kotlin 1.9.24, Java 17
