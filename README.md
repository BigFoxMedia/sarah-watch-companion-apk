Latest signed Android release APK **1.0.5** for the **dedicated Sarah Companion** app —
separate from OpenCode Mobile (own package com.logicedge.sarahcompanion). Updates installed
1.0.0/1.0.1/1.0.2/1.0.3/1.0.4 in place with the same package and release signer.

- APK: sarah-watch-companion-1.0.5-android-release.apk
- SHA-256: da74f496c1e2208e76d1f3264ba6060e00278ff2a07f23128b73dc4bc2d4e1c7
- Size: 1,244,728 bytes
- Package: com.logicedge.sarahcompanion · versionName 1.0.5 · versionCode 1000005
- Signer SHA-256: f0d0996e6b941501ff184e7f781a63c7103be89c1c5ce01f5f66aecacb3f7400
- 1.0.5 adds: a native Android **foreground service** (`WatchForegroundService`,
  `foregroundServiceType="connectedDevice"`) that owns the BLE connection and the whole
  voice-turn pipeline (ASR → relay → TTS → reply), so the watch link **survives the app being
  backgrounded**. The WebView is a thin client over the new `WatchBridge` Capacitor plugin;
  the in-WebView BLE path is kept as a fallback. The Kotlin frame/ADPCM ports are
  byte-identical to the TypeScript reference the firmware uses (unit-tested). Reply/event JSON
  is fragmented + reassembled per the wire protocol; the session id is stable and persisted.
  The release gate now proves the plugin class is present in the DEX un-obfuscated (R8 keeps
  it identity-mapped), so the reflective plugin load resolves on a minified build.
- 1.0.4 fixes retained: async relay jobs + polling (`async:true` → 202 `job_id`, then poll
  `/v1/watch/turn/<jobId>`) so long tool/TTS turns never hit the held-open HTTP timeout;
  automatic saved-watch reconnect; updates preserve Android bond/app data and watch NVS, so
  no unpair/re-pair after APK or firmware updates.
- Pairing: stale Android bond detection + Forget guidance, **Open Bluetooth settings** button,
  `createBond()` before connect, watch-side secure Numeric Comparison (6-digit code + ACCEPT).
- Diagnostics: phone + watch + server events relayed to one server log.

Raw download:
https://raw.githubusercontent.com/BigFoxMedia/sarah-watch-companion-apk/main/sarah-watch-companion-1.0.5-android-release.apk

Previous APKs (kept for rollback):
- 1.0.4: sarah-watch-companion-1.0.4-android-release.apk · SHA-256 6264f845906109e2a1aa20c127f20975782ba71c0fdc28d49b93fe24abe9b908 · 1,229,926 bytes · versionCode 1000004
- 1.0.3: sarah-watch-companion-1.0.3-android-release.apk · SHA-256 a2daa3f80d9b3f7a19f313c5f0f4725c7c6bc47daed538f3fa3eafb9f1569a55 · 1,229,650 bytes · versionCode 1000003
- 1.0.2: sarah-watch-companion-1.0.2-android-release.apk · SHA-256 2965f4c4c312556d871746c21b35f645bb671f11d499daaf6840614a8dda7dae · 1,229,018 bytes · versionCode 1000002
- 1.0.1: sarah-watch-companion-1.0.1-android-release.apk · SHA-256 383558d38c9f00da1e5607cd9a350d13cb773d61e6a6bcb1f7a9034dbe892ef0 · 1,228,574 bytes · versionCode 1000001
- 1.0.0: sarah-watch-companion-1.0.0-android-release.apk · SHA-256 9a708751174231a9663a98e08cc4054b0225c24234cca4baa1c671af91afb1ad · 1,225,822 bytes · versionCode 1000000

Relay URL/token: enter https://litellm.apps-prod.enpraise.com/watch-relay and the token
from C:\watch\watch-companion.env (phone-only secret) in the app.