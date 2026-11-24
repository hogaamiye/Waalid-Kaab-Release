# Waalid Kaab Android releases

Latest release: [Waalid Kaab 2.14.2](https://github.com/hogaamiye/Waalid-Kaab-Release/releases/tag/v2.14.2).

- [Parent 2.14.2 - build 54](https://github.com/hogaamiye/Waalid-Kaab-Release/releases/download/v2.14.2/waalid-kaab-parent-build-54.apk)
- [Companion 2.14.1 - build 55](https://github.com/hogaamiye/Waalid-Kaab-Release/releases/download/v2.14.2/waalid-kaab-companion-build-55.apk)
- [Online USB setup](https://hogaamiye.github.io/Waalid-Kaab-Release/)

Parent 2.14.2 (build 54) fixes startup being stuck on HTTP 401 Unauthenticated when a saved login is rejected. It returns to sign-in with a clear message, handles idle-state recovery, and protects a newer login from late old-session responses. Server authentication remains required. No backend deployment, migration or .env changes are needed for this fix.

Companion remains 2.14.1 (build 55), unchanged. Its first-launch invitation capture still needs the matching private backend download-page update supplied previously. Managed QR enrollment, standard connection links and USB/wireless setup remain available. Standard APK installation alone does not grant Device Owner.

Recent Parent versions can stage this update through a background checker using public rollout policy and GitHub, even when the parent login is rejected. Open the app online and allow Android time to download. Installation permission and confirmation may be required. If no prompt appears, use the direct Parent APK as a manual fallback.

Check a Companion APK locally on your phone at https://hogaamiye.github.io/Waalid-Kaab-Release/apk-check.html; no file is uploaded. The reported Samsung parsing issue remains separate from this Parent authentication fix.

Install over existing apps without uninstalling. Parent 2.8.1 and 2.9.0 require a one-time manual Parent APK installation to receive the automatic checker. Later versions check for updates automatically; Android may require installation confirmation.

Open online USB setup in desktop Chrome or Edge on the computer connected to the phone. No local ADB folder or setup script is required. Enable USB debugging and approve access on the phone. Windows may require the manufacturer's USB driver.

USB protection is opt-in on supported Android 12+ Device Owner phones. Open Companion > Removal protection > USB protection & maintenance and confirm with the parent PIN. Charging remains available. Parent-authorized maintenance can temporarily allow computer access; close it when finished. Android may delay background expiry work. USB policy does not control recovery or firmware service modes.

The Parent app shows reported USB protection state and configurable missing-report alerts. These features require the matching private backend update and migrations. Keep the server scheduler and queue worker running. Missing reports can result from loss of power or connectivity and do not prove tampering.

Quran practice includes Surah, From ayah and To ayah selection, learning plans and revision tools.

Graduation academy adds administrator-managed cohorts, PDF and image uploads, AI-generated reading and questions, reviewed study packs, practice and timed mocks, and optional parent progress access. Puntland, Somalia is the default. Deploy the matching private backend update and migrations before using the module. AI generation uses the existing OpenAI study settings and study-ai worker; API charges apply. Practice scores are not official examination grades.

Preserve the server's .env and APP_KEY when deploying backend updates. Backend source, credentials and signing keys are not published here. Signed APKs are attached under Releases; this repository contains the public release index and browser USB setup tools.