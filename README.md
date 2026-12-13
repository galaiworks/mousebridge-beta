# MouseBridge beta

[日本語](README.ja.md)

MouseBridge is a standalone macOS utility for the Bluetooth Buffalo BSTBB700. The beta app is free to use for personal or business purposes; its source code remains private. This repository contains release notes, downloads and feedback, with no product source code.

**[Download the free beta](https://github.com/galaiworks/mousebridge-beta/releases/tag/v0.3.4-beta.1)** · [License](LICENSE.md) · [Known issues](KNOWN_ISSUES.md) · [Report an issue](https://github.com/galaiworks/mousebridge-beta/issues)

Publisher: [galaiworks](https://github.com/galaiworks). The signed Universal app is Apple-notarized. **Final signed-package installation/permission/input testing and whole-Mac reboot/login testing have been deferred and have not passed.** This beta is released with those limitations disclosed.

## Device and system requirements

- One Bluetooth BSTBB700, vendor/product ID `0411:0416`. Other models and multiple target devices are not supported by this beta.
- Version 0.3.4 targets macOS 14.0 or later and contains Apple Silicon and Intel code. Compiling for a system does not establish runtime compatibility: macOS 14 and Intel hardware have not been tested.
- Development and automated tests ran on macOS 26.5.1 / Apple Silicon. The interface supports Japanese, English, Simplified Chinese, Korean, Spanish, French, German and Portuguese.
- Accessibility and Input Monitoring permissions are required to receive and replay the selected mouse's input.

## Controls

| Input | Initial action |
| --- | --- |
| Left / right click | Standard click |
| Wheel press | Mission Control |
| Back side button | Back (`⌘[`) |
| Forward side button | Close window or tab (`⌘W`) |

Settings include app-specific actions, shortcuts, long press, four-direction gestures, macros and a radial menu. Pointer speed ranges from 0.1× to 4×; vertical and horizontal scroll multipliers range from 0.1× to 8×. These are relative multipliers, not an absolute scrolling speed. See [known issues and test coverage](KNOWN_ISSUES.md) before evaluating the beta.

Choose **Language** in the sidebar to select one of the eight languages, or follow the system language. Changes apply immediately and persist across launches. Item names saved by older versions, and names you type, keep their original text. macOS-owned dialogs follow macOS language settings.

## Installation

1. Download the signed, notarized ZIP from this repository's Releases page, extract it and move MouseBridge.app to Applications.
2. Open MouseBridge. In **Status** (「状態」), use **Open settings** (「設定を開く」) to allow MouseBridge under Accessibility and Input Monitoring, then quit and reopen it.
3. Prepare a disposable window or browser tab and select **30-second test** (「30秒の動作確認」). Check movement, clicks, dragging, scrolling and the three assigned buttons. The test stops automatically after 30 seconds. The close action really closes the frontmost tab/window.
4. Select **Start** (「使い始める」) after checking the result. Pointer speed and vertical scroll reversal changes apply immediately during use; use **Save settings** (「設定を保存」) to keep them for later launches. Other settings are applied by saving, which resumes normal use after the previous capture has closed. A manually stopped session stays stopped.
5. To start at login, opt in with **Launch at login and start normal use** (「ログイン時に自動起動し、通常利用を開始」). It uses saved settings. This option is off by default on a new installation.

Stop with **Control + Option + Esc**, **Stop** (「停止」), or the menu bar mouse icon. Quitting, sleep and target-device disconnection also stop remapping. MouseBridge keeps the normal-use intent while waiting for Bluetooth, permissions or wake. Login connection waits and repeated disconnections do not expire resident mode. Reconnection waits for two seconds of stable readiness and the previous capture to finish closing. Automatic acquisition is limited to three attempts per 60-second window, with backoff up to 60 seconds; the app keeps waiting and can retry in later windows. Release all buttons after reconnection. Explicit Stop, the emergency shortcut and Quit cancel the intent. Only the explicitly selected 30-second test has a 30-second deadline.


## Privacy, terms and feedback

Read [privacy](PRIVACY.md), the [free beta binary license](LICENSE.md) and [release notes](CHANGELOG.md). Support and permission requests use [GitHub Issues](https://github.com/galaiworks/mousebridge-beta/issues). Feedback should describe the model, connection, OS, app version, assigned action and result. Do not attach passwords, full system logs or your settings file.

MouseBridge is not an official Buffalo or Logitech application. It does not include Logitech software, Flow, cloud sync or proprietary Logitech hardware controls.
