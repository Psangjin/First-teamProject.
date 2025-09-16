# FundFlow (First-teamProject) - 펀드·자금 흐름 대시보드

**FundFlow**는 개인/팀의 **펀드·예산·현금흐름을 한 눈에 파악**할 수 있도록 만든 1차 팀 프로젝트의 프런트엔드 웹앱입니다.  
거래 입력, 카테고리/계정 관리, 예산 대비 지출 현황, 간단한 펀드(모의) 포트폴리오 뷰, 시각화 대시보드를 제공합니다.

> Repo: https://github.com/Psangjin/First-teamProject  


---

## 목차
- [🚀 주요 기능](#-주요-기능)
- [🙋 나의 역할](#-나의-역할)
- [🛠 기술 스택](#-기술-스택)
- [📁 프로젝트 구조](#-프로젝트-구조)
- [🔗 라우팅 구조](#-라우팅-구조)
- [⚙️ 실행 방법](#️-실행-방법)
- [🧪 테스트(선택)](#-테스트선택)
- [🧭 발표 스크립트 요약](#-발표-스크립트-요약)
- [📝 회고 & 보완 계획](#-회고--보완-계획)
- [📄 라이선스](#-라이선스)

---

## 🚀 주요 기능

- **대시보드**
  - 월별 총수입/지출, 순현금흐름, 예산 대비 사용률, 최근 거래 목록
  - 카테고리별 파이 차트, 월간 추이 라인 차트(Chart.js)
- **거래 관리**
  - 거래 등록/수정/삭제 (수입/지출, 카테고리, 결제수단, 메모)
  - CSV 임포트(선택) 및 검색/필터
- **카테고리/계정 관리**
  - 카테고리 CRUD (식비/교통/주거/통신/엔터테인먼트 등)
  - 계정(현금/카드/은행 등) 관리
- **예산 관리**
  - 카테고리별 월 예산 설정, 초과 시 경고 배지
- **펀드 뷰(모의)**
  - 관심 펀드 등록/삭제, 간단한 수익률 계산, 가중 포트폴리오 뷰
- **사용성**
  - 반응형 레이아웃, 다크모드(선택), 접근성 고려(키보드 포커스)

> ⚠️ 백엔드가 아직 없거나 일부 화면만 있는 경우 **Mock(JSON)/localStorage**로 동작합니다. 실제 API 연동 시 `services/api.js`만 교체하세요.

---

## 🙋 나의 역할

- **기획 & 발표**: 문제정의 → 목표 → 기능 스코프 → 데모 플로우 구성, 발표 진행  
- **프런트엔드 개발**: 라우팅/레이아웃, 거래 폼·리스트, 예산 카드, 차트 위젯 구현  
- **상태관리/품질**: Context+Reducer, 폼 검증, UI 토큰(색/간격/타이포) 정리



---

## 🛠 기술 스택

- **React 18 (Create React App)**
- **React Router v6**
- **Context API + Reducer**
- **Chart.js** (시각화)
- **Axios** (API 래퍼)
- **CSS Modules / Styled Components**


---

## 📁 프로젝트 구조

~~~text
First-teamProject/
├── public/
│   ├── index.html
│   └── assets/
├── src/
│   ├── api/
│   │   └── api.js                 # Axios 인스턴스/Mock 스위치
│   ├── components/
│   │   ├── charts/
│   │   │   ├── CategoryPie.jsx
│   │   │   └── MonthlyFlowLine.jsx
│   │   ├── forms/
│   │   │   └── TransactionForm.jsx
│   │   ├── layout/
│   │   │   ├── Header.jsx
│   │   │   └── Sidebar.jsx
│   │   └── commons/               # Button/Input/Card 등
│   ├── pages/
│   │   ├── Dashboard.jsx
│   │   ├── Transactions.jsx
│   │   ├── Categories.jsx
│   │   ├── Accounts.jsx
│   │   ├── Budget.jsx
│   │   ├── Funds.jsx
│   │   ├── Login.jsx
│   │   └── NotFound.jsx
│   ├── store/
│   │   ├── AppContext.jsx
│   │   └── appReducer.js
│   ├── utils/
│   │   ├── format.js              # 통화/날짜 포맷터
│   │   └── validator.js
│   ├── App.jsx
│   ├── index.js
│   └── styles/
│       ├── variables.css
│       └── global.css
├── .gitignore
├── package.json
└── README.md
~~~

---

## 🔗 라우팅 구조

~~~text
/                      -> Dashboard (요약 차트/지표)
/login                 -> 로그인
/transactions          -> 거래 리스트 + 등록/수정
/categories            -> 카테고리 관리
/accounts              -> 계정(카드/현금/은행) 관리
/budget                -> 예산 설정
/funds                 -> 관심 펀드(모의) 포트폴리오
/*                     -> 404
~~~

---

## ⚙️ 실행 방법

~~~bash
# 1) 의존성 설치
npm install

# 2) 개발 서버
npm start         # http://localhost:3000

# 3) 프로덕션 빌드
npm run build     # build/ 폴더 생성

# 4) (선택) 정적 호스팅 미리보기
npm install -g serve
serve -s build    # http://localhost:3000
~~~

### 환경변수(선택)

루트에 `.env` 생성:

~~~env
REACT_APP_API_BASE=https://api.example.com
REACT_APP_ENABLE_MOCK=true
~~~

---

## 🧪 테스트(선택)

~~~bash
npm test
~~~

- 컴포넌트 스냅샷/폼 검증 로직 위주 간단 테스트  
- React Testing Library/Jest 기반

---

## 🧭 발표 스크립트 요약

1. **문제정의**: 지출·예산·투자 현황을 한 화면에서 보기 어렵다 → 입력은 간단, 시각화는 명확해야 한다.  
2. **목표**: “한 번의 입력 → 즉시 대시보드 반영 → 월간/카테고리/계정 기준 비교”.  
3. **핵심 기능**: 거래 CRUD, 예산 경고, 카테고리/계정 관리, 펀드(모의), 차트 시각화.  
4. **데모 흐름**: 로그인 → 거래 등록 → 예산 초과 배지 확인 → 필터/검색 → 펀드 관심 등록/삭제 → 대시보드 지표 변화.  
5. **차별점**: 최소 입력·자동완성, 즉시 반응 대시보드, localStorage 영속으로 재방문 시 상태 유지.  
6. **마무리**: 이후 백엔드 API+JWT 연동, 자동 분류/추천, E2E 테스트 계획.

---

## 📝 회고 & 보완 계획

- **잘한 점**: 컴포넌트 분리로 재사용성↑, Context/Reducer로 예측 가능성↑  
- **아쉬운 점**: 자동 분류/추천 미흡, 접근성 세부 점검 필요  
- **보완 계획**:  
  1) API 연동 + JWT 인증,  
  2) 거래 자동 분류(간단 규칙/키워드),  
  3) 예산 추천(최근 3개월 평균),  
  4) Cypress E2E 도입

---

## 📄 라이선스

이 프로젝트는 **MIT License**를 따릅니다.
