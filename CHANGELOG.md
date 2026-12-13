# Release notes

## 0.3.4-beta.1 — 2026-12-14

- Fixes the vertical scroll reversal switch changing only the edited settings while active capture kept the old direction. Changes now reach active and waiting capture sessions immediately, without reopening capture or applying unrelated unsaved settings.
- Clears old vertical smoothing momentum when the direction changes, while preserving horizontal momentum and held buttons. Reapplying the same value preserves pending scrolling.
- Adds immediate-versus-saved guidance in all eight interface languages. Save settings to keep the selected direction after quitting.
- The reviewed source passed 128 Core, 123 capture/residency and 1,639 localization checks, plus 10 independent boundary checks. A local GUI on/off/on check confirmed the active setting; physical wheel direction/feel was not tested.
- The free Universal distribution is Developer ID-signed and Apple-notarized. Final signed-package installation/permission/input, whole-Mac reboot/login, Intel and macOS 14 hardware acceptance remain deferred and unpassed. Product source stays private.

日本語：縦反転のスイッチ変更を実行中と待機中の入力処理へすぐ反映するよう修正しました。旧い縦慣性だけを破棄し、他の未保存設定は取り込みません。次回起動にも保持するには設定を保存してください。機械試験と独立レビューは合格、物理ホイールの向き・体感と最終署名版実機、Mac本体再起動は後日に保留しています。

## 0.3.3-beta.1 — 2026-12-13

- Pointer speed changes apply immediately to active and waiting input sessions without reopening capture or applying other unsaved settings.
- Small pointer movements retain fractional displacement across reports. Speed changes, session release and blocked display edges clear the relevant remainder.
- Clarifies immediate pointer changes versus saving for later launches in all eight interface languages.
- A local build passed an owner-observed pointer-speed check and one automatic physical reconnect cycle. Final signed-package installation/input, whole-Mac reboot/login and wider hardware/OS acceptance remain separate checks.
- Released the free Developer ID-signed, Apple-notarized Universal package. Signature, stapled ticket, Gatekeeper and ZIP roundtrip checks passed, including 35 independent static checks. Source code remains private.
- Final signed-package hardware testing and whole-Mac reboot/login testing remain deferred and unpassed. These limitations are disclosed for this beta release.

## 0.3.2-beta.1 — preparation draft

- Keeps normal-use intent through login connection waits, repeated disconnects, wake and temporary permission loss. Attempt windows and backoff limit acquisition frequency, without a session expiry.
- Saving during normal use resumes the new settings. Explicit Stop, emergency stop and Quit remain effective.
- Handles the observed removed-device BadArgument close only when cancellation and an independent registry query prove the old active service absent. Other close failures remain visible.
- Avoids bringing the settings window forward for the documented macOS login-item launch event. Prevents App Nap during resident input handling while allowing system sleep.
- Physical disconnect/wake and whole-Mac login acceptance remain separate checks.

## 0.3.1 — earlier local version

- Waits for capture cancellation to complete before reopening. Rejects stale capture reports and removal notifications. Replay events from a previous session are excluded from the new session’s delivery confirmation.
- Adds bounded opt-in reconnection during normal use: three episodes per process, 60 seconds each, two seconds of stable availability, and a stop after two consecutive failed episodes. Manual stop, saving and test completion do not trigger recovery.
- Shows actual connection separately from capture state, received/decoded/excluded counts and last input age. No-input sessions are not automatically reopened.
- Adds a fixed, size-limited capture-state file without report payloads. Recovery messages are available in all eight interface languages.
- Physical recovery acceptance is pending; Bluetooth radio disconnections are not claimed to be fixed.

## 0.3.0 — earlier local version

- macOS minimum version is explicitly 14.0 for both Apple Silicon and Intel, matching Info.plist.
- The candidate is a Universal app. Older macOS and Intel runtime verification is still pending.
- Added an immediate, persistent language selector for Japanese, English, Simplified Chinese, Korean, Spanish, French, German and Portuguese, including app menus and localized permission descriptions.
- Development self-tests, diagnostic device-capture modes and the action-test window are excluded from the release configuration.
- The app retains button assignments, per-app settings, 0.1–8× scrolling and opt-in start at login from earlier local versions.
- Planned distribution is a free app download, with private source code. No release has been published yet.

日本語：0.3.3ベータは無料・ソース非公開で配布します。署名・公証・配布ZIPの独立静的35項目は合格済みです。最終署名物の実機確認とMac再起動実験は後日に保留したまま、この制限を明記して公開しています。
