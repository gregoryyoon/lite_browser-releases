# 🌐 Lite Browser

<p align="center">
  <img src="docs/logo.png" width="108" height="108" alt="Lite Browser Logo" />
</p>

<p align="center">
  <b>가벼움의 한계를 넘고, AI 에이전트와 엔터프라이즈 보안을 품다.</b><br/>
  <sub>Chromium Embedded Framework (CEF 154) · 순수 Win32 C11 C API 기반 차세대 초경량·초고속 하이브리드 데스크톱 웹 브라우저</sub>
</p>

<p align="center">
  <a href="https://github.com/gregoryyoon/lite_browser-releases/releases/latest"><img src="https://img.shields.io/badge/Release-v0.2.23-brightgreen.svg?logo=github&logoColor=white" alt="Latest Release v0.2.23" /></a>
  <a href="https://github.com/gregoryyoon/lite_browser-releases/releases/latest"><img src="https://img.shields.io/badge/Platform-Windows%2064--bit-0078D4.svg?logo=windows&logoColor=white" alt="Platform Windows 64-bit" /></a>
  <a href="https://github.com/gregoryyoon/lite_browser-releases/releases/latest"><img src="https://img.shields.io/badge/Engine-CEF%20154%20(Chromium%20154)-FF6F00.svg?logo=googlechrome&logoColor=white" alt="CEF 154 / Chromium 154" /></a>
  <a href="https://github.com/gregoryyoon/lite_browser-releases/releases/latest"><img src="https://img.shields.io/badge/AI-Native%20Agent%20%26%2015%20Quick%20Chips-7C3AED.svg?logo=sparkles&logoColor=white" alt="AI Native Agent & 15 Quick Chips" /></a>
  <a href="https://github.com/gregoryyoon/lite_browser-releases/releases/latest"><img src="https://img.shields.io/badge/UI-Bento%20Grid%20%2F%20Lucide%20SVG-F7DF1E.svg?logo=javascript&logoColor=black" alt="Bento Grid & Lucide SVG" /></a>
  <a href="https://github.com/gregoryyoon/lite_browser-releases/releases/latest"><img src="https://img.shields.io/badge/Optimization-ThinLTO%20%2F%20LTCG-orange.svg" alt="ThinLTO & LTCG Whole Program Optimization" /></a>
  <a href="https://github.com/gregoryyoon/lite_browser-releases/releases/latest"><img src="https://img.shields.io/badge/Security-Authenticode%20SHA--256-success.svg" alt="Authenticode SHA-256 Code Signed" /></a>
  <a href="https://github.com/gregoryyoon/lite_browser-releases/releases/latest"><img src="https://img.shields.io/badge/Updater-Zero--UAC%20Per--User-blueviolet.svg" alt="Zero-UAC Silent Updater" /></a>
</p>

---

## 📌 왜 Lite Browser인가요? (Why Lite Browser?)

오늘날의 웹 브라우저는 수많은 부가 레이어와 백그라운드 프로세스로 점점 더 무거워지고 있습니다. **Lite Browser**는 무거운 C++ 프레임워크 오버헤드를 과감히 덜어내고, **순수 C11**으로 최신 **Chromium 154(CEF)** 엔진과 **Windows Win32 Native API**를 직결해 **속도·메모리·생산성·보안**을 모두 잡은 차세대 데스크톱 브라우저입니다.

| 4대 핵심 가치 | Lite Browser만의 차별화 포인트 |
| :--- | :--- |
| **⚡ 극한의 네이티브 속도** | Zero C++ 오버헤드, Pure C11 + Win32 직결, 링크 타임 전체 최적화, RAM 30~50% 절감 모드 |
| **🤖 실행하는 AI 에이전트** | 구독 계정 원클릭 연동, **원클릭 AI 추천 칩 15종**, 자율 웹 자동화, 오프라인 PDF·다운로드 분석, 9:16 쇼츠 제작 |
| **🍱 프로급 멀티태스킹 & UX** | 내장 **듀얼 화면 분할(Split-View)**, **시각적 탭 그룹**, 실시간 탭 분리/재결합, Bento Grid UI, 내장 PDF·마크다운 위지웍 에디터 |
| **🛡️ Personal & Enterprise 분리 보안** | 평소엔 가벼운 개인용 브라우저, 필요 시 탭별 2모드 격리 · **GenAI DLP** · **Windows GPO(ADMX)** 엔터프라이즈 전환 |

---

## 🚀 다운로드 및 설치 (Download & Install)

### 공식 설치 파일 다운로드
- **[최신 버전 다운로드 (LiteBrowserInstaller.exe)](https://github.com/gregoryyoon/lite_browser-releases/releases/latest)**
- **지원 환경**: Windows 10 / Windows 11 (64-bit)
- **Zero-UAC 사용자별 설치**: 관리자 권한(UAC) 승인 팝업 없이 `%LOCALAPPDATA%\Programs\LiteBrowser` 경로에 깔끔하게 설치되며, 설치 이후 백그라운드에서 무음 자동 업데이트됩니다.
- **무결성 및 전자 서명**: Authenticode SHA-256 디지털 서명 및 DigiCert RFC 3161 공인 타임스탬프가 적용되어 있습니다.

---

## ✨ 핵심 기술 및 주요 기능 (Key Technologies & Highlights)

### ⚡ 1. 압도적인 성능과 극상의 메모리 효율
- **초경량 네이티브 엔진**: 무거운 C++ 추상화 계층 없이 순수 C11과 Windows Win32 API로 Chromium 154 엔진을 직접 구동해 번개 같은 시동 속도와 즉각적인 반응성을 제공합니다.
- **맞춤형 런타임 성능 프로파일 (`lite://settings`)**:
  - **실행 속도 우선 (Speed Priority)**: GPU 하드웨어 가속과 Direct3D 래스터화로 고해상도 미디어·복합 웹앱을 최상급 프레임으로 렌더링합니다.
  - **메모리 절감 우선 (Memory Saver Priority)**: 렌더러 프로세스 통합과 V8 힙 최적화로 저사양 PC·노트북에서도 RAM 점유율을 **30~50% 대폭 절감**합니다.

### 🍱 2. 감각적인 벤토 그리드(Bento Grid) UI & Zero White-Flash 테마
- **일관된 모던 대시보드 경험**: 설정(`lite://settings`), 북마크(`lite://favorites`), 다운로드(`lite://downloads`), AI 사이드패널까지 모든 내부 화면을 시인성과 정보 밀도가 뛰어난 **Bento Grid** 카드로 통일했습니다.
- **화이트 플래시(White Flash) 제로 다크 모드**: Windows 네이티브 배경 브러시와 DWM 다크 타이틀바를 완벽 동기화해 새 탭 열기·창 전환 순간에도 눈부심 없는 다크 모드를 완성했습니다.
- **실시간 한/영 다국어 지원**: OS 언어 자동 감지 · 한국어 · English를 지원하며, 언어 변경 시 브라우저 재시작 없이 모든 창·탭·사이드패널·마크다운 에디터·메뉴가 즉시 전환됩니다.

### ◫ 3. 프로페셔널 멀티태스킹: 듀얼 화면 분할 · 시각적 탭 그룹 · 자유로운 탭 도킹
- **원클릭 내장 듀얼 화면 분할 (Dual Split-View)**: 확장 프로그램 없이 단일 탭 안에서 좌/우 2개의 웹페이지를 동시에 비교·작업합니다 (0.2 ~ 0.8 비율 자유 조절, 현재 페이지 자동 복제 로드).
- **시각적 탭 그룹 (Visual Tab Groups) & AI 자동 정리**: 다수의 탭을 주제별 컬러 그룹으로 묶어 한눈에 파악하고, AI 명령 한 번으로 수십 개의 열린 탭을 자동 분류·재배치할 수 있습니다.
- **매끄러운 스마트 탭 매니지먼트**:
  - 탭이 늘어나도 균등 축소되는 모던 탭바와 현재 탭 바로 옆에 열리는 스마트 상대 위치 삽입.
  - 탭을 창 밖으로 드래그하면 즉시 독립 창으로 분리되고, 다른 창으로 드롭하면 자연스럽게 재결합됩니다.
  - `Ctrl + 휠` 확대/축소 시 주소창에 실시간 배율 배지를 표시해 직관적인 화면 제어를 제공합니다.

### 🤖 4. 상시 도킹 AI 에이전트 사이드패널 & 원클릭 추천 칩 15종

탭을 전환하거나 새 창을 열어도 대화가 끊기지 않는 **독립 네이티브 도킹 AI 사이드패널**은 단순한 챗봇을 넘어, **브라우저를 직접 보고·이해하고·행동하는 차세대 AI 에이전트**입니다.

#### 🔌 유료 구독 원클릭 연동 & 멀티 프로바이더 자유 선택
- **종량제 API Key 없이 기존 구독 계정 그대로**: **ChatGPT Plus/Pro (`gpt-5.6-terra` / `luna`)** 및 **Claude Pro (`claude-opus-4-7` / `sonnet-4-6`)** 구독 계정을 원클릭으로 연동해 바로 활용할 수 있습니다.
- **클라우드부터 완전 로컬까지**: **Google Gemini (`gemini-4-hydrogen` / `neon`)**, API Key 모드, 그리고 사내·오프라인 보안을 위한 **로컬 Ollama (`num_ctx` 16K / 32K / 64K 지원)** 까지 모든 AI 환경을 아우릅니다.

#### 🎯 클릭 한 번으로 시작하는 AI 추천 칩 15종 (Quick Prompt Chips)
복잡한 프롬프트를 매번 입력할 필요 없이, 사이드패널 첫 화면의 **기본 추천 칩 9종**과 **더보기 확장 자동화 칩 6종**으로 일상 리서치부터 콘텐츠 제작·업무 자동화까지 즉시 실행할 수 있습니다.

**기본 추천 칩 (9종 — 정보 분석 · 생산성 · 콘텐츠 제작)**

| 추천 칩 | 핵심 기능 및 활용 가치 |
| :--- | :--- |
| **📄 현재 페이지 요약** | 긴 뉴스·기술 문서·블로그부터 **YouTube 영상**까지 5단계 스마트 추출 엔진으로 핵심만 즉시 요약 |
| **🌐 한국어로 번역** | 해외 웹페이지의 원본 레이아웃을 깨뜨리지 않고 자연스러운 한국어로 **인플레이스 번역** 및 원문/번역문 실시간 토글 |
| **📷 화면 캡처 후 분석** | 현재 브라우저 화면을 즉시 시각 캡처해 차트·도표·디자인·오류 화면을 멀티모달 Vision AI로 정밀 해석 |
| **⚖️ 열린 탭 비교** | 여러 탭에 열어 둔 제품 스펙·문서·리서치 자료를 한 번에 교차 비교하고 표로 정리 |
| **🗂️ 탭 자동 그룹핑** | 어지럽게 열린 탭들의 문맥을 AI가 분석해 **주제별 컬러 탭 그룹**으로 자동 분류·순서 정렬 |
| **📑 PDF 문서 분석** | 내장 **오프라인 PDF 엔진**으로 목차·전체 구조·핵심 요약을 페이지 번호 인용과 함께 정리 (**페이지 클릭 시 즉시 점프**, 스캔 문서 시각 분석 지원) |
| **📥 다운로드 분석/정리** | 다운로드 폴더의 PDF·Office(`.docx`/`.xlsx`/`.pptx`)·압축파일·이미지를 오프라인 분석하고, **승인 카드 + Windows 휴지통 보호**로 안전하게 폴더 정리 및 Markdown 리포트 저장 |
| **🎬 쇼츠 제작** | 인기 상품 선정 → 실구매자 리뷰 100건 분석 → 15초 대본·자막 작성 → **질문 카드 연출 확인** → AI 이미지 4장·음성·**9:16 로컬 영상 합성** → YouTube Studio 비공개 업로드까지 원스톱 자동화 |
| **💬 댓글 분석** | 뉴스·커뮤니티·YouTube·쇼핑 페이지의 수많은 댓글에서 핵심 여론, 장단점, 반응 트렌드를 한눈에 분석 |

**더보기 확장 칩 (6종 — 자율 웹 탐색 · 생활/업무 액션 자동화)**

| 추천 칩 | 핵심 기능 및 활용 가치 |
| :--- | :--- |
| **🔑 자동 로그인** | 페이지 로그인 폼을 자동 탐지해 **Windows DPAPI 보안 볼트**와 사용자 승인 카드를 거쳐 비밀번호 노출 없이 안전 대리 로그인 |
| **✍️ 쇼핑 리뷰 작성** | 구매한 상품 항목을 파악해 맞춤형 리뷰 초안을 작성하고 등록 과정을 스마트하게 보조 |
| **🛒 장바구니 담기** | 상품 페이지의 옵션·수량 구조를 이해해 장바구니 담기 흐름을 자율 수행 |
| **📋 미해결 이슈 조회** | 업무·개발 이슈 트래커에서 본인에게 할당된 미해결 이슈를 빠르게 조회하고 우선순위 정리 |
| **📍 장소 검색** | 등급·편의시설 등 복합 조건에 맞는 호텔·장소를 탐색하고 핵심 조건을 비교 추천 |
| **📅 일정 예약** | 날짜·시간·인원 조건에 맞춘 웹 예약 플로우를 단계별 안전 검증과 함께 자동 진행 |

#### 🧠 AI 에이전트 핵심 기술
- **자율 웹 자동화 & 사람 중심 안전 제어**: 계층형 시맨틱 페이지 분석, 구조화된 **의사결정 질문 카드**, 민감 작업 전 **승인 카드 게이트**, 한눈에 보는 **1행 컴팩트 도구카드 타임라인**, **CAPTCHA 탐지 시 자동 일시정지 및 해결 후 자동 재개**를 지원합니다.
- **온디맨드 통합 메모리 & Windows DPAPI v2 보안 볼트**: 한국어 2-gram 검색 기반 통합 메모리로 대화 맥락을 필요할 때 정확히 기억·활용하며, 다중 계정 자격 증명과 API 키를 Windows OS 수준(`CryptProtectData`)으로 격리 암호화합니다.
- **TOAST UI 마크다운 뷰어 & 원클릭 에디터 내보내기**: 코드 하이라이팅·수식·표·Mermaid 다이어그램이 렌더링된 AI 답변을 클릭 한 번으로 내장 전체화면 위지웍 에디터 새 탭으로 넘겨 바로 편집·저장할 수 있습니다.

### 🔍 5. 지능형 옴니박스 & 차세대 스마트 북마크 (`lite://favorites`)
- **통합 스마트 검색 카드**: 주소창 입력 시 북마크, 웹 검색, 방문 기록을 한 화면에서 통합 탐색하며 `#태그` 필터링을 지원합니다.
- **방문 빈도 × 최신성 2단계 지능형 랭킹**: 최근 30일간 방문 빈도와 최신성을 가중 계산해 자주 찾는 페이지를 최상단에 자동 배치합니다.
- **AI 자동 요약 & 하이라이트 인용구 앵커**: 북마크 저장 시 본문 **200자 자동 요약**과 핵심 키워드 태그 5개를 생성하며, 드래그한 문장을 위치 앵커와 함께 저장해 원문 맥락으로 즉시 복귀할 수 있습니다.

### 📥 6. 조용한 다운로드 관리자 대시보드 (`lite://downloads`)
- **시야를 가리지 않는 백그라운드 다운로드**: 번거로운 팝업 버블 없이 백그라운드에서 신속히 수신하고 상단 툴바의 **실시간 원형 프로그레스 링(0~100%)** 으로 진행 상태를 안내합니다.
- **중복 방지 & 유니코드 파일 관리**: 동일 파일명 자동 순번 부여(`filename (1).ext`) 및 한글·공백·특수문자 경로의 안전한 열기를 지원합니다.

### 📄 7. 내장 고속 PDF 뷰어 & 100% 오프라인 마크다운 위지웍 에디터
- **내장 고속 PDF 뷰어**: 별도 뷰어 설치 없이 웹 PDF 및 로컬 `.pdf` 파일을 즉시 열람하고 목차 탐색, 텍스트 검색, 2페이지 보기, 인쇄를 지원합니다 (Windows `.pdf` 기본 연결 프로그램 등록).
- **웹 `.md` 즉시 렌더링 & 로컬 위지웍(WYSIWYG) 편집**: 웹 `.md` 링크를 깔끔한 문서로 자동 렌더링하며, 로컬 `.md` 파일을 열어 실시간 위지웍 편집·원본 서식 보존 저장(`Ctrl + S`)·Mermaid 다이어그램을 100% 오프라인으로 구동합니다.

### 🔄 8. Zero-UAC 무음 자동 업데이트 & Windows 10/11 네이티브 일체감
- **방해 없는 무음 업데이트**: 브라우징 중 백그라운드에서 최신 설치 파일을 수신하고 `WinVerifyTrust` 전자 서명을 검증한 뒤, 툴바 알림 뱃지 클릭 한 번으로 UAC 창 없이 즉시 업데이트합니다.
- **원클릭 기본 브라우저 연동**: 설정 화면에서 Windows 기본 브라우저로 간편하게 등록하고 상태를 실시간으로 확인할 수 있습니다.

### 🛡️ 9. 탭별 2모드 엔터프라이즈 보안 브라우저 & GenAI DLP (Personal / Enterprise 선택)
- **평소엔 가벼운 개인용, 업무엔 강력한 엔터프라이즈**: 기본 실행은 순수 일반 브라우저(개인용)로 가볍게 동작하며, 필요 시 설정(`lite://settings`)에서 엔터프라이즈 보안 모드로 전환해 업무 환경에 맞는 강력한 보안 기능을 활성화할 수 있습니다.
- **탭 단위 2모드 격리 아키텍처**: 일반 탭과 분리된 비영속 보안 탭으로 **내부 직원용(Work Zone Smart DLP: 사내/외부망 자동 감지, 개인 계정 읽기 전용 격리, 개인정보 마스킹, 화면 캡처 방지)** 과 **외부 개발자용(Zero-Footprint VDI Sandbox: 단말 보안 점검, 비인가 클라우드·파일 업로드 차단, 종료 시 Crypto-Wipe 완전 파기)** 을 지원합니다.
- **생성형 AI 기밀 유출 방지 (GenAI DLP Guard)**: 외부 AI 서비스 및 내장 AI 사이드패널 사용 시 API 키, 사내 인프라 정보, 개인정보, 소스코드 유출을 실시간 탐지해 자동 익명화·승인 검토·차단을 수행합니다.
- **Strict Zero-Extension & Windows GPO(ADMX) 중앙 정책 배포**: 비인가 확장 프로그램 로드 경로를 전면 차단하며, AD/Intune 그룹 정책 기반 필드별 잠금, 멀티-NIC CIDR/DNS 정밀 사내망 판별(VPN 지원) 및 Windows Application Event Log 감사 연동을 지원합니다.

---

## ⚠️ 알려진 제한 사항 및 호환성 안내 (Known Limitations & Compatibility)

### 🔒 국내 금융·증권사 보안 프로그램 (Kings Online Security 등) 호환성
- **현상**: 한국투자증권 등 일부 국내 금융 및 증권 포털 접속 시 `Kings Online Security 작동 중 오류가 발생했습니다. (ERROR_PROTECTION_FAILED)` 경고창이 발생하며 로그인/거래 페이지 진입이 제한될 수 있습니다.
- **원인**: 금융권 키보드 보안·프로세스 보호 솔루션(Kings Online Security)이 보호 대상 브라우저 실행 파일명을 메이저 브라우저 화이트리스트(`chrome.exe`, `msedge.exe`, `whale.exe` 등)로 제한하기 때문에 `lite_browser.exe`에서 보안 모듈 연동이 차단됩니다.
- **안내**: Lite Browser는 프로세스 위장이나 비인가 DLL 강제 주입 등 보안 안정성을 해치는 우회 처리를 수행하지 않습니다. 해당 보안 프로그램 구동이 필수적인 금융/증권 거래 시에는 **Microsoft Edge** 또는 **Google Chrome**을 이용해 주시기 바랍니다.

---

## 📄 라이선스 및 고지 사항 (License & Notices)

- 본 소프트웨어는 Chromium 및 CEF (Chromium Embedded Framework) 오픈소스 구성 요소를 포함하고 있습니다.
- **Chromium / CEF**: [BSD 3-Clause License](https://opensource.org/licenses/BSD-3-Clause)
- **Lite Browser**: Copyright (C) 2026 Gregory Yoon. All rights reserved.
