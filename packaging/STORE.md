# Microsoft Store 제출

Store에는 MSIX 패키지(`dist\A-Pen.msix`)를 올립니다. 패키지 서명은 Store가 하므로 인증서가 필요 없습니다.

## 1. 개발자 계정과 앱 이름 예약

1. [Microsoft Store 개발자 등록](https://storedeveloper.microsoft.com)에서 **개인 개발자** 계정을 만듭니다. 무료이며, 신분증 스캔과 셀카로 본인 확인을 합니다.
2. [Partner Center](https://partner.microsoft.com/dashboard/apps-and-games/overview)에서 **새 제품 → MSIX 또는 PWA 앱**을 고르고 이름 `A-Pen`을 예약합니다.
3. 제품 페이지의 **제품 관리 → 제품 ID**에서 세 값을 확인합니다.
   - `Package/Identity/Name`
   - `Package/Identity/Publisher` (`CN=...`)
   - `Package/Properties/PublisherDisplayName`
4. 세 값을 `packaging\AppxManifest.xml`의 `Identity Name`, `Identity Publisher`, `PublisherDisplayName`에 넣습니다. 실제 값과 다르면 업로드할 때 거부됩니다.

   A-Pen의 값 (2026-12-06 반영)

   | 항목 | 값 |
   | --- | --- |
   | Package/Identity/Name | `antexlab.A-Pen` |
   | Package/Identity/Publisher | `CN=4B66B799-2EFC-4079-BAB1-C4EDE5765036` |
   | Package/Properties/PublisherDisplayName | `antexlab` |
   | Package Family Name | `antexlab.A-Pen_2csvwpj0q1sx0` |
   | Store ID / 링크 | `9N3WVB1S3V55` / https://apps.microsoft.com/detail/9N3WVB1S3V55 |

## 2. 패키지 빌드

```
.\packaging\build-msix.ps1
```

- `build.ps1 -Target app`으로 `dist\A-Pen.exe`를 다시 빌드한 뒤 패키지로 묶습니다.
- Windows SDK의 `makeappx.exe`, `makepri.exe`를 씁니다. SDK가 없으면 NuGet 패키지 [Microsoft.Windows.SDK.BuildTools](https://www.nuget.org/packages/Microsoft.Windows.SDK.BuildTools)를 받아 압축을 풀고 `-MakeAppx <bin\...\x64\makeappx.exe>`로 지정합니다.
- 버전은 `src\HighPen.cs`의 `AppVersion` 뒤에 `.0`을 붙여 정합니다(예: `1.0.0` → `1.0.0.0`). Store는 마지막 자리가 0이어야 하고, 새로 올릴 때마다 이전보다 커야 합니다.
- 로고(`packaging\Assets`)는 `src\make-icon.ps1`이 아이콘과 함께 만듭니다.

## 3. 제출 항목

| 항목 | 입력 |
| --- | --- |
| 가격 및 사용 가능 여부 | 무료, 모든 시장 |
| 범주 | 생산성 (또는 교육) |
| 개인정보 처리방침 URL | https://github.com/biyanet-ap/A-Pen/blob/main/PRIVACY.md |
| 웹 사이트 | https://github.com/biyanet-ap/A-Pen |
| 지원 연락처 | https://github.com/biyanet-ap/A-Pen/issues |
| 연령 등급 | 설문에서 사용자 간 소통·개인정보 수집·구매 없음으로 답변 |
| 패키지 | `dist\A-Pen.msix` |
| 스크린샷 | PNG, 1366×768 이상, 최대 10장 (최소 1장). `screen\hero.jpg`, `screen\board.jpg`(1456×819)는 크기는 맞지만 JPG라 PNG로 바꿔서 올립니다 |

### 제한된 기능(runFullTrust) 사용 사유

> A-Pen is a classic Win32 (WPF) desktop app for on-screen annotation during online lectures and classes. It needs full trust to register global hotkeys, to draw a topmost transparent overlay across the whole screen and multiple monitors, to use the Windows Magnification API for zoom, and to save screen captures to the user's Desktop when the user clicks Capture. It does not access the network or collect any data.

### 설명

**English**

> A-Pen is a pen app for online lectures and classrooms. Write over any window, switch to a green, white or black board with multiple pages, erase only where you rub or clear a dragged area, undo and redo, add text notes, spotlight the mouse pointer, and zoom the screen. Save your board work as a PNG and open it again as a board page in the next class. Supports pen pressure, multiple monitors and interactive displays. Korean, Japanese and English UI. Based on HighPen by StephenWon (MIT License).

**한국어**

> A-Pen은 비대면 강의와 교실 수업을 위한 펜 앱입니다. 어떤 창 위에서든 필기하고, 녹색·흰색·검정 칠판을 여러 페이지로 쓰고, 문지른 부분만 지우거나 드래그한 영역을 지우고, 되돌리기와 다시 실행, 말풍선, 마우스 스팟, 화면 확대를 쓸 수 있습니다. 판서를 PNG로 저장해 두었다가 다음 수업에서 칠판 페이지로 다시 불러올 수 있습니다. 필압, 다중 모니터, 전자칠판을 지원하며 한국어·일본어·영어 화면을 제공합니다. StephenWon의 HighPen(MIT License)을 바탕으로 만들었습니다.

**日本語**

> A-Pen はオンライン授業や教室での授業のためのペンアプリです。どのウィンドウの上にも書き込め、緑・白・黒のボードを複数ページで使い、こすった部分だけを消したりドラッグした範囲を消したり、元に戻す・やり直し、吹き出し、マウススポット、画面拡大が使えます。板書を PNG で保存し、次の授業でボードのページとして開き直せます。筆圧、マルチモニター、電子黒板に対応し、韓国語・日本語・英語の画面を備えています。StephenWon 氏の HighPen（MIT License）をもとに作成しました。

## 4. 심사 후

- 인증 심사는 보통 1~3일 걸립니다.
- 게시되면 Store에서 설치할 수 있고, `winget install --source msstore`로도 검색됩니다.
- Store판은 설정 파일(`%APPDATA%\A-Pen\settings.txt`)을 Windows가 앱 전용 위치로 옮겨 저장합니다. 실제 위치는 Store판을 설치한 뒤 확인해 README와 개인정보 처리방침에 반영합니다.
- 새 버전: `AppVersion`을 올리고 → `build-msix.ps1` → Partner Center에서 **새 제출**로 패키지를 바꿔 올립니다.
