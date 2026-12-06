# jaebul-politics-app

**『이번 생은 상한가 × 대한민국 제패』** 를 **App Store / Google Play에 제출하기 위한 Capacitor 래퍼**입니다.

게임 본체(라이브): **https://wodyd664.github.io/game/**

- 웹게임 한 파일(`www/index.html`)을 그대로 앱 안에 넣는 방식(오프라인 동작)입니다.
- iOS/Android 네이티브 프로젝트는 Capacitor CLI가 생성합니다(`ios/`, `android/`는 기기에 생성되므로 이 저장소에는 커밋하지 않습니다).

---

## 0. 준비물

| 항목 | 비고 |
| --- | --- |
| Node.js 18+ | `node -v` |
| Xcode 15+ (Mac) | iOS 빌드/제출 |
| Android Studio (Giraffe 이상) + JDK 17 | Android 빌드/제출 |
| Apple Developer Program | **연 $99** (개인/법인) — https://developer.apple.com/programs/ |
| Google Play 개발자 계정 | **1회 $25** — https://play.google.com/console/signup |

> Mac이 없다면 아래 **5. 클라우드 빌드** 항목(Codemagic / Expo EAS 등)을 사용하세요.

## 1. 프로젝트 준비

```bash
git clone https://github.com/wodyd664/jaebul-politics-app.git
cd jaebul-politics-app
npm install

# 웹게임 최신본을 www/로 가져오기 (이미 들어 있으면 생략)
npm run sync:web

# 네이티브 플랫폼 추가 (한 번만)
npm run cap:add:ios
npm run cap:add:android

# 이후 웹 내용이 바뀔 때마다
npx cap sync
```

## 2. 앱 아이콘 / 스플래시

`resources/icon.png`(1024×1024)와 `resources/splash.png`(2732×2732)를 넣고:

```bash
npm run assets
npx cap sync
```

(없으면 `https://wodyd664.github.io/game/icon-512.png`를 1024로 확대해 쓰면 됩니다.)

## 3. iOS 빌드 & 제출

```bash
npx cap open ios
```

Xcode에서:

1. 좌측 **App** 타깃 → **Signing & Capabilities** → Team 선택(자동 서명), Bundle Identifier 확인
   (`com.wodyd664.jaebul`)
2. **General** → Version `1.0.0`, Build `1`
3. 상단 기기 선택 → **Any iOS Device (arm64)** → **Product › Archive**
4. Organizer → **Distribute App › App Store Connect › Upload**
5. App Store Connect(https://appstoreconnect.apple.com) → 나의 앱 › 새 앱
   - 이름: `이번 생은 상한가` (30자 이내, 중복 불가 시 `이번 생은 상한가 : 회귀 주식`)
   - 기본 언어: 한국어, 번들 ID: `com.wodyd664.jaebul`
   - 카테고리: **게임 › 시뮬레이션**
   - 등급: 12+ (모의 투자·정치 표현), 가격: 무료 + 광고 포함 여부 체크
6. 스크린샷(6.7" 1290×2796, 6.5" 1242×2688 최소 3장) + 설명 + 개인정보 처리방침 URL
   (`https://wodyd664.github.io/game/privacy.html` 같은 페이지를 사이트에 만들거나, 저장소 README 링크 사용)
7. **App Privacy**: "데이터를 수집하지 않음" (localStorage만 사용, 서버 전송 없음)
8. 빌드 선택 → **심사 제출** (보통 1~3일)

> **심사 통과 팁**: Apple 가이드라인 4.2(최소 기능) 때문에 "웹사이트를 그대로 감싼 앱"은 반려될 수 있습니다.
> 이 앱은 오프라인 동작, 터치 조작, 자체 게임 루프, 저장 기능을 갖고 있으므로 통과 가능성이 높지만,
> 심사 노트에 "오프라인 플레이 가능한 자체 게임이며 웹뷰는 런타임일 뿐"이라고 적어 주세요.

## 4. Android 빌드 & 제출

```bash
npx cap open android
```

Android Studio에서:

1. **Build › Generate Signed Bundle / APK › Android App Bundle**
2. 키스토어 생성(최초 1회) → 키 별칭/비밀번호 보관
3. `release` 빌드 → `android/app/release/app-release.aab` 생성
4. Play Console(https://play.google.com/console) → 앱 만들기
   - 앱 이름: `이번 생은 상한가`, 기본 언어 한국어, 앱/게임: **게임**
   - 패키지 이름: `com.wodyd664.jaebul`
5. **프로덕션 › 앱 번들** 업로드, 스토어 등록정보(설명·스크린샷·아이콘 512×512), 콘텐츠 등급 설문
6. **데이터 보안**: "수집/공유 없음" (기기 내 저장만)
7. 내부 테스트 → 프로덕션 출시 (심사 1~7일)

## 5. 클라우드 빌드 (Mac 없이)

### Codemagic (권장, iOS+Android)
1. https://codemagic.io 가입 → 이 저장소 연결
2. 워크플로: `npm install` → `npx cap sync` → iOS: `xcodebuild -workspace ios/App/App.xcworkspace -scheme App archive`
3. App Store Connect API 키를 Codemagic에 등록하면 **자동 업로드**까지 가능

### Expo EAS (웹뷰 앱을 Expo로 감쌀 경우)
```bash
npx create-expo-app jaebul && cd jaebul
npx expo install react-native-webview
# App.tsx 에서 WebView source={{ uri: 'https://wodyd664.github.io/game/' }} 또는 require('./assets/index.html')
npx eas build -p ios --auto-submit
npx eas build -p android --auto-submit
```

### PWABuilder (가장 빠른 경로)
https://www.pwabuilder.com 에 `https://wodyd664.github.io/game/` 를 넣으면
**iOS/Android 패키지(zip, 프로젝트)** 를 자동 생성해 줍니다. 서명만 직접 하면 됩니다.

## 6. 업데이트 흐름

```bash
npm run sync:web   # 라이브 사이트의 최신 index.html 받기
npx cap sync
# Xcode/Android Studio에서 빌드 번호 올리고 다시 제출
```

## 7. 개인정보 / 고지

- 게임은 **기기 localStorage에만** 진행 상황을 저장하고 서버로 아무것도 보내지 않습니다.
- 등장 종목·인물은 가상이며 실제 투자 권유가 아닙니다. 스토어 설명에도 동일 문구를 넣으세요.
- 광고를 붙일 경우 App Store/Play 모두 **광고 포함** 표시와 (EU) 동의 관리가 필요합니다.

## 라이선스

게임 코드: 저장소 소유자 전용. 아이콘·이름 포함 재배포 금지.
