# crossMouse 내려받기

crossMouse의 설치 파일을 올리는 곳입니다. 키보드와 마우스 한 벌로 같은 네트워크의 Windows와 Mac을 함께 다루는 앱입니다.

- 웹사이트: https://crossmouse.app
- 문의: support@crossmouse.app
- 소스 코드는 이 저장소에 없습니다. 설치 파일만 있습니다.

## 내려받기

[Releases](../../releases/latest)에서 가장 최근 판을 받습니다.

| 컴퓨터 | 파일 |
|---|---|
| Windows 10, 11 (64비트) | `crossmouse-windows-x64.exe` |
| macOS 13 이상 (Apple Silicon, Intel) | `crossmouse-macos.dmg` |

받은 파일이 맞는지 확인하려면 같은 판에 있는 `SHA256SUMS`와 비교합니다.

```powershell
Get-FileHash .\crossmouse-windows-x64.exe -Algorithm SHA256
```

```sh
shasum -a 256 crossmouse-macos.dmg
```

## 설치

두 컴퓨터에 모두 설치합니다. 둘은 같은 공유기에 연결돼 있어야 합니다.

1. 키보드와 마우스가 연결된 컴퓨터에서 crossMouse를 켭니다. 화면에 6자리 연결 코드가 나옵니다.
2. 다른 컴퓨터에서 crossMouse를 켜고 그 코드를 넣습니다.
3. 커서를 화면 끝으로 밀면 옆 컴퓨터로 넘어갑니다.

### Windows

1. `crossmouse-windows-x64.exe`를 실행합니다. 설치에 관리자 권한이 필요합니다.
2. "Windows의 PC 보호" 창(SmartScreen)이 뜨면 **추가 정보**를 누른 다음 **실행**을 누릅니다. 새로 나온 프로그램은 내려받은 사람이 아직 적어서 이 창이 뜰 수 있습니다.
3. 처음 연결할 때 Windows 방화벽이 물으면 **개인 네트워크**를 허용합니다.

### Mac

1. `crossmouse-macos.dmg`를 열고 crossMouse를 응용 프로그램 폴더로 옮깁니다.
2. 처음 열 때 "확인되지 않은 개발자" 경고가 뜨면 **시스템 설정 → 개인정보 보호 및 보안**으로 가서 아래쪽의 **그래도 열기**를 누릅니다.
3. crossMouse가 **손쉬운 사용** 권한을 묻습니다. 키보드와 마우스 입력을 넣는 데 필요합니다. 화면 보기 기능을 쓰면 **화면 기록** 권한도 묻습니다.

## 지우기

- Windows: 설정 → 앱 → 설치된 앱에서 crossMouse를 제거합니다.
- Mac: 응용 프로그램 폴더에서 crossMouse를 휴지통으로 옮깁니다.

---

# crossMouse downloads

This repository holds the installers for crossMouse, an app that shares one keyboard and mouse across Windows and Mac computers on the same network.

- Website: https://crossmouse.app
- Contact: support@crossmouse.app
- The source code is not in this repository. It holds installers only.

## Download

Get the newest version from [Releases](../../releases/latest).

| Computer | File |
|---|---|
| Windows 10, 11 (64-bit) | `crossmouse-windows-x64.exe` |
| macOS 13 or later (Apple Silicon, Intel) | `crossmouse-macos.dmg` |

To check a download, compare it with `SHA256SUMS` in the same release (commands above).

## Install

Install it on both computers. They must be on the same router.

1. Start crossMouse on the computer that has the keyboard and mouse. It shows a 6-digit pairing code.
2. Start crossMouse on the other computer and enter the code.
3. Push the cursor past the edge of the screen and it moves to the next computer.

### Windows

1. Run `crossmouse-windows-x64.exe`. Installing needs administrator rights.
2. If "Windows protected your PC" (SmartScreen) appears, click **More info**, then **Run anyway**. New programs can trigger this until enough people have downloaded them.
3. If Windows Firewall asks on first connection, allow **Private networks**.

### Mac

1. Open `crossmouse-macos.dmg` and move crossMouse to Applications.
2. If the first launch shows an "unidentified developer" warning, go to **System Settings → Privacy & Security** and click **Open Anyway** near the bottom.
3. crossMouse asks for **Accessibility** permission, which it needs to send keyboard and mouse input. If you use screen viewing, it also asks for **Screen Recording**.

## Uninstall

- Windows: Settings → Apps → Installed apps, then remove crossMouse.
- Mac: move crossMouse from Applications to the Trash.
