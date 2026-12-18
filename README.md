# 안드로이드용 MuseDive

**한국어** · [English](README.en.md) · [日本語](README.ja.md)

MuseDive는 내 Android 휴대전화를 Muse에 연결해 음성으로 앱을 열고 화면을 조작할 수 있게 해 줍니다. 예를 들어 설정 앱을 열어 달라고 요청하면 Muse가 Android 접근성 서비스를 통해 앱을 열고, 화면의 글자를 읽고, 필요한 버튼을 누를 수 있습니다. 별도의 ESP32 보드는 필요 없습니다.

> **이 저장소는 [notef-neighbor의 MuseDive for Android](https://github.com/notef-neighbor/musedive-android)를 바탕으로 한 비공식 포크입니다.** 이 포크에서 원본 README를 한국어로 번역·재구성하고 언어별 안내를 연결했습니다. 아래 설명은 [원본 v0.1.0](https://github.com/notef-neighbor/musedive-android/releases/tag/v0.1.0) 기준입니다. 공개된 APK의 화면 언어는 영어와 일본어입니다. 한국어판 앱과 Ubuntu·Omarchy용 페어링 중계기는 이 공개 버전에 포함되지 않습니다.

[원본 APK 및 체크섬](https://github.com/notef-neighbor/musedive-android/releases/tag/v0.1.0) · [설계 문서](docs/DESIGN.md) · [지원 명령](docs/API-REFERENCE.md)

## 시작하기 전에

| 항목 | 필요한 환경 |
| --- | --- |
| 기본 사용 | Android 8.0 이상, 본인의 Muse 계정과 인터넷 연결 |
| 화면 이미지 전송 | Android 11 이상 |
| 키보드에 의존하지 않는 문자 입력 | Android 13 이상 |
| 같은 휴대전화에서 Muse와 처음 연결 | 원본 v0.1.0에서는 블루투스를 지원하는 Mac과 USB 데이터 케이블 사용 |

### 개인정보 보호

요청을 처리할 때 화면의 글자와 위치, 화면 캡처, 음성 입력이 Meta 서버의 내 Muse로 전송될 수 있습니다. 마지막으로 전송한 화면 이미지는 다음 이미지가 덮어쓸 때까지 내 Muse에 남습니다. 금융 앱이나 비밀번호 관리 앱은 **Details → Blocked apps**에서 차단하세요. 페어링 파일과 SDK 토큰은 다른 사람과 공유하거나 저장소에 올리지 마세요.

## 설치와 첫 설정

1. [원본 릴리스](https://github.com/notef-neighbor/musedive-android/releases/tag/v0.1.0)에서 APK를 받고 파일의 SHA-256 값이 함께 제공된 체크섬과 일치하는지 확인하세요.
2. 휴대전화에서 APK를 열어 설치합니다. 외부 앱 설치 권한을 요청하면 신뢰하는 파일 관리자에만 필요한 동안 허용하세요.
3. MuseDive를 열어 화면 정보 사용 안내를 읽고, 동의하는 경우 **Agree**를 누르세요.
4. Android **설정 → 접근성 → 설치된 앱**에서 MuseDive를 켭니다. Android 13 이상에서 스위치가 잠겨 있다면 설치 경로를 신뢰하는 경우에만 **앱 정보 → ⋮ → 제한된 설정 허용**을 확인하세요.
5. 음성 요청에 필요한 마이크와 작업 상태를 알려 주는 알림 권한을 설정하세요. 화면이 꺼진 뒤에도 연결을 유지하려면 배터리 설정에서 MuseDive의 백그라운드 실행을 허용하세요.
6. **Pair with Muse**에서 아래 방법 중 하나로 등록합니다. 연결된 Muse 이름을 확인한 뒤 설정을 마치고 **Start**를 누르세요.

## Muse와 연결하기

### 같은 휴대전화에 두 앱이 있을 때

원본의 Mac 중계기는 **최초 등록 과정**에서 USB와 블루투스 사이의 메시지를 전달합니다. 등록이 끝나면 케이블을 빼고 Mac을 꺼도 됩니다.

1. [Mac 중계기 안내](mac-relay/README.md)에 따라 신뢰하는 Mac과 휴대전화를 USB로 연결하고 USB 디버깅을 허용합니다. 주변에 다른 사람이 없는 곳에서 진행하세요.
2. Mac에서 `mac-relay/start.command`를 실행합니다. SDK 토큰은 터미널에 입력하지 마세요.
3. 휴대전화의 **Pair with Muse → Use Muse on this phone**에서 [Muse Gadgets](https://gadgets.muse.ai/settings/sdk-tokens)의 SDK 토큰을 복사한 뒤 **Paste and start**를 누르세요.
4. Muse 앱의 **Devices**에서 커뮤니티 기기를 허용하고 **MG-mac**을 추가합니다. Wi-Fi 선택을 요청하면 **Use current connection**을 고르세요.
5. MuseDive에서 등록 결과를 확인하세요. 중계기가 종료되면 USB 케이블을 분리하고, 설정을 위해 켰던 USB 디버깅을 끄세요.

### 다른 기기나 페어링 파일을 이용할 때

- **다른 휴대전화나 태블릿**에 Muse가 있다면 MuseDive에서 블루투스 페어링을 시작하고 상대 기기의 Muse에서 기기를 추가할 수 있습니다. 원본은 이 경로를 실기기 미검증으로 안내합니다.
- **이 휴대전화 전용 페어링 파일**이 있다면 **Pair with Muse → Choose pairing file**에서 선택하세요. 다른 기기와 같은 파일을 쓰면 연결이 번갈아 끊길 수 있습니다. 등록을 확인한 뒤 남은 사본을 안전하게 삭제하세요. 파일 생성 방법은 [영문 안내](README.en.md#pair-with-muse)에 있습니다.

## 사용과 중지

| 하고 싶은 일 | 조작 방법 |
| --- | --- |
| 음성 요청 보내기 | 아바타나 **Talk**를 누른 뒤 말하고 다시 눌러 전송합니다. |
| 아바타 숨기기·표시하기 | 아바타를 길게 누르거나 빠른 설정의 **MUSE** 타일을 사용합니다. 숨겨도 접근 권한은 유지됩니다. |
| 최근 작업 확인하기 | **Details**에서 최근 명령, 결과, 소요 시간을 확인합니다. |
| 진행 중인 작업 중지하기 | 작업 알림에서 **Stop**을 누릅니다. |
| 접근 일시 중지·연결 종료하기 | 알림에서 **Pause** 또는 **Quit**을 누릅니다. 접근 권한은 Android 접근성 설정에서 끌 수 있습니다. |

## 소스에서 빌드하고 시험하기

JDK 17 이상과 Android SDK 플랫폼 36을 준비하세요. `JAVA_HOME`과 `ANDROID_HOME`을 각 설치 폴더로 지정합니다. 아바타를 포함하려면 Android NDK 27.2.12479018과 [아바타 모듈 안내](avatar/README.md)를 확인하세요.

```sh
./gradlew test assembleDebug
```

디버그 APK는 `app/build/outputs/apk/debug/app-debug.apk`에 생성됩니다. 원본 릴리스와 서명이 달라 전환할 때 재설치와 재등록이 필요합니다.

기기 테스트는 접근성 설정을 변경합니다. 개인 휴대전화 대신 전용 Android 35 에뮬레이터에서 실행하세요. 아래 기기 번호는 예시입니다.

```sh
ANDROID_SERIAL=emulator-5554 ./gradlew :app:connectedDebugAndroidTest
```

## 출처와 라이선스

원본 MuseDive for Android의 저작권은 notef에 있습니다. 프로젝트는 [Apache License 2.0](LICENSE)을 따르며, Meta의 Muse Gadget SDK에서 가져온 코드와 외부 라이브러리를 포함합니다. 자세한 내용은 [저작권 고지](NOTICE), [외부 구성 요소 고지](THIRD_PARTY_NOTICES.md), [프로젝트 구조](docs/STRUCTURE.md)를 참고하세요.
