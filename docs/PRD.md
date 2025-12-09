# 개인 개발 블로그 PRD (Product Requirements Document)

## 1. 프로젝트 개요

### 1.1 프로젝트 정보
- **프로젝트명**: 개인 개발 블로그
- **버전**: 1.0.0
- **작성일**: 2025-12-09
- **담당자**: 개인 프로젝트

### 1.2 프로젝트 목적
Notion을 CMS(Content Management System)로 활용하여 개인 기술 블로그를 구축합니다. Notion에서 글을 작성하면 자동으로 블로그에 반영되어 별도의 관리자 페이지 없이도 콘텐츠를 관리할 수 있습니다.

### 1.3 CMS 선택 이유
- **편의성**: 익숙한 Notion 인터페이스에서 글 작성 가능
- **자동 동기화**: Notion에서 작성한 글이 자동으로 블로그에 반영
- **비용 절감**: 별도의 CMS 서버 구축 불필요
- **유지보수**: Notion API를 통한 간편한 데이터 관리

## 2. 기술 스택

### 2.1 Frontend
- **Framework**: Next.js 15
- **Language**: TypeScript
- **Runtime**: React 19

### 2.2 CMS & API
- **CMS**: Notion
- **API Client**: @notionhq/client

### 2.3 Styling & UI
- **CSS Framework**: Tailwind CSS
- **UI Components**: shadcn/ui
- **Icons**: Lucide React

### 2.4 Deployment
- **Platform**: Vercel

## 3. 주요 기능

### 3.1 필수 기능 (MVP)
1. **Notion 데이터베이스 연동**
   - Notion API를 통한 데이터 조회
   - 환경 변수 기반 API 키 관리

2. **블로그 글 목록 조회**
   - Notion 데이터베이스에서 발행된 글 목록 가져오기
   - 발행일 기준 최신순 정렬
   - 카드 형식으로 글 미리보기 표시

3. **개별 글 상세 페이지**
   - Notion 페이지 콘텐츠를 블로그 형식으로 렌더링
   - 제목, 발행일, 카테고리, 태그 정보 표시
   - 마크다운 형식 지원

4. **카테고리별 필터링**
   - 카테고리 선택 시 해당 카테고리 글만 표시
   - 카테고리 목록 자동 생성

5. **검색 기능**
   - 글 제목 기반 검색
   - 실시간 검색 결과 표시

6. **반응형 디자인**
   - 모바일, 태블릿, 데스크톱 대응
   - Tailwind CSS를 활용한 반응형 레이아웃

### 3.2 향후 기능 (Post-MVP)
- 태그 기반 필터링
- 다크 모드 지원
- 댓글 시스템 (Giscus 등)
- RSS 피드
- SEO 최적화 (메타 태그, 사이트맵)
- 조회수 트래킹
- 관련 글 추천

## 4. Notion 데이터베이스 구조

### 4.1 데이터베이스 속성

| 속성명 | 타입 | 필수 여부 | 설명 |
|--------|------|-----------|------|
| Title | title | 필수 | 글 제목 |
| Category | select | 선택 | 카테고리 (예: Frontend, Backend, DevOps) |
| Tags | multi_select | 선택 | 태그 (예: React, TypeScript, Next.js) |
| Published | date | 필수 | 발행일 |
| Status | select | 필수 | 상태 (초안/발행됨) |
| Content | page content | 필수 | 본문 내용 (Notion 블록) |

### 4.2 Status 옵션
- **초안**: 작성 중이거나 아직 발행하지 않은 글
- **발행됨**: 블로그에 공개된 글 (이 상태의 글만 API로 조회)

## 5. 화면 구성

### 5.1 페이지 구조
```
/                    # 홈 - 최근 글 목록
/posts/[id]         # 글 상세 페이지
/category/[slug]    # 카테고리별 글 목록
```

### 5.2 주요 컴포넌트
- **Header**: 네비게이션, 로고, 검색 바
- **PostCard**: 글 미리보기 카드
- **PostList**: 글 목록 그리드
- **PostDetail**: 글 상세 콘텐츠
- **CategoryFilter**: 카테고리 필터 바
- **SearchBar**: 검색 입력 필드
- **Footer**: 저작권 정보, 링크

### 5.3 화면별 상세 정의

#### 홈 페이지 (/)
- **목적**: 최근 발행된 블로그 글 목록 표시
- **구성 요소**:
  - 헤더 (검색 바 포함)
  - 카테고리 필터 바
  - 글 목록 (카드 그리드)
  - 푸터
- **표시 정보**: 제목, 발행일, 카테고리, 태그, 미리보기 텍스트

#### 글 상세 페이지 (/posts/[id])
- **목적**: 개별 글의 전체 내용 표시
- **구성 요소**:
  - 헤더
  - 글 메타 정보 (제목, 발행일, 카테고리, 태그)
  - 본문 콘텐츠 (Notion 블록 렌더링)
  - 푸터
- **기능**: Notion 블록을 HTML로 변환하여 표시

#### 카테고리 페이지 (/category/[slug])
- **목적**: 특정 카테고리의 글만 필터링하여 표시
- **구성 요소**: 홈과 동일하나 선택된 카테고리의 글만 표시

## 6. MVP 범위

### 6.1 포함 기능
- ✅ Notion API 연동 및 인증
- ✅ 발행된 글 목록 조회 (Status: "발행됨")
- ✅ 글 상세 페이지 구현
- ✅ 카테고리별 필터링
- ✅ 기본 검색 기능 (제목 기반)
- ✅ 반응형 디자인 (모바일, 태블릿, 데스크톱)
- ✅ shadcn/ui 기반 UI 구성

### 6.2 제외 기능 (향후 구현)
- ❌ 태그 기반 상세 필터링
- ❌ 다크 모드
- ❌ 댓글 시스템
- ❌ RSS 피드
- ❌ 고급 SEO 최적화
- ❌ 조회수 통계

## 7. 구현 단계

### 7.1 Phase 1: 환경 설정 (1일)
- [ ] Next.js 15 프로젝트 초기화
- [ ] TypeScript 설정
- [ ] Tailwind CSS 설정
- [ ] shadcn/ui 설치 및 초기 컴포넌트 추가
- [ ] Notion API 패키지 설치 (`@notionhq/client`)
- [ ] 환경 변수 설정 (`.env.local`)

### 7.2 Phase 2: Notion 연동 (1-2일)
- [ ] Notion Integration 생성
- [ ] Notion 데이터베이스 생성 및 속성 설정
- [ ] API 키 발급 및 권한 설정
- [ ] Notion API 클라이언트 설정
- [ ] 데이터 조회 유틸리티 함수 작성

### 7.3 Phase 3: 글 목록 페이지 구현 (2-3일)
- [ ] 홈 페이지 레이아웃 구성
- [ ] PostCard 컴포넌트 개발
- [ ] PostList 컴포넌트 개발
- [ ] Notion에서 글 목록 가져오기 API 구현
- [ ] 카테고리 필터 UI 및 로직 구현
- [ ] 검색 기능 구현

### 7.4 Phase 4: 글 상세 페이지 구현 (2-3일)
- [ ] 글 상세 페이지 레이아웃 구성
- [ ] Notion 블록 렌더링 로직 구현
- [ ] 동적 라우팅 설정 (`/posts/[id]`)
- [ ] 메타 정보 표시 컴포넌트
- [ ] 이미지, 코드 블록 등 다양한 Notion 블록 타입 지원

### 7.5 Phase 5: 스타일링 및 최적화 (1-2일)
- [ ] 전체 UI/UX 개선
- [ ] 반응형 디자인 테스트 및 수정
- [ ] 로딩 상태 및 에러 처리
- [ ] 성능 최적화 (이미지 최적화, 코드 스플리팅)
- [ ] 접근성(a11y) 개선

### 7.6 Phase 6: 배포 (1일)
- [ ] Vercel 프로젝트 설정
- [ ] 환경 변수 설정
- [ ] 배포 및 테스트
- [ ] 도메인 연결 (선택)

**총 예상 소요 기간**: 1-2주

## 8. API 명세

### 8.1 Notion API 엔드포인트

#### 글 목록 조회
```typescript
// GET /api/posts
// 응답 형식
{
  posts: [
    {
      id: string;
      title: string;
      category: string;
      tags: string[];
      published: string; // ISO 8601 날짜
      status: "초안" | "발행됨";
    }
  ]
}
```

#### 글 상세 조회
```typescript
// GET /api/posts/[id]
// 응답 형식
{
  id: string;
  title: string;
  category: string;
  tags: string[];
  published: string;
  status: string;
  content: NotionBlock[]; // Notion 블록 배열
}
```

## 9. 환경 변수

```bash
# .env.local
NOTION_API_KEY=secret_xxxxxxxxxxxxx
NOTION_DATABASE_ID=xxxxxxxxxxxxx
```

## 10. 성능 요구사항

- **초기 로딩 시간**: 3초 이내 (LCP)
- **페이지 전환**: 1초 이내
- **모바일 최적화**: Lighthouse 성능 점수 90점 이상
- **이미지 최적화**: Next.js Image 컴포넌트 활용

## 11. 브라우저 지원

- Chrome (최신 2개 버전)
- Firefox (최신 2개 버전)
- Safari (최신 2개 버전)
- Edge (최신 2개 버전)
- 모바일 브라우저 (iOS Safari, Chrome Mobile)

## 12. 보안 고려사항

- **API 키 보호**: 환경 변수로 관리, 클라이언트 노출 방지
- **CORS 설정**: Vercel 도메인만 허용
- **Rate Limiting**: Notion API 호출 제한 준수
- **데이터 검증**: 사용자 입력 sanitization

## 13. 테스트 계획

### 13.1 수동 테스트
- [ ] Notion에서 글 작성 후 블로그 반영 확인
- [ ] 카테고리 필터링 동작 확인
- [ ] 검색 기능 동작 확인
- [ ] 다양한 디바이스에서 반응형 디자인 확인

### 13.2 자동 테스트 (향후)
- Unit Test (유틸리티 함수)
- Integration Test (API 라우트)
- E2E Test (주요 사용자 플로우)

## 14. 성공 지표

- ✅ Notion에서 작성한 글이 5분 이내에 블로그에 반영
- ✅ 모바일/데스크톱 모든 화면에서 정상 동작
- ✅ 페이지 로딩 속도 3초 이내
- ✅ 배포 후 안정적 운영 (1주일 무장애)

## 15. 참고 자료

- [Notion API 공식 문서](https://developers.notion.com/)
- [Next.js 15 공식 문서](https://nextjs.org/docs)
- [shadcn/ui 문서](https://ui.shadcn.com/)
- [Tailwind CSS 문서](https://tailwindcss.com/)

## 16. 버전 히스토리

| 버전 | 날짜 | 변경 내용 | 작성자 |
|------|------|-----------|--------|
| 1.0.0 | 2025-12-09 | 초안 작성 | - |
