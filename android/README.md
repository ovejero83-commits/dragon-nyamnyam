# 드래곤 냠냠 안드로이드 앱 (Google Play용)

게임(단일 HTML)을 WebView로 감싼 오프라인 앱입니다. 인터넷 권한이 없습니다.

## 게임을 고친 뒤 새 버전 만들기
1. `dragon-game/build.py`로 `드래곤냠냠_오프라인.html`을 만든다.
2. 그 파일을 `android/app/src/main/assets/index.html`로 복사한다.
3. `app/build.gradle`의 `versionCode`를 1 올리고 `versionName`을 바꾼다.
4. `android/keystore.properties`(업로드 키 정보, git에 올리지 않음)를 둔 뒤
   `./gradlew bundleRelease` → `app/build/outputs/bundle/release/app-release.aab`

필요: JDK 17+, Android SDK (platform 36, build-tools 36).
