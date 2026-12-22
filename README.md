# Sarah Companion APK (dedicated watch companion)

Latest signed Android release APK **1.0.1** for the **dedicated Sarah Companion** app —
separate from OpenCode Mobile (own package com.logicedge.sarahcompanion). Updates the
installed 1.0.0 in place with the same package and release signer.

- APK: sarah-watch-companion-1.0.1-android-release.apk
- SHA-256: 383558d38c9f00da1e5607cd9a350d13cb773d61e6a6bcb1f7a9034dbe892ef0
- Size: 1,228,574 bytes
- Package: com.logicedge.sarahcompanion · versionName 1.0.1 · versionCode 1000001
- Signer SHA-256: f0d0996e6b941501ff184e7f781a63c7103be89c1c5ce01f5f66aecacb3f7400
- Includes BLE connect-first/bond pairing + high-priority connection, reliable watch
  audio frame TX/validation, and centralized diagnostics relayed to the server log
  (`POST /watch-relay/v1/watch/logs`; phone + watch + server in one relay log).

Raw download:
https://raw.githubusercontent.com/BigFoxMedia/sarah-watch-companion-apk/main/sarah-watch-companion-1.0.1-android-release.apk

Previous 1.0.0 APK (kept for rollback):
sarah-watch-companion-1.0.0-android-release.apk · SHA-256
9a708751174231a9663a98e08cc4054b0225c24234cca4baa1c671af91afb1ad · 1,225,822 bytes ·
versionCode 1000000 · same signer.
Raw: https://raw.githubusercontent.com/BigFoxMedia/sarah-watch-companion-apk/main/sarah-watch-companion-1.0.0-android-release.apk

Relay URL/token: enter https://litellm.apps-prod.enpraise.com/watch-relay and the token
from C:\watch\watch-companion.env (phone-only secret) in the app.
