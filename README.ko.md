# RegionCompositor

<img src="docs/images/region-compositor-wordmark.png" alt="RegionCompositor" width="360">

[![Latest Release](https://img.shields.io/github/v/release/noobcoderbkr/region-compositor?style=flat-square)](https://github.com/noobcoderbkr/region-compositor/releases/latest)
[![Flutter Windows CI](https://img.shields.io/github/actions/workflow/status/noobcoderbkr/region-compositor/flutter-windows.yml?branch=main&label=Windows%20CI&style=flat-square)](https://github.com/noobcoderbkr/region-compositor/actions/workflows/flutter-windows.yml)
![Platform](https://img.shields.io/badge/platform-Windows%20x64-0078D4?style=flat-square)
![Stack](https://img.shields.io/badge/stack-Flutter%20%7C%20Python%2FPillow-02569B?style=flat-square)

[English](README.md)

**Stable Diffusion으로 게임 스프라이트 이미지를 제작하기 위한 도구로 설계된** Flutter Windows 데스크톱 이미지 영역 합성 앱입니다.
생성된 두 이미지의 원하는 영역을 로컬 Python/Pillow 합성 엔진으로 자연스럽게 합성할 수 있으며, 설치판은 별도 Python 설치, 서버, 내장 AI 모델, API 키가 필요하지 않습니다.

## 다운로드

[최신 릴리스에서 Windows 설치용 EXE 다운로드](https://github.com/noobcoderbkr/region-compositor/releases/latest)

Setup EXE 하나를 실행하면 앱과 엔진을 함께 설치합니다. 휴대용 ZIP과 `SHA256SUMS.txt` 체크섬도 함께 제공합니다.

## 아키텍처

```mermaid
flowchart LR
    UI["Flutter Desktop UI (Dart)"] -->|stdio JSON| W["Local Python/Pillow Worker"]
    W --> C["128 MiB Decoded Pixel Cache"]
    C -->|Preview PNG| UI
    W -->|캐시 우회 · 원본 직접 로드| E["Full-Resolution PNG Export"]
```

## 엔지니어링 하이라이트

- **4K 반복 미리보기 최적화 (`v0.2.2`)**: 128 MiB 디코딩 픽셀 캐시, 경량 무손실 미리보기 PNG 압축, 불필요한 베이스 이미지 복사 제거로 **3840 × 2160 PNG 2장 기준** 반복 미리보기 10회 중앙값을 **609.3 ms → 221.1 ms (약 2.76× 단축)** 했습니다. *(미리보기 PNG 크기: 1.56 MB → 3.13 MB, Flutter 화면 표시 시간 제외.)*
- **픽셀 단위 회귀 검증**: 기존 **27개 픽셀 기준값**을 모두 유지했고, 워밍업 포함 11프레임이 동일 픽셀로 디코딩됨을 확인했습니다. 입력 파일 교체 감지·캐시 축출·내보내기 캐시 우회 테스트도 포함합니다.
- **오프라인 단일 패키징**: Python 런타임과 DLL을 Setup EXE 및 휴대용 ZIP에 내장하고 `SHA256SUMS.txt`를 제공합니다.

## 기능

- PNG/JPEG/WebP/BMP/TIFF 열기
- 영역 그리기·이동·모서리 크기 조절 및 위치·크기 슬라이더
- 불투명도·경계 부드럽게·경계 색상 맞춤 미리보기
- 입력 파일을 보존하는 원본 해상도 PNG 저장
- 편집 상태를 유지하는 한영 전환 및 언어 설정 저장
- 외부 업로드 없는 로컬 이미지 처리

## 개발 실행과 빌드

Windows x64, Flutter 3.47.8, Python 3.13, Visual Studio C++ 빌드 도구가 필요합니다.

```powershell
.\run.bat
.\build.ps1
```

실행 스크립트가 프로젝트 전용 Python 환경을 준비하고 Flutter를 시작합니다.
빌드는 테스트를 실행하고 Python 엔진을 Windows 앱과 함께 패키징합니다.
[실행·빌드·설치 안내](docs/FLUTTER_WINDOWS.md),
[검증 결과](docs/FLUTTER_VALIDATION.md), [변경 이력](CHANGELOG.md), [로고 기록](docs/BRANDING.md)을 참고하세요.

## 구성

- `flutter_app/`: 메인 앱과 Windows 실행기
- `backend/`: 화면 없는 Python/Pillow 엔진
- `tests/`: 합성 결과 기준값 및 worker 연동 테스트
- `scripts/`, `packaging/`: 실행·빌드·단일 설치 EXE 제작

## 라이선스

사용자 코드에는 [비상업적 사용·재배포 금지 라이선스](LICENSE)가 적용됩니다.
[제3자 구성요소](docs/THIRD_PARTY_NOTICES.md)에는 각각의 라이선스가 적용됩니다.
