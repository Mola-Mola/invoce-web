# 개발 가이드라인

## 프로젝트 개요

### 목적
- **최종 목표**: Notion을 CMS로 활용하는 개인 기술 블로그 구축
- **현재 상태**: Next.js 스타터킷 기반 프로젝트
- **참고 문서**: `docs/PRD.md`, `docs/ROADMAP.md`

### 핵심 기술 스택
- **프레임워크**: Next.js 16.0.7 (App Router)
- **언어**: TypeScript (strict mode)
- **UI**: React 19
- **스타일링**: Tailwind CSS v4
- **컴포넌트**: shadcn/ui (new-york 스타일)
- **상태 관리**: Zustand
- **폼**: React Hook Form + Zod
- **데이터 페칭**: TanStack Query
- **아이콘**: Lucide React

## 프로젝트 아키텍처

### 디렉토리 구조

```
src/
├── app/                    # Next.js App Router 페이지
│   ├── layout.tsx         # 루트 레이아웃 (메타데이터, Header, Footer 포함)
│   ├── page.tsx           # 홈 페이지
│   └── globals.css        # 전역 스타일 (Tailwind v4, 테마 변수)
├── components/
│   ├── ui/                # shadcn/ui 컴포넌트 (자동 생성, 수동 수정 금지)
│   ├── molecules/         # 복합 컴포넌트 (예: theme-toggle)
│   └── organisms/         # 레이아웃 컴포넌트 (예: header, footer, mobile-nav)
├── config/
│   ├── site.ts           # 사이트 설정 (이름, 설명, URL, 작성자)
│   └── navigation.ts     # 네비게이션 설정 (메인 메뉴, 푸터 링크)
├── lib/
│   └── utils.ts          # cn() 유틸리티 함수
├── providers/
│   ├── index.tsx         # 전역 Provider 통합
│   ├── theme-provider.tsx
│   └── query-provider.tsx
├── stores/               # Zustand 상태 관리
│   ├── use-theme-store.ts
│   └── use-sidebar-store.ts
└── types/
    └── index.ts          # 공통 타입 정의
```

### 디렉토리별 역할

- **`app/`**: 라우팅 및 페이지 정의. 각 폴더가 URL 경로가 됨
- **`components/ui/`**: shadcn/ui CLI로 자동 생성된 기본 컴포넌트. **절대 수동으로 수정하지 마세요**
- **`components/molecules/`**: 2개 이상의 ui 컴포넌트를 조합한 재사용 가능한 컴포넌트
- **`components/organisms/`**: 페이지의 주요 레이아웃 블록 (Header, Footer 등)
- **`config/`**: 하드코딩 방지를 위한 설정 파일. 사이트 정보나 네비게이션 변경 시 이 폴더의 파일만 수정
- **`lib/`**: 유틸리티 함수 모음
- **`providers/`**: React Context Provider 관리
- **`stores/`**: Zustand 전역 상태 관리
- **`types/`**: TypeScript 타입 정의

## 코드 표준

### 네이밍 규칙

- **변수/함수**: camelCase
  ```typescript
  const userName = 'John'
  function getUserData() {}
  ```

- **컴포넌트/타입/인터페이스**: PascalCase
  ```typescript
  function UserProfile() {}
  interface UserData {}
  type Theme = 'light' | 'dark'
  ```

- **파일명**:
  - 컴포넌트 파일: kebab-case (예: `user-profile.tsx`)
  - Store 파일: `use-*-store.ts` 형식 필수 (예: `use-user-store.ts`)
  - 타입 파일: kebab-case (예: `user-types.ts`)

- **CSS 클래스**: Tailwind 유틸리티 클래스 사용, 커스텀 클래스는 kebab-case

### 포맷팅

- **들여쓰기**: 2칸 (스페이스)
- **세미콜론**: 사용하지 않음 (ESLint 설정 준수)
- **따옴표**: 작은따옴표 (`'`) 사용
- **줄 길이**: 80자 권장, 100자 이내

### 주석 및 문서화

- **모든 주석은 한국어로 작성**
- **커밋 메시지는 한국어로 작성**
- **README 및 문서는 한국어로 작성**
- 코드는 자체적으로 설명 가능하도록 작성. 불필요한 주석 지양
- 복잡한 로직에만 주석 추가

```typescript
// ✅ 좋은 예
// 사용자 권한에 따라 대시보드 접근 제어
if (user.role === 'admin') {
  return <AdminDashboard />
}

// ❌ 나쁜 예
// Check if user is admin
if (user.role === 'admin') {
  return <AdminDashboard />
}
```

## 컴포넌트 개발 표준

### Atomic Design 원칙 적용

- **atoms (ui/)**: 버튼, 인풋 등 최소 단위 컴포넌트
- **molecules**: 검색바(인풋 + 버튼), 카드 헤더 등
- **organisms**: Header, Footer, PostList 등 페이지 섹션

### Server vs Client 컴포넌트

- **기본값**: Server 컴포넌트
- **Client 컴포넌트 사용 조건**:
  - 상태(useState, useReducer) 사용
  - 이벤트 핸들러 필요
  - 브라우저 전용 API 사용
  - Zustand store 접근
  - next-themes 등 클라이언트 라이브러리 사용

- **Client 컴포넌트 선언**: 파일 최상단에 `'use client'` 지시어 추가

```typescript
// ✅ 클라이언트 컴포넌트 예시
'use client'

import { useState } from 'react'

export function Counter() {
  const [count, setCount] = useState(0)
  return <button onClick={() => setCount(count + 1)}>{count}</button>
}
```

### shadcn/ui 컴포넌트 사용

- **새 컴포넌트 추가**: CLI 명령 사용
  ```bash
  npx shadcn@latest add [component-name]
  ```

- **components/ui/ 수정 금지**: shadcn/ui가 관리하는 파일은 절대 수정하지 마세요
- **커스터마이징**: ui 컴포넌트를 molecules나 organisms에서 래핑하여 사용

```typescript
// ✅ 좋은 예 (molecules/custom-button.tsx)
import { Button } from '@/components/ui/button'

export function CustomButton() {
  return <Button className="bg-gradient-to-r from-blue-500 to-purple-500">클릭</Button>
}

// ❌ 나쁜 예 (components/ui/button.tsx 직접 수정)
```

### 컴포넌트 구조

```typescript
'use client' // 필요한 경우에만

import { useState } from 'react'
import { SomeComponent } from '@/components/ui/some-component'
import { cn } from '@/lib/utils'

interface ComponentProps {
  title: string
  className?: string
}

export function Component({ title, className }: ComponentProps) {
  const [state, setState] = useState('')

  return (
    <div className={cn('base-classes', className)}>
      <h1>{title}</h1>
    </div>
  )
}
```

## 상태 관리

### Zustand 사용 규칙

- **파일 위치**: `src/stores/use-*-store.ts`
- **네이밍**: `use[Name]Store` 형식 (예: `useThemeStore`, `useUserStore`)
- **persist 미들웨어**: 로컬 스토리지 저장이 필요한 경우 사용

```typescript
// ✅ 예시: src/stores/use-post-store.ts
import { create } from 'zustand'
import { persist } from 'zustand/middleware'

interface PostStore {
  selectedCategory: string
  setSelectedCategory: (category: string) => void
}

export const usePostStore = create<PostStore>()(
  persist(
    (set) => ({
      selectedCategory: 'all',
      setSelectedCategory: (category) => set({ selectedCategory: category }),
    }),
    { name: 'post-storage' }
  )
)
```

### 로컬 상태 vs 전역 상태

- **로컬 상태 (useState)**: 단일 컴포넌트 내부에서만 사용
- **전역 상태 (Zustand)**: 여러 컴포넌트에서 공유하는 데이터
- **서버 상태 (TanStack Query)**: API에서 가져온 데이터

## 폼 처리

### React Hook Form + Zod 사용

- **모든 폼은 React Hook Form으로 관리**
- **Zod로 스키마 정의 및 유효성 검사**

```typescript
import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { z } from 'zod'

// Zod 스키마 정의
const formSchema = z.object({
  email: z.string().email('올바른 이메일을 입력하세요'),
  password: z.string().min(8, '비밀번호는 최소 8자 이상이어야 합니다'),
})

type FormValues = z.infer<typeof formSchema>

export function LoginForm() {
  const form = useForm<FormValues>({
    resolver: zodResolver(formSchema),
    defaultValues: {
      email: '',
      password: '',
    },
  })

  function onSubmit(values: FormValues) {
    console.log(values)
  }

  return <form onSubmit={form.handleSubmit(onSubmit)}>...</form>
}
```

## 스타일링

### Tailwind CSS v4 사용

- **Tailwind 유틸리티 클래스 우선 사용**
- **인라인 스타일 금지**: `style` prop 사용하지 마세요
- **커스텀 CSS**: `globals.css`에만 추가 가능

```typescript
// ✅ 좋은 예
<div className="flex items-center justify-between p-4 bg-background">

// ❌ 나쁜 예
<div style={{ display: 'flex', padding: '16px' }}>
```

### cn() 유틸리티 함수

- **조건부 클래스**: `cn()` 함수 사용 필수
- **className prop 병합**: 외부에서 전달받은 className과 기본 클래스 병합

```typescript
import { cn } from '@/lib/utils'

<Button className={cn(
  'base-class',
  isActive && 'active-class',
  className
)} />
```

### 테마 및 색상

- **CSS 변수 사용**: `globals.css`에 정의된 변수 활용
- **다크모드**: `.dark` 클래스로 자동 전환
- **색상 체계**: oklch 색상 사용 (Tailwind 설정 준수)

```typescript
// ✅ 좋은 예 (CSS 변수 활용)
<div className="bg-background text-foreground border-border">

// ❌ 나쁜 예 (하드코딩된 색상)
<div className="bg-white text-black border-gray-300">
```

## TypeScript 사용

### 타입 안전성

- **any 타입 사용 절대 금지**
- **unknown 사용**: 타입을 모를 경우 any 대신 unknown 사용 후 타입 가드 적용
- **타입 추론 활용**: 명확한 경우 타입 생략 가능

```typescript
// ✅ 좋은 예
const user: User = { name: 'John', age: 30 }
const users = [] as User[] // 빈 배열은 명시적 타입 지정

// ❌ 나쁜 예
const user: any = { name: 'John', age: 30 }
```

### 타입 정의 위치

- **공통 타입**: `src/types/index.ts`
- **컴포넌트 Props**: 컴포넌트 파일 내부에 interface로 정의
- **API 응답 타입**: `src/types/api.ts` (향후 추가 예정)

```typescript
// src/types/index.ts
export interface Post {
  id: string
  title: string
  content: string
  category: string
  tags: string[]
  published: string
  status: 'draft' | 'published'
}

// 컴포넌트 파일 내부
interface PostCardProps {
  post: Post
  onClick?: () => void
}
```

## 파일 및 모듈 구조

### 경로 별칭

- **`@/*` 사용**: 절대 경로로 import
- **상대 경로 지양**: 같은 폴더가 아니면 @/ 사용

```typescript
// ✅ 좋은 예
import { Button } from '@/components/ui/button'
import { siteConfig } from '@/config/site'

// ❌ 나쁜 예
import { Button } from '../../../components/ui/button'
```

### Export/Import 규칙

- **Named Export 사용**: 컴포넌트는 named export
- **Default Export 지양**: 페이지 컴포넌트(app/ 폴더)를 제외하고 사용 지양

```typescript
// ✅ 좋은 예
export function Header() {}

// ❌ 나쁜 예 (컴포넌트 파일)
export default Header
```

## 주요 파일 상호작용 표준

### 사이트 설정 변경 시

**다음 파일들을 함께 수정해야 합니다:**

1. **`config/site.ts`**: 사이트 이름, 설명, URL 수정
2. **`app/layout.tsx`**: metadata 확인 (siteConfig를 자동으로 참조하므로 대부분 수정 불필요)

```typescript
// config/site.ts 수정 시
export const siteConfig = {
  name: '개인 블로그', // 여기만 수정하면
  description: 'Notion 기반 기술 블로그',
  // ...
}

// app/layout.tsx는 자동으로 반영됨 (수정 불필요)
export const metadata: Metadata = {
  title: {
    default: siteConfig.name, // ✅ 자동 반영
    template: `%s | ${siteConfig.name}`,
  },
}
```

### 네비게이션 변경 시

**다음 파일들을 함께 수정해야 합니다:**

1. **`config/navigation.ts`**: mainNav 배열 수정
2. **`components/organisms/header.tsx`**: 자동 반영 (수정 불필요)
3. **`components/organisms/mobile-nav.tsx`**: 자동 반영 (수정 불필요)

```typescript
// config/navigation.ts 수정
export const mainNav: NavItem[] = [
  { href: '/', label: '홈', icon: Home },
  { href: '/posts', label: '블로그', icon: FileText }, // 새 메뉴 추가
]
// Header와 MobileNav는 이 배열을 자동으로 반영
```

### 새 페이지 추가 시

**다음 단계를 순서대로 진행:**

1. **`app/[page-name]/page.tsx`** 생성
2. **`config/navigation.ts`**에 경로 추가 (네비게이션에 노출할 경우)
3. 메타데이터가 필요한 경우 페이지에 `generateMetadata()` 추가

### Provider 추가 시

**다음 파일들을 함께 수정:**

1. **`providers/[new-provider].tsx`** 생성
2. **`providers/index.tsx`**에 새 Provider 추가

```typescript
// providers/new-provider.tsx 생성 후
// providers/index.tsx 수정
export function Providers({ children }: ProvidersProps) {
  return (
    <QueryProvider>
      <ThemeProvider>
        <NewProvider>{children}</NewProvider> {/* 추가 */}
      </ThemeProvider>
    </QueryProvider>
  )
}
```

## Notion 블로그 구현 표준

### Notion API 연동

**다음 디렉토리 구조를 생성해야 합니다:**

```
src/lib/notion/
├── client.ts          # Notion Client 초기화
├── database.ts        # 데이터베이스 조회 함수
└── blocks.ts          # 블록 파싱 및 렌더링
```

**환경 변수 설정:**
- `.env.local`에 `NOTION_API_KEY`, `NOTION_DATABASE_ID` 추가
- `.env.example` 파일에 템플릿 추가

### API 라우트 구조

```
src/app/api/
├── posts/
│   ├── route.ts       # GET /api/posts (목록)
│   └── [id]/
│       └── route.ts   # GET /api/posts/[id] (상세)
```

### 타입 정의

**`src/types/notion.ts` 파일 생성 필수:**

```typescript
export interface Post {
  id: string
  title: string
  category: string
  tags: string[]
  published: string
  status: 'draft' | 'published'
  preview?: string
}

export interface NotionPage {
  // Notion API 응답 타입
}
```

## AI 의사결정 표준

### 컴포넌트 배치 결정

- **단일 UI 요소** → `components/ui/` (shadcn/ui 사용)
- **2-3개 UI 조합** → `components/molecules/`
- **페이지 섹션** → `components/organisms/`

### 상태 관리 선택

- **단일 컴포넌트 내부** → useState
- **여러 컴포넌트 공유** → Zustand
- **API 데이터** → TanStack Query

### 스타일링 우선순위

1. **Tailwind 유틸리티 클래스** (최우선)
2. **CSS 변수** (테마 관련)
3. **globals.css** (전역 스타일)
4. ~~인라인 스타일~~ (절대 금지)

## 금지 사항

### ⛔ 절대 하지 말아야 할 것

1. **any 타입 사용**
   ```typescript
   // ❌
   const data: any = fetchData()
   ```

2. **components/ui/ 수동 수정**
   ```typescript
   // ❌ components/ui/button.tsx 직접 수정
   ```

3. **인라인 스타일 사용**
   ```typescript
   // ❌
   <div style={{ color: 'red' }}>
   ```

4. **영어로 주석/커밋 작성**
   ```typescript
   // ❌ Fetch user data
   // ✅ 사용자 데이터 조회
   ```

5. **하드코딩된 설정값**
   ```typescript
   // ❌
   <title>My Blog</title>

   // ✅
   <title>{siteConfig.name}</title>
   ```

6. **상대 경로로 import** (같은 폴더 제외)
   ```typescript
   // ❌
   import { Button } from '../../../components/ui/button'

   // ✅
   import { Button } from '@/components/ui/button'
   ```

7. **3칸 이상 들여쓰기**
   ```typescript
   // ❌
   function example() {
      const x = 1 // 3칸
   }

   // ✅
   function example() {
     const x = 1 // 2칸
   }
   ```

8. **클라이언트 컴포넌트에 'use client' 지시어 누락**
   ```typescript
   // ❌ (useState 사용하는데 'use client' 없음)
   import { useState } from 'react'
   export function Component() {
     const [state, setState] = useState('')
   }

   // ✅
   'use client'
   import { useState } from 'react'
   export function Component() {
     const [state, setState] = useState('')
   }
   ```

## 개발 워크플로우

### 새 기능 개발 순서

1. **타입 정의** (types/)
2. **API 또는 유틸리티 함수** (lib/)
3. **UI 컴포넌트** (components/)
4. **페이지 통합** (app/)
5. **테스트 및 확인**

### 코드 작성 전 체크리스트

- [ ] 수정할 파일이 정확한가?
- [ ] 다른 파일도 함께 수정해야 하는가? (config/site.ts ↔ layout.tsx 등)
- [ ] any 타입을 사용하지 않았는가?
- [ ] 클라이언트 컴포넌트에 'use client'를 추가했는가?
- [ ] Tailwind 클래스를 사용했는가?
- [ ] 주석과 커밋 메시지가 한국어인가?

### 문제 해결 우선순위

1. **기존 코드 패턴 참조**: 같은 종류의 파일 확인
2. **config 파일 확인**: 설정 변경으로 해결 가능한지 확인
3. **공식 문서 참조**: Next.js, shadcn/ui, Tailwind 문서
4. **새 파일/함수 생성**: 기존 패턴으로 해결 불가능한 경우에만

## 참고 문서

- **프로젝트 계획**: `docs/PRD.md`
- **개발 로드맵**: `docs/ROADMAP.md`
- **Next.js 공식 문서**: https://nextjs.org/docs
- **shadcn/ui 문서**: https://ui.shadcn.com
- **Tailwind CSS v4 문서**: https://tailwindcss.com
- **Notion API**: https://developers.notion.com

---

**이 문서는 AI Agent를 위한 개발 가이드입니다. 모든 규칙은 반드시 준수해야 합니다.**
