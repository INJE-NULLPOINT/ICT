<p align="center">
  <img src="docs/images/readme-banner.png" alt="동남권 정착 도우미 — 2026 동남권 이노베이션 해커톤 ICT INNOHACK" width="100%">
</p>

<h1 align="center">동남권 정착 도우미 (Settle Guide)</h1>

<p align="center">
  <b>부산·울산·경남에 처음 왔다면, 필요한 건 여기 다 있어요.</b><br>
  외국인 유학생·근로자·결혼이민자와 타지역 이주민의 정착을 돕는 <b>슈퍼앱 컨셉의 반응형 웹 서비스</b>입니다.
</p>

<p align="center">
  <img alt="ICT INNOHACK 2026" src="https://img.shields.io/badge/2026_ICT_INNOHACK-%EB%8F%99%EB%82%A8%EA%B6%8C_%ED%95%B4%EC%BB%A4%ED%86%A4-0b7489?style=flat-square">
  <img alt="Next.js 16" src="https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs">
  <img alt="React 19" src="https://img.shields.io/badge/React-19-61dafb?style=flat-square&logo=react&logoColor=black">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-3178c6?style=flat-square&logo=typescript&logoColor=white">
  <img alt="Tailwind CSS 4" src="https://img.shields.io/badge/Tailwind_CSS-4-06b6d4?style=flat-square&logo=tailwindcss&logoColor=white">
  <img alt="Leaflet" src="https://img.shields.io/badge/Leaflet-OpenStreetMap-199900?style=flat-square&logo=leaflet&logoColor=white">
  <img alt="4개 언어" src="https://img.shields.io/badge/i18n-%ED%95%9C%C2%B7%EC%98%81%C2%B7%EC%A4%91%C2%B7%EB%B2%A0-6b7280?style=flat-square">
</p>

---

## 대회

**2026 동남권 이노베이션 해커톤 ICT INNOHACK** 출품작

## 한눈에 보기

새 지역에 오면 해야 할 일은 많은데 정보는 여기저기 흩어져 있습니다. 외국인등록은 언제까지인지, 출입국사무소는 어디인지, 지하철 요금은 얼마인지, 집 계약은 무엇을 확인해야 하는지 — 언어까지 다르면 더 막막합니다.

동남권 정착 도우미는 **처음 열 때 고른 언어·지역·상황에 맞춰** 행정·생활·일자리·소통·안전 서비스를 '미니앱'처럼 한곳에 모아 보여 줍니다. PC와 모바일에서 모두 쓸 수 있고, **한국어·영어·중국어·베트남어**를 지원합니다.

<p align="center">
  <img src="docs/images/readme-flow.png" alt="정착 흐름: 나의 상황 고르기 → 체크리스트 → 지도·교통 → 묻고 지키기" width="100%">
</p>

> 체크리스트 기한, 전화번호, 제도 내용은 공개 전에 공식 출처로 다시 확인해야 합니다. 자세한 내용은 [운영 전에 확인할 것](#운영-전에-확인할-것)을 보세요.

## 누구를 위한 서비스인가

| 사용자 | 이런 걸 먼저 보여 줍니다 |
| --- | --- |
| 외국인 유학생 | 외국인등록, 학교 근처 집 구하기, 생활 한국어, 교육 프로그램 |
| 외국인 근로자 | 외국인등록, 근로계약서 확인, 임금 체불·산재 대처, 고용24·EPS |
| 결혼·가족 이민자 | 체류 절차, 가족센터, 다국어 상담(1345), 커뮤니티 멘토 |
| 타지역 이주민(내국인) | 전입신고, 확정일자, 교통카드, 지역 교통·쓰레기 분리배출 |

## 화면

<p align="center">
  <img src="docs/images/readme-screens.png" alt="동남권 정착 도우미 화면: 홈, 정착 체크리스트, 생활 지도, 커뮤니티" width="100%">
</p>

<sub>커뮤니티 글은 데모용 예시입니다.</sub>

## 주요 기능

### 1. 슈퍼앱 홈

- 알리페이·위챗·메이퇀 같은 슈퍼앱의 화면 패턴을 웹에 맞게 옮겼습니다.
- 상단에 **지역 선택 · 통합 검색 · 언어** 버튼, 그 아래 큰 바로가기 4개(체크리스트 · 생활 지도 · 일자리·주거 · 긴급·법률).
- **내 서비스** 아이콘 그리드는 편집 모드에서 추가·삭제할 수 있고, 알림 띠·캠페인 배너·추천 피드가 이어집니다.
- **통합 검색**(PC: Ctrl/⌘ K)으로 서비스·할 일·도움말·장소·교육을 4개 언어로 한 번에 찾습니다.
- 홈 화면에 추가하면 앱처럼 열리는 **웹앱(PWA)**, 아이콘을 길게 누르면 바로가기 4개.

### 2. 정착 체크리스트

- 고른 상황에 맞는 행정 절차를 **필수 할 일**과 **편리한 생활을 위한 일**로 나눠 보여 줍니다.
- 항목마다 기한(예: 외국인등록 *입국 후 90일 이내*), 신청 장소, 준비물, 공식 링크를 펼쳐 봅니다.
- 진행 상황은 로그인하면 계정에, 비로그인이면 브라우저에 저장됩니다. 모두 끝내면 축하 효과가 나옵니다.

### 3. 생활 지도 · 교통 · 스탬프 투어

- **생활 지도**: 출입국·관공서·큰 병원·교통 거점을 부울경 경계 지도 위에 표시하고, 건물·주소 검색과 *내 주변순* 정렬, 카카오맵·네이버지도·구글맵 길찾기 연결을 지원합니다.
- **교통**: 부산·울산·경남의 도시철도·경전철·버스를 노선색 카드로 보여 주고, 요금·첫차/막차·노선도를 팝업으로 엽니다.
- **바다 스탬프 투어**: 덜 알려진 부울경 바다 동네 15곳을 걸어서 찾아가면 **GPS 반경 인증**으로 도장을 찍고 그 동네 이야기를 엽니다.

### 4. 일자리·주거

- 고용24·EPS·하이코리아 같은 공식 구인·체류 사이트와 비자별 주의사항.
- 월세·전세·기숙사 등 주거 형태 설명과 **계약 전 꼭 확인할 5가지**(등기부등본, 집주인 본인 계좌, 공인중개사, 관리비, 확정일자).

### 5. 커뮤니티

- 질문 · 정보·팁 · 멘토 찾기/되기 · 모임 분류의 2열 카드 피드와 아래에서 올라오는 상세 시트, 댓글.
- 누구나 사유를 골라 **신고**할 수 있고, 서로 다른 사람의 신고가 5번 쌓이면 자동으로 숨깁니다. 관리자는 신고 메시지함에서 바로 해당 글로 이동해 처리합니다.

### 6. 긴급·법률

- 112 · 119 · 1345(외국인종합안내센터) · 1330 · 1339 · 1366 원터치 전화.
- 임금 체불, 산업재해, 폭행, 보증금, 비자 문제 등 **상황별 도움 받는 곳**과 대처법. 체류 자격과 상관없이 신고·도움을 받을 수 있다는 안내를 먼저 보여 줍니다.

### 그 밖에

생활 가이드(지역별 교통, 쓰레기 분리배출, 생활 한국어, 경상도 사투리), 행사·교육(KIIP·TOPIK, 지역 축제), 나(계정·프로필·진행 현황·설정·이 기기 데이터 지우기). 모든 팝업은 X·배경 클릭·Esc로 닫히고, 자동으로 넘어가는 띠·배너에는 멈춤 버튼이 있으며 '동작 줄이기' 설정을 따릅니다.

## 시스템 구조

<p align="center">
  <img src="docs/images/readme-arch.png" alt="동남권 정착 도우미 시스템 구조" width="100%">
</p>

| 영역 | 사용 기술 |
| --- | --- |
| 프론트엔드 | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, lucide-react · Phosphor Icons, Pretendard |
| 다국어 | `src/lib/i18n.ts` 사전 + `src/data/*.ts` 콘텐츠 (한국어·영어·중국어·베트남어) |
| 지도 | Leaflet / react-leaflet, OpenStreetMap·Esri 타일, 통계청 행정경계 |
| 백엔드 | Next.js API Routes — `auth`(가입·로그인·세션), `progress`(진행 상황), `posts`·`reports`(커뮤니티·신고), `geocode`(주소 검색) |
| 저장소 (MVP) | `data/*.json` 파일 — 이메일·닉네임 AES-256-GCM 암호화, 비밀번호 scrypt 해시, HMAC 블라인드 색인 |
| 외부 | OpenStreetMap Nominatim (서버에서만 호출, 요청 간격 제한) |

| 메뉴 | 경로 |
| --- | --- |
| 홈 · 전체 서비스 · 나 | `/` · `/services` · `/me` |
| 체크리스트 · 생활 지도 · 교통 · 스탬프 투어 | `/checklist` · `/map` · `/transport` · `/stamp` |
| 일자리·주거 · 커뮤니티 · 생활 가이드 · 행사·교육 · 긴급·법률 | `/jobs-housing` · `/community` · `/guide` · `/events` · `/help` |
| 로그인 · 회원가입 · 신고 메시지함 | `/login` · `/signup` · `/admin/reports` |

미니앱 목록은 `src/lib/services.ts` 한 곳에서 관리합니다. 서비스를 추가하면 홈 그리드, 전체 서비스, 메가 메뉴, 통합 검색, 캡슐 메뉴에 함께 반영됩니다. `href`에 `#`을 붙이면 화면 안의 특정 영역으로 바로 이동합니다(예: `/help#wages`, `/map#place=장소id`).

## 실행 방법

Node.js 20 이상이 필요합니다.

```bash
npm install
cp .env.example .env.local   # AUTH_SECRET을 채운다
npm run dev                  # http://localhost:3000
```

배포용 빌드:

```bash
npm run build
npm run start
```

| 환경 변수 | 설명 |
| --- | --- |
| `AUTH_SECRET` | 회원 정보 암호화 키(32자 이상). 운영에서는 필수, 개발 중 비어 있으면 `data/auth-secret.key`를 자동 생성합니다. **바꾸거나 잃어버리면 기존 계정을 읽을 수 없습니다** |
| `ADMIN_ID` · `ADMIN_PASSWORD` | (선택) 관리자 계정. 기본값은 데모용 `NewB` / `NewB`이며, 첫 로그인·가입 요청 때 만들어진 뒤에는 바뀌지 않습니다 |

> 비밀값은 `.env.local`에만 두고 커밋하지 않습니다(`.gitignore`의 `.env*`). 계정·글·진행 상황 데이터가 쌓이는 `data/` 폴더도 저장소에서 제외됩니다.

## 폴더 구조

```
src/
  app/              화면(홈, 체크리스트, 지도, 교통, 스탬프, 일자리·주거, 커뮤니티 …)과 API
    api/auth/       가입·로그인·로그아웃·내 정보
    api/progress/   계정별 체크리스트·내 상황 저장
    api/posts/      커뮤니티 글·댓글
    api/reports/    신고 접수·처리
    api/geocode/    동남권 건물·주소 검색(Nominatim)
  components/       상단바, 하단 탭, 미니앱 메뉴, 통합 검색, 메가 메뉴, 지도, 공통 UI
    home/           홈 화면 블록(브랜드 영역, 알림 띠, 배너, 추천 피드)
  data/             체크리스트·장소·교통·생활정보·지원기관·스탬프 데이터(4개 언어)
  lib/              i18n, 전역 설정, 저장소, 미니앱 목록(services), 검색 색인, 인증·암호화
public/             사진, 앱 아이콘, 일러스트
```

## 운영 전에 확인할 것

- **데이터 출처** (2026-11-27 확인)
  - 출입국 관서 주소·관할·전화: [법무부 출입국·외국인정책본부 기관 안내](https://www.immigration.go.kr/immigration/2058/subview.do). 좌표는 OpenStreetMap Nominatim 검색으로, 시설이 등록된 곳은 `precision: "poi"`, 도로 위치만 잡힌 곳은 `"street"`(점선 테두리)로 표시합니다.
  - 교통 요금·첫차/막차·환승: 부산교통공사, 부산김해경전철, 코레일, 부산·울산·창원시 공식 페이지. 확인 못 한 값은 비워 두어 '공식 사이트에서 확인하세요'가 나옵니다.
  - 사진·노선도: 위키미디어 공용 CC BY / CC BY-SA 파일. 저작자·라이선스는 화면의 출처 표시에 있습니다. 지도: © OpenStreetMap 기여자(ODbL).
- **나머지 데이터**: 체크리스트 기한, 전화번호, 제도 내용(기한·자격)은 공개 전에 공식 출처로 다시 확인하세요.
- **저장소**: 계정·세션·진행 상황·커뮤니티를 `data/*.json` 파일에 저장하는 MVP 방식이라 서버 한 대에서만 쓸 수 있습니다. 서버리스 환경에 배포하려면 DB(PostgreSQL, Supabase 등)로 옮겨야 합니다.
- **인증**: 세션은 HttpOnly·SameSite=Lax 쿠키(운영에서는 Secure)이고 서버에는 토큰 해시만 저장합니다. 로그인 시도 제한은 서버 메모리라 재시작하면 초기화됩니다. 프록시 뒤에 둘 때는 `X-Forwarded-For`를 프록시가 덮어쓰도록 설정하세요.
- **관리자 비밀번호**: 기본 `NewB`는 데모용입니다. **공개 배포 전에 반드시 `ADMIN_PASSWORD`로 바꾸세요.**
- **아직 없는 기능**: 비밀번호 찾기(이메일 발송), 이메일 인증, 회원 탈퇴, 비밀번호 변경, 글쓰기 도배 방지.

## 팀원

[lsj070910](https://github.com/lsj070910) · [gminchan905-web](https://github.com/gminchan905-web) · [haechu132](https://github.com/haechu132) · [jeongmin5663-sys](https://github.com/jeongmin5663-sys)

<sub>원본 저장소: [NullpointNewb/ICT](https://github.com/NullpointNewb/ICT)</sub>
