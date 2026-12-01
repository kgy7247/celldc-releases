# CellDC Node — APK 배포 저장소

구형 안드로이드폰을 24시간 서버 노드로 돌리는 **CellDC Node** 앱의 설치 파일 배포 전용 저장소입니다.
소스코드는 이 저장소에 없습니다. 여기에는 **릴리즈 APK**, 앱이 업데이트를 확인하는 **`latest.json`**, 안내 문서만 있습니다.

## 설치 (처음 한 번)

1. 아래 **최신 릴리즈**에서 `celldc-node-v<버전>.apk`를 내려받습니다.
   - 최신 릴리즈: https://github.com/kgy7247/celldc-releases/releases/latest
   - 파일: `celldc-node-v0.3.1.apk` (약 50MB)
2. 폰에서 APK를 열고, 물으면 **이 출처의 앱 설치 허용**(설정 → 앱 → CellDC Node → 알 수 없는 앱 설치)을 켭니다.
3. 설치 후 앱을 열어 **[노드 시작]** → **[에이전트 연결 링크 만들기]** 순서로 진행합니다.
4. 공폰이 2대 이상이면 **[클러스터 연결 (중앙 허브)]** 카드에 허브 주소와 클러스터 키를 넣고
   **[저장하고 허브에 연결]** 을 누르면 스펙이 하나로 합산됩니다(v0.3.1+).

> **v0.2.0 → v0.3.0은 서명이 다릅니다(이미 v0.3.x를 쓰고 있다면 해당 없음).**
> v0.2.0은 임시(debug) 키로 서명되어 있어 v0.3.0을 덮어쓸 수 없습니다.
> 이번 한 번만 기존 앱을 **제거한 뒤** 설치해 주세요. v0.3.0부터는 서명이 고정되므로
> 이후 버전은 앱 안의 **[업데이트 확인] → [업데이트 설치]** 로 그대로 업데이트됩니다.

## 인앱 업데이트

앱은 실행 중 다음 주소를 읽어 새 버전이 있는지 확인합니다.

```
https://raw.githubusercontent.com/kgy7247/celldc-releases/main/latest.json
```

`latest.json` 예시:

```json
{
  "versionCode": 5,
  "versionName": "0.3.1",
  "tag": "v0.3.1",
  "apkName": "celldc-node-v0.3.1.apk",
  "apkUrl": "https://github.com/kgy7247/celldc-releases/releases/download/v0.3.1/celldc-node-v0.3.1.apk",
  "sizeBytes": 52249561,
  "sha256": "2c6e7b6b5a68285fa4599c42e1d60f8442c1527a5d45c12c0de88a2034ebe69e",
  "publishedAt": "2026-12-01T01:21:46Z",
  "notes": "- 클러스터 연결(중앙 허브) 카드 · 기기 이름(localhost) 수정 · 허브 하트비트"
}
```

- 앱은 `versionCode`를 자기 `versionCode`와 비교해 새 버전 여부를 판단합니다.
- 내려받은 APK의 `sha256`이 위 값과 다르면 설치하지 않습니다.
- `latest.json`을 못 읽으면 GitHub API(`.../releases/latest`)로 한 번 더 시도합니다.

## 릴리즈 이력

| 태그 | 버전 | versionCode | 서명 | 비고 |
| --- | --- | --- | --- | --- |
| v0.3.1 | 0.3.1 | 5 | 고정 키 (SHA-256 `df47e3…5c42`) | 클러스터 연결(중앙 허브) 카드, 기기 이름 수정 |
| v0.3.0 | 0.3.0 | 4 | 고정 키 (SHA-256 `df47e3…5c42`) | 인앱 업데이트 도입, 최초 배포 |
| (v0.2.0) | 0.2.0 | 3 | 임시 debug 키 | 인앱 업데이트 없음, 이 저장소 이전 배포 |

## 서명

- 모든 APK는 하나의 고정 키로 서명됩니다. 인증서 SHA-256:
  `df47e350ecd6128eadbc720b8cf2f0d0c552d0d5ee5e09f0508771f107f15c42`
- APK Signature Scheme v2/v3로 서명됩니다(v1 JAR 서명 없음, minSdk 26).
- 배포 빌드는 서명 후 지문을 자동 검증하며, 다른 키로 빌드되면 배포되지 않습니다.

## 다운로드 확인

```bash
curl -sL -o celldc-node-v0.3.0.apk \
  https://github.com/kgy7247/celldc-releases/releases/download/v0.3.0/celldc-node-v0.3.0.apk
sha256sum celldc-node-v0.3.0.apk
# 53dca85dcdc335996056e83ab09a1d588273e27e79c38978c2dba3f2c8562034
```
