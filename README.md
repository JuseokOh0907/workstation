# 워크스테이션 (Workstation) 배포 저장소

Android 문서 뷰어 · 스캐너 앱 **워크스테이션**의 업데이트 배포용 저장소입니다.
앱 소스 코드는 이 저장소에 없습니다.

## 설치

1. [Releases](https://github.com/JuseokOh0907/workstation/releases/latest)에서 최신 `Workstation_x.y.z.apk`를 받습니다.
2. 휴대폰에서 APK를 열어 설치합니다. 처음에는 "출처를 알 수 없는 앱 설치"를 허용해야 할 수 있습니다.
3. 이미 설치된 앱 위에 그대로 덮어 설치됩니다. 저장한 스캔과 최근 목록은 유지됩니다.

- 최소 Android 10 이상
- 받은 APK의 SHA-256 값이 `version.json`의 `sha256` 값과 같은지 확인하면, 파일이 바뀌지 않았다는 것을 확인할 수 있습니다.

## 앱의 업데이트 확인 방식

앱은 하루에 한 번(또는 메뉴의 "업데이트 확인"을 누를 때) 아래 파일을 읽습니다.

```
https://raw.githubusercontent.com/JuseokOh0907/workstation/main/version.json
```

`versionCode`가 설치된 앱보다 크면 메인화면에 "새 버전 있음"을 표시합니다. **받기**를 누르면 `apkUrl`을 브라우저로 엽니다.

| 항목 | 뜻 |
|---|---|
| `versionCode` | 빌드 번호. 새 버전마다 반드시 1 이상 커져야 합니다 |
| `versionName` | 화면에 보이는 버전 (예: 0.4.0) |
| `apkUrl` | Releases에 올린 APK의 직접 다운로드 주소 |
| `sha256` | APK 파일의 SHA-256 |
| `notes` | 바뀐 점 요약 |
| `minSupported` | 예약 항목 (강제 업데이트 기준, 아직 사용하지 않음) |

## 새 버전 올리는 순서 (중요: 순서를 지켜 주세요)

1. **Release를 먼저 만듭니다.** GitHub 웹의 Releases → Draft a new release에서 태그 `vX.Y.Z`를 만들고 `Workstation_X.Y.Z.apk`를 첨부합니다.
2. **`version.json`을 바꿉니다.** 소스 저장소의 `Tools/Release/Publish-Version.ps1`이 APK 주소가 실제로 받아지는지 확인한 뒤 `version.json`과 CHANGELOG를 준비합니다.
3. **GitHub Desktop에서 commit → Push origin** 합니다.

순서를 거꾸로 하면 앱이 새 버전을 안내하는데, 정작 받기 링크가 깨지는 시간이 생깁니다.
`raw.githubusercontent.com`은 약 5분 동안 캐시하므로 push한 뒤 바로 반영되지 않을 수 있습니다.

변경 기록은 [CHANGELOG.md](CHANGELOG.md)를 보세요.
