<p align="center">
  <img src="./docs/assets/portfolio-banner.png" width="100%" alt="FLICK | 영화는 끝나도, 감상은 남도록. 공개 웹 베타의 취향 선택 화면" />
</p>

<p align="center">
  <a href="https://flick-film-journal--beta.expo.app"><img src="https://img.shields.io/badge/Try_FLICK-Web_Beta-E82E50?style=flat-square" alt="웹 베타 사용하기" /></a>
  <img src="https://img.shields.io/badge/Expo-React_Native-28232A?style=flat-square" alt="Expo와 React Native" />
  <img src="https://img.shields.io/badge/TypeScript-Strict-B6203C?style=flat-square" alt="TypeScript strict" />
  <a href="https://github.com/hoya0328/flick/actions/workflows/ci.yml"><img src="https://github.com/hoya0328/flick/actions/workflows/ci.yml/badge.svg" alt="CI 검사 상태" /></a>
</p>

# FLICK

**그날의 감정으로 영화를 발견하고, 나만의 시선으로 기록하는 영화 저널입니다.**

[웹 베타 사용해 보기](https://flick-film-journal--beta.expo.app) · [화면 구성](docs/SCREEN_STRUCTURE.md) · [아키텍처](docs/ARCHITECTURE.md) · [로드맵](docs/ROADMAP.md)

## Project Snapshot

| 항목 | 내용 |
| :--- | :--- |
| **프로젝트 형태** | HOYA 개인 프로젝트 · 반응형 웹 베타 |
| **협업** | 신한대 디자인학과 학생과 협업해 서비스로 발전시켰고, 해당 학생의 졸업작품 기재에도 함께 도움을 준 앱입니다. |
| **담당 범위** | 제품 흐름·기록 모드 기획, Expo 앱·웹 구현, 인증·데이터 설계, 외부 API 연동과 문서화 |
| **핵심 설계** | Light/Core 기록, 사용자 검토형 AI 보조(저장은 사용자가 확정), 비공개 기본값과 데이터 접근 정책, 게스트 세션 만료 시 초안 복구 |
| **검증 과제** | 계정 간 접근 경계·계정 삭제의 최종 통합 검증, 네이티브 배포 준비 |

AI 개발 도구를 구현과 검토에 활용했습니다. 제품 안의 AI 기능은 별도로 동의를 받아 질문과 초안 정리를 보조하며, 기록 확정은 사용자가 결정합니다.

### 게스트 세션이 만료돼도 초안을 잃지 않게 (2026-11-24)

전시용 게스트 체험의 2시간 세션이 만료된 뒤에도 기존 코드가 세션을 그대로 복원해, 빈 영화 목록이나 저장 실패까지 진행할 수 있었습니다. 운영 집계에서 기존 게스트 5개가 모두 만료 상태였고, 기간 연장만으로는 해결되지 않는 문제였습니다. 만료 세션에는 입력 화면 대신 **만료 안내와 복사할 수 있는 초안**을 보여 주고, 자동 삭제나 자동 가입 없이 사용자가 "새 체험 시작"을 눌러야 새로 시작하도록 바꿨습니다. 운영 베타에서 테스트 게스트 1개로 비공개 Light 기록의 저장, 새로고침 후 복원, 체험 종료를 확인했습니다. 만료 시각 경계는 단위·DB 테스트 범위이며, 실제 사용자 관찰은 아직 기록하지 않았습니다. [변경 커밋](https://github.com/hoya0328/flick/commit/b102f4b67f27d4e1b49bd682dd67086bdb9cdef7) · [운영 검증 기록](docs/GUEST_RECOVERY_2026-11-24.md)

<details>
<summary><strong>기능 추가·변경 이력</strong></summary>

홈 화면은 새 Figma 디자인에 맞춰 포스터 스와이프와 가로 스크롤 콘텐츠 중심으로 개편했습니다. [변경 사항과 이전 화면 롤백 안내](docs/HOME_REDESIGN.md)를 참고하세요. 실제 공개 콘텐츠가 없는 카드는 디자인 예시로 구분합니다.

폰트·여백·크기를 402px Figma 프레임 기준으로 재검토하고 로고·아이콘·별점·태그 컨트롤을 SVG/벡터로 전환했습니다. [대조 기준·검증·예외·롤백](docs/UI_FIDELITY.md)을 참고하세요.

전시용 [가입 없는 게스트 체험](https://flick-film-journal--beta.expo.app/exhibition)을 추가했습니다. 일반 회원과 분리된 기기별 세션에서 Light/Core 기록 한 편을 비공개로 저장하고, 선택 동의한 성인만 무료 AI를 이용합니다. 공유 AI 한도는 하루 400회·분당 12회, 게스트당 최대 8회입니다. 초과·확인 만료 시 유료로 넘어가지 않고 직접 작성을 제공합니다. [운영 기간·개인정보·검증·롤백](docs/EXHIBITION_IMPLEMENTATION.md).

12가지 영화 취향 리포트를 연결했습니다. Light 질문 맥락·선택 키워드와 별점을 계산하고, 별도 동의한 Core 원문만 무료 Gemini로 분석합니다. 영화별 중복 제거, 임시/대표/혼합 상태, 원문 변경 캐시와 무료 한도를 적용했습니다. 무료 확인 만료·한도 초과 때는 유료로 전환하지 않습니다. [12유형 계산·개인정보·무료 운영 기준](docs/TASTE_TYPES.md).

마이페이지도 Figma 구성으로 개편했습니다. 닉네임·소개·사진 편집, 실제 기록 기반 통계와 취향 카드, 날짜별 영화 포스터 캘린더, 관심 영화·스크랩 리뷰·매거진·컬렉션 보관함을 제공합니다. 기존 비밀번호·관리자·계정 관리 기능은 오른쪽 위 설정에 그대로 있습니다. [마이페이지 범위·권한·롤백](docs/PROFILE_REDESIGN.md).

무료 커뮤니티 v1을 추가했습니다. **공개 동의형 프로필 → 팔로우 → 일상/팔로잉 피드 → 공감·댓글·저장 → 앱 내 알림**이 연결됩니다. 프로필 공개와 새 일상 글은 비공개 기본값이며, 다른 계정의 수정·삭제는 서버에서도 막습니다. 일상 글은 본문 2,000자·사진 5장, 삭제 후 7일 안에 비공개로 복원할 수 있습니다. 계정 설정의 ‘홈 화면에 FLICK 설치’에서 PWA 설치를 안내합니다. 유료 SMTP·외부 푸시·추가 AI 업체를 연결하지 않았습니다. [무료 기능·한도·권한](docs/FREE_COMMUNITY.md) · [검증·운영 한계](docs/FREE_RELEASE_QA.md).

Light와 집중 기록에 새 Figma 흐름을 적용했습니다. Light는 별점 → 5개 질문 → 키워드 종합 → 수정·저장, Core는 답변별 코멘트·연계 질문 → 최대 5개 답변 → 1,000자 이내 매거진 → 편집·저장으로 이어집니다. 중간에 그만하기를 선택하면 현재까지의 답변으로 매거진을 만듭니다. [Light 안내](docs/LIGHT_REVIEW_REDESIGN.md) · [Core 화면·무료 정책·복구 안내](docs/CORE_REDESIGN.md).

</details>


## 프로젝트를 시작한 이유

2026-11-05 Figma 개편: 소개4장·탐색/필터·영화 상세·영화/투표/익명 질문 피드·프로필/보관함·12유형 리포트·Light/Core 기록을 연결했습니다. 통계는 실제 기록을 사용하고 데모/계정 저장은 분리합니다. [구현5단계](docs/FIGMA_IMPLEMENTATION_PLAN.md) · [프로필/기록 안내](docs/PROFILE_REPORT_REDESIGN.md) · [검증과 한계](docs/FIGMA_RELEASE_QA_2026-11-05.md). 비디오·유료 AI는 미연결이며 무료 AI는 서버 확인 조건을 따릅니다.

영화 감상을 남길 때 별점만으로는 맥락이 부족하고, 긴 리뷰를 작성하기에는 부담이 큽니다. 기록 방식의 부담을 낮추면서 그날의 감정과 개인의 시선을 보존하는 방법을 고민했습니다.

FLICK은 이 사이의 간격을 줄이는 서비스입니다. 지금의 감정에 맞는 영화를 발견하고, 짧게 남기거나 깊게 생각할 수 있는 기록 방식을 선택하게 했습니다. 쌓인 기록은 캘린더와 취향 리포트로 돌아와 다음 영화를 고르는 단서가 됩니다.

제품의 기준은 **부담 없이 기록을 시작하고, 쌓인 감상을 다음 발견으로 연결하는 것**입니다.

## 실제 사용 화면

<p align="center">
  <img src="./docs/assets/product-onboarding.png" width="480" alt="FLICK 공개 웹 베타에서 감정 키워드를 선택하는 첫 취향 설정 화면" />
  <br />
  <sub>공개 웹 베타의 데모 진입 후 첫 취향 설정 화면입니다. 2026-09-15 촬영.</sub>
</p>

## 발견부터 재발견까지

| 흐름 | 사용자가 할 수 있는 일 |
| :--- | :--- |
| **발견** | 감정 키워드를 고르고, 영화를 검색하거나 한국 OTT 제공 정보를 확인합니다. |
| **감상 준비** | 보고 싶은 영화를 저장해 다음 감상을 준비합니다. |
| **기록** | Light 또는 Core를 선택해 감상을 남깁니다. 작성 중인 초안은 자동 저장됩니다. |
| **회고** | 캘린더와 취향 리포트에서 그동안의 감상과 선호를 살펴봅니다. |
| **재발견** | 공개 기록·컬렉션·큐레이션에서 다른 관점을 만나고 다음 영화를 찾습니다. |

공개 피드에는 공감·댓글·저장 기능을 더했고, 가볍게 방문할 수 있는 이모지 영화 퀴즈도 제공합니다. 다만 서비스의 중심은 어디까지나 자신의 기록을 쌓고 돌아보는 경험입니다.

## 상황에 맞게 선택하는 두 가지 기록

| | Light | Core |
| :--- | :--- | :--- |
| **사용하는 순간** | 짧게라도 감상을 남기고 싶을 때 | 인상 깊었던 이유를 더 정리하고 싶을 때 |
| **입력 방식** | 질문과 느낌 태그 중심으로 빠르게 기록합니다. | 앞선 답변에 따라 이어지는 질문에 답합니다. |
| **AI의 역할** | AI 없이도 기록할 수 있습니다. | 동의한 경우 질문과 초안 정리를 보조합니다. |
| **완성 방식** | 간결한 감상 기록으로 마무리합니다. | 초안을 직접 읽고 수정해 자신의 글로 완성합니다. |

AI가 결과를 바로 게시하지 않습니다. 사용자가 검토하고 완료해야 기록이 확정되며, 공개 여부도 별도로 선택합니다.

## 설계에서 중요하게 다룬 점

### 1. 글쓰기 부담을 기능으로 나눴습니다

처음부터 긴 텍스트 입력을 요구하는 대신, 모드 선택과 질문·태그를 통해 시작할 수 있게 했습니다. 작성 도중 화면을 벗어나더라도 이어갈 수 있도록 초안을 로컬에 보관합니다. AI나 영화 API의 일시적인 오류가 기록 자체를 막지 않도록 경계도 나눴습니다.

### 2. 공개 기능보다 개인 기록의 소유권을 먼저 정했습니다

새 기록은 `나만 보기`로 시작합니다. 공개 링크는 편집 화면과 분리된 읽기 전용 상세로 연결하고, 사용자별 읽기·쓰기 권한은 Supabase RLS에서 다시 확인합니다. 화면에서 버튼을 숨기는 것만으로 접근 제어를 대신하지 않습니다.

### 3. AI 호출과 외부 키를 서버로 모았습니다

영화 데이터와 AI 요청은 서버 함수를 거칩니다. 공급자 키와 프롬프트·호출 한도를 앱 번들에 두지 않으며, AI가 만든 초안과 사용자가 확정한 기록을 구분합니다. 호출 실패와 비용을 제품 흐름 안에서 다룰 수 있도록 구성했습니다.

## 시스템 구조

```mermaid
flowchart TD
    U["Expo · React Native · Expo Router"] --> A["Supabase Auth"]
    U --> D["PostgreSQL · 사용자별 RLS"]
    U --> L["로컬 초안 · 복구"]
    U --> F["Edge Functions · 사용량 제한"]
    F --> T["TMDB · OTT 제공 정보"]
    F --> G["Gemini · 질문과 초안 보조"]
    G --> R["사용자 검토 · 수정 · 완료"]
    R --> D
    style F fill:#e82e50,color:#ffffff,stroke:#b6203c
    style R fill:#fff2f5,color:#28232a,stroke:#e82e50
```

| 영역 | 기술과 선택 배경 |
| :--- | :--- |
| 앱·웹 | Expo · React Native · Expo Router로 웹·iOS·Android의 공통 흐름을 관리합니다. |
| 타입·검증 | TypeScript strict와 Vitest로 입력·상태·권한 관련 계약을 검증합니다. |
| 인증·데이터 | Supabase Auth · PostgreSQL · RLS로 사용자별 기록을 분리합니다. |
| 외부 연동 | Edge Functions에서 TMDB 조회와 선택적 Gemini 보조를 처리합니다. |
| 웹 배포 | EAS Hosting의 기존 beta 환경을 사용합니다. |
| CI | 타입 검사·린트·테스트·웹 정적 빌드를 검사합니다. |

## 구현 상태와 다음 과제

| 구분 | 현재 범위 |
| :--- | :--- |
| **구현·웹 베타** | 감정 기반 발견, 영화 검색·상세, 관심 목록, Light/Core 기록, AI 보조, 자동 초안 저장 |
| **구현·웹 베타** | 캘린더·취향 리포트, 공개 기록·댓글·컬렉션·큐레이션, 영화 퀴즈 |
| **최종 통합 검증 예정** | 서로 다른 계정의 접근 경계, 계정 삭제 시 연관 데이터 정리, 보안 점검 후속 항목 |
| **후속 배포** | iOS TestFlight와 Android 빌드, 스토어 자산과 정식 출시 안내 정비 |

웹 베타 공개와 정식 출시 준비 완료는 구분합니다. 2026-10-28 의존성 보안 경고를 무료 수정판과 호환 검증으로 보완하고 CI 보안 검사를 추가했습니다. [보안 수정·검증 범위](docs/SECURITY_REMEDIATION.md) · [릴리스 체크리스트](docs/RELEASE_CHECKLIST.md) · [인수인계](docs/HANDOFF.md).

<details>
<summary><strong>로컬 실행과 검증</strong></summary>

CI와 같은 Node.js 22.12 이상 또는 Node.js 24 이상 환경을 사용합니다. 보안 수정 decoder의 ESM 연결을 자동 적용하므로 install scripts를 끄지 않습니다.

```bash
git clone https://github.com/hoya0328/flick.git
cd flick
npm ci
cp .env.example .env.local
npm run web
```

Windows PowerShell에서는 환경 파일 복사에 `Copy-Item .env.example .env.local`을 사용할 수 있습니다. 인증·영화 조회 등 외부 연동을 직접 실행하려면 [Supabase 설정](docs/SUPABASE_SETUP.md)과 환경 변수 예시를 확인해 주세요. 서버 전용 키를 공개 클라이언트 변수에 넣지 않습니다.

```bash
npm run check
npm run security:audit
npm run security:secrets -- --history
npm run build:web
```

</details>

API 키 위치와 업로드 방어는 [키 관리 안내](docs/SECRETS_MANAGEMENT.md)를 참고하세요. 새 clone에서는 기존 hook 설정을 확인한 뒤 `git config --local core.hooksPath .githooks`로 커밋·push 전 검사를 연결합니다. `.env.local`은 업로드하지 않으며 AI·TMDB·관리자 비밀키는 서버에만 둡니다.

## 더 자세한 문서

| 궁금한 내용 | 문서 |
| :--- | :--- |
| 문제 정의와 제품 범위 | [프로젝트 맥락](docs/PROJECT_CONTEXT.md) · [화면 구조](docs/SCREEN_STRUCTURE.md) |
| 데이터 모델과 접근 권한 | [아키텍처](docs/ARCHITECTURE.md) · [설계 결정](docs/DECISIONS.md) |
| 외부 데이터와 운영 비용 | [영화 카탈로그](docs/TMDB_CATALOG.md) · [비용 기준](docs/COSTS.md) |
| 다음 개발과 검증 | [로드맵](docs/ROADMAP.md) · [릴리스 체크리스트](docs/RELEASE_CHECKLIST.md) |

### 데이터 출처

영화 정보와 이미지는 [TMDB](https://www.themoviedb.org/)를 사용합니다. OTT 정보는 TMDB가 제공하는 JustWatch 기반 데이터를 표시하며, 실제 제공 여부는 해당 서비스에서 확인할 수 있습니다.

> This product uses the TMDB API but is not endorsed or certified by TMDB.

---

[기여 안내](CONTRIBUTING.md) · [보안 제보](SECURITY.md) · [권리·출처 고지](NOTICE.md) · [HOYA의 다른 프로젝트](https://github.com/hoya0328)
