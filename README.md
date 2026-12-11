# MUSECLUB 자동 APK 빌드 패키지

## 포함된 파일
- `www/index.html` : MUSECLUB 앱 화면 및 한↔일 번역/채팅 로직
- `package.json` : Capacitor Android 의존성 설정
- `capacitor.config.json` : 앱 ID (`com.museclub.exchange`), 앱 이름 (`MUSECLUB`) 설정
- `.github/workflows/build-apk.yml` : GitHub Actions 자동 `MUSECLUB.apk` 생성 워크플로

## GitHub에서 3분 만에 MUSECLUB.apk 받는 방법
1. GitHub에 새 저장소(Repository)를 만들고 압축 해제한 파일들을 그대로 업로드합니다.
2. 저장소 상단의 **Actions** 탭 → **Build MUSECLUB Android APK** → **Run workflow**를 클릭합니다.
3. 빌드가 완료되면 하단 **Artifacts** 항목에서 **`MUSECLUB-APK`**를 다운로드하여 압축을 풀면 **`MUSECLUB.apk`** 파일이 바로 나옵니다.
