# Frontend Architecture Pattern - FSD Lite

*Sveltekit* 프레임워크로 개발 시 활용하는 디자인 패턴


## 대상 에이전트
frontend

## 용어 설명

FSD - Feature Sliced Design
Sveltekit - Svelte 전용 Meta Framework

## FSD-Lite 패턴
기존 Sveltekit 의 `lib`, `routes` 폴더 구성 중 핵심적인 routes 폴더만 유지하고 FSD 의 계층을 도입


### 기존 FSD 와 비교

> 기존 FSD 아키텍쳐

```
레이어 구조 (상위 → 하위 의존 허용)
┌───────────────────────────────────────────────┐
│ app      - 앱 초기화, 라우팅 등                    │
├───────────────────────────────────────────────┤
│ pages      - 페이지 구성                         │
├───────────────────────────────────────────────┤
│ widgets     - 복합 UI 블록                      │
├───────────────────────────────────────────────┤
│ features    - 사용자 시나리오                     │
├───────────────────────────────────────────────┤
│ entities    - 비즈니스 엔티티                     │
├───────────────────────────────────────────────┤
│ shared      - 재사용 가능 코드                    │
└───────────────────────────────────────────────┘
```

> FSD-Lite 아키텍쳐

```
레이어 구조 (상위 → 하위 의존 허용)
┌───────────────────────────────────────────────┐
│ routes      - 앱 초기화, 라우팅, 페이지 구성         │
├───────────────────────────────────────────────┤
│ widgets     - 복합 UI 블록                      │
├───────────────────────────────────────────────┤
│ features    - 사용자 시나리오                    │
├───────────────────────────────────────────────┤
│ entities    - 비즈니스 엔티티                     │
├───────────────────────────────────────────────┤
│ shared      - 재사용 가능 코드                    │
└───────────────────────────────────────────────┘
```

sveltekit의 파일 기반 라우트를 따르므로,
기존 FSD 아키텍쳐의 app과 pages 레이어는 routes에 병합됩니다.

각 레이어는 명확한 책임과 의존성 규칙을 가집니다.


### 레이어 설명

#### 1. **Routes Layer** (`routes/`)

- 애플리케이션 진입점 및 초기화
- 글로벌 스타일, 테마, 프로바이더 설정
- 파일 기반 최상위 라우팅
- 페이지 단위 작성
- Widgets와 Features를 조합하여 전체 화면 구성

#### 3. **Widgets Layer** (`widgets/`)

- 독립적인 UI 블록 (헤더, 푸터, 사이드바 등)
- 여러 Features를 조합 가능
- 예: `ribbon-menu`, `footer-bar`, `dock-component`

#### 4. **Features Layer** (`features/`)

- 사용자 중심 기능 (사용자 시나리오)
- 비즈니스 로직이 포함된 기능 단위
- 예: `panel-map`, `dialog-device`, `control-set-operation`

#### 5. **Entities Layer** (`entities/`)

- 비즈니스 엔티티 및 도메인 모델
- API 클라이언트, 데이터 모델, 비즈니스 로직
- 예: `military-symbol`, `operation-device`, `scenario`


#### 6. **Shared Layer** (`shared/`)

- Shared 레이어는 FSD의 Shared 레이어와 동일한 역할
  - Shared Layer 는 Slice 없이 Segment만 존재하며, 각 세그먼트는 Tree Shaking 을 위해 전체를 public api로 뽑지는 않음.
- 프로젝트 전체에서 재사용되는 코드
- UI 컴포넌트, 유틸리티, 타입, 상태 관리
- `ui/` - shadcn-svelte ui 컴포넌트 / 사용자 작성 ui 컴포넌트
- `lib/` - 유틸리티 함수 / 프로젝트 전역 공통 타입
- `hooks/` - 프로젝트 전역 공통 훅
- `stores/` - 프로젝트 전역 공통 store (Svelte/store)


## 개발 가이드

### 컴포넌트 추가

새로운 기능을 추가할 때는 FSD 레이어에 맞게 배치할것

layer 아래 slice 배치하기

```bash
# Feature 추가
src/features/
  └── feature-name/
      ├── ui/              # UI 컴포넌트
      ├── model/           # 상태 및 로직
      ├── api/             # API 호출
      └── index.ts         # Public API

# Entity 추가
src/entities/
  └── entity-name/
      ├── model/           # 데이터 모델
      ├── api/             # API 클라이언트
      ├── ui/              # 엔티티 UI
      └── index.ts         # Public API

# Widget 추가
src/widgets/
  └── widget-name/
      ├── model/           # 데이터 모델
      ├── api/             # API 클라이언트
      ├── ui/              # 엔티티 UI
      └── index.ts         # Public API
```

#### Shared 레이어의 특이성

Shared 레이어는 Slice 없이 Segment만 존재함

```bash
src/shared/
  └── ui/
      ├── select/                               # UI 요소 'Select' 모음
      │   ├── select-content.svelte             # 컴포넌트 'SelectContent' 구현체 
      │   ├── select-group-heading.svelte       # 컴포넌트 'SelectGroupHeading' 구현체 
      │   ├── select-group.svelte               # 컴포넌트 'SelectGroup' 구현체 
      │   ├── select-item.svelte                # 컴포넌트 'SelectItem' 구현체
      │   ├── select-label.svelte               # 컴포넌트 'SelectLabel' 구현체
      │   ├── select-portal.svelte              # 컴포넌트 'SelectPortal' 구현체 
      │   ├── select-scroll-down-button.svelte  # 컴포넌트 'SelectScrollDownButton' 구현체
      │   ├── select-scroll-up-button.svelte    # 컴포넌트 'SelectScrollUpButton' 구현체
      │   ├── select-separator.svelte           # 컴포넌트 'SelectSeparator' 구현체
      │   ├── select-trigger.svelte             # 컴포넌트 'SelectTrigger' 구현체 
      │   ├── select.svelte                     # 컴포넌트 'Select' 구현체
      │   └── index.ts                          # UI 컴포넌트 단위의 Public API
      └── button/                               # UI 요소 'Button' 모음
          ├── button.svelte                     # 컴포넌트 'Button' 구현체
          └── index.ts                          # Public API
```

번들링 시 Tree Shaking 을 위해 각 세그먼트 내 모듈을 따로 import 하도록 해야함

Shared layer 내 각 segment 에 public api 는 사용을 지양할것.



```svelte
<script lang="ts">
    import { Button } from '@/shared/ui/button';

</script>

<div class="flex flex-col">
    <Button>버튼</Button>
</div>
```




## 명명규칙

각 스벨트 파일은 kebab-case 로 파일명을 입력해야 하며, import/export 시에는 Pascal case로 명시해주어야 합니다.


**주의사항**

> **svelte 특성상 명시적 Export 는 import하는 다른 Svelte 파일에서 일어남.**


### public api 로 내보내는 경우
명시적 import를 위한 export name 을 각 slice의 public api에 명시해줘야 함

```ts
import MyComponent from './ui/my-component.svelte';
export { MyComponent }

```

### 한 slice 내에서 import 하는 경우
```svelte
<script lang="ts">
    import MyComponent from './my-component.svelte';
</script>

<MyComponent>

</MyComponent>
```


## 타입 관련 규칙

모든 프로젝트 내 `svelte` 파일은 타입스크립트로 작성되며, 
Svelte 5 의 `Runes` 모드를 사용하는 것을 전제로 함.

```svelte
<script lang="ts">
    type MyProps = {
        aaa: string;
        bbb: number;
        ccc?: bool;
    }

    let { aaa, bbb, ccc=$bindable(false) }: MyProps = $props()
</script>
```

