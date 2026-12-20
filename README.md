# FilmCam S25 (Kotlin + CameraX 1.6)

갤럭시 S25 및 홍미노트 13 프로 등 Android 기기에서 GitHub Actions로 `.apk`를 자동 빌드할 수 있는 카메라 앱 프로젝트입니다.

## 포함된 기능
- 필름 색감 프리셋: `NORMAL`, `M9 Classic`, `M10-R`, `M3 Mono`, `M4 Film`, `LP9`
- CameraX 1.6+ Extensions API 기반 **보케(Bokeh) 모드** 자동 감지 및 전환
- 촬영 결과 `Pictures/FilmCamS25` 갤러리 자동 저장

## APK 빌드 방법 (Android Studio 불필요)
1. GitHub에 새 저장소(Repository)를 만듭니다.
2. 이 압축을 푼 폴더 안의 모든 파일(`.github/workflows/build.yml` 포함)을 저장소에 업로드합니다.
3. 저장소 상단 **Actions** 탭 → **Build Android APK** → **Run workflow** 실행합니다.
4. 빌드가 끝나면 하단 **Artifacts**에서 `FilmCamS25-debug-apk`를 내려받아 압축을 풀고 `app-debug.apk`를 스마트폰에 설치합니다.
