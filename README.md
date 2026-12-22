# crossMouse

One keyboard and mouse for the Windows PCs and Macs on your desk. Push the cursor past the edge of one screen and it moves to the next computer, with Ctrl and ⌘ matched, the Korean 한/영 key, and copy and paste for text, images and files.

This repository holds the installers. The source code is not public.

- Website: https://crossmouse.app
- Bugs and questions: support@crossmouse.app

<img src="https://crossmouse.app/shots/app-connect-top-en.png" alt="crossMouse settings window, Connect page: a 6-digit code to enter on the new device" width="720">

## Install

Run one line on each computer. It downloads the installer, checks its SHA-256, installs, and then asks for the 6-digit code shown on the main PC (press Enter on the main PC itself).

**Windows 10, 11 (64-bit)**, in PowerShell:

```powershell
irm https://crossmouse.app/win | iex
```

**macOS 13 or later (Apple silicon, Intel)**, in Terminal:

```sh
curl -fsSL https://crossmouse.app/mac | sh
```

You can read the scripts first: [install.ps1](https://crossmouse.app/install.ps1) and [install.sh](https://crossmouse.app/install.sh). Windows asks for administrator approval once for the installer.

Both computers must be on the same router.

### Or download the file

Get the newest version from [Releases](../../releases/latest).

| Computer | File |
|---|---|
| Windows 10, 11 (64-bit) | `crossmouse-windows-x64.exe` |
| macOS 13 or later | `crossmouse-macos.dmg` |

## Check a download

Each release has a `SHA256SUMS` file listing the SHA-256 of every installer. Compute the hash of your file and compare it with the line for that file name.

Windows (PowerShell):

```powershell
Get-FileHash .\crossmouse-windows-x64.exe -Algorithm SHA256
Select-String crossmouse-windows-x64.exe .\SHA256SUMS
```

Mac (Terminal):

```sh
shasum -a 256 crossmouse-macos.dmg
grep crossmouse-macos.dmg SHA256SUMS
```

The two hashes must be identical.

## Connect two computers

1. On the computer that has the keyboard and mouse (the main PC), start crossMouse. It shows a 6-digit code.
2. On the other computer, start crossMouse and enter the code.
3. Push the cursor past the edge of the screen. It moves to the other computer.

Connections are always encrypted. No account is needed for the free Lite plan.

### Windows

- If "Windows protected your PC" (SmartScreen) appears, click **More info**, then **Run anyway**.
- If Windows Firewall asks on first connection, allow **Private networks**.

### Mac

- crossMouse asks for **Accessibility** permission, which it needs to send keyboard and mouse input. If you use screen viewing, it also asks for **Screen Recording**.
- If macOS asks you to confirm opening the app, go to **System Settings → Privacy & Security** and click **Open Anyway**.

## Plans

| Plan | Price | Includes |
|---|---|---|
| Lite | Free | 2 devices, copy and paste of text, images, formatted text and files up to 100MB, Ctrl/⌘ matching, the 한/영 key |
| Duo | $9 | Lite, plus viewing another device's screen |
| Pro | $39 | Duo, plus 5 devices, files of any size, virtual monitor, dragging a window to another device |

Duo and Pro are one-time purchases, not subscriptions. Prices above are launch prices through January 31, 2027. Full refund within 30 days of payment. Updates, including new major versions, come at no extra charge. Tax calculated at checkout. Details: https://crossmouse.app/index-en#pricing

## Uninstall

- Windows: Settings → Apps → Installed apps, then remove crossMouse.
- Mac: move crossMouse from Applications to the Trash.

## Support

Bugs and questions: support@crossmouse.app. From the app, Settings → General can write a bug report and export a log; it sends nothing by itself.

---

## 한국어

키보드와 마우스 하나로 같은 네트워크의 Windows와 Mac을 함께 쓰는 앱 crossMouse의 설치 파일 저장소입니다. 소스 코드는 공개하지 않습니다.

- Windows 10, 11 (64비트), PowerShell: `irm https://crossmouse.app/win | iex`
- macOS 13 이상, 터미널: `curl -fsSL https://crossmouse.app/mac | sh`
- 직접 받으려면 [Releases](../../releases/latest)에서 파일을 받고, 같은 판의 `SHA256SUMS`와 해시를 비교합니다(위 "Check a download").
- 요금제: Lite 무료, Duo $9, Pro $39(한 번 구매, 구독 아님). 결제 후 30일 안에 전액 환불합니다. 새 큰 버전까지 추가 비용 없이 업데이트합니다.
- 웹사이트 https://crossmouse.app, 버그·문의 support@crossmouse.app
