Latest signed Android release APK **1.0.3** for the **dedicated Sarah Companion** app —
separate from OpenCode Mobile (own package com.logicedge.sarahcompanion). Updates installed
1.0.0/1.0.1/1.0.2 in place with the same package and release signer.

- APK: sarah-watch-companion-1.0.3-android-release.apk
- SHA-256: a2daa3f80d9b3f7a19f313c5f0f4725c7c6bc47daed538f3fa3eafb9f1569a55
- Size: 1,229,650 bytes
- Package: com.logicedge.sarahcompanion · versionName 1.0.3 · versionCode 1000003
- Signer SHA-256: f0d0996e6b941501ff184e7f781a63c7103be89c1c5ce01f5f66aecacb3f7400
- 1.0.3 fixes: automatic saved-watch reconnect after reboot/disconnect; phone DNS/network
  failures shown as **Phone network error** with retry; faster reply-audio pacing (fixes
  static/stretched playback); longer turn timeout for tool-calling turns.
- Pairing: stale Android bond detection + Forget guidance, **Open Bluetooth settings** button,
  `createBond()` before connect, watch-side secure Numeric Comparison (6-digit code + ACCEPT).
- Diagnostics: phone + watch + server events relayed to one server log.

Raw download:
https://raw.githubusercontent.com/BigFoxMedia/sarah-watch-companion-apk/main/sarah-watch-companion-1.0.3-android-release.apk

Previous APKs (kept for rollback):
- 1.0.2: sarah-watch-companion-1.0.2-android-release.apk · SHA-256 2965f4c4c312556d871746c21b35f645bb671f11d499daaf6840614a8dda7dae · 1,229,018 bytes · versionCode 1000002
- 1.0.1: sarah-watch-companion-1.0.1-android-release.apk · SHA-256 383558d38c9f00da1e5607cd9a350d13cb773d61e6a6bcb1f7a9034dbe892ef0 · 1,228,574 bytes · versionCode 1000001
- 1.0.0: sarah-watch-companion-1.0.0-android-release.apk · SHA-256 9a708751174231a9663a98e08cc4054b0225c24234cca4baa1c671af91afb1ad · 1,225,822 bytes · versionCode 1000000

Relay URL/token: enter https://litellm.apps-prod.enpraise.com/watch-relay and the token
from C:\watch\watch-companion.env (phone-only secret) in the app.
