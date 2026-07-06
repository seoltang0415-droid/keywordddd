# 🏷️ Keyword Cloud Map Analyzer (키워드 클라우드 맵 분석기)

**웹 페이지 URL을 입력하면 해당 페이지와 관련된 핵심 검색 키워드를 분석하여 아름답고 인터랙티브한 워드 클라우드 맵과 상세 마케팅 인사이트로 시각화해 주는 풀스택 웹 애플리케이션입니다.**

이 애플리케이션은 **React (Vite)** 와 **Express** 서버, 그리고 **Google Gemini AI (Gemini 3.5)** 를 활용하여 최신 웹 페이지의 콘텐츠를 정밀 분석하고 검색 키워드 가치를 한눈에 모니터링할 수 있도록 설계되었습니다.

---

## ✨ 핵심 기능 (Key Features)

- **🔗 스마트 URL 본문 크롤링 & 분석**: 웹 페이지의 HTML 본문을 정밀 크롤링하여 핵심 맥락을 신속하게 파악합니다.
- **☁️ 인터랙티브 워드 클라우드 (Word Cloud)**:
  - 단어 빈도수와 중요도(Weight)를 반영하여 동적으로 정밀 배치되는 고품질 워드 클라우드를 렌더링합니다.
  - 마우스 오버(Hover) 시 세부 정보 제공 및 개별 키워드 필터링/선택 기능이 제공됩니다.
  - 단어 간 겹침 방지(Collision Avoidance) 알고리즘이 적용되어 가독성이 뛰어납니다.
- **📊 상세 마케팅/SEO 분석 리포트**:
  - **검색 핵심 의도(Intent)** 분류 및 핵심 타겟층 제안
  - **카테고리별 키워드 매핑** 및 가중치 시각화
  - 페이지 내 핵심 요약과 주요 요점 정리 제공
- **🕒 분석 히스토리**: 최근 분석한 URL과 키워드 요약을 사이드바에서 간편하게 다시 탐색할 수 있습니다.

---

## 🛠️ 기술 스택 (Tech Stack)

### Frontend (Client-Side)
- **Framework**: React 19, TypeScript
- **Bundler / Dev Server**: Vite 6
- **Styling**: Tailwind CSS v4 (초고속, 무설정 모던 CSS 프레임워크)
- **Animations**: `motion` (`motion/react`를 활용한 자연스럽고 부드러운 전환 효과)
- **Icons**: Lucide React

### Backend (Server-Side)
- **Runtime**: Node.js
- **Server Framework**: Express (Vite Middleware 모드로 개발과 운영 환경 완벽 분리 지원)
- **AI Integration**: `@google/genai` (Google 공식 최신 SDK 활용, Gemini 3.5 모델 서빙)
- **Build / Packaging**: `esbuild`를 통한 최적화된 백엔드 번들링 (`dist/server.cjs` 단일 패키지 구성)

---

## 🚀 시작하기 (Getting Started)

로컬 개발 환경에서 애플리케이션을 구동하는 방법은 다음과 같습니다.

### 1. 필수 요구사항
- Node.js 18 버전 이상 설치 필요

### 2. 저장소 복제 및 패키지 설치
GitHub에 업로드된 프로젝트를 복제한 후, 필요한 패키지를 설치합니다.

```bash
# 저장소 복제
git clone <your-repository-url>
cd <repository-folder>

# 의존성 패키지 설치
npm install
```

### 3. 환경 변수 설정
루트 디렉토리에 있는 `.env.example` 파일을 복사하여 `.env` 파일을 생성하고 필요한 API Key를 입력합니다.

```bash
cp .env.example .env
```

생성된 `.env` 파일 내부를 열어 Google AI Studio에서 발급받은 **Gemini API Key**를 입력합니다.

```env
# .env 파일 예시
GEMINI_API_KEY="AIzaSy..."
APP_URL="http://localhost:3000"
```

---

## 💻 실행 및 빌드 명령어 (Scripts)

`package.json`에 구성된 핵심 스크립트를 사용하여 개발 모드 구동 또는 프로덕션 빌드를 진행합니다.

| 명령어 | 설명 |
| :--- | :--- |
| `npm run dev` | **로컬 개발 서버 실행** (Vite + Express 통합 실시간 핫 리로딩 제공) |
| `npm run build` | **프로덕션 빌드** (클라이언트 정적 빌드 및 백엔드 `esbuild` 컴파일을 수행하여 `dist/` 폴더에 출력) |
| `npm run start` | **프로덕션 서버 구동** (빌드 완료된 파일로 포트 3000번에서 서비스 가동) |
| `npm run lint` | TypeScript 타입 오류 및 문법 검사 실행 |

### 로컬 개발 모드 구동하기
```bash
npm run dev
```
개발 서버가 시작되면 브라우저에서 `http://localhost:3000`으로 접속하여 즉시 사용할 수 있습니다.

### 프로덕션 빌드 및 가동
```bash
# 1. 빌드 수행
npm run build

# 2. 프로덕션 서버 시작
npm run start
```

---

## 📦 AI Studio 가이드 (Google AI Studio 사용자를 위한 팁)

이 앱은 **Google AI Studio Build** 생태계와 100% 호환되도록 구성되어 있습니다.

1. **GitHub 연동**: AI Studio의 우측 상단 **설정(Settings) 메뉴**에서 **Export to GitHub** 버튼을 눌러 본 코드를 원클릭으로 개인 GitHub 레포지토리에 연결하거나 ZIP 파일로 다운로드할 수 있습니다.
2. **배포**: AI Studio UI 내에서 **Deploy** 버튼을 이용해 Cloud Run 인프라에 즉시 서버리스 패키지로 안정적인 글로벌 배포가 가능합니다.
3. **Secrets 관리**: `GEMINI_API_KEY`와 같은 민감 정보는 소스 코드에 하드코딩하지 말고, AI Studio 내부의 **Secrets** 관리 패널에 등록하여 안전하게 주입해 주십시오.

---

## 📝 라이선스

This project is licensed under the MIT License.
