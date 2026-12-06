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

**제출 옵션 → 제한된 기능**에 넣습니다.

```text
A-Pen is a classic Win32 desktop app (WPF on .NET Framework 4.8) for writing on the screen during online lectures and classes. It is packaged as a full-trust desktop app (EntryPoint Windows.FullTrustApplication), so runFullTrust is required for the app to run at all. It uses these desktop APIs:
- RegisterHotKey for global keyboard shortcuts (pen, eraser, board, undo) that work while another window such as a presentation has focus.
- Topmost, transparent layered windows that cover the whole screen on the monitor the user picks, so the user can write over any app.
- The Windows Magnification API to zoom the screen around the pointer.
- Screen capture (BitBlt) to save what the screen shows as a PNG on the user's Desktop, only when the user clicks Capture.
A-Pen stores only its own settings under the user's AppData folder. It does not access the network, does not collect or send any data, does not need administrator rights, and installs no services or drivers.
```

### 인증 참고 사항 (선택, 추가 테스트 정보)

```text
A-Pen starts with a small toolbar at the top left of the screen (English UI by default). Click Pen and draw anywhere; click Board to cover the screen with a board (Green, White, Black, Off); click Capture to save a PNG to the Desktop. No account or sign-in is needed.
```

## 4. Store 목록 (언어별)

**Microsoft Store 목록**에서 언어(영어(미국), 한국어(한국), 일본어(일본))를 하나씩 눌러 아래 내용을 넣습니다.

- 필수: **설명**, **스크린샷 1장 이상**. 나머지는 선택입니다.
- 스크린샷은 같은 그림이라도 언어마다 따로 올려야 합니다. 세 언어 모두 `packaging\StoreListing\screenshot-1.png`, `screenshot-2.png`를 올리고 캡션만 언어에 맞게 넣습니다.
- 새 버전 정보(What's new)는 첫 제출이라 비워 둡니다.
- 언어마다 같은 값을 넣는 항목:

| 항목 | 값 |
| --- | --- |
| 저작권 및 상표 정보 | `Copyright (c) 2026 Andy. Based on HighPen, Copyright (c) 2026 StephenWon. MIT License.` |
| 추가 라이선스 조건 | `https://github.com/biyanet-ap/A-Pen/blob/main/LICENSE` |
| 개발자 (Developed by) | `Andy` |

### 4.1 영어(미국) — en-us

**설명**

```text
A-Pen is a pen app for online lectures and classroom teaching on Windows. Write directly over your slides or any window, switch to a board when you need a clean surface, and save your board work so you can open it again in the next class.

Writing
• Write over any window in 8 colors and widths from 1 to 30. Pen pressure works with tablets such as Wacom.
• Turn Pen off and your ink stays on the screen while you click through your slides.
• Add typed text in a note box.

Boards and pages
• Green, white and black boards cover the whole screen. Each board has its own pages that you can add, move between and delete.
• A pen color that would disappear into the board changes automatically.

Erasing
• The eraser wipes only where you rub, like a chalkboard eraser. Set its size from 10 to 150.
• Area erase clears everything inside a rectangle you drag.
• Undo and redo work separately on each page.

Saving and presenting
• Capture saves what the screen shows as a PNG on your Desktop. Open brings an image back as a new board page so you can keep writing on it.
• Zoom in 1.5x, 2x or 2.5x around the pointer, and write while zoomed.
• A mouse spotlight helps viewers follow the pointer.

More
• Works on the monitor you pick, including an interactive display connected to a laptop.
• Korean, Japanese and English UI.
• A-Pen does not connect to the network and does not collect any data. Ink and board pages are kept only while the app is running, so capture what you want to keep.

A-Pen is based on HighPen by StephenWon (MIT License).
```

**짧은 설명**

```text
Write over any window, switch to a green, white or black board with multiple pages, and save your board work to open it again in the next class. A pen app for online lectures and classrooms.
```

**제품 기능** (한 줄에 하나씩)

```text
Write over any window in 8 colors with pen pressure
Green, white and black boards, each with multiple pages
Eraser that wipes only where you rub, with adjustable size
Area erase: drag a rectangle to clear everything inside
Undo and redo on each page
Typed text notes
Capture the screen to a PNG and open it again as a board page
Zoom 1.5x, 2x or 2.5x and write while zoomed
Mouse spotlight for viewers
Multiple monitors and interactive displays
Korean, Japanese and English UI
No network access and no data collection
```

**스크린샷 캡션**

| 그림 | 캡션 |
| --- | --- |
| screenshot-1.png | `Write over your slides: circle, underline and add notes.` |
| screenshot-2.png | `Green board with multiple pages.` |

**키워드** (한 칸에 하나씩)

```text
pen
screen annotation
whiteboard
blackboard
online lecture
classroom
interactive display
```

### 4.2 한국어(한국) — ko-kr

**설명**

```text
A-Pen은 비대면 강의와 교실 수업을 위한 Windows 펜 앱입니다. 발표 화면이나 어떤 창 위에든 바로 쓰고, 깨끗한 판이 필요하면 칠판으로 바꾸고, 판서를 저장해 두었다가 다음 수업에서 다시 불러올 수 있습니다.

쓰기
• 어떤 창 위에든 8가지 색, 두께 1~30으로 씁니다. 와콤 같은 펜 태블릿에서는 필압이 반영됩니다.
• 펜을 끄면 필기는 화면에 남은 채로 발표 자료를 넘길 수 있습니다.
• 입력한 글자를 말풍선 상자로 붙일 수 있습니다.

칠판과 페이지
• 녹색·흰색·검정 칠판이 화면 전체를 덮습니다. 칠판마다 페이지를 따로 가지며, 페이지를 추가하고 넘기고 지울 수 있습니다.
• 칠판 색에 묻히는 펜 색은 자동으로 바뀝니다.

지우기
• 지우개는 칠판 지우개처럼 문지른 부분만 지웁니다. 크기는 10~150으로 고를 수 있습니다.
• 영역 지우기는 드래그한 사각형 안을 한 번에 지웁니다.
• 되돌리기와 다시 실행은 페이지마다 따로 동작합니다.

저장과 발표
• 캡처는 화면에 보이는 그대로 바탕화면에 PNG로 저장합니다. 불러오기로 이미지를 칠판 새 페이지로 열어 이어서 쓸 수 있습니다.
• 포인터 주변을 1.5배·2배·2.5배로 확대하고, 확대한 채로 쓸 수 있습니다.
• 마우스 스팟이 포인터를 따라다녀 보는 사람이 위치를 쉽게 찾습니다.

그 밖에
• 고른 모니터에서 동작하며, 노트북에 연결한 전자칠판에서도 쓸 수 있습니다.
• 한국어·일본어·영어 화면을 제공합니다.
• A-Pen은 네트워크에 연결하지 않으며 어떤 정보도 수집하지 않습니다. 필기와 칠판 페이지는 앱이 실행 중일 때만 남으니, 남길 판서는 캡처해 두세요.

A-Pen은 StephenWon의 HighPen(MIT License)을 바탕으로 만들었습니다.
```

**짧은 설명**

```text
어떤 창 위에든 바로 쓰고, 녹색·흰색·검정 칠판을 여러 페이지로 쓰고, 판서를 저장해 다음 수업에서 다시 불러옵니다. 비대면 강의와 교실 수업을 위한 펜 앱입니다.
```

**제품 기능** (한 줄에 하나씩)

```text
어떤 창 위에든 8가지 색으로 필기, 필압 지원
녹색·흰색·검정 칠판, 칠판마다 여러 페이지
문지른 부분만 지우는 지우개, 크기 조절
영역 지우기: 드래그한 사각형 안을 한 번에 지움
페이지별 되돌리기와 다시 실행
글자를 넣는 말풍선
화면을 PNG로 캡처하고 칠판 페이지로 다시 불러오기
1.5배·2배·2.5배 확대, 확대한 채로 필기
보는 사람을 위한 마우스 스팟
다중 모니터와 전자칠판 지원
한국어·일본어·영어 화면
네트워크 연결 없음, 정보 수집 없음
```

**스크린샷 캡션**

| 그림 | 캡션 |
| --- | --- |
| screenshot-1.png | `슬라이드 위에 바로 동그라미, 밑줄, 말풍선을 넣습니다.` |
| screenshot-2.png | `여러 페이지를 쓸 수 있는 녹색 칠판` |

**키워드** (한 칸에 하나씩)

```text
펜
화면 필기
판서
칠판
온라인 강의
수업
전자칠판
```

### 4.3 일본어(일본) — ja-jp

**설명**

```text
A-Pen は、オンライン授業や教室での授業のための Windows 用ペンアプリです。スライドやどのウィンドウの上にも直接書き込め、まっさらな面が必要なときはボードに切り替え、板書を保存しておいて次の授業で開き直せます。

書き込み
• どのウィンドウの上にも、8 色・太さ 1〜30 で書き込めます。ワコムなどのペンタブレットでは筆圧に対応します。
• ペンをオフにすると、書き込みを画面に残したまま発表資料をめくれます。
• 入力した文字を吹き出しの箱として貼れます。

ボードとページ
• 緑・白・黒のボードが画面全体を覆います。ボードごとにページを持ち、ページの追加・移動・削除ができます。
• ボードの色に埋もれるペンの色は自動で変わります。

消去
• 消しゴムは黒板消しのように、こすった部分だけを消します。大きさは 10〜150 で選べます。
• 範囲消去は、ドラッグした四角形の中をまとめて消します。
• 元に戻す・やり直しはページごとに動きます。

保存と発表
• キャプチャは、画面に見えているとおりにデスクトップへ PNG で保存します。開くで画像をボードの新しいページとして開き、続けて書き込めます。
• ポインターのまわりを 1.5 倍・2 倍・2.5 倍に拡大し、拡大したまま書き込めます。
• マウススポットがポインターについて動き、見ている人が位置を見つけやすくなります。

そのほか
• 選んだモニターで動き、ノートパソコンにつないだ電子黒板でも使えます。
• 韓国語・日本語・英語の画面を備えています。
• A-Pen はネットワークに接続せず、どんな情報も収集しません。書き込みとボードのページはアプリの実行中にだけ残るので、残したい板書はキャプチャしておいてください。

A-Pen は StephenWon 氏の HighPen（MIT License）をもとに作成しました。
```

**짧은 설명**

```text
どのウィンドウの上にも書き込め、緑・白・黒のボードを複数ページで使い、板書を保存して次の授業で開き直せます。オンライン授業と教室での授業のためのペンアプリです。
```

**제품 기능** (한 줄에 하나씩)

```text
どのウィンドウの上にも 8 色で書き込み、筆圧に対応
緑・白・黒のボード、ボードごとに複数ページ
こすった部分だけを消す消しゴム、大きさを調整可能
範囲消去：ドラッグした四角形の中をまとめて消去
ページごとの元に戻す・やり直し
文字を入れる吹き出し
画面を PNG でキャプチャし、ボードのページとして開き直す
1.5 倍・2 倍・2.5 倍に拡大、拡大したまま書き込み
見ている人のためのマウススポット
マルチモニターと電子黒板に対応
韓国語・日本語・英語の画面
ネットワーク接続なし、情報収集なし
```

**스크린샷 캡션**

| 그림 | 캡션 |
| --- | --- |
| screenshot-1.png | `スライドの上に丸や下線、吹き出しを直接書き込めます。` |
| screenshot-2.png | `複数ページを使える緑ボード` |

**키워드** (한 칸에 하나씩)

```text
ペン
画面 書き込み
板書
黒板
オンライン授業
授業
電子黒板
```

## 5. 심사 후

- 인증 심사는 보통 1~3일 걸립니다.
- 게시되면 Store에서 설치할 수 있고, `winget install --source msstore`로도 검색됩니다.
- Store판은 설정 파일(`%APPDATA%\A-Pen\settings.txt`)을 Windows가 앱 전용 위치로 옮겨 저장합니다. 실제 위치는 Store판을 설치한 뒤 확인해 README와 개인정보 처리방침에 반영합니다.
- 새 버전: `AppVersion`을 올리고 → `build-msix.ps1` → Partner Center에서 **새 제출**로 패키지를 바꿔 올립니다.
