<div align="center">

# NOLSEOUL (놀서울)

**서울의 문화행사·문화공간·야경을 한곳에서**

[사이트 보기 → nolseoul.vercel.app](https://nolseoul.vercel.app)

</div>

## 소개

놀서울은 서울시 공공데이터로 만든 문화 탐색 사이트입니다. 이번 주 문화행사, 문화공간, 야경명소를 찾아보고 지도에서 둘러볼 수 있습니다.

2026년 11월에 디자인을 새로 정리했습니다(Redesign v3). 디자인 토큰, 공용 카드, 상태 색 규칙을 만들고 모든 화면에 적용했습니다. 그 과정에서 데이터 처리(행사 ID, 무료 판정, 데이터 범위)도 함께 바로잡았습니다.

## 화면

| 화면 | 주소 | 내용 |
|---|---|---|
| 홈 | `/` | 이번 주 배너, 카테고리, 이번 주 행사, 문화공간 지도, 에디터 추천, 오늘 밤 야경 |
| 문화행사 | `/events` | 분류·지역·요금 필터, 페이지 나눔, 요금 배지 |
| 행사 상세 | `/event/:id` | 포스터, 일정·요금·장소, 위치 지도, 관련 행사 |
| 문화공간 상세 | `/space/:id` | 공간 정보·소개·교통, 위치 지도, 이 공간에서 열리는 행사, 가까운 공간 |
| 지도탐색 | `/map` | 행사·공간·야경 핀(확대 수준에 따라 묶어서 표시), 실시간 현황 띠(Live Bar) |
| 야경명소 | `/night` | 일몰 시각 기준 "지금 켜진 곳 / 갈 수 있는 곳" |
| 마이페이지 | `/mypage` | 찜 모아보기(종류별 탭, 마감 임박순). 브라우저에 저장됩니다. |
| 검색 | 모든 화면 | 행사·공간·야경 통합 검색, 최근 검색어 |
| AI 코스추천 | 모든 화면 | 조건을 적으면 행사 → 문화공간 → 야경 3곳 코스를 짜 줍니다. |

## 데이터 처리

- **실제 데이터만 표시:** API에 없는 정보(후기, 평점, 좋아요 수 등)는 만들어 넣지 않습니다.
- **데이터 범위와 캐시:** 서버 함수(`api/seoulapi.ts`)가 서울시 API 세 개를 모두 받아 Vercel CDN에 24시간 캐시합니다. 행사는 오늘 진행 중이거나 3개월 안에 시작하는 것만 보여 줍니다. API 키는 서버에만 있습니다.
- **고정 ID:** 행사는 cultcode, 문화공간은 `s<번호>`, 야경명소는 `n<번호>`를 씁니다. 그래서 데이터 순서가 바뀌어도 링크와 찜이 어긋나지 않습니다. 예전 방식으로 저장된 찜은 처음 접속할 때 한 번 옮겨지고, 원본은 백업으로 남습니다.
- **요금:** 무료·유료·일부 무료·가격 상이를 한 규칙(`utils/fee.ts`)으로 판정합니다.
- **야경 사진:** 한국관광공사 사진을 미리 짝지어 `data/night-photos.json`에 고정해 둡니다. 앱이 관광공사 API를 직접 부르지는 않습니다.
- **AI 코스추천:**
  - 브라우저가 지금 불러온 데이터에서 후보를 골라 서버 함수(`api/course.ts`)로 보냅니다. 서버는 Claude에게 그 목록 안에서만 코스를 고르게 합니다.
  - 키가 없거나 AI가 응답하지 못하면 규칙으로 만든 코스를 보여 주고, 화면에 "기본 규칙 코스"라고 표시합니다.

## 기술 스택

| 구분 | 기술 |
|---|---|
| Frontend | React 19, TypeScript, Vite 6 |
| 라우팅 | React Router DOM 7 (HashRouter) |
| 데이터 | TanStack Query 5 |
| 스타일 | v3 디자인 토큰(CSS 변수, `index.css`) + 화면별 CSS, Tailwind(CDN) |
| 지도 | Kakao Maps JavaScript SDK (+ 마커 클러스터러) |
| 서버 | Vercel Serverless Functions (서울시 API 프록시, AI 코스추천) |
| AI | Anthropic SDK (`claude-haiku-5-5`) |
| 테스트 | Playwright (가짜 데이터와 고정 시각으로 실행, 유료 API는 부르지 않음) |

## 로컬 실행

**사전 요구사항:** Node.js 18 이상

```bash
npm install

# .env.local
SEOUL_API_KEY=서울시_열린데이터_키            # 서버 전용
VITE_KAKAO_MAP_API_KEY=카카오맵_JavaScript_키 # 브라우저에 들어가는 공개 키
ANTHROPIC_API_KEY=선택_AI_코스추천용           # 서버 전용, 없으면 기본 규칙 코스

npm run dev        # http://localhost:3000
```

- 카카오맵은 [Kakao Developers](https://developers.kakao.com)에 사이트 도메인(`http://localhost:3000` 등)을 등록해야 뜹니다.
- 서버 전용 키에는 `VITE_`를 붙이지 마세요. `VITE_`가 붙은 값은 브라우저 번들에 그대로 들어갑니다.

### 검사

```bash
npm run typecheck   # TypeScript 검사
npm run test:e2e    # Playwright 테스트 (최초 1회: npx playwright install chromium)
npm run build
```

테스트는 Chromium 데스크톱에서 실행합니다. 지도 타일과 모바일 화면 모양은 자동 검사 범위에 들어 있지 않습니다.

## 프로젝트 구조

```
├── api/                 # Vercel 서버 함수
│   ├── seoulapi.ts      # 서울시 API 프록시 (로직은 _lib/seoulApi.ts, 개발 서버와 공유)
│   ├── course.ts        # AI 코스추천
│   └── _lib/
├── pages/               # 화면 (Home, EventList, EventDetail, SpaceDetail, MapDiscovery, NightPage, MyPage)
├── components/
│   ├── v3/              # 공용 카드·배지 (EventCard, SpaceCard, FeeBadge)
│   ├── home/ events/ detail/ space/ map/ night/ mypage/ search/ course/ live/
│   └── SearchOverlay.tsx
├── hooks/               # 데이터 훅, 찜, 찜 이전, 카카오 SDK 로더
├── utils/               # 날짜·요금·ID·일몰 계산 등 순수 함수
├── data/                # 사람이 고른 데이터 (배너, 에디터 추천, 야경 사진, 야경 운영 규칙)
├── styles/v3.css        # 공용 v3 스타일
├── index.css            # v3 디자인 토큰
├── e2e/                 # Playwright 테스트와 가짜 데이터
└── design-ref/          # Redesign v3 시안 (참고용)
```

## 문서

- [DESIGN.md](DESIGN.md): 디자인 토큰, 컴포넌트, 화면별 결정, 버그·개선 목록
- [docs/portfolio-notes.md](docs/portfolio-notes.md): 주요 결정 정리 (문제 → 근거 → 선택지 → 결정 → 결과)
- [docs/deploy-checklist.md](docs/deploy-checklist.md): 배포 환경변수, 카카오 도메인, API 호출량과 캐시, 배포 후 확인

## 배포

GitHub `main`에 합치면 Vercel이 자동으로 배포합니다. 환경변수와 배포 후 확인할 것은 [배포 체크리스트](docs/deploy-checklist.md)에 정리했습니다.

## 데이터 출처

| 출처 | 용도 |
|---|---|
| [서울 열린데이터광장](https://data.seoul.go.kr) | 문화행사, 문화공간, 야경명소 |
| [카카오맵](https://developers.kakao.com) | 지도 |
| [한국관광공사 관광사진 갤러리 (공공데이터포털)](https://www.data.go.kr) | 야경명소 사진 (미리 짝지어 고정) |

## 라이선스

MIT
