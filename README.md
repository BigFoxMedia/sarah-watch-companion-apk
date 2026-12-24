Latest signed Android release APK **1.0.8** for the **dedicated Sarah Companion** app —
separate from OpenCode Mobile (own package com.logicedge.sarahcompanion). Updates installed
1.0.0–1.0.7 in place with the same package and release signer.

- APK: sarah-watch-companion-1.0.8-android-release.apk
- SHA-256: 49a4704733af40ab8979e45f81255a8979580aa70c30910d3ad658b5e2a64746
- Size: 1,247,636 bytes
- Package: com.logicedge.sarahcompanion · versionName 1.0.8 · versionCode 1000008
- Signer SHA-256: f0d0996e6b941501ff184e7f781a63c7103be89c1c5ce01f5f66aecacb3f7400
- 1.0.8 fixes: the bug that killed every native turn. `WatchForegroundService.finishWatchTurn`
  read a CLEARED map as the turn's contents (`val chunks = turnChunks` is a reference;
  `turnChunks.clear()` emptied it), so every turn was rejected "audio incomplete (0/N)".
  Fix: snapshot before clearing (`HashMap(turnChunks)`) + `WatchTurn.evaluate` (pure,
  unit-tested). Also: status=22 on the first reconnect after a failed turn is a
  settling-link collision, not an MTU-ordering fault — the service now auto-retries it
  (capped 3×/3 s). 44 tests green.
- 1.0.7 adds: logging on every silent turn-pipeline exit.
- 1.0.6 adds: native BLE negotiates the ATT MTU before subscribing (the status=22 /
  length-mismatch fix); 36 contract tests lock the wire format, routing, subscribe gate.
- 1.0.5 adds: native foreground service owning the BLE link + turn pipeline (watch works
  backgrounded); WatchBridge plugin; stable persisted session id.
- Pairing: stale Android bond detection + Forget guidance, **Open Bluetooth settings**
  button, `createBond()` before connect, watch-side secure Numeric Comparison
  (6-digit code + ACCEPT).
- Diagnostics: phone + watch + server events relayed to one server log (vm-138
  `/home/dev/projects/watch-phone-relay/logs/watch.log`).

Raw download:
https://raw.githubusercontent.com/BigFoxMedia/sarah-watch-companion-apk/main/sarah-watch-companion-1.0.8-android-release.apk

Previous APKs (kept for rollback):
- 1.0.7: sarah-watch-companion-1.0.7-android-release.apk · SHA-256 87cc45f2e036c42107383cedd7e21fe346f1fc9823be38148c041bad3b3bdf2f · 1,246,340 bytes · versionCode 1000007
- 1.0.6: sarah-watch-companion-1.0.6-android-release.apk · SHA-256 329d6cc83da77a33d98ac4000e3d48de4069f459750c8751e9d269426918eb1f · 1,245,500 bytes · versionCode 1000006
- 1.0.5: sarah-watch-companion-1.0.5-android-release.apk · SHA-256 da74f496c1e2208e76d1f3264ba6060e00278ff2a07f23128b73dc4bc2d4e1c7 · 1,244,728 bytes · versionCode 1000005
- 1.0.4: sarah-watch-companion-1.0.4-android-release.apk · SHA-256 6264f845906109e2a1aa20c127f20975782ba71c0fdc28d49b93fe24abe9b908 · 1,229,926 bytes · versionCode 1000004
- 1.0.3: sarah-watch-companion-1.0.3-android-release.apk · SHA-256 a2daa3f80d9b3f7a19f313c5f0f4725c7c6bc47daed538f3fa3eafb9f1569a55 · 1,229,650 bytes · versionCode 1000003
- 1.0.2: sarah-watch-companion-1.0.2-android-release.apk · SHA-256 2965f4c4c312556d871746c21b35f645bb671f11d499daaf6840614a8dda7dae · 1,229,018 bytes · versionCode 1000002
- 1.0.1: sarah-watch-companion-1.0.1-android-release.apk · SHA-256 383558d38c9f00da1e5607cd9a350d13cb773d61e6a6bcb1f7a9034dbe892ef0 · 1,228,574 bytes · versionCode 1000001
- 1.0.0: sarah-watch-companion-1.0.0-android-release.apk · SHA-256 9a708751174231a9663a98e08cc4054b0225c24234cca4baa1c671af91afb1ad · 1,225,822 bytes · versionCode 1000000

Relay URL/token: enter https://litellm.apps-prod.enpraise.com/watch-relay and the token
from C:\watch\watch-companion.env (phone-only secret) in the app.