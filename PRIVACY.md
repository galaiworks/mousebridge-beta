# Privacy / プライバシー

For the 0.3.4 beta. This describes the app's current implementation; GitHub and macOS operate their own services and policies.

- MouseBridge has no account, analytics, telemetry, crash uploader, advertising or cloud sync code. It does not automatically send settings or input logs to the developer.
- It opens only the configured Bluetooth BSTBB700. The app decodes its pointer, button, scroll and supported navigation reports and replays the configured actions. It uses the frontmost application's bundle identifier for app-specific settings and cancellation. A mouse-event observation tap checks its own tagged replay events; it does not install a general keyboard logger.
- Settings (including user-defined shortcuts, macros and application identifiers) are saved locally under `~/Library/Application Support/MouseBridge/` in `settings.json`. Automatic-start preference and the latest startup state use `startup.json` and `startup-state.json`. Capture lifecycle diagnostics use one overwritten file, `capture-state.json`, limited to 4 KB. It stores session phase, local device registry ID, counts, active pointer multiplier, raw close result, service-absence proof and retry-window state, without report payloads or general keyboard data. State files are overwritten; input-operation messages are kept in memory up to 200 entries and are not saved as a growing log.
- The app requires macOS Accessibility and Input Monitoring permission. A login item is registered only when automatic start is enabled. Permissions can be removed in System Settings.
- The display-language choice is stored locally in the app's macOS UserDefaults under `MouseBridgeDisplayLanguage`. Changing it does not change the system language or upload data.
- Copy/Paste assignments send shortcuts to the receiving application. MouseBridge does not read the clipboard itself.
- Feedback on GitHub is voluntary and public when posted to a public issue. Do not include passwords, document contents, private app identifiers, full system logs or settings files. The app does not submit feedback for you.

日本語：アカウント・利用状況解析・自動ログ送信・クラウド同期はありません。対象マウスの入力と前面アプリの識別子を処理し、設定と最新起動状態をMac内へ保存します。設定にはショートカットやマクロが含まれるため、設定ファイルを公開の不具合報告に添付しないでください。入力取得の状態・ローカル機器ID・件数・復旧回数はcapture-state.jsonの固定1ファイル（4KB以下）へ上書きします。report payloadや一般キーボード内容は保存しません。操作ログはメモリ内200件までです。コピー／ペーストはショートカット送信で、アプリ自身がクリップボードの内容を読み取ることはありません。

表示言語はMac内のアプリ用UserDefaultsに保存します（MouseBridgeDisplayLanguage）。システム言語やマウスの割り当て設定は変更しません。
