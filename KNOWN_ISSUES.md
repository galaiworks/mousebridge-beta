# Known issues / 制限と検証範囲

Released beta: **0.3.3/build9**, tag **v0.3.3-beta.1**. Final-package hardware acceptance and whole-Mac reboot/login acceptance remain deferred and have not passed; this beta is distributed with these limitations disclosed.

- Supports one Bluetooth Buffalo BSTBB700 (`0411:0416`). Other models and multiple target devices are not supported. The three extra logical buttons and horizontal Pan have not been physically confirmed on this model.
- The Universal build contains Apple Silicon and Intel code with macOS 14.0 as the declared minimum. Actual macOS 14 and Intel runtime tests remain pending.
- Automated tests cover 3,790 defined cases (including 116 Core checks), separately all 65,536 standard button-mask transitions, and 106 capture/residency cases. An independent checker also ran 36 extra pointer/state cases. These tests use fake input and do not establish every OS/application/device combination.
- On the owner's local 0.3.3 build, changing pointer speed without saving changed the actual pointer feel. One physical mouse power-off/on cycle recovered input in the same app process; the owner confirmed automatic recovery and the requested operations without manually starting the app. These local observations preceded the final Developer ID-signed distribution package. Installation/permission/input acceptance of the final signed package is deferred by the owner and has not been tested.
- Whole-Mac reboot/login acceptance is deferred by the owner and has not passed. Sleep/wake, repeated long-term Bluetooth reconnections, extra buttons, horizontal Pan, all macros/radial items and all per-app combinations remain unverified. The cause of radio disconnections is not claimed to be fixed.
- The Developer ID-signed, Apple-notarized Universal package passed signature, stapled ticket, Gatekeeper and ZIP roundtrip checks on the preparation Mac, with 35 independent static checks. Installation/permission/input acceptance of the final signed package remains deferred. Download the release asset; an older LOCAL-REVIEW ZIP is not the distribution package.
- Pointer speed is 0.1-4x and applies immediately during use. Save settings to retain it for later launches. Other settings keep the existing save/apply flow. Scroll multipliers are 0.1-8x; physical feel also depends on the device, macOS and the receiving app.
- Back/Forward use application shortcuts. Applications and keyboard layouts may behave differently. Close sends Command-W and closes the frontmost window/tab.
- Explicit Stop, emergency stop and Quit cancel resident intent. After reconnection, release all buttons before testing a fresh button action.
- The interface has eight languages and 182 translation keys. Automated localization checks passed 1,631 cases; native-speaker proofreading is pending. User-entered labels retain their original text, and OS dialogs use the OS language.
- There is no automatic updater or cloud service. Stop and quit the old copy before replacing it; OS permissions may require confirmation after an update.
- MouseBridge is an independent app and does not include Logitech software, Flow, proprietary hardware control or cloud sync.

日本語：0.3.3のローカル版で速度の即時反映と電源off/on後の自動復帰1巡を利用者確認済みです。最終署名パッケージのインストール・権限・入力とMac再起動実験は、利用者の希望で後日に保留しており未実施です。macOS14/Intel等も別途確認が必要です。機械試験の件数を全機能・全環境の動作保証とは扱いません。
