# AR 총게임 (갤럭시 + 아이폰 앱)

폰 카메라로 상대를 비추고 쏘는 커플 AR 총게임. Capacitor로 만든 앱이라 같은 코드로 안드로이드(삼성)와 iOS(아이폰) 앱이 둘 다 나옵니다.

게임 화면 코드: `www/index.html`

## 갤럭시(안드로이드) 앱 만들기 — 방법 A: GitHub (컴퓨터 없이도 가능)
1. github.com에서 새 저장소를 만들고 이 폴더 내용을 전부 업로드
2. 저장소의 **Actions** 탭 → "Android APK" 작업이 자동 실행 (약 5분)
3. 끝나면 작업 화면 맨 아래 **Artifacts**에서 `ar-gun-game-apk` 다운로드 → 압축 풀면 `app-debug.apk`
4. 갤럭시로 APK를 옮겨 설치 (설정에서 "출처를 알 수 없는 앱 설치" 허용)

## 갤럭시 앱 — 방법 B: Android Studio
1. 터미널에서 `npm install` → `npx cap sync android`
2. Android Studio로 `android` 폴더 열기 → 폰 연결 → ▶ 실행

## 아이폰 앱 만들기 (Mac 필요)
1. Mac에 Xcode 설치, 이 폴더에서 `npm install` → `npx cap sync ios`
2. `npx cap open ios` → Xcode가 열리면 Signing & Capabilities에서 본인 Apple ID 팀 선택
3. 아이폰을 Mac에 연결하고 ▶ 실행
   - 무료 Apple ID: 7일마다 다시 설치해야 함
   - Apple Developer 유료 계정(연 $99): TestFlight로 친구 폰에도 설치 가능, 앱스토어 출시 가능

## 앱스토어 / 플레이스토어 출시
- 플레이스토어: Google Play 개발자 계정(1회 $25) + `./gradlew bundleRelease`로 서명된 AAB 업로드
- 앱스토어: Apple Developer 계정(연 $99) + Xcode에서 Archive → 업로드

## 권한
- 안드로이드: CAMERA, VIBRATE (AndroidManifest.xml에 설정됨)
- iOS: NSCameraUsageDescription (Info.plist에 설정됨)

## 참고
- 사람 인식 AI(TensorFlow.js COCO-SSD) 모델은 처음 실행 때 인터넷에서 받아옵니다.
- 두 폰은 4자리 방 번호로 연결됩니다(PeerJS 무료 중계 서버로 연결 후 폰끼리 직접 통신). 맞히면 상대 폰의 체력이 깎여요.
- AI 모드: 카메라 화면에 적 드론이 나타나고, 폰을 돌려 조준해요(자이로 센서). 난이도 쉬움·보통·어려움.
- 인터넷이 안 되면 "연결 없이 하기"로 내 폰에서만 상대 체력을 계산할 수 있어요.
