<p align="center">
  <img src="assets/sgu-logo.jpg" alt="SGU – SuperGen UNITED" width="720">
</p>

<p align="center">
  <b>한국어</b> · <a href="README.en.md">English</a> · <a href="README.ja.md">日本語</a>
</p>

<p align="center">
  <a href="https://github.com/moonrize1428/supergen_united_release/releases/latest"><img src="https://img.shields.io/github/v/release/moonrize1428/supergen_united_release?include_prereleases&label=%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C" alt="다운로드"></a>
  <img src="https://img.shields.io/badge/Android-APK-3DDC84?logo=android&logoColor=white" alt="Android">
  <img src="https://img.shields.io/badge/PC-Windows%20%7C%20macOS%20%7C%20Linux-6E40C9" alt="PC">
  <img src="https://img.shields.io/badge/license-PolyForm%20Noncommercial%201.0.0-orange" alt="License">
</p>

---

## 개요: SuperGen UNITED

**SGU(SuperGen UNITED)** 는 [RisuAI](https://github.com/kwaroran/RisuAI) 용 **캐릭터 카드 · 모듈 · 플러그인 · 페르소나** 제작을 돕는 ai 툴입니다.
복잡한 배경지식 없이도 그저 원하는 내용, 편집 요청 등을 입력하면 LLM이 필드를 직접 읽고 새로 쓰거나 고침으로써 새로운 자료를 만들거나, 기존의 자료를 입맛대로 고칠 수 있습니다
## 주요 기능

### 1) LLM 으로 만드는 캐릭터 카드와 자료
- **캐릭터 카드 · 페르소나 · 모듈 · 플러그인**을 한 프로젝트 안에서 함께 다룰 수 있음
- 원하는 걸 작업실에 요청하면 AI 가 필요한 필드만 열어 보고 직접 작성 · 수정
- **NovelAI와 연동하여**으로 캐릭터 아이콘, 추가 에셋 이미지까지 제작 가능
- 완성한 결과는 별도 추가 편집 없이 그대로 RisuAI에서 사용 가능

### 2) 초보에게는 쉽게, 익숙한 유저에게는 더욱 편하게
- risuai에 대한 배경지식이 부족해도 간단한 요청들만으로도 캐릭터를 만들 수 있습니다
- 숙련자에게는 더욱 편리한 툴로 쓰일 수 있습니다
  - 타 프로잭트를 참고시켜 레퍼런스로 사용할 수 있음
  - 카드 검수 · 스크립트 문법 검사 기능
  - undo/redo 기능, 버전 기록 기능 지원
   - 토큰 사용 현황 + 예상 청구 금액 확인 가능
   - 텍스트 편집 툴들을 이용해 대규모 텍스트 편집에서도 토큰을 대폭 절약
   - 캐싱 최적화로 비용 절감
  - 인페인트 · Enhance · 업스케일 · Precise Reference 등 이미지 생성을 위한 세부 기능 지원
  - PC ↔ 모바일 연동을 통해 데이터를 공유할 수 있고, PC용 기능을 모바일도 사용할 수 있음
  - LLM에게 브라우저를 주어 세부적인 자료조사를 맡길 수 있음
   - LLM이 스스로 작업을 분할하여 진행할 수 있음

### 3) 바로 쓸 수 있는 프리셋 · 템플릿 · 자료
- 캐릭터, 페르소나 디스크립션부터 이미지 생성을 위한 템플릿들이 마련되어 있음
- RisuAI CBS, 스크립트 문법 및 관련 자료등이 내장되어있음
- 템플릿을 찾아 헤메거나 직접 만들 필요 없이 기본적인 템플릿들이 완전히 준비되어있음

### 4) 다양한 프로바이더, 연결 하나로 바로 시작
- 여러 AI 프로바이더 · 모델과 연동할 수 있음.
- 복잡한 추가 준비 없이 **프로바이더 하나만 연결하면** 곧바로 작업을 시작할 수 있음.

## 다운로드

[**Releases**](https://github.com/moonrize1428/supergen_united_release/releases) 에서 받을 수 있습니다.

| 플랫폼 | 파일 | 설명 |
|---|---|---|
| Android | `SGU-<버전>-android.apk` | 받아서 설치 |
| Windows | `SGU-<버전>-win-x64-setup.exe` | 설치판 (보통 이것) |
| Windows | `SGU-<버전>-win-x64.7z` | 무설치판. 압축을 풀어 실행. 백신이 설치 파일을 막으면 이것을 쓰세요 |
| macOS | `SGU-<버전>-mac-arm64.zip` / `-mac-x64.zip` | Apple Silicon(M1 이후) / Intel. 서명되지 않은 앱이라 처음 열 때 허용이 필요합니다 |
| Linux | `SGU-<버전>-linux-x64.AppImage` / `.tar.xz` | AppImage 는 실행 권한을 주고 바로 실행, tar.xz 는 압축을 풀어 실행 |

> AI 기능을 쓰려면 사용할 프로바이더의 API 키가, 이미지 생성에는 NovelAI 구독이 필요합니다.

## 라이선스

[PolyForm Noncommercial License 1.0.0](LICENSE)

개인 · 학습 · 취미 · 비영리 목적이라면 자유롭게 사용 · 수정 · 재배포할 수 있습니다. **상업적 이용은 허용되지 않습니다.**

SGU 로 만든 결과물(캐릭터 카드 · 페르소나 · 모듈 · 플러그인 · 생성한 이미지 등)은 이 라이선스의 제약 대상이 아닙니다
