# 개인 개발 블로그 개발 로드맵

> Notion CMS 기반 개인 기술 블로그 프로젝트의 단계별 개발 계획

## 📋 목차
- [전체 개요](#전체-개요)
- [Phase 1: 프로젝트 초기 설정](#phase-1-프로젝트-초기-설정)
- [Phase 2: 공통 모듈 개발](#phase-2-공통-모듈-개발)
- [Phase 3: 핵심 기능 개발](#phase-3-핵심-기능-개발)
- [Phase 4: 추가 기능 개발](#phase-4-추가-기능-개발)
- [Phase 5: 최적화 및 배포](#phase-5-최적화-및-배포)

---

## 전체 개요

### 총 예상 기간
**9-14일** (약 2주)

### 개발 원칙
1. **기반 우선**: 견고한 프로젝트 구조와 환경 설정부터 시작
2. **재사용성**: 공통 모듈을 먼저 개발하여 중복 코드 방지
3. **점진적 구현**: 핵심 기능부터 구현 후 부가 기능 추가
4. **품질 우선**: 기능 완성 후 최적화 및 테스트 진행

### 마일스톤
- 🏗️ **Week 1**: Phase 1-3 완료 (기본 블로그 동작)
- 🚀 **Week 2**: Phase 4-5 완료 (기능 추가 및 배포)

---

## Phase 1: 프로젝트 초기 설정

### 📅 예상 소요 시간
**1-2일**

### 🎯 목표
프로젝트의 기반이 되는 개발 환경과 기본 구조를 구축합니다.

### 🔑 핵심 이유
견고한 기반 없이는 이후 기능 개발이 어렵고, 나중에 구조를 변경하려면 많은 리팩토링이 필요합니다. 처음부터 올바른 구조로 시작하는 것이 중요합니다.

### ✅ 작업 목록

#### 1.1 Next.js 프로젝트 초기화
```bash
npx create-next-app@latest invoice-web --typescript --tailwind --app
```
- [ ] Next.js 15 프로젝트 생성
- [ ] TypeScript 설정 (`tsconfig.json`)
- [ ] App Router 구조 확인
- [ ] 기본 디렉토리 구조 생성
  ```
  /app
    /api
    /posts
    /category
  /components
    /common
    /posts
  /lib
    /notion
    /utils
  /types
  ```

#### 1.2 스타일링 도구 설정
- [ ] Tailwind CSS 설정 (`tailwind.config.ts`)
- [ ] 전역 스타일 설정 (`app/globals.css`)
- [ ] shadcn/ui 초기화
  ```bash
  npx shadcn@latest init
  ```
- [ ] 필수 shadcn/ui 컴포넌트 설치
  ```bash
  npx shadcn@latest add button card input
  ```

#### 1.3 Notion API 패키지 설치
- [ ] Notion Client 설치
  ```bash
  npm install @notionhq/client
  ```
- [ ] 추가 필수 패키지 설치
  ```bash
  npm install lucide-react date-fns
  ```

#### 1.4 환경 변수 설정
- [ ] `.env.local` 파일 생성
  ```bash
  NOTION_API_KEY=
  NOTION_DATABASE_ID=
  ```
- [ ] `.env.example` 파일 생성 (템플릿)
- [ ] `.gitignore`에 `.env.local` 추가 확인

#### 1.5 기본 레이아웃 구조 생성
- [ ] Root Layout 설정 (`app/layout.tsx`)
- [ ] 기본 메타데이터 설정
- [ ] 폰트 설정 (예: Inter, Noto Sans KR)

### ✨ 완료 기준
- ✅ `npm run dev` 실행 시 로컬 서버 정상 동작
- ✅ Tailwind CSS 스타일 정상 적용
- ✅ TypeScript 타입 체크 에러 없음
- ✅ shadcn/ui 컴포넌트 임포트 가능
- ✅ 환경 변수 파일 준비 완료

### 📝 산출물
- `package.json` (의존성 목록)
- `tsconfig.json` (TypeScript 설정)
- `tailwind.config.ts` (Tailwind 설정)
- `.env.local` (환경 변수)
- 기본 디렉토리 구조

---

## Phase 2: 공통 모듈 개발

### 📅 예상 소요 시간
**2-3일**

### 🎯 목표
모든 기능에서 재사용되는 공통 코드를 먼저 개발하여 중복을 방지하고 일관성을 유지합니다.

### 🔑 핵심 이유
공통 모듈을 먼저 만들지 않으면 각 기능에서 중복 코드가 발생하고, 나중에 수정 시 여러 곳을 변경해야 합니다. DRY(Don't Repeat Yourself) 원칙을 따라야 합니다.

### ✅ 작업 목록

#### 2.1 TypeScript 타입 정의
- [ ] `types/notion.ts` 생성
  ```typescript
  // Post, Category, Tag, NotionBlock 등
  export interface Post {
    id: string;
    title: string;
    category: string;
    tags: string[];
    published: string;
    status: 'draft' | 'published';
    preview?: string;
  }

  export interface NotionPage {
    // Notion API 응답 타입
  }
  ```
- [ ] `types/index.ts` 생성 (통합 export)

#### 2.2 Notion API 공통 함수
- [ ] `lib/notion/client.ts` - Notion Client 초기화
  ```typescript
  import { Client } from '@notionhq/client';

  export const notion = new Client({
    auth: process.env.NOTION_API_KEY,
  });
  ```
- [ ] `lib/notion/database.ts` - 데이터베이스 조회 함수
  ```typescript
  // fetchPages(): 글 목록 조회
  // fetchPageById(): 개별 글 조회
  // fetchPublishedPages(): 발행된 글만 조회
  ```
- [ ] `lib/notion/blocks.ts` - 블록 조회 및 파싱 함수
  ```typescript
  // fetchPageBlocks(): 페이지 블록 조회
  // parseBlocks(): 블록을 렌더링 가능한 형태로 변환
  ```

#### 2.3 유틸리티 함수
- [ ] `lib/utils/date.ts` - 날짜 포맷팅
  ```typescript
  // formatDate(): ISO 날짜를 한국어 형식으로 변환
  // getRelativeTime(): 상대 시간 표시 (예: 3일 전)
  ```
- [ ] `lib/utils/text.ts` - 텍스트 처리
  ```typescript
  // truncate(): 텍스트 자르기
  // extractPreview(): 미리보기 텍스트 추출
  ```

#### 2.4 공통 UI 컴포넌트
- [ ] `components/common/Header.tsx`
  - 로고, 네비게이션
  - 모바일 반응형 메뉴
- [ ] `components/common/Footer.tsx`
  - 저작권 정보
  - 소셜 링크
- [ ] `components/common/Container.tsx`
  - 최대 너비 제한 컨테이너
- [ ] `components/common/Spinner.tsx`
  - 로딩 스피너

#### 2.5 포스트 관련 공통 컴포넌트
- [ ] `components/posts/PostCard.tsx`
  - 글 미리보기 카드
  - 제목, 날짜, 카테고리, 태그 표시
  - 호버 효과
- [ ] `components/posts/PostMeta.tsx`
  - 글 메타 정보 (날짜, 카테고리, 태그)
  - 아이콘과 함께 표시
- [ ] `components/posts/CategoryBadge.tsx`
  - 카테고리 뱃지
  - 색상 구분

### ✨ 완료 기준
- ✅ 모든 타입 정의 완료 및 타입 에러 없음
- ✅ Notion API 함수 테스트 완료 (실제 데이터 조회 성공)
- ✅ 공통 컴포넌트 Storybook 또는 테스트 페이지에서 확인 가능
- ✅ Header, Footer가 모든 페이지에 정상 표시
- ✅ PostCard 컴포넌트 재사용 가능한 형태로 완성

### 📝 산출물
- `types/` 디렉토리 (타입 정의)
- `lib/notion/` 디렉토리 (Notion API 함수)
- `lib/utils/` 디렉토리 (유틸리티 함수)
- `components/common/` 디렉토리 (공통 컴포넌트)
- `components/posts/` 디렉토리 (포스트 컴포넌트)

---

## Phase 3: 핵심 기능 개발

### 📅 예상 소요 시간
**3-4일**

### 🎯 목표
블로그의 핵심 기능인 글 목록과 상세 페이지를 구현합니다.

### 🔑 핵심 이유
글 목록과 상세 페이지는 블로그의 가장 기본이 되는 기능입니다. 이 기능이 없으면 블로그로서 의미가 없으므로 최우선으로 구현해야 합니다.

### ✅ 작업 목록

#### 3.1 Notion 연동 설정
- [ ] Notion Integration 생성
  - Notion 개발자 페이지에서 Integration 생성
  - API 키 발급
- [ ] Notion 데이터베이스 생성
  - Title, Category, Tags, Published, Status 속성 추가
- [ ] 데이터베이스를 Integration에 연결
- [ ] 테스트 포스트 3-5개 작성

#### 3.2 API 라우트 개발
- [ ] `app/api/posts/route.ts` - 글 목록 API
  ```typescript
  // GET /api/posts
  // Query: category, search
  // Response: Post[]
  ```
- [ ] `app/api/posts/[id]/route.ts` - 글 상세 API
  ```typescript
  // GET /api/posts/[id]
  // Response: Post & { content: NotionBlock[] }
  ```

#### 3.3 홈 페이지 (글 목록)
- [ ] `app/page.tsx` 구현
  - 서버 컴포넌트로 글 목록 조회
  - PostCard 그리드 레이아웃
  - 빈 상태 처리 (글이 없을 때)
- [ ] `components/posts/PostList.tsx` 구현
  - PostCard 목록을 그리드로 표시
  - 반응형 그리드 (모바일 1열, 태블릿 2열, 데스크톱 3열)

#### 3.4 글 상세 페이지
- [ ] `app/posts/[id]/page.tsx` 구현
  - 동적 라우팅 설정
  - 서버 컴포넌트로 글 데이터 조회
  - generateMetadata() 구현 (SEO)
- [ ] `components/posts/PostDetail.tsx` 구현
  - 제목, 메타 정보 표시
  - 본문 컨텐츠 영역
- [ ] `components/posts/NotionRenderer.tsx` 구현
  - Notion 블록을 HTML로 렌더링
  - 지원 블록 타입:
    - Paragraph (단락)
    - Heading 1, 2, 3
    - Bulleted List (글머리 기호 목록)
    - Numbered List (번호 매기기 목록)
    - Code (코드 블록)
    - Image (이미지)
    - Quote (인용)

#### 3.5 에러 처리 및 로딩 상태
- [ ] `app/error.tsx` - 에러 페이지
- [ ] `app/loading.tsx` - 로딩 상태
- [ ] `app/posts/[id]/loading.tsx` - 상세 페이지 로딩
- [ ] `app/posts/[id]/not-found.tsx` - 404 페이지

### ✨ 완료 기준
- ✅ Notion 데이터베이스에서 글 목록 정상 조회
- ✅ 홈 페이지에서 글 카드 그리드 정상 표시
- ✅ 글 카드 클릭 시 상세 페이지로 이동
- ✅ 상세 페이지에서 Notion 컨텐츠 정상 렌더링
- ✅ 이미지, 코드 블록 등 다양한 블록 타입 표시 확인
- ✅ 에러 발생 시 에러 페이지 표시
- ✅ 모바일/데스크톱 반응형 동작 확인

### 📝 산출물
- `app/page.tsx` (홈 페이지)
- `app/posts/[id]/page.tsx` (상세 페이지)
- `app/api/posts/` (API 라우트)
- `components/posts/PostList.tsx`
- `components/posts/PostDetail.tsx`
- `components/posts/NotionRenderer.tsx`

---

## Phase 4: 추가 기능 개발

### 📅 예상 소요 시간
**2-3일**

### 🎯 목표
사용자 경험을 향상시키는 필터링, 검색, SEO 기능을 추가합니다.

### 🔑 핵심 이유
핵심 기능이 완성된 후 부가 기능을 추가해야 기능 간 의존성 문제를 최소화할 수 있습니다. 또한 우선순위가 낮은 기능이 핵심 기능 개발을 지연시키지 않습니다.

### ✅ 작업 목록

#### 4.1 카테고리 필터링
- [ ] `components/posts/CategoryFilter.tsx` 구현
  - 전체 카테고리 목록 표시
  - 선택된 카테고리 하이라이트
  - 클릭 시 필터링
- [ ] `app/page.tsx` 업데이트
  - URL 쿼리 파라미터로 카테고리 전달
  - 선택된 카테고리의 글만 표시
- [ ] `app/category/[slug]/page.tsx` 생성 (선택)
  - 카테고리별 전용 페이지
  - generateStaticParams() 구현

#### 4.2 검색 기능
- [ ] `components/common/SearchBar.tsx` 구현
  - 검색어 입력 필드
  - 실시간 검색 (debounce 적용)
  - 검색 아이콘 (Lucide React)
- [ ] Header에 SearchBar 추가
- [ ] 검색 로직 구현
  - 제목 기반 검색
  - 대소문자 구분 없음
  - 공백 처리

#### 4.3 SEO 최적화
- [ ] 메타데이터 설정
  - `app/layout.tsx`에 기본 메타데이터
  - Open Graph 태그
  - Twitter Card 태그
- [ ] 상세 페이지 동적 메타데이터
  - 글 제목, 미리보기 텍스트
  - OG 이미지 (Notion 커버 이미지)
- [ ] `robots.txt` 생성
- [ ] `sitemap.xml` 생성 (동적)
  ```typescript
  // app/sitemap.ts
  export default async function sitemap() {
    // 모든 글의 URL 생성
  }
  ```

#### 4.4 추가 UI 개선
- [ ] 글이 없을 때 Empty State
- [ ] 검색 결과 없을 때 Empty State
- [ ] "맨 위로" 버튼 (글 상세 페이지)
- [ ] 읽기 진행률 표시 (선택)

### ✨ 완료 기준
- ✅ 카테고리 필터 클릭 시 해당 카테고리 글만 표시
- ✅ 검색어 입력 시 실시간으로 결과 필터링
- ✅ 검색 결과 없을 때 안내 메시지 표시
- ✅ 메타 태그가 올바르게 설정됨 (Open Graph Debugger 확인)
- ✅ sitemap.xml 접근 가능
- ✅ Google Search Console에서 사이트맵 인식

### 📝 산출물
- `components/posts/CategoryFilter.tsx`
- `components/common/SearchBar.tsx`
- `app/sitemap.ts`
- `public/robots.txt`
- 업데이트된 메타데이터 설정

---

## Phase 5: 최적화 및 배포

### 📅 예상 소요 시간
**1-2일**

### 🎯 목표
성능을 최적화하고 프로덕션 환경에 배포합니다.

### 🔑 핵심 이유
기능이 완성된 후 최적화를 진행해야 불필요한 작업을 방지할 수 있습니다. 또한 배포 전에 성능과 접근성을 개선하여 사용자 경험을 향상시킵니다.

### ✅ 작업 목록

#### 5.1 성능 최적화
- [ ] 이미지 최적화
  - Next.js Image 컴포넌트 사용
  - 적절한 width/height 설정
  - lazy loading 적용
- [ ] 코드 스플리팅 확인
  - 동적 import 사용 (필요 시)
  - 번들 크기 분석 (`@next/bundle-analyzer`)
- [ ] 캐싱 전략
  - API 라우트 revalidate 설정
  - generateStaticParams() 활용
- [ ] 폰트 최적화
  - next/font 사용
  - subset 설정 (한글, 영문)

#### 5.2 반응형 디자인 개선
- [ ] 모바일 테스트 (iPhone, Android)
  - 터치 영역 크기 확인
  - 스크롤 동작 확인
- [ ] 태블릿 테스트 (iPad)
  - 레이아웃 깨짐 확인
- [ ] 데스크톱 테스트 (다양한 해상도)
  - 초대형 화면에서도 레이아웃 유지

#### 5.3 접근성(a11y) 개선
- [ ] 시맨틱 HTML 사용
  - header, nav, main, article, footer
- [ ] ARIA 속성 추가
  - aria-label, aria-labelledby
- [ ] 키보드 네비게이션 확인
  - Tab 키로 모든 요소 접근 가능
  - Focus 스타일 명확히 표시
- [ ] 색상 대비 확인 (WCAG AA 기준)

#### 5.4 빌드 및 테스트
- [ ] 프로덕션 빌드
  ```bash
  npm run build
  ```
- [ ] 빌드 에러 수정
- [ ] Lighthouse 성능 테스트
  - Performance: 90점 이상
  - Accessibility: 90점 이상
  - Best Practices: 90점 이상
  - SEO: 90점 이상
- [ ] 다양한 브라우저 테스트
  - Chrome, Safari, Firefox, Edge

#### 5.5 Vercel 배포
- [ ] Vercel 프로젝트 생성
  - GitHub 저장소 연결
- [ ] 환경 변수 설정
  - `NOTION_API_KEY`
  - `NOTION_DATABASE_ID`
- [ ] 배포 실행
  ```bash
  vercel --prod
  ```
- [ ] 배포된 사이트 테스트
  - 모든 페이지 정상 동작 확인
  - API 응답 확인
  - 이미지 로딩 확인
- [ ] 도메인 연결 (선택)
  - 커스텀 도메인 설정
  - HTTPS 인증서 확인

#### 5.6 모니터링 설정 (선택)
- [ ] Vercel Analytics 활성화
- [ ] 에러 추적 (Sentry 등)
- [ ] 성능 모니터링

### ✨ 완료 기준
- ✅ `npm run build` 에러 없이 성공
- ✅ Lighthouse 성능 점수 90점 이상 (모든 항목)
- ✅ 모바일/태블릿/데스크톱 모두 정상 동작
- ✅ Vercel 배포 성공 및 사이트 접근 가능
- ✅ Notion에서 새 글 작성 시 블로그에 반영 확인 (revalidate)
- ✅ 1주일 무장애 운영

### 📝 산출물
- 프로덕션 빌드 결과
- Lighthouse 리포트
- Vercel 배포 URL
- 성능 최적화 보고서

---

## 🎯 체크리스트 요약

### Week 1: 기본 블로그 구축
- [ ] Phase 1: 프로젝트 초기 설정 완료
- [ ] Phase 2: 공통 모듈 개발 완료
- [ ] Phase 3: 핵심 기능 개발 완료
- [ ] **마일스톤**: 글 목록 및 상세 페이지 동작

### Week 2: 기능 추가 및 배포
- [ ] Phase 4: 추가 기능 개발 완료
- [ ] Phase 5: 최적화 및 배포 완료
- [ ] **마일스톤**: 프로덕션 배포 및 운영 시작

---

## 📊 진행 상황 추적

| Phase | 상태 | 시작일 | 완료일 | 비고 |
|-------|------|--------|--------|------|
| Phase 1: 프로젝트 초기 설정 | ⬜ 대기 | - | - | |
| Phase 2: 공통 모듈 개발 | ⬜ 대기 | - | - | |
| Phase 3: 핵심 기능 개발 | ⬜ 대기 | - | - | |
| Phase 4: 추가 기능 개발 | ⬜ 대기 | - | - | |
| Phase 5: 최적화 및 배포 | ⬜ 대기 | - | - | |

**상태 표시**
- ⬜ 대기
- 🔄 진행 중
- ✅ 완료
- ⚠️ 지연

---

## 💡 참고 사항

### 개발 시 주의사항
1. **Git 커밋**: 각 Phase 완료 시 커밋 생성
2. **코드 리뷰**: 주요 기능 완성 시 자체 리뷰 진행
3. **테스트**: 각 Phase 완료 기준 충족 여부 확인
4. **문서화**: README.md 업데이트

### 일정 조정
- 예상 시간은 참고용이며, 실제 소요 시간은 다를 수 있습니다
- 각 Phase는 독립적이므로 순서를 지켜야 합니다
- 막히는 부분이 있으면 해당 Phase 내에서 우선순위 조정 가능

### 추가 학습 자료
- [Next.js 15 공식 문서](https://nextjs.org/docs)
- [Notion API 가이드](https://developers.notion.com/)
- [shadcn/ui 컴포넌트](https://ui.shadcn.com/)
- [Vercel 배포 가이드](https://vercel.com/docs)

---

## 📝 버전 히스토리

| 버전 | 날짜 | 변경 내용 | 작성자 |
|------|------|-----------|--------|
| 1.0.0 | 2025-12-11 | 초안 작성 | - |
