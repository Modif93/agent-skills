# Feature-Sliced Design

# Overview

Feature-Sliced Design (FSD) 는 프론트엔드 애플리케이션의 코드를 구조화하기 위한 아키텍처 방법론입니다.<br /><!-- -->이 방법론의 목적은 **요구사항이 바뀌어도 코드 구조가 무너지지 않고, 새 기능을 쉽게 추가할 수 있는 프로젝트를 만드는 것**입니다.<br /><!-- -->FSD는 코드를 **얼마나 많은 책임을 가지는지**와 **다른 모듈에 얼마나 의존하는지**에 따라 계층화합니다.

FSD는 단순한 폴더 규칙이 아닙니다.<br /><!-- -->실제 개발 환경에서 구조를 설계하고 유지하기 위한 도구도 함께 제공합니다.

* [Steiger](https://github.com/feature-sliced/steiger) — 프로젝트 구조가 FSD 기준에 맞는지 검사합니다.
* [Awesome](https://github.com/feature-sliced/awesome?tab=readme-ov-file#tools) — FSD 예제와 도구를 모아둔 참고 리스트입니다.
* [예제 모음](/kr/examples.md) — 다양한 프로젝트에서 사용된 폴더 구조 예시를 볼 수 있습니다.

## 내 프로젝트에 적합할까요?[​](#is-it-right-for-me "해당 헤딩으로 이동")

FSD는 웹, 모바일, 데스크톱 등 **프론트엔드 애플리케이션을 만드는 프로젝트에 잘 어울립니다.**<br /><!-- -->단순한 라이브러리보다는 **애플리케이션**에 더 적합합니다.

그리고 특정 언어나 프레임워크에 제한이 없고, Monorepo 환경에서도 단계적으로 적용할 수 있습니다.

> 지금 구조에 특별한 문제가 없다면 굳이 바꿀 필요는 없습니다.<br /><!-- -->하지만 다음과 같은 상황이라면 FSD가 도움이 될 수 있습니다:
>
> * 프로젝트가 커지면서 구조가 얽히고, 유지보수 속도가 느려졌을 때
> * 새로 합류한 팀원이 폴더 구조를 이해하기 힘들어할 때

다만 모든 프로젝트가 FSD에 꼭 맞는 것은 아닙니다.<br /><!-- -->예시로 각 페이지가 독립적인 특성을 가진 프로젝트에서는 오히려 구조가 복잡해질 수 있습니다.<br /><!-- -->따라서 도입 전에는 **파일럿 프로젝트로 먼저 검증해보는 것**을 적극 추천합니다.

구조를 전환하기로 했다면 [Migration 가이드](/kr/docs/guides/migration/from-custom.md)를 참고하세요.

## 구조 예시[​](#basic-example "해당 헤딩으로 이동")

간단한 FSD 구조는 다음과 같습니다:

```
- 📁 app
- 📁 pages
- 📁 shared
```

이 상위 폴더들이 **Layer**입니다.<br /><!-- -->Layer는 표준화된 이름을 가지며, 각각 명확한 역할을 담당합니다.

```
- 📂 app
   - 📁 routes
   - 📁 analytics
- 📂 pages
   - 📁 home
   - 📂 article-reader
      - 📁 ui
      - 📁 api
   - 📁 settings
- 📂 shared
   - 📁 ui
   - 📁 api
```

📂 pages 내부의 *home*, *article-reader*, *settings*는 **Slice**입니다.<br /><!-- -->Slice는 비즈니스 도메인(이 예시에서는 각 페이지) 단위로 코드를 구분합니다.

각 Slice 안에는 ui, api, model 등의 **Segment**가 있습니다.<br /><!-- -->Segment는 코드의 역할이나 기능에 따라 분류됩니다.

* **ui** - UI Components
* **api** - REST/GraphQL Client, Fetchers
* **model** - State, Types, Selectors

예를 들어 UI 구성 요소, 서버 연동 등이 이에 해당합니다.<br /><!-- -->동일한 구조는 app과 shared Layer에도 적용할 수 있습니다.

## 개념[​](#concepts "해당 헤딩으로 이동")

FSD는 다음과 같은 3단계 계층 구조를 따릅니다:

![아래에 설명된 FSD 개념의 계층 구조](/kr/assets/images/visual_schema-e826067f573946613dcdc76e3f585082.jpg)

위 다이어그램은 FSD의 계층 구조를 시각적으로 보여줍니다.<br />세 개의 수직 블록 그룹은 각각 **Layer**, **Slice**, **Segment**를 나타냅니다.

왼쪽의 Layer 블록에는 `app`, `processes`, `pages`, `widgets`, `features`, `entities`, `shared`가 포함됩니다.

예를 들어, `entities` Layer 안에는 여러 개의 Slice가 존재하며, 예시로는 `user`, `post`, `comment` 등이 있습니다.

Slice는 비즈니스 도메인별(user, post, comment)로 나뉘며, 각 Slice 안의 Segment들은 코드의 역할(예: UI, 데이터, 상태) 에 따라 구성됩니다.<br />예시로 `post` Slice에는 `ui`, `model`, `api` Segment가 포함됩니다.

### Layer[​](#layers "해당 헤딩으로 이동")

Layer는 모든 FSD 프로젝트의 표준 최상위 폴더입니다.

1. **App** - Routing, Entrypoint, Global Styles, Provider 등 앱을 실행하는 모든 요소
2. **Processes** - 더 이상 사용되지 않음
3. **Pages** - Route 기준으로 구성된 주요 화면 단위
4. **Widgets** - 크고 독립적으로 동작하는 UI 구성 단위, 일반적으로 하나의 완결된 화면 기능(use case)을 제공합니다.
5. **Features** - 사용자에게 비즈니스 가치를 제공하는 액션을 구현한 재사용 가능한 제품 기능 단위
6. **Entities** - 프로젝트가 다루는 비즈니스 Entity
7. **Shared** - 모든 Layer에서 재사용되는 코드(라이브러리, 유틸리티 등)

**App/Shared** Layer는 Slice 없이 Segment로 구성됩니다.<br /><!-- -->상위 Layer는 자신보다 하위 Layer를 참조 할 수 있지만, 하위 Layer가 상위 Layer를 참조하는 것은 허용되지 않습니다.<br /><!-- -->예를 들어 pages는 features나 entities의 모듈을 참조할 수 있지만, features가 pages를 참조하는 것은 금지됩니다.

### Slice[​](#slices "해당 헤딩으로 이동")

Slice는 Layer 내부를 비즈니스 도메인별로 나눕니다.<br /><!-- -->이름/개수에 제한이 없으며, 같은 Layer 내 다른 Slice를 참조할 수 없습니다.<br /><!-- -->이 규칙이 높은 응집도와 낮은 결합도를 보장합니다.

### Segment[​](#segments "해당 헤딩으로 이동")

Slice와 App/Shared Layer는 Segment로 세분화되어, 코드의 역할(예: UI, 데이터 처리, 상태 관리 등)에 따라 코드를 그룹화합니다.<br /><!-- -->일반적으로 다음과 같은 Segment를 사용합니다

* `ui` - UI components, date formatter, styles 등 UI 표현과 직접 관련된 코드
* `api` - request functions, data types, mappers 등 백엔드 통신 및 데이터 로직
* `model` - schema, interfaces, store, business logic 등 애플리케이션 도메인 모델
* `lib` - 해당 Slice에서 여러 모듈이 함께 사용하는 공통 library code
* `config` - configuration files, feature flags 등 환경/기능 설정

대부분의 Layer에서는 위 다섯 Segment로 충분합니다.<br /><!-- -->필요하다면 App 또는 Shared Layer에서만 추가 Segment를 정의하세요.

## 장점[​](#advantages "해당 헤딩으로 이동")

FSD 구조를 사용하면 다음과 같은 장점을 얻을 수 있습니다:

**일관성**<br /><!-- -->구조가 표준화되어 팀 간 협업과 신규 멤버 온보딩이 쉬워집니다.

**격리성**<br /><!-- -->Layer와 Slice 간 의존성을 제한하여, 특정 모듈만 안전하게 수정할 수 있습니다.

**재사용 범위 제어**<br /><!-- -->재사용 가능한 코드를 필요한 범위에서만 활용할 수 있어, **DRY** 원칙과 실용성을 균형 있게 유지합니다.

**도메인 중심 구조**<br /><!-- -->비즈니스 용어 기반의 구조로 되어 있어, 전체 코드를 몰라도 특정 기능을 독립적으로 구현할 수 있습니다.

## 점진적 도입[​](#incremental-adoption "해당 헤딩으로 이동")

기존 프로젝트에 FSD를 도입하는 방법:

1. `app`, `shared` Layer를 먼저 정리하며 기반을 다집니다.
2. 기존 UI를 `widgets`, `pages` Layer로 분배합니다. 이 과정에서 FSD 규칙을 위반해도 괜찮습니다.
3. Import 위반을 하나씩 해결하면서, 코드에서 로직을 분리해 `entities`와 `features`로 옮깁니다.

> 도입 단계에서는 새로운 대규모 Entity나 복잡한 기능을 추가하지 않는 것이 좋습니다.<br /><!-- -->구조를 안정적으로 정리하는 데 집중하는 것이 우선입니다.<br /><!-- -->자세한 절차는 [Migration 가이드](/kr/docs/guides/migration/from-custom.md)를 참고하세요.

## 다음 단계[​](#next-steps "해당 헤딩으로 이동")

* [Tutorial](/kr/docs/get-started/tutorial.md)을 통해 FSD 방식의 사고를 익혀보세요.
* 다양한 [예제](/kr/examples.md)를 통해 실제 프로젝트 구조를 살펴보세요.
* 궁금한 점은 [Telegram 커뮤니티](https://t.me/feature_sliced)에서 질문해보세요.


---

# Tutorial

## Part 1. 설계[​](#part-1-설계 "해당 헤딩으로 이동")

이 튜토리얼에서는 Real World App이라고도 알려진 Conduit를 살펴보겠습니다. Conduit는 기본적인 [Medium](https://medium.com/) 클론입니다 - 글을 읽고 쓸 수 있으며 다른 사람의 글에 댓글을 달 수 있습니다.

![Conduit home page](/kr/assets/images/realworld-feed-anonymous-8cbba45f488931979f6c8da8968ad685.jpg)

이 애플리케이션은 매우 작은 애플리케이션이므로 과도한 분해를 피하고 간단하게 유지할 것입니다. 전체 애플리케이션이 세 개의 레이어인 **App**, **Pages**, 그리고 **Shared**에 맞춰 들어갈 것입니다. 그렇지 않다면 우리는 계속해서 추가적인 레이어를 도입할 것입니다. 준비되셨나요?

### 먼저 페이지를 나열해 봅시다.[​](#먼저-페이지를-나열해-봅시다 "해당 헤딩으로 이동")

위의 스크린샷을 보면 최소한 다음과 같은 페이지들이 있다고 가정할 수 있습니다:

* 홈 (글 피드)
* 로그인 및 회원가입
* 글 읽기
* 글 편집기
* 사용자 프로필 보기
* 사용자 프로필 편집 (사용자 설정)

이 페이지들 각각은 Pages *레이어*의 독립된 *슬라이스*가 될 것입니다. 개요에서 언급했듯이 슬라이스는 단순히 레이어 내의 폴더이고, 레이어는 `pages`와 같은 미리 정의된 이름을 가진 폴더일 뿐입니다.

따라서 우리의 Pages 폴더는 다음과 같이 보일 것입니다.

```
📂 pages/
  📁 feed/
  📁 sign-in/
  📁 article-read/
  📁 article-edit/
  📁 profile/
  📁 settings/
```

Feature-Sliced Design이 규제되지 않은 코드 구조와 다른 주요 차이점은 페이지들이 서로를 참조할 수 없다는 것입니다. 즉, 한 페이지가 다른 페이지의 코드를 가져올 수 없습니다. 이는 **레이어의 import 규칙** 때문입니다.

*슬라이스의 모듈은 엄격히 아래에 있는 레이어에 위치한 다른 슬라이스만 가져올 수 있습니다.*

이 경우 페이지는 슬라이스이므로, 이 페이지 내의 모듈(파일)은 같은 레이어인 Pages가 아닌 아래 레이어의 코드만 참조할 수 있습니다.

### 피드 자세히 보기[​](#피드-자세히-보기 "해당 헤딩으로 이동")

![Anonymous user’s perspective](/kr/assets/images/realworld-feed-anonymous-8cbba45f488931979f6c8da8968ad685.jpg)

*익명 사용자의 관점*

![Authenticated user’s perspective](/kr/assets/images/realworld-feed-authenticated-15427d9ff7baae009b47b501bee6c059.jpg)

*인증된 사용자의 관점*

피드 페이지에는 세 가지 동적 영역이 있습니다.

1. 로그인 여부를 나타내는 로그인 링크
2. 피드에서 필터링을 트리거하는 태그 목록
3. 좋아요 버튼이 있는 하나/두 개의 글 피드

로그인 링크는 모든 페이지에 공통적인 헤더의 일부이므로 나중에 따로 다루겠습니다.

#### 태그 목록[​](#태그-목록 "해당 헤딩으로 이동")

태그 목록을 만들기 위해서는 사용 가능한 태그를 가져오고, 각 태그를 칩으로 렌더링하고, 선택된 태그를 클라이언트 측 저장소에 저장해야 합니다. 이러한 작업들은 각각 "API 상호작용", "사용자 인터페이스", "저장소" 카테고리에 속합니다. Feature-Sliced Design에서는 코드를 *세그먼트*를 사용하여 목적별로 분리합니다. 세그먼트는 슬라이스 내의 폴더이며, 목적을 설명하는 임의의 이름을 가질 수 있지만, 일부 목적은 너무 일반적이어서 특정 세그먼트 이름에 대한 규칙이 있습니다.

* 📂 `api/` 백엔드 상호작용
* 📂 `ui/` 렌더링과 외관을 다루는 코드
* 📂 `model/` 저장소와 비즈니스 로직
* 📂 `config/` 기능 플래그, 환경 변수 및 기타 구성 형식

태그를 가져오는 코드는 `api`에, 태그 컴포넌트는 `ui`에, 저장소 상호작용은 `model`에 배치할 것입니다.

#### 글[​](#글 "해당 헤딩으로 이동")

같은 그룹화 원칙을 사용하여 글 피드를 같은 세 개의 세그먼트로 분해할 수 있습니다.

* 📂 `api/`: 좋아요 수가 포함된 페이지네이션된 글 가져오기

* 📂 `ui/`:

  <!-- -->

  * 태그가 선택된 경우 추가 탭을 렌더링할 수 있는 탭 목록
  * 개별 글
  * 기능적 페이지네이션

* 📂 `model/`: 현재 로드된 글과 현재 페이지의 클라이언트 측 저장소 (필요한 경우)

### 일반적인 코드 재사용[​](#일반적인-코드-재사용 "해당 헤딩으로 이동")

대부분의 페이지는 의도가 매우 다르지만, 앱 전체에 걸쳐 일부 요소는 동일하게 유지됩니다. 예를 들어, 디자인 언어를 준수하는 UI 키트나 모든 것이 동일한 인증 방식으로 REST API를 통해 수행되는 백엔드의 규칙 등이 있습니다. 슬라이스는 격리되도록 설계되었기 때문에, 코드 재사용은 더 낮은 계층인 **Shared**에 의해 촉진됩니다.

Shared는 슬라이스가 아닌 세그먼트를 포함한다는 점에서 다른 계층과 다릅니다. 이런 면에서 Shared 계층은 계층과 슬라이스의 하이브리드로 생각할 수 있습니다.

일반적으로 Shared의 코드는 미리 계획되지 않고 개발 중에 추출됩니다. 실제로 어떤 코드 부분이 공유되는지는 개발 중에만 명확해지기 때문입니다. 그러나 어떤 종류의 코드가 자연스럽게 Shared에 속하는지 머릿속에 메모해 두는 것은 여전히 도움이 됩니다.

* 📂 `ui/` — UI 키트, 비즈니스 로직이 없는 순수한 UI. 예: 버튼, 모달 대화 상자, 폼 입력.
* 📂 `api/` — 요청 생성 기본 요소(예: 웹의 `fetch()`)에 대한 편의 래퍼 및 선택적으로 백엔드 사양에 따라 특정 요청을 트리거하는 함수.
* 📂 `config/` — 환경 변수 파싱
* 📂 `i18n/` — 언어 지원에 대한 구성
* 📂 `router/` — 라우팅 기본 요소 및 라우트 상수

이는 Shared의 세그먼트 이름의 몇 가지 예시일 뿐이며, 이 중 일부를 생략하거나 자신만의 세그먼트를 만들 수 있습니다. 새로운 세그먼트를 만들 때 기억해야 할 유일한 중요한 점은 세그먼트 이름이 **본질(무엇인지)이 아닌 목적(왜)을 설명해야 한다**는 것입니다. "components", "hooks", "modals"과 같은 이름은 이 파일들이 무엇인지는 설명하지만 내부 코드를 탐색하는 데 도움이 되지 않기 때문에 사용해서는 안 됩니다. 이는 팀원들이 이러한 폴더의 모든 파일을 파헤쳐야 하며, 관련 없는 코드를 가까이 유지하게 되어 리팩토링의 영향을 받는 코드 영역이 넓어지고 결과적으로 코드 리뷰와 테스트를 더 어렵게 만듭니다.

### 엄격한 공개 API 정의[​](#엄격한-공개-api-정의 "해당 헤딩으로 이동")

Feature-Sliced Design의 맥락에서 *공개 API*라는 용어는 슬라이스나 세그먼트가 프로젝트의 다른 모듈에서 가져올 수 있는 것을 선언하는 것을 의미합니다. 예를 들어, JavaScript에서는 슬라이스의 다른 파일에서 객체를 다시 내보내는 `index.js` 파일일 수 있습니다. 이를 통해 외부 세계와의 계약(즉, 공개 API)이 동일하게 유지되는 한 슬라이스 내부의 코드를 자유롭게 리팩토링할 수 있습니다.

슬라이스가 없는 Shared 계층의 경우, Shared의 모든 것에 대한 단일 인덱스를 정의하는 것과 반대로 각 세그먼트에 대해 별도의 공개 API를 정의하는 것이 일반적으로 더 편리합니다. 이렇게 하면 Shared에서의 가져오기가 자연스럽게 의도별로 구성됩니다. 슬라이스가 있는 다른 계층의 경우 반대가 사실입니다 — 일반적으로 슬라이스당 하나의 인덱스를 정의하고 슬라이스가 외부 세계에 알려지지 않은 자체 세그먼트 세트를 결정하도록 하는 것이 더 실용적입니다. 다른 계층은 일반적으로 내보내기가 훨씬 적기 때문입니다.

우리의 슬라이스/세그먼트는 서로에게 다음과 같이 나타날 것입니다.

```
📂 pages/
  📂 feed/
    📄 index
  📂 sign-in/
    📄 index
  📂 article-read/
    📄 index
  📁 …
📂 shared/
  📂 ui/
    📄 index
  📂 api/
    📄 index
  📁 …
```

`pages/feed`나 `shared/ui`와 같은 폴더 내부의 내용은 해당 폴더에만 알려져 있으며, 다른 파일은 이러한 폴더의 내부 구조에 의존해서는 안 됩니다.

### UI의 큰 재사용 블록[​](#ui의-큰-재사용-블록 "해당 헤딩으로 이동")

앞서 모든 페이지에 나타나는 헤더를 다시 살펴보기로 했습니다. 모든 페이지에서 처음부터 다시 만드는 것은 비실용적이므로 재사용하고 싶을 것입니다. 우리는 이미 코드 재사용을 용이하게 하는 Shared를 가지고 있지만, Shared에 큰 UI 블록을 넣는 데는 주의할 점이 있습니다 — Shared 계층은 위의 계층에 대해 알지 못해야 합니다.

Shared와 Pages 사이에는 Entities, Features, Widgets의 세 가지 다른 계층이 있습니다. 일부 프로젝트는 이러한 계층에 큰 재사용 가능한 블록에 필요한 것이 있을 수 있으며, 이는 해당 재사용 가능한 블록을 Shared에 넣을 수 없다는 것을 의미합니다. 그렇지 않으면 상위 계층에서 가져오게 되어 금지됩니다. 이것이 Widgets 계층이 필요한 이유입니다. Widgets는 Shared, Entities, Features 위에 위치하므로 이들 모두를 사용할 수 있습니다.

우리의 경우, 헤더는 매우 간단합니다 — 정적 로고와 최상위 탐색입니다. 탐색은 사용자가 현재 로그인했는지 여부를 확인하기 위해 API에 요청을 해야 하지만, 이는 `api` 세그먼트에서 간단한 가져오기로 처리할 수 있습니다. 따라서 우리는 헤더를 Shared에 유지할 것입니다.

### 폼이 있는 페이지 자세히 보기[​](#폼이-있는-페이지-자세히-보기 "해당 헤딩으로 이동")

읽기가 아닌 편집을 위한 페이지도 살펴보겠습니다.

![Conduit post editor](/kr/assets/images/realworld-editor-authenticated-10de4d01479270886859e08592045b1e.jpg)

간단해 보이지만, 폼 유효성 검사, 오류 상태, 데이터 지속성 등 아직 탐구하지 않은 애플리케이션 개발의 여러 측면을 포함하고 있습니다.

이 페이지를 만들려면 Shared에서 일부 입력과 버튼을 가져와 이 페이지의 `ui` 세그먼트에서 폼을 구성할 것입니다. 그런 다음 `api` 세그먼트에서 백엔드에 글을 생성하는 변경 요청을 정의할 것입니다.

요청을 보내기 전에 유효성을 검사하려면 유효성 검사 스키마가 필요하며, 이를 위한 좋은 위치는 데이터 모델이기 때문에 `model` 세그먼트입니다. 여기서 오류 메시지를 생성하고 `ui` 세그먼트의 다른 컴포넌트를 사용하여 표시할 것입니다.

사용자 경험을 개선하기 위해 우발적인 데이터 손실을 방지하기 위해 입력을 지속시킬 수도 있습니다. 이것도 `model` 세그먼트의 작업입니다.

### 요약[​](#요약 "해당 헤딩으로 이동")

우리는 여러 페이지를 검토하고 애플리케이션의 예비 구조를 개략적으로 설명했습니다.

1. Shared layer

   <!-- -->

   1. `ui`는 재사용 가능한 UI 키트를 포함할 것입니다.
   2. `api`는 백엔드와의 기본적인 상호작용을 포함할 것입니다.
   3. 나머지는 필요에 따라 정리될 것입니다.

2. Pages layer — 각 페이지는 별도의 슬라이스입니다.

   <!-- -->

   1. `ui`는 페이지 자체와 모든 부분을 포함할 것입니다.
   2. `api`는 `shared/api`를 사용하여 더 특화된 데이터 가져오기를 포함할 것입니다.
   3. `model`은 표시할 데이터의 클라이언트 측 저장소를 포함할 수 있습니다.

이제 코드 작성을 시작해 봅시다!

## Part 2. 코드 작성[​](#part-2-코드-작성 "해당 헤딩으로 이동")

이제 설계를 완료했으니 실제로 코드를 작성해 봅시다. React와 [Remix](https://remix.run)를 사용할 것입니다.

이 프로젝트를 위한 템플릿이 준비되어 있습니다. GitHub에서 클론하여 시작하세요. <https://github.com/feature-sliced/tutorial-conduit/tree/clean>.

`npm install`로 의존성을 설치하고 `npm run dev`로 개발 서버를 시작하세요. <http://localhost:3000>을 열면 빈 앱이 보일 것입니다.

### 페이지 레이아웃[​](#페이지-레이아웃 "해당 헤딩으로 이동")

모든 페이지에 대한 빈 컴포넌트를 만드는 것부터 시작하겠습니다. 프로젝트에서 다음 명령을 실행하세요.

```
npx fsd pages feed sign-in article-read article-edit profile settings --segments ui
```

이렇게 하면 `pages/feed/ui/`와 같은 폴더와 모든 페이지에 대한 인덱스 파일인 `pages/feed/index.ts`가 생성됩니다.

### 피드 페이지 연결[​](#피드-페이지-연결 "해당 헤딩으로 이동")

애플리케이션의 루트 경로를 피드 페이지에 연결해 봅시다. `pages/feed/ui`에 `FeedPage.tsx` 컴포넌트를 만들고 다음 내용을 넣으세요:

pages/feed/ui/FeedPage.tsx

```tsx
export function FeedPage() {
  return (
    <div className="home-page">
      <div className="banner">
        <div className="container">
          <h1 className="logo-font">conduit</h1>
          <p>A place to share your knowledge.</p>
        </div>
      </div>
    </div>
  );
}
```

그런 다음 피드 페이지의 공개 API인 `pages/feed/index.ts` 파일에서 이 컴포넌트를 다시 내보내세요.

pages/feed/index.ts

```ts
export { FeedPage } from "./ui/FeedPage";
```

이제 루트 경로에 연결합니다. Remix에서 라우팅은 파일 기반이며, 라우트 파일은 `app/routes` 폴더에 있어 Feature-Sliced Design과 잘 맞습니다.

`app/routes/_index.tsx`에서 `FeedPage` 컴포넌트를 사용하세요.

app/routes/\_index.tsx

```tsx
import type { MetaFunction } from "@remix-run/node";
import { FeedPage } from "pages/feed";

export const meta: MetaFunction = () => {
  return [{ title: "Conduit" }];
};

export default FeedPage;
```

그런 다음 개발 서버를 실행하고 애플리케이션을 열면 Conduit 배너가 보일 것입니다!

![The banner of Conduit](/kr/assets/images/conduit-banner-a20e38edcd109ee21a8b1426d93a66b3.jpg)

### API 클라이언트[​](#api-클라이언트 "해당 헤딩으로 이동")

RealWorld 백엔드와 통신하기 위해 Shared에 편리한 API 클라이언트를 만들어 봅시다. 클라이언트를 위한 `api`와 백엔드 기본 URL과 같은 변수를 위한 `config`, 두 개의 세그먼트를 만드세요.

```
npx fsd shared --segments api config
```

그런 다음 `shared/config/backend.ts`를 만드세요.

shared/config/backend.ts

```ts
export { mockBackendUrl as backendBaseUrl } from "mocks/handlers";
```

shared/config/index.ts

```ts
export { backendBaseUrl } from "./backend";
```

RealWorld 프로젝트는 편리하게 [OpenAPI 사양](https://github.com/gothinkster/realworld/blob/main/api/openapi.yml)을 제공하므로, 클라이언트를 위한 자동 생성 타입을 활용할 수 있습니다. 추가 타입 생성기가 포함된 [`openapi-fetch` 패키지](https://openapi-ts.pages.dev/openapi-fetch/)를 사용할 것입니다.

다음 명령을 실행하여 최신 API 타입을 생성하세요.

```
npm run generate-api-types
```

이렇게 하면 `shared/api/v1.d.ts` 파일이 생성됩니다. 이 파일을 사용하여 `shared/api/client.ts`에 타입이 지정된 API 클라이언트를 만들 것입니다.

shared/api/client.ts

```ts
import createClient from "openapi-fetch";

import { backendBaseUrl } from "shared/config";
import type { paths } from "./v1";

export const { GET, POST, PUT, DELETE } = createClient<paths>({ baseUrl: backendBaseUrl });
```

shared/api/index.ts

```ts
export { GET, POST, PUT, DELETE } from "./client";
```

### 피드의 실제 데이터[​](#피드의-실제-데이터 "해당 헤딩으로 이동")

이제 백엔드에서 가져온 글을 피드에 추가할 수 있습니다. 글 미리보기 컴포넌트를 구현하는 것부터 시작하겠습니다.

다음 내용으로 `pages/feed/ui/ArticlePreview.tsx`를 만드세요.

pages/feed/ui/ArticlePreview\.tsx

```tsx
export function ArticlePreview({ article }) { /* TODO */ }
```

TypeScript를 사용하고 있으므로 글 객체에 타입을 지정하면 좋을 것 같습니다. 생성된 `v1.d.ts`를 살펴보면 글 객체가 `components["schemas"]["Article"]`을 통해 사용 가능한 것을 볼 수 있습니다. 그럼 Shared에 데이터 모델이 있는 파일을 만들고 모델을 내보내겠습니다.

shared/api/models.ts

```ts
import type { components } from "./v1";

export type Article = components["schemas"]["Article"];
```

shared/api/index.ts

```ts
export { GET, POST, PUT, DELETE } from "./client";

export type { Article } from "./models";
```

이제 글 미리보기 컴포넌트로 돌아가 데이터로 마크업을 채울 수 있습니다. 컴포넌트를 다음 내용으로 업데이트하세요.

pages/feed/ui/ArticlePreview\.tsx

```tsx
import { Link } from "@remix-run/react";
import type { Article } from "shared/api";

interface ArticlePreviewProps {
  article: Article;
}

export function ArticlePreview({ article }: ArticlePreviewProps) {
  return (
    <div className="article-preview">
      <div className="article-meta">
        <Link to={`/profile/${article.author.username}`} prefetch="intent">
          <img src={article.author.image} alt="" />
        </Link>
        <div className="info">
          <Link
            to={`/profile/${article.author.username}`}
            className="author"
            prefetch="intent"
          >
            {article.author.username}
          </Link>
          <span className="date" suppressHydrationWarning>
            {new Date(article.createdAt).toLocaleDateString(undefined, {
              dateStyle: "long",
            })}
          </span>
        </div>
        <button className="btn btn-outline-primary btn-sm pull-xs-right">
          <i className="ion-heart"></i> {article.favoritesCount}
        </button>
      </div>
      <Link
        to={`/article/${article.slug}`}
        className="preview-link"
        prefetch="intent"
      >
        <h1>{article.title}</h1>
        <p>{article.description}</p>
        <span>Read more...</span>
        <ul className="tag-list">
          {article.tagList.map((tag) => (
            <li key={tag} className="tag-default tag-pill tag-outline">
              {tag}
            </li>
          ))}
        </ul>
      </Link>
    </div>
  );
}
```

좋아요 버튼은 지금은 아무 작업도 하지 않습니다. 글 읽기 페이지를 만들고 좋아요 기능을 구현할 때 수정하겠습니다.

이제 글을 가져와서 이러한 카드를 여러 개 렌더링할 수 있습니다. Remix에서 데이터 가져오기는 *로더* — 페이지가 필요로 하는 것을 정확히 가져오는 서버 측 함수 — 를 통해 수행됩니다. 로더는 페이지를 대신하여 API와 상호 작용하므로 페이지의 `api` 세그먼트에 넣을 것입니다:

pages/feed/api/loader.ts

```ts
import { json } from "@remix-run/node";

import { GET } from "shared/api";

export const loader = async () => {
  const { data: articles, error, response } = await GET("/articles");

  if (error !== undefined) {
    throw json(error, { status: response.status });
  }

  return json({ articles });
};
```

페이지에 연결하려면 라우트 파일에서 `loader`라는 이름으로 내보내야 합니다.

pages/feed/index.ts

```ts
export { FeedPage } from "./ui/FeedPage";
export { loader } from "./api/loader";
```

app/routes/\_index.tsx

```tsx
import type { MetaFunction } from "@remix-run/node";
import { FeedPage } from "pages/feed";

export { loader } from "pages/feed";

export const meta: MetaFunction = () => {
  return [{ title: "Conduit" }];
};

export default FeedPage;
```

마지막 단계는 피드에 이러한 카드를 렌더링하는 것입니다. `FeedPage`를 다음 코드로 업데이트하세요.

pages/feed/ui/FeedPage.tsx

```tsx
import { useLoaderData } from "@remix-run/react";

import type { loader } from "../api/loader";
import { ArticlePreview } from "./ArticlePreview";

export function FeedPage() {
  const { articles } = useLoaderData<typeof loader>();

  return (
    <div className="home-page">
      <div className="banner">
        <div className="container">
          <h1 className="logo-font">conduit</h1>
          <p>A place to share your knowledge.</p>
        </div>
      </div>

      <div className="container page">
        <div className="row">
          <div className="col-md-9">
            {articles.articles.map((article) => (
              <ArticlePreview key={article.slug} article={article} />
            ))}
          </div>
        </div>
      </div>
    </div>
  );
}
```

### 태그로 필터링[​](#태그로-필터링 "해당 헤딩으로 이동")

태그와 관련해서는 백엔드에서 태그를 가져오고 현재 선택된 태그를 저장해야 합니다. 가져오기 방법은 이미 알고 있습니다 — 로더에서 또 다른 요청을 하면 됩니다. `remix-utils` 패키지에서 `promiseHash`라는 편리한 함수를 사용할 것입니다. 이 패키지는 이미 설치되어 있습니다.

로더 파일인 `pages/feed/api/loader.ts`를 다음 코드로 업데이트하세요.

pages/feed/api/loader.ts

```ts
import { json } from "@remix-run/node";
import type { FetchResponse } from "openapi-fetch";
import { promiseHash } from "remix-utils/promise";

import { GET } from "shared/api";

async function throwAnyErrors<T, O, Media extends `${string}/${string}`>(
  responsePromise: Promise<FetchResponse<T, O, Media>>,
) {
  const { data, error, response } = await responsePromise;

  if (error !== undefined) {
    throw json(error, { status: response.status });
  }

  return data as NonNullable<typeof data>;
}

export const loader = async () => {
  return json(
    await promiseHash({
      articles: throwAnyErrors(GET("/articles")),
      tags: throwAnyErrors(GET("/tags")),
    }),
  );
};
```

오류 처리를 일반 함수 `throwAnyErrors`로 추출했다는 점에 주목하세요. 꽤 유용해 보이므로 나중에 재사용할 수 있을 것 같습니다. 지금은 그냥 주목해 두겠습니다.

이제 태그 목록으로 넘어갑시다. 이는 상호작용이 가능해야 합니다 — 태그를 클릭하면 해당 태그가 선택되어야 합니다. Remix 규칙에 따라 URL 검색 매개변수를 선택된 태그의 저장소로 사용할 것입니다. 브라우저가 저장을 처리하게 하고 우리는 더 중요한 일에 집중하겠습니다.

`pages/feed/ui/FeedPage.tsx`를 다음 코드로 업데이트하세요.

pages/feed/ui/FeedPage.tsx

```tsx
import { Form, useLoaderData } from "@remix-run/react";
import { ExistingSearchParams } from "remix-utils/existing-search-params";

import type { loader } from "../api/loader";
import { ArticlePreview } from "./ArticlePreview";

export function FeedPage() {
  const { articles, tags } = useLoaderData<typeof loader>();

  return (
    <div className="home-page">
      <div className="banner">
        <div className="container">
          <h1 className="logo-font">conduit</h1>
          <p>A place to share your knowledge.</p>
        </div>
      </div>

      <div className="container page">
        <div className="row">
          <div className="col-md-9">
            {articles.articles.map((article) => (
              <ArticlePreview key={article.slug} article={article} />
            ))}
          </div>

          <div className="col-md-3">
            <div className="sidebar">
              <p>Popular Tags</p>

              <Form>
                <ExistingSearchParams exclude={["tag"]} />
                <div className="tag-list">
                  {tags.tags.map((tag) => (
                    <button
                      key={tag}
                      name="tag"
                      value={tag}
                      className="tag-pill tag-default"
                    >
                      {tag}
                    </button>
                  ))}
                </div>
              </Form>
            </div>
          </div>
        </div>
      </div>
    </div>
  );
} 
```

그런 다음 로더에서 `tag` 검색 매개변수를 사용해야 합니다. `pages/feed/api/loader.ts`의 `loader` 함수를 다음과 같이 변경하세요.

pages/feed/api/loader.ts

```ts
import { json, type LoaderFunctionArgs } from "@remix-run/node";
import type { FetchResponse } from "openapi-fetch";
import { promiseHash } from "remix-utils/promise";

import { GET } from "shared/api";

async function throwAnyErrors<T, O, Media extends `${string}/${string}`>(
  responsePromise: Promise<FetchResponse<T, O, Media>>,
) {
  const { data, error, response } = await responsePromise;

  if (error !== undefined) {
    throw json(error, { status: response.status });
  }

  return data as NonNullable<typeof data>;
}

export const loader = async ({ request }: LoaderFunctionArgs) => {
  const url = new URL(request.url);
  const selectedTag = url.searchParams.get("tag") ?? undefined;

  return json(
    await promiseHash({
      articles: throwAnyErrors(
        GET("/articles", { params: { query: { tag: selectedTag } } }),
      ),
      tags: throwAnyErrors(GET("/tags")),
    }),
  );
};
```

이게 전부입니다. `model` 세그먼트가 필요하지 않습니다. Remix는 꽤 깔끔하죠.

### 페이지네이션[​](#페이지네이션 "해당 헤딩으로 이동")

비슷한 방식으로 페이지네이션을 구현할 수 있습니다. 직접 시도해 보거나 아래 코드를 복사하세요. 어차피 당신을 판단할 사람은 없습니다.

pages/feed/api/loader.ts

```ts
import { json, type LoaderFunctionArgs } from "@remix-run/node";
import type { FetchResponse } from "openapi-fetch";
import { promiseHash } from "remix-utils/promise";

import { GET } from "shared/api";

async function throwAnyErrors<T, O, Media extends `${string}/${string}`>(
  responsePromise: Promise<FetchResponse<T, O, Media>>,
) {
  const { data, error, response } = await responsePromise;

  if (error !== undefined) {
    throw json(error, { status: response.status });
  }

  return data as NonNullable<typeof data>;
}

/** Amount of articles on one page. */
export const LIMIT = 20;

export const loader = async ({ request }: LoaderFunctionArgs) => {
  const url = new URL(request.url);
  const selectedTag = url.searchParams.get("tag") ?? undefined;
  const page = parseInt(url.searchParams.get("page") ?? "", 10);

  return json(
    await promiseHash({
      articles: throwAnyErrors(
        GET("/articles", {
          params: {
            query: {
              tag: selectedTag,
              limit: LIMIT,
              offset: !Number.isNaN(page) ? page * LIMIT : undefined,
            },
          },
        }),
      ),
      tags: throwAnyErrors(GET("/tags")),
    }),
  );
};
```

pages/feed/ui/FeedPage.tsx

```tsx
import { Form, useLoaderData, useSearchParams } from "@remix-run/react";
import { ExistingSearchParams } from "remix-utils/existing-search-params";

import { LIMIT, type loader } from "../api/loader";
import { ArticlePreview } from "./ArticlePreview";

export function FeedPage() {
  const [searchParams] = useSearchParams();
  const { articles, tags } = useLoaderData<typeof loader>();
  const pageAmount = Math.ceil(articles.articlesCount / LIMIT);
  const currentPage = parseInt(searchParams.get("page") ?? "1", 10);

  return (
    <div className="home-page">
      <div className="banner">
        <div className="container">
          <h1 className="logo-font">conduit</h1>
          <p>A place to share your knowledge.</p>
        </div>
      </div>

      <div className="container page">
        <div className="row">
          <div className="col-md-9">
            {articles.articles.map((article) => (
              <ArticlePreview key={article.slug} article={article} />
            ))}

            <Form>
              <ExistingSearchParams exclude={["page"]} />
              <ul className="pagination">
                {Array(pageAmount)
                  .fill(null)
                  .map((_, index) =>
                    index + 1 === currentPage ? (
                      <li key={index} className="page-item active">
                        <span className="page-link">{index + 1}</span>
                      </li>
                    ) : (
                      <li key={index} className="page-item">
                        <button
                          className="page-link"
                          name="page"
                          value={index + 1}
                        >
                          {index + 1}
                        </button>
                      </li>
                    ),
                  )}
              </ul>
            </Form>
          </div>

          <div className="col-md-3">
            <div className="sidebar">
              <p>Popular Tags</p>

              <Form>
                <ExistingSearchParams exclude={["tag", "page"]} />
                <div className="tag-list">
                  {tags.tags.map((tag) => (
                    <button
                      key={tag}
                      name="tag"
                      value={tag}
                      className="tag-pill tag-default"
                    >
                      {tag}
                    </button>
                  ))}
                </div>
              </Form>
            </div>
          </div>
        </div>
      </div>
    </div>
  );
}
```

이것으로 완료되었습니다. 탭 목록도 비슷하게 구현할 수 있지만, 인증을 구현할 때까지 잠시 보류하겠습니다. 그런데 말이 나왔으니!

### 인증[​](#인증 "해당 헤딩으로 이동")

인증에는 두 개의 페이지가 관련됩니다 - 로그인과 회원가입입니다. 이들은 대부분 동일하므로 필요한 경우 코드를 재사용할 수 있도록 `sign-in`이라는 동일한 슬라이스에 유지하는 것이 합리적입니다.

`pages/sign-in`의 `ui` 세그먼트에 다음 내용으로 `RegisterPage.tsx`를 만드세요.

pages/sign-in/ui/RegisterPage.tsx

```tsx
import { Form, Link, useActionData } from "@remix-run/react";

import type { register } from "../api/register";

export function RegisterPage() {
  const registerData = useActionData<typeof register>();

  return (
    <div className="auth-page">
      <div className="container page">
        <div className="row">
          <div className="col-md-6 offset-md-3 col-xs-12">
            <h1 className="text-xs-center">Sign up</h1>
            <p className="text-xs-center">
              <Link to="/login">Have an account?</Link>
            </p>

            {registerData?.error && (
              <ul className="error-messages">
                {registerData.error.errors.body.map((error) => (
                  <li key={error}>{error}</li>
                ))}
              </ul>
            )}

            <Form method="post">
              <fieldset className="form-group">
                <input
                  className="form-control form-control-lg"
                  type="text"
                  name="username"
                  placeholder="Username"
                />
              </fieldset>
              <fieldset className="form-group">
                <input
                  className="form-control form-control-lg"
                  type="text"
                  name="email"
                  placeholder="Email"
                />
              </fieldset>
              <fieldset className="form-group">
                <input
                  className="form-control form-control-lg"
                  type="password"
                  name="password"
                  placeholder="Password"
                />
              </fieldset>
              <button className="btn btn-lg btn-primary pull-xs-right">
                Sign up
              </button>
            </Form>
          </div>
        </div>
      </div>
    </div>
  );
}
```

이제 고쳐야 할 깨진 import가 있습니다. 새로운 세그먼트가 필요하므로 다음과 같이 만드세요.

```
npx fsd pages sign-in -s api
```

그러나 등록의 백엔드 부분을 구현하기 전에 Remix가 세션을 처리할 수 있도록 일부 인프라 코드가 필요합니다. 다른 페이지에서도 필요할 수 있으므로 이는 Shared로 갑니다.

다음 코드를 `shared/api/auth.server.ts`에 넣으세요. 이는 Remix에 매우 특화된 것이므로 너무 걱정하지 마세요. 그냥 복사-붙여넣기 하세요.

shared/api/auth.server.ts

```ts
import { createCookieSessionStorage, redirect } from "@remix-run/node";
import invariant from "tiny-invariant";

import type { User } from "./models";

invariant(
  process.env.SESSION_SECRET,
  "SESSION_SECRET must be set for authentication to work",
);

const sessionStorage = createCookieSessionStorage<{
  user: User;
}>({
  cookie: {
    name: "__session",
    httpOnly: true,
    path: "/",
    sameSite: "lax",
    secrets: [process.env.SESSION_SECRET],
    secure: process.env.NODE_ENV === "production",
  },
});

export async function createUserSession({
  request,
  user,
  redirectTo,
}: {
  request: Request;
  user: User;
  redirectTo: string;
}) {
  const cookie = request.headers.get("Cookie");
  const session = await sessionStorage.getSession(cookie);

  session.set("user", user);

  return redirect(redirectTo, {
    headers: {
      "Set-Cookie": await sessionStorage.commitSession(session, {
        maxAge: 60 * 60 * 24 * 7, // 7 days
      }),
    },
  });
}

export async function getUserFromSession(request: Request) {
  const cookie = request.headers.get("Cookie");
  const session = await sessionStorage.getSession(cookie);

  return session.get("user") ?? null;
}

export async function requireUser(request: Request) {
  const user = await getUserFromSession(request);

  if (user === null) {
    throw redirect("/login");
  }

  return user;
}
```

그리고 바로 옆에 있는 `models.ts` 파일에서 `User` 모델도 내보내세요.

shared/api/models.ts

```ts
import type { components } from "./v1";

export type Article = components["schemas"]["Article"];
export type User = components["schemas"]["User"];
```

이 코드가 작동하려면 `SESSION_SECRET` 환경 변수를 설정해야 합니다. 프로젝트 루트에 `.env` 파일을 만들고 `SESSION_SECRET=`을 작성한 다음 키보드에서 무작위로 키를 눌러 긴 무작위 문자열을 만드세요. 다음과 같은 결과가 나와야 합니다.

.env

```
SESSION_SECRET=dontyoudarecopypastethis
```

마지막으로 이 코드를 사용하기 위해 공개 API에 일부 내보내기를 추가하세요.

shared/api/index.ts

```ts
export { GET, POST, PUT, DELETE } from "./client";

export type { Article } from "./models";

export { createUserSession, getUserFromSession, requireUser } from "./auth.server";
```

이제 RealWorld 백엔드와 실제로 통신하여 등록을 수행하는 코드를 작성할 수 있습니다. 그것을 `pages/sign-in/api`에 유지할 것입니다. `register.ts`라는 파일을 만들고 다음 코드를 넣으세요.

pages/sign-in/api/register.ts

```ts
import { json, type ActionFunctionArgs } from "@remix-run/node";

import { POST, createUserSession } from "shared/api";

export const register = async ({ request }: ActionFunctionArgs) => {
  const formData = await request.formData();
  const username = formData.get("username")?.toString() ?? "";
  const email = formData.get("email")?.toString() ?? "";
  const password = formData.get("password")?.toString() ?? "";

  const { data, error } = await POST("/users", {
    body: { user: { email, password, username } },
  });

  if (error) {
    return json({ error }, { status: 400 });
  } else {
    return createUserSession({
      request: request,
      user: data.user,
      redirectTo: "/",
    });
  }
};
```

pages/sign-in/index.ts

```tsx
export { RegisterPage } from './ui/RegisterPage';
export { register } from './api/register';
```

거의 다 왔습니다! 페이지와 액션을 `/register` 라우트에 연결하기만 하면 됩니다. `app/routes`에 `register.tsx`를 만드세요.

app/routes/register.tsx

```tsx
import { RegisterPage, register } from "pages/sign-in";

export { register as action };

export default RegisterPage;
```

이제 <http://localhost:3000/register>로 가면 사용자를 생성할 수 있어야 합니다! 애플리케이션의 나머지 부분은 아직 이에 반응하지 않을 것입니다. 곧 그 문제를 해결하겠습니다.

매우 유사한 방식으로 로그인 페이지를 구현할 수 있습니다. 직접 시도해 보거나 그냥 코드를 가져와서 계속 진행하세요.

pages/sign-in/api/sign-in.ts

```ts
import { json, type ActionFunctionArgs } from "@remix-run/node";

import { POST, createUserSession } from "shared/api";

export const signIn = async ({ request }: ActionFunctionArgs) => {
  const formData = await request.formData();
  const email = formData.get("email")?.toString() ?? "";
  const password = formData.get("password")?.toString() ?? "";

  const { data, error } = await POST("/users/login", {
    body: { user: { email, password } },
  });

  if (error) {
    return json({ error }, { status: 400 });
  } else {
    return createUserSession({
      request: request,
      user: data.user,
      redirectTo: "/",
    });
  }
};
```

pages/sign-in/ui/SignInPage.tsx

```tsx
import { Form, Link, useActionData } from "@remix-run/react";

import type { signIn } from "../api/sign-in";

export function SignInPage() {
  const signInData = useActionData<typeof signIn>();

  return (
    <div className="auth-page">
      <div className="container page">
        <div className="row">
          <div className="col-md-6 offset-md-3 col-xs-12">
            <h1 className="text-xs-center">Sign in</h1>
            <p className="text-xs-center">
              <Link to="/register">Need an account?</Link>
            </p>

            {signInData?.error && (
              <ul className="error-messages">
                {signInData.error.errors.body.map((error) => (
                  <li key={error}>{error}</li>
                ))}
              </ul>
            )}

            <Form method="post">
              <fieldset className="form-group">
                <input
                  className="form-control form-control-lg"
                  name="email"
                  type="text"
                  placeholder="Email"
                />
              </fieldset>
              <fieldset className="form-group">
                <input
                  className="form-control form-control-lg"
                  name="password"
                  type="password"
                  placeholder="Password"
                />
              </fieldset>
              <button className="btn btn-lg btn-primary pull-xs-right">
                Sign in
              </button>
            </Form>
          </div>
        </div>
      </div>
    </div>
  );
}
```

pages/sign-in/index.ts

```ts
export { RegisterPage } from './ui/RegisterPage';
export { register } from './api/register';
export { SignInPage } from './ui/SignInPage';
export { signIn } from './api/sign-in';
```

app/routes/login.tsx

```tsx
import { SignInPage, signIn } from "pages/sign-in";

export { signIn as action };

export default SignInPage;
```

이제 사용자가 이 페이지에 실제로 접근할 수 있는 방법을 제공해 봅시다.

### 헤더[​](#헤더 "해당 헤딩으로 이동")

1부에서 논의했듯이, 앱 헤더는 일반적으로 Widgets나 Shared에 배치됩니다. 매우 간단하고 모든 비즈니스 로직을 외부에 유지할 수 있기 때문에 Shared에 넣을 것입니다. 이를 위한 장소를 만들어 봅시다.

```
npx fsd shared ui
```

이제 다음 내용으로 `shared/ui/Header.tsx`를 만드세요.

shared/ui/Header.tsx

```tsx
import { useContext } from "react";
import { Link, useLocation } from "@remix-run/react";

import { CurrentUser } from "../api/currentUser";

export function Header() {
  const currentUser = useContext(CurrentUser);
  const { pathname } = useLocation();

  return (
    <nav className="navbar navbar-light">
      <div className="container">
        <Link className="navbar-brand" to="/" prefetch="intent">
          conduit
        </Link>
        <ul className="nav navbar-nav pull-xs-right">
          <li className="nav-item">
            <Link
              prefetch="intent"
              className={`nav-link ${pathname == "/" ? "active" : ""}`}
              to="/"
            >
              Home
            </Link>
          </li>
          {currentUser == null ? (
            <>
              <li className="nav-item">
                <Link
                  prefetch="intent"
                  className={`nav-link ${pathname == "/login" ? "active" : ""}`}
                  to="/login"
                >
                  Sign in
                </Link>
              </li>
              <li className="nav-item">
                <Link
                  prefetch="intent"
                  className={`nav-link ${pathname == "/register" ? "active" : ""}`}
                  to="/register"
                >
                  Sign up
                </Link>
              </li>
            </>
          ) : (
            <>
              <li className="nav-item">
                <Link
                  prefetch="intent"
                  className={`nav-link ${pathname == "/editor" ? "active" : ""}`}
                  to="/editor"
                >
                  <i className="ion-compose"></i>&nbsp;New Article{" "}
                </Link>
              </li>

              <li className="nav-item">
                <Link
                  prefetch="intent"
                  className={`nav-link ${pathname == "/settings" ? "active" : ""}`}
                  to="/settings"
                >
                  {" "}
                  <i className="ion-gear-a"></i>&nbsp;Settings{" "}
                </Link>
              </li>
              <li className="nav-item">
                <Link
                  prefetch="intent"
                  className={`nav-link ${pathname.includes("/profile") ? "active" : ""}`}
                  to={`/profile/${currentUser.username}`}
                >
                  {currentUser.image && (
                    <img
                      width={25}
                      height={25}
                      src={currentUser.image}
                      className="user-pic"
                      alt=""
                    />
                  )}
                  {currentUser.username}
                </Link>
              </li>
            </>
          )}
        </ul>
      </div>
    </nav>
  );
}
```

이 컴포넌트를 `shared/ui`에서 내보내세요.

shared/ui/index.ts

```ts
export { Header } from "./Header";
```

헤더에서는 `shared/api`에 유지되는 컨텍스트에 의존합니다. 그것도 만드세요.

shared/api/currentUser.ts

```ts
import { createContext } from "react";

import type { User } from "./models";

export const CurrentUser = createContext<User | null>(null);
```

shared/api/index.ts

```ts
export { GET, POST, PUT, DELETE } from "./client";

export type { Article } from "./models";

export { createUserSession, getUserFromSession, requireUser } from "./auth.server";
export { CurrentUser } from "./currentUser";
```

이제 페이지에 헤더를 추가해 봅시다. 모든 페이지에 있어야 하므로 루트 라우트에 추가하고 outlet(페이지가 렌더링될 위치)을 `CurrentUser` 컨텍스트 제공자로 감싸는 것이 합리적입니다. 이렇게 하면 전체 앱과 헤더가 현재 사용자 객체에 접근할 수 있습니다. 또한 쿠키에서 실제로 현재 사용자 객체를 가져오는 로더를 추가할 것입니다. `app/root.tsx`에 다음 내용을 넣으세요.

app/root.tsx

```tsx
import { cssBundleHref } from "@remix-run/css-bundle";
import type { LinksFunction, LoaderFunctionArgs } from "@remix-run/node";
import {
  Links,
  LiveReload,
  Meta,
  Outlet,
  Scripts,
  ScrollRestoration,
  useLoaderData,
} from "@remix-run/react";

import { Header } from "shared/ui";
import { getUserFromSession, CurrentUser } from "shared/api";

export const links: LinksFunction = () => [
  ...(cssBundleHref ? [{ rel: "stylesheet", href: cssBundleHref }] : []),
];

export const loader = ({ request }: LoaderFunctionArgs) =>
  getUserFromSession(request);

export default function App() {
  const user = useLoaderData<typeof loader>();

  return (
    <html lang="en">
      <head>
        <meta charSet="utf-8" />
        <meta name="viewport" content="width=device-width, initial-scale=1" />
        <Meta />
        <Links />
        <link
          href="//code.ionicframework.com/ionicons/2.0.1/css/ionicons.min.css"
          rel="stylesheet"
          type="text/css"
        />
        <link
          href="//fonts.googleapis.com/css?family=Titillium+Web:700|Source+Serif+Pro:400,700|Merriweather+Sans:400,700|Source+Sans+Pro:400,300,600,700,300italic,400italic,600italic,700italic"
          rel="stylesheet"
          type="text/css"
        />
        <link rel="stylesheet" href="//demo.productionready.io/main.css" />
        <style>{`
          button {
            border: 0;
          }
        `}</style>
      </head>
      <body>
        <CurrentUser.Provider value={user}>
          <Header />
          <Outlet />
        </CurrentUser.Provider>
        <ScrollRestoration />
        <Scripts />
        <LiveReload />
      </body>
    </html>
  );
}
```

이 시점에서 홈 페이지에 다음과 같은 내용이 표시되어야 합니다.

![The feed page of Conduit, including the header, the feed, and the tags. The tabs are still missing.](/kr/assets/images/realworld-feed-without-tabs-5da4c9072101ac20e82e2234bd3badbe.jpg)

헤더, 피드, 태그를 포함한 Conduit의 피드 페이지. 탭은 아직 없습니다.

### 탭[​](#탭 "해당 헤딩으로 이동")

이제 인증 상태를 감지할 수 있으므로 탭과 글 좋아요를 빠르게 구현하여 피드 페이지를 완성해 봅시다. 또 다른 폼이 필요하지만 이 페이지 파일이 꽤 커지고 있으므로 이러한 폼을 인접한 파일로 옮기겠습니다. `Tabs.tsx`, `PopularTags.tsx`, `Pagination.tsx`를 다음 내용으로 만들 것입니다.

pages/feed/ui/Tabs.tsx

```tsx
import { useContext } from "react";
import { Form, useSearchParams } from "@remix-run/react";

import { CurrentUser } from "shared/api";

export function Tabs() {
  const [searchParams] = useSearchParams();
  const currentUser = useContext(CurrentUser);

  return (
    <Form>
      <div className="feed-toggle">
        <ul className="nav nav-pills outline-active">
          {currentUser !== null && (
            <li className="nav-item">
              <button
                name="source"
                value="my-feed"
                className={`nav-link ${searchParams.get("source") === "my-feed" ? "active" : ""}`}
              >
                Your Feed
              </button>
            </li>
          )}
          <li className="nav-item">
            <button
              className={`nav-link ${searchParams.has("tag") || searchParams.has("source") ? "" : "active"}`}
            >
              Global Feed
            </button>
          </li>
          {searchParams.has("tag") && (
            <li className="nav-item">
              <span className="nav-link active">
                <i className="ion-pound"></i> {searchParams.get("tag")}
              </span>
            </li>
          )}
        </ul>
      </div>
    </Form>
  );
}
```

pages/feed/ui/PopularTags.tsx

```tsx
import { Form, useLoaderData } from "@remix-run/react";
import { ExistingSearchParams } from "remix-utils/existing-search-params";

import type { loader } from "../api/loader";

export function PopularTags() {
  const { tags } = useLoaderData<typeof loader>();

  return (
    <div className="sidebar">
      <p>Popular Tags</p>

      <Form>
        <ExistingSearchParams exclude={["tag", "page", "source"]} />
        <div className="tag-list">
          {tags.tags.map((tag) => (
            <button
              key={tag}
              name="tag"
              value={tag}
              className="tag-pill tag-default"
            >
              {tag}
            </button>
          ))}
        </div>
      </Form>
    </div>
  );
}
```

pages/feed/ui/Pagination.tsx

```tsx
import { Form, useLoaderData, useSearchParams } from "@remix-run/react";
import { ExistingSearchParams } from "remix-utils/existing-search-params";

import { LIMIT, type loader } from "../api/loader";

export function Pagination() {
  const [searchParams] = useSearchParams();
  const { articles } = useLoaderData<typeof loader>();
  const pageAmount = Math.ceil(articles.articlesCount / LIMIT);
  const currentPage = parseInt(searchParams.get("page") ?? "1", 10);

  return (
    <Form>
      <ExistingSearchParams exclude={["page"]} />
      <ul className="pagination">
        {Array(pageAmount)
          .fill(null)
          .map((_, index) =>
            index + 1 === currentPage ? (
              <li key={index} className="page-item active">
                <span className="page-link">{index + 1}</span>
              </li>
            ) : (
              <li key={index} className="page-item">
                <button className="page-link" name="page" value={index + 1}>
                  {index + 1}
                </button>
              </li>
            ),
          )}
      </ul>
    </Form>
  );
}
```

이제 `FeedPage`를 다음과 같이 업데이트하세요.

pages/feed/ui/FeedPage.tsx

```tsx
import { useLoaderData } from "@remix-run/react";

import type { loader } from "../api/loader";
import { ArticlePreview } from "./ArticlePreview";
import { Tabs } from "./Tabs";
import { PopularTags } from "./PopularTags";
import { Pagination } from "./Pagination";

export function FeedPage() {
  const { articles } = useLoaderData<typeof loader>();

  return (
    <div className="home-page">
      <div className="banner">
        <div className="container">
          <h1 className="logo-font">conduit</h1>
          <p>A place to share your knowledge.</p>
        </div>
      </div>

      <div className="container page">
        <div className="row">
          <div className="col-md-9">
            <Tabs />

            {articles.articles.map((article) => (
              <ArticlePreview key={article.slug} article={article} />
            ))}

            <Pagination />
          </div>

          <div className="col-md-3">
            <PopularTags />
          </div>
        </div>
      </div>
    </div>
  );
}
```

마지막으로 로더를 업데이트하여 새로운 필터를 처리하세요.

pages/feed/api/loader.ts

```ts
import { json, type LoaderFunctionArgs } from "@remix-run/node";
import type { FetchResponse } from "openapi-fetch";
import { promiseHash } from "remix-utils/promise";

import { GET, requireUser } from "shared/api";

async function throwAnyErrors<T, O, Media extends `${string}/${string}`>(
  responsePromise: Promise<FetchResponse<T, O, Media>>,
) {
  /* unchanged */
}

/** Amount of articles on one page. */
export const LIMIT = 20;

export const loader = async ({ request }: LoaderFunctionArgs) => {
  const url = new URL(request.url);
  const selectedTag = url.searchParams.get("tag") ?? undefined;
  const page = parseInt(url.searchParams.get("page") ?? "", 10);

  if (url.searchParams.get("source") === "my-feed") {
    const userSession = await requireUser(request);

    return json(
      await promiseHash({
        articles: throwAnyErrors(
          GET("/articles/feed", {
            params: {
              query: {
                limit: LIMIT,
                offset: !Number.isNaN(page) ? page * LIMIT : undefined,
              },
            },
            headers: { Authorization: `Token ${userSession.token}` },
          }),
        ),
        tags: throwAnyErrors(GET("/tags")),
      }),
    );
  }

  return json(
    await promiseHash({
      articles: throwAnyErrors(
        GET("/articles", {
          params: {
            query: {
              tag: selectedTag,
              limit: LIMIT,
              offset: !Number.isNaN(page) ? page * LIMIT : undefined,
            },
          },
        }),
      ),
      tags: throwAnyErrors(GET("/tags")),
    }),
  );
};
```

피드 페이지를 떠나기 전에, 글에 대한 좋아요를 처리하는 코드를 추가해 봅시다. `ArticlePreview.tsx`를 다음과 같이 변경하세요.

pages/feed/ui/ArticlePreview\.tsx

```tsx
import { Form, Link } from "@remix-run/react";
import type { Article } from "shared/api";

interface ArticlePreviewProps {
  article: Article;
}

export function ArticlePreview({ article }: ArticlePreviewProps) {
  return (
    <div className="article-preview">
      <div className="article-meta">
        <Link to={`/profile/${article.author.username}`} prefetch="intent">
          <img src={article.author.image} alt="" />
        </Link>
        <div className="info">
          <Link
            to={`/profile/${article.author.username}`}
            className="author"
            prefetch="intent"
          >
            {article.author.username}
          </Link>
          <span className="date" suppressHydrationWarning>
            {new Date(article.createdAt).toLocaleDateString(undefined, {
              dateStyle: "long",
            })}
          </span>
        </div>
        <Form
          method="post"
          action={`/article/${article.slug}`}
          preventScrollReset
        >
          <button
            name="_action"
            value={article.favorited ? "unfavorite" : "favorite"}
            className={`btn ${article.favorited ? "btn-primary" : "btn-outline-primary"} btn-sm pull-xs-right`}
          >
            <i className="ion-heart"></i> {article.favoritesCount}
          </button>
        </Form>
      </div>
      <Link
        to={`/article/${article.slug}`}
        className="preview-link"
        prefetch="intent"
      >
        <h1>{article.title}</h1>
        <p>{article.description}</p>
        <span>Read more...</span>
        <ul className="tag-list">
          {article.tagList.map((tag) => (
            <li key={tag} className="tag-default tag-pill tag-outline">
              {tag}
            </li>
          ))}
        </ul>
      </Link>
    </div>
  );
}
```

이 코드는 글에 좋아요를 표시하기 위해 `/article/:slug`로 `_action=favorite`과 함께 POST 요청을 보냅니다. 아직 작동하지 않겠지만, 글 읽기 페이지 작업을 시작하면서 이것도 구현할 것입니다.

이것으로 피드가 공식적으로 완성되었습니다! 야호!

### 글 읽기 페이지[​](#글-읽기-페이지 "해당 헤딩으로 이동")

먼저 데이터가 필요합니다. 로더를 만들어 봅시다.

```
npx fsd pages article-read -s api
```

pages/article-read/api/loader.ts

```ts
import { json, type LoaderFunctionArgs } from "@remix-run/node";
import invariant from "tiny-invariant";
import type { FetchResponse } from "openapi-fetch";
import { promiseHash } from "remix-utils/promise";

import { GET, getUserFromSession } from "shared/api";

async function throwAnyErrors<T, O, Media extends `${string}/${string}`>(
  responsePromise: Promise<FetchResponse<T, O, Media>>,
) {
  const { data, error, response } = await responsePromise;

  if (error !== undefined) {
    throw json(error, { status: response.status });
  }

  return data as NonNullable<typeof data>;
}

export const loader = async ({ request, params }: LoaderFunctionArgs) => {
  invariant(params.slug, "Expected a slug parameter");
  const currentUser = await getUserFromSession(request);
  const authorization = currentUser
    ? { Authorization: `Token ${currentUser.token}` }
    : undefined;

  return json(
    await promiseHash({
      article: throwAnyErrors(
        GET("/articles/{slug}", {
          params: {
            path: { slug: params.slug },
          },
          headers: authorization,
        }),
      ),
      comments: throwAnyErrors(
        GET("/articles/{slug}/comments", {
          params: {
            path: { slug: params.slug },
          },
          headers: authorization,
        }),
      ),
    }),
  );
};
```

pages/article-read/index.ts

```ts
export { loader } from "./api/loader";
```

이제 `/article/:slug` 라우트에 연결할 수 있습니다. `article.$slug.tsx`라는 라우트 파일을 만드세요.

app/routes/article.$slug.tsx

```tsx
export { loader } from "pages/article-read";
```

페이지 자체는 세 가지 주요 블록으로 구성됩니다 - 글 헤더와 액션(두 번 반복), 글 본문, 댓글 섹션입니다. 다음은 페이지의 마크업입니다. 특별히 흥미로운 내용은 없습니다:

pages/article-read/ui/ArticleReadPage.tsx

```tsx
import { useLoaderData } from "@remix-run/react";

import type { loader } from "../api/loader";
import { ArticleMeta } from "./ArticleMeta";
import { Comments } from "./Comments";

export function ArticleReadPage() {
  const { article } = useLoaderData<typeof loader>();

  return (
    <div className="article-page">
      <div className="banner">
        <div className="container">
          <h1>{article.article.title}</h1>

          <ArticleMeta />
        </div>
      </div>

      <div className="container page">
        <div className="row article-content">
          <div className="col-md-12">
            <p>{article.article.body}</p>
            <ul className="tag-list">
              {article.article.tagList.map((tag) => (
                <li className="tag-default tag-pill tag-outline" key={tag}>
                  {tag}
                </li>
              ))}
            </ul>
          </div>
        </div>

        <hr />

        <div className="article-actions">
          <ArticleMeta />
        </div>

        <div className="row">
          <Comments />
        </div>
      </div>
    </div>
  );
}
```

더 흥미로운 것은 `ArticleMeta`와 `Comments`입니다. 이들은 글 좋아요, 댓글 작성 등과 같은 쓰기 작업을 포함합니다. 이들을 작동시키려면 먼저 백엔드 부분을 구현해야 합니다. 페이지의 `api` 세그먼트에 `action.ts`를 만드세요:

pages/article-read/api/action.ts

```ts
import { redirect, type ActionFunctionArgs } from "@remix-run/node";
import { namedAction } from "remix-utils/named-action";
import { redirectBack } from "remix-utils/redirect-back";
import invariant from "tiny-invariant";

import { DELETE, POST, requireUser } from "shared/api";

export const action = async ({ request, params }: ActionFunctionArgs) => {
  const currentUser = await requireUser(request);

  const authorization = { Authorization: `Token ${currentUser.token}` };

  const formData = await request.formData();

  return namedAction(formData, {
    async delete() {
      invariant(params.slug, "Expected a slug parameter");
      await DELETE("/articles/{slug}", {
        params: { path: { slug: params.slug } },
        headers: authorization,
      });
      return redirect("/");
    },
    async favorite() {
      invariant(params.slug, "Expected a slug parameter");
      await POST("/articles/{slug}/favorite", {
        params: { path: { slug: params.slug } },
        headers: authorization,
      });
      return redirectBack(request, { fallback: "/" });
    },
    async unfavorite() {
      invariant(params.slug, "Expected a slug parameter");
      await DELETE("/articles/{slug}/favorite", {
        params: { path: { slug: params.slug } },
        headers: authorization,
      });
      return redirectBack(request, { fallback: "/" });
    },
    async createComment() {
      invariant(params.slug, "Expected a slug parameter");
      const comment = formData.get("comment");
      invariant(typeof comment === "string", "Expected a comment parameter");
      await POST("/articles/{slug}/comments", {
        params: { path: { slug: params.slug } },
        headers: { ...authorization, "Content-Type": "application/json" },
        body: { comment: { body: comment } },
      });
      return redirectBack(request, { fallback: "/" });
    },
    async deleteComment() {
      invariant(params.slug, "Expected a slug parameter");
      const commentId = formData.get("id");
      invariant(typeof commentId === "string", "Expected an id parameter");
      const commentIdNumeric = parseInt(commentId, 10);
      invariant(
        !Number.isNaN(commentIdNumeric),
        "Expected a numeric id parameter",
      );
      await DELETE("/articles/{slug}/comments/{id}", {
        params: { path: { slug: params.slug, id: commentIdNumeric } },
        headers: authorization,
      });
      return redirectBack(request, { fallback: "/" });
    },
    async followAuthor() {
      const authorUsername = formData.get("username");
      invariant(
        typeof authorUsername === "string",
        "Expected a username parameter",
      );
      await POST("/profiles/{username}/follow", {
        params: { path: { username: authorUsername } },
        headers: authorization,
      });
      return redirectBack(request, { fallback: "/" });
    },
    async unfollowAuthor() {
      const authorUsername = formData.get("username");
      invariant(
        typeof authorUsername === "string",
        "Expected a username parameter",
      );
      await DELETE("/profiles/{username}/follow", {
        params: { path: { username: authorUsername } },
        headers: authorization,
      });
      return redirectBack(request, { fallback: "/" });
    },
  });
};
```

그 슬라이스에서 이를 내보내고 라우트에서도 내보내세요. 그리고 페이지 자체도 연결하겠습니다.

pages/article-read/index.ts

```ts
export { ArticleReadPage } from "./ui/ArticleReadPage";
export { loader } from "./api/loader";
export { action } from "./api/action";
```

app/routes/article.$slug.tsx

```tsx
import { ArticleReadPage } from "pages/article-read";

export { loader, action } from "pages/article-read";

export default ArticleReadPage;
```

이제 독자 페이지에서 좋아요 버튼을 아직 구현하지 않았지만, 피드의 좋아요 버튼이 작동하기 시작할 것입니다! 이 라우트로 "좋아요" 요청을 보내고 있었기 때문입니다. 한번 시도해 보세요.

`ArticleMeta`와 `Comments`는 다시 한번 폼들의 모음입니다. 이전에 이미 해봤으니, 코드를 가져와서 넘어가겠습니다.

pages/article-read/ui/ArticleMeta.tsx

```tsx
import { Form, Link, useLoaderData } from "@remix-run/react";
import { useContext } from "react";

import { CurrentUser } from "shared/api";
import type { loader } from "../api/loader";

export function ArticleMeta() {
  const currentUser = useContext(CurrentUser);
  const { article } = useLoaderData<typeof loader>();

  return (
    <Form method="post">
      <div className="article-meta">
        <Link
          prefetch="intent"
          to={`/profile/${article.article.author.username}`}
        >
          <img src={article.article.author.image} alt="" />
        </Link>

        <div className="info">
          <Link
            prefetch="intent"
            to={`/profile/${article.article.author.username}`}
            className="author"
          >
            {article.article.author.username}
          </Link>
          <span className="date">{article.article.createdAt}</span>
        </div>

        {article.article.author.username == currentUser?.username ? (
          <>
            <Link
              prefetch="intent"
              to={`/editor/${article.article.slug}`}
              className="btn btn-sm btn-outline-secondary"
            >
              <i className="ion-edit"></i> Edit Article
            </Link>
            &nbsp;&nbsp;
            <button
              name="_action"
              value="delete"
              className="btn btn-sm btn-outline-danger"
            >
              <i className="ion-trash-a"></i> Delete Article
            </button>
          </>
        ) : (
          <>
            <input
              name="username"
              value={article.article.author.username}
              type="hidden"
            />
            <button
              name="_action"
              value={
                article.article.author.following
                  ? "unfollowAuthor"
                  : "followAuthor"
              }
              className={`btn btn-sm ${article.article.author.following ? "btn-secondary" : "btn-outline-secondary"}`}
            >
              <i className="ion-plus-round"></i>
              &nbsp;{" "}
              {article.article.author.following
                ? "Unfollow"
                : "Follow"}{" "}
              {article.article.author.username}
            </button>
            &nbsp;&nbsp;
            <button
              name="_action"
              value={article.article.favorited ? "unfavorite" : "favorite"}
              className={`btn btn-sm ${article.article.favorited ? "btn-primary" : "btn-outline-primary"}`}
            >
              <i className="ion-heart"></i>
              &nbsp; {article.article.favorited
                ? "Unfavorite"
                : "Favorite"}{" "}
              Post{" "}
              <span className="counter">
                ({article.article.favoritesCount})
              </span>
            </button>
          </>
        )}
      </div>
    </Form>
  );
}
```

pages/article-read/ui/Comments.tsx

```tsx
import { useContext } from "react";
import { Form, Link, useLoaderData } from "@remix-run/react";

import { CurrentUser } from "shared/api";
import type { loader } from "../api/loader";

export function Comments() {
  const { comments } = useLoaderData<typeof loader>();
  const currentUser = useContext(CurrentUser);

  return (
    <div className="col-xs-12 col-md-8 offset-md-2">
      {currentUser !== null ? (
        <Form
          preventScrollReset={true}
          method="post"
          className="card comment-form"
        >
          <div className="card-block">
            <textarea
              required
              className="form-control"
              name="comment"
              placeholder="Write a comment..."
              rows={3}
            ></textarea>
          </div>
          <div className="card-footer">
            <img
              src={currentUser.image}
              className="comment-author-img"
              alt=""
            />
            <button
              className="btn btn-sm btn-primary"
              name="_action"
              value="createComment"
            >
              Post Comment
            </button>
          </div>
        </Form>
      ) : (
        <div className="row">
          <div className="col-xs-12 col-md-8 offset-md-2">
            <p>
              <Link to="/login">Sign in</Link>
              &nbsp; or &nbsp;
              <Link to="/register">Sign up</Link>
              &nbsp; to add comments on this article.
            </p>
          </div>
        </div>
      )}

      {comments.comments.map((comment) => (
        <div className="card" key={comment.id}>
          <div className="card-block">
            <p className="card-text">{comment.body}</p>
          </div>

          <div className="card-footer">
            <Link
              to={`/profile/${comment.author.username}`}
              className="comment-author"
            >
              <img
                src={comment.author.image}
                className="comment-author-img"
                alt=""
              />
            </Link>
            &nbsp;
            <Link
              to={`/profile/${comment.author.username}`}
              className="comment-author"
            >
              {comment.author.username}
            </Link>
            <span className="date-posted">{comment.createdAt}</span>
            {comment.author.username === currentUser?.username && (
              <span className="mod-options">
                <Form method="post" preventScrollReset={true}>
                  <input type="hidden" name="id" value={comment.id} />
                  <button
                    name="_action"
                    value="deleteComment"
                    style={{
                      border: "none",
                      outline: "none",
                      backgroundColor: "transparent",
                    }}
                  >
                    <i className="ion-trash-a"></i>
                  </button>
                </Form>
              </span>
            )}
          </div>
        </div>
      ))}
    </div>
  );
}
```

이것으로 우리의 글 읽기 페이지도 완성되었습니다! 이제 작성자를 팔로우하고, 글에 좋아요를 누르고, 댓글을 남기는 버튼들이 예상대로 작동해야 합니다.

![Article reader with functioning buttons to like and follow](/kr/assets/images/realworld-article-reader-6a420e4f2afe139d2bdd54d62974f0b9.jpg)

기능하는 좋아요와 팔로우 버튼이 있는 글 읽기 페이지

### 글 작성 페이지[​](#글-작성-페이지 "해당 헤딩으로 이동")

이것은 이 튜토리얼에서 다룰 마지막 페이지이며, 여기서 가장 흥미로운 부분은 폼 데이터를 어떻게 검증할 것인가 입니다.

페이지 자체인 `article-edit/ui/ArticleEditPage.tsx`는 꽤 간단할 것이며, 추가적인 복잡성은 다른 두 개의 컴포넌트로 숨겨질 것입니다.

pages/article-edit/ui/ArticleEditPage.tsx

```tsx
import { Form, useLoaderData } from "@remix-run/react";

import type { loader } from "../api/loader";
import { TagsInput } from "./TagsInput";
import { FormErrors } from "./FormErrors";

export function ArticleEditPage() {
  const article = useLoaderData<typeof loader>();

  return (
    <div className="editor-page">
      <div className="container page">
        <div className="row">
          <div className="col-md-10 offset-md-1 col-xs-12">
            <FormErrors />

            <Form method="post">
              <fieldset>
                <fieldset className="form-group">
                  <input
                    type="text"
                    className="form-control form-control-lg"
                    name="title"
                    placeholder="Article Title"
                    defaultValue={article.article?.title}
                  />
                </fieldset>
                <fieldset className="form-group">
                  <input
                    type="text"
                    className="form-control"
                    name="description"
                    placeholder="What's this article about?"
                    defaultValue={article.article?.description}
                  />
                </fieldset>
                <fieldset className="form-group">
                  <textarea
                    className="form-control"
                    name="body"
                    rows={8}
                    placeholder="Write your article (in markdown)"
                    defaultValue={article.article?.body}
                  ></textarea>
                </fieldset>
                <fieldset className="form-group">
                  <TagsInput
                    name="tags"
                    defaultValue={article.article?.tagList ?? []}
                  />
                </fieldset>

                <button className="btn btn-lg pull-xs-right btn-primary">
                  Publish Article
                </button>
              </fieldset>
            </Form>
          </div>
        </div>
      </div>
    </div>
  );
}
```

이 페이지는 현재 글(새로 작성하는 경우가 아니라면)을 가져와서 해당하는 폼 필드를 채웁니다. 이전에 본 적이 있습니다. 흥미로운 부분은 `FormErrors`인데, 이는 검증 결과를 받아 사용자에게 표시할 것입니다. 한번 살펴보겠습니다.

pages/article-edit/ui/FormErrors.tsx

```tsx
import { useActionData } from "@remix-run/react";
import type { action } from "../api/action";

export function FormErrors() {
  const actionData = useActionData<typeof action>();

  return actionData?.errors != null ? (
    <ul className="error-messages">
      {actionData.errors.map((error) => (
        <li key={error}>{error}</li>
      ))}
    </ul>
  ) : null;
}
```

여기서는 우리의 액션이 `errors` 필드, 즉 사람이 읽을 수 있는 오류 메시지 배열을 반환할 것이라고 가정하고 있습니다. 곧 액션에 대해 다루겠습니다.

또 다른 컴포넌트는 태그 입력입니다. 이는 단순한 입력 필드에 선택된 태그의 추가적인 미리보기가 있는 것입니다. 여기에는 특별한 것이 없습니다:

pages/article-edit/ui/TagsInput.tsx

```tsx
import { useEffect, useRef, useState } from "react";

export function TagsInput({
  name,
  defaultValue,
}: {
  name: string;
  defaultValue?: Array<string>;
}) {
  const [tagListState, setTagListState] = useState(defaultValue ?? []);

  function removeTag(tag: string): void {
    const newTagList = tagListState.filter((t) => t !== tag);
    setTagListState(newTagList);
  }

  const tagsInput = useRef<HTMLInputElement>(null);
  useEffect(() => {
    tagsInput.current && (tagsInput.current.value = tagListState.join(","));
  }, [tagListState]);

  return (
    <>
      <input
        type="text"
        className="form-control"
        id="tags"
        name={name}
        placeholder="Enter tags"
        defaultValue={tagListState.join(",")}
        onChange={(e) =>
          setTagListState(e.target.value.split(",").filter(Boolean))
        }
      />
      <div className="tag-list">
        {tagListState.map((tag) => (
          <span className="tag-default tag-pill" key={tag}>
            <i
              className="ion-close-round"
              role="button"
              tabIndex={0}
              onKeyDown={(e) =>
                [" ", "Enter"].includes(e.key) && removeTag(tag)
              }
              onClick={() => removeTag(tag)}
            ></i>{" "}
            {tag}
          </span>
        ))}
      </div>
    </>
  );
}
```

이제 API 부분입니다. 로더는 URL을 살펴보고, 글 슬러그가 포함되어 있다면 기존 글을 수정하는 것이므로 해당 데이터를 로드해야 합니다. 그렇지 않으면 아무것도 반환하지 않습니다. 그 로더를 만들어 봅시다.

pages/article-edit/api/loader.ts

```ts
import { json, type LoaderFunctionArgs } from "@remix-run/node";
import type { FetchResponse } from "openapi-fetch";

import { GET, requireUser } from "shared/api";

async function throwAnyErrors<T, O, Media extends `${string}/${string}`>(
  responsePromise: Promise<FetchResponse<T, O, Media>>,
) {
  const { data, error, response } = await responsePromise;

  if (error !== undefined) {
    throw json(error, { status: response.status });
  }

  return data as NonNullable<typeof data>;
}

export const loader = async ({ params, request }: LoaderFunctionArgs) => {
  const currentUser = await requireUser(request);

  if (!params.slug) {
    return { article: null };
  }

  return throwAnyErrors(
    GET("/articles/{slug}", {
      params: { path: { slug: params.slug } },
      headers: { Authorization: `Token ${currentUser.token}` },
    }),
  );
};
```

액션은 새로운 필드 값들을 받아 우리의 데이터 스키마를 통해 실행하고, 모든 것이 올바르다면 이러한 변경사항을 백엔드에 커밋합니다. 이는 기존 글을 업데이트하거나 새 글을 생성하는 방식으로 이루어집니다.

pages/article-edit/api/action.ts

```ts
import { json, redirect, type ActionFunctionArgs } from "@remix-run/node";

import { POST, PUT, requireUser } from "shared/api";
import { parseAsArticle } from "../model/parseAsArticle";

export const action = async ({ request, params }: ActionFunctionArgs) => {
  try {
    const { body, description, title, tags } = parseAsArticle(
      await request.formData(),
    );
    const tagList = tags?.split(",") ?? [];

    const currentUser = await requireUser(request);
    const payload = {
      body: {
        article: {
          title,
          description,
          body,
          tagList,
        },
      },
      headers: { Authorization: `Token ${currentUser.token}` },
    };

    const { data, error } = await (params.slug
      ? PUT("/articles/{slug}", {
          params: { path: { slug: params.slug } },
          ...payload,
        })
      : POST("/articles", payload));

    if (error) {
      return json({ errors: error }, { status: 422 });
    }

    return redirect(`/article/${data.article.slug ?? ""}`);
  } catch (errors) {
    return json({ errors }, { status: 400 });
  }
};
```

스키마는 `FormData`를 위한 파싱 함수로도 작동하여, 깨끗한 필드를 편리하게 얻거나 마지막에 처리할 오류를 던질 수 있게 해줍니다. 그 파싱 함수는 다음과 같이 보일 수 있습니다.

pages/article-edit/model/parseAsArticle.ts

```ts
export function parseAsArticle(data: FormData) {
  const errors = [];

  const title = data.get("title");
  if (typeof title !== "string" || title === "") {
    errors.push("Give this article a title");
  }

  const description = data.get("description");
  if (typeof description !== "string" || description === "") {
    errors.push("Describe what this article is about");
  }

  const body = data.get("body");
  if (typeof body !== "string" || body === "") {
    errors.push("Write the article itself");
  }

  const tags = data.get("tags");
  if (typeof tags !== "string") {
    errors.push("The tags must be a string");
  }

  if (errors.length > 0) {
    throw errors;
  }

  return { title, description, body, tags: data.get("tags") ?? "" } as {
    title: string;
    description: string;
    body: string;
    tags: string;
  };
}
```

물론 이는 다소 길고 반복적이지만, 사람이 읽을 수 있는 오류 메시지를 위해 우리가 지불해야 하는 대가입니다. 이것은 Zod 스키마일 수도 있지만, 그렇게 하면 프론트엔드에서 오류 메시지를 렌더링해야 하고, 이 폼은 그런 복잡성을 감당할 만한 가치가 없습니다.

마지막 단계로 - 페이지, 로더, 그리고 액션을 라우트에 연결합니다. 우리는 생성과 편집을 모두 깔끔하게 지원하므로 `editor._index.tsx`와 `editor.$slug.tsx` 모두에서 동일한 것을 내보낼 수 있습니다.

pages/article-edit/index.ts

```ts
export { ArticleEditPage } from "./ui/ArticleEditPage";
export { loader } from "./api/loader";
export { action } from "./api/action";
```

app/routes/editor.\_index.tsx, app/routes/editor.$slug.tsx (same content)

```tsx
import { ArticleEditPage } from "pages/article-edit";

export { loader, action } from "pages/article-edit";

export default ArticleEditPage;
```

이제 완료되었습니다! 로그인하고 새 글을 작성해보세요. 또는 글을 "잊어버리고" 검증이 작동하는 것을 확인해보세요.

![The Conduit article editor, with the title field saying “New article” and the rest of the fields empty. Above the form there are two errors: “Describe what this article is about” and “Write the article itself”.](/kr/assets/images/realworld-article-editor-bc3ee45c96ae905fdbb54d6463d12723.jpg)

제목 필드에 "새 글"이라고 쓰여 있고 나머지 필드는 비어 있는 Conduit 글 편집기. 폼 위에 두 개의 오류가 있습니다. **"이 글이 무엇에 관한 것인지 설명해주세요"**, **"글 본문을 작성해주세요"**.

프로필과 설정 페이지는 글 읽기와 편집기 페이지와 매우 유사하므로, 독자인 여러분의 연습 과제로 남겨두겠습니다 :)


---

# Handling API Requests

## Shared API Requests[​](#shared-api-requests "해당 헤딩으로 이동")

공통적으로 사용하는 API 요청 로직은 `shared/api` 폴더에 보관하는 것을 권장합니다.<br /><!-- -->이렇게 하면 애플리케이션 전체에서 **일관된 방식으로 재사용**할 수 있고,<br /><!-- -->초기 구현 속도(프로토타이핑)도 빠르게 유지할 수 있습니다.

대부분의 프로젝트는 다음 구조와 `client.ts` 설정만으로 충분합니다.

일반적인 파일 구조 예시:

```
- 📂 shared
    - 📂 api
        - 📄 client.ts
        - 📄 index.ts
        - 📂 endpoints
            - 📄 login.ts
```

`client.ts` 파일은 모든 HTTP request 관련 설정을 **한 곳에서** 관리합니다.<br /><!-- -->즉, 공통 설정을 client에 모아두면 개별 endpoint 로직에서는 **request를 보내는 데만** 집중할 수 있습니다.

`client.ts`에서는 다음 항목들을 설정합니다:

* 백엔드 기본 URL
* Default headers (예: 인증 header)
* JSON 직렬화/파싱

아래 예시에서 axios 버전과 fetch 버전 모두 확인할 수 있습니다.

* Axios
* Fetch

shared/api/client.ts

```ts
// Axios 예시
import axios from 'axios';

export const client = axios.create({
  baseURL: 'https://your-api-domain.com/api/',
  timeout: 5000,
  headers: { 'X-Custom-Header': 'my-custom-value' }
});
```

shared/api/client.ts

```ts
export const client = {
  async post(endpoint: string, body: any, options?: RequestInit) {
    const response = await fetch(`https://your-api-domain.com/api${endpoint}`, {
      method: 'POST',
      body: JSON.stringify(body),
      ...options,
      headers: {
        'Content-Type': 'application/json',
        'X-Custom-Header': 'my-custom-value',
        ...options?.headers,
      },
    });
    return response.json();
  }
  // ... other methods like put, delete, etc.
};
```

이제 `shared/api/endpoints` 폴더 안에 API endpoint별 request 함수를 작성합니다.<br /><!-- -->이렇게 endpoint 단위로 분리해두면 API 변경이 있을 때 유지보수가 매우 쉬워집니다.

note

예제를 단순화하기 위해 form handling이나 입력 검증(Zod/Valibot)은 생략했습니다.<br /><!-- -->필요하다면 아래 문서를 참고하세요:<br />[Type Validation and Schemas](/kr/docs/guides/examples/types.md#type-validation-schemas-and-zod)

shared/api/endpoints/login.ts

```ts
import { client } from '../client';

export interface LoginCredentials {
  email: string;
  password: string;
}

export function login(credentials: LoginCredentials) {
  return client.post('/login', credentials);
}
```

그리고 다음처럼 `shared/api/index.ts`에서 request 함수와 타입들을 공개 API로 내보냅니다:

shared/api/index.ts

```ts
export { client } from './client'; // If you want to export the client itself
export { login } from './endpoints/login';
export type { LoginCredentials } from './endpoints/login';
```

## Slice-specific API Requests[​](#slice-specific-api-requests "해당 헤딩으로 이동")

특정 페이지나 feature 내부에서만 사용하는 request는 해당 slice의 api 폴더에 넣어 관리하는 것을 권장합니다.<br /><!-- -->이렇게 하면 slice별 코드가 서로 섞이지 않고, 책임이 명확하게 분리되며, 유지보수가 쉬워집니다.

예시 구조:

```
- 📂 pages
    - 📂 login
        - 📄 index.ts
        - 📂 api
            - 📄 login.ts
        - 📂 ui
            - 📄 LoginPage.tsx
```

pages/login/api/login.ts

```ts
import { client } from 'shared/api';

interface LoginCredentials {
  email: string;
  password: string;
}

export function login(credentials: LoginCredentials) {
  return client.post('/login', credentials);
}
```

이 함수는 **로그인 페이지 내부에서만 사용하는 API 요청** 이므로<br /><!-- -->slice의 public API(`index.ts`)로 다시 export할 필요는 없습니다.

note

entities layer에는 **backend response 타입**이나 **API 요청 함수**를 직접 두지 마세요.<br /><!-- -->그 이유는 backend 구조와 `entities` 구조가 서로 **역할과 책임이 다르기 때문입니다**.

* `shared/api` 또는 각 slice의 `api` 폴더에서는 **백엔드에서 온 데이터**를 다루고,
* `entities`에서는 **프론트엔드 관점에서 필요한 데이터 구조**에 집중해야 합니다.
  <br />
  <!-- -->
  (예: UI 표시용 데이터, 도메인 로직 처리용 데이터 등)

## API 타입과 클라이언트 자동 생성[​](#api-타입과-클라이언트-자동-생성 "해당 헤딩으로 이동")

백엔드에 OpenAPI 스펙이 준비되어 있다면,<br />[orval](https://orval.dev/)이나 [openapi-typescript](https://openapi-ts.dev/) 같은 도구를 사용해<br />**API 타입과 request 함수**를 자동으로 생성할 수 있습니다.

이렇게 생성된 코드는 보통 `shared/api/openapi` 같은 폴더에 두고,<br />`README.md`에 다음 내용을 함께 문서화하는 것을 권장합니다.

* 생성 스크립트를 어떻게 실행하는지
* 어떤 타입/클라이언트가 생성되는지
* 사용하는 방법 예시

## 서버 상태 라이브러리 연동[​](#서버-상태-라이브러리-연동 "해당 헤딩으로 이동")

[TanStack Query (React Query)](https://tanstack.com/query/latest)나 [Pinia Colada](https://pinia-colada.esm.dev/) 같은 **서버 상태 관리 라이브러리**를 사용할 때는,<br /><!-- -->서로 다른 slice에서 **타입이나 cache key를 공유**해야 할 때가 자주 생깁니다.

이런 경우에는 다음과 같은 항목들을 `shared` layer에 두고 같이 쓰는 것이 좋습니다.

* API 데이터 타입 (API data types)
* 캐시 키 (cache keys)
* 공통 query/mutation 옵션 (common query/mutation options)


---

# Authentication

웹 애플리케이션에서의 **인증(Authentication)** 플로우는 보통 다음과 같은 세 단계로 진행됩니다.

1. **Credential 입력 수집** — 아이디, 비밀번호(또는 OAuth redirect URL)를 사용자에게 입력받습니다.
2. **백엔드 Endpoint 호출** — `/login`, `/oauth/callback`, `/2fa` 등 로그인 관련 API endpoint로 request를 보냅니다.
3. **Token 저장** — 응답으로 받은 token을 **cookie** 또는 **store**에 저장해, 이후 request에 자동으로 포함되도록 합니다.

## 1. Credential 입력 수집[​](#1-credential-입력-수집 "해당 헤딩으로 이동")

이 단계에서는 사용자가 로그인에 필요한 정보를 입력할 수 있는 UI를 준비합니다.

> OAuth 로그인만 사용한다면, **2단계(credential 전송)** 에서 별도로 아이디/비밀번호를 보내지 않습니다.<br /><!-- -->이 경우 바로 [token 저장](#how-to-store-the-token-for-authenticated-requests) 단계로 넘어갑니다.

### 1-1. 로그인 전용 페이지[​](#1-1-로그인-전용-페이지 "해당 헤딩으로 이동")

웹 애플리케이션에서는 일반적으로 **/login** 같은 로그인 Form 전용 페이지를 만들어, 사용자가 **사용자 이름 / 이메일, 비밀번호**를 입력하도록 합니다.

이 페이지는 하는 일이 단순하기 때문에, 추가적인 **decomposition(구조 분할)** 이 크게 필요하지 않습니다.<br /><!-- -->대신, 로그인 폼과 회원가입 폼을 각각 **하나의 컴포넌트**로 만들어 두고 재사용하는 방식이 적합합니다.

```
- 📂 pages
    - 📂 login
        - 📂 ui
            - 📄 LoginPage.tsx (or your framework's component file format)
            - 📄 RegisterPage.tsx
        - 📄 index.ts
    - other pages…
```

LoginPage와 RegisterPage 컴포넌트는 서로 **분리** 된 컴포넌트로 구현하고, 다른 곳에서 사용할 필요가 있다면 index.ts에서 export 합니다.<br /><!-- -->각 컴포넌트는 form element와 form submit handler만 포함하도록 해서,<br /><!-- -->복잡한 비즈니스 로직은 다른 segment로 분리하고 UI는 단순하게 유지합니다.

### 1-2. 로그인 dialog 만들기[​](#1-2-로그인-dialog-만들기 "해당 헤딩으로 이동")

어떤 페이지에서든 공통으로 사용할 수 있는 로그인 dialog가 필요하다면, 이를 **재사용 가능한 widget**으로 구현하는 것이 좋습니다.<br />**widget**으로 구현하면 페이지마다 로그인 로직을 따로 만들 필요 없이, 필요한 곳에서 동일한 dialog를 불러와 사용할 수 있고,<br /><!-- -->구조를 과하게 쪼개지 않으면서도 재사용성을 확보할 수 있습니다.

```
- 📂 widgets
    - 📂 login-dialog
        - 📂 ui
            - 📄 LoginDialog.tsx
        - 📄 index.ts
    - other widgets…
```

> 이후 설명은 **로그인 전용 페이지** 를 기준으로 진행하지만,<br /><!-- -->여기서 다루는 원칙은 login dialog widget에도 동일하게 적용됩니다.

### 1-3. Client-side Validation[​](#1-3-client-side-validation "해당 헤딩으로 이동")

회원가입 페이지에서 잘못된 입력을 즉시 알려주면 UX가 훨씬 좋아집니다.<br /><!-- -->이를 위해 client-side validation을 적용할 수 있습니다.

검증 규칙은 `pages/login/model` segment에 schema 형태로 정의하고,`ui` segment에서는 이 schema를 불러와 재사용합니다.<br /><!-- -->아래 예시는 [Zod](https://zod.dev)를 사용해 타입과 값을 동시에 검증하는 패턴입니다.

pages/login/model/registration-schema.ts

```ts
import { z } from "zod";

export const registrationData = z.object({
    email: z.string().email(),
    password: z.string().min(6),
    confirmPassword: z.string(),
}).refine((data) => data.password === data.confirmPassword, {
    message: "비밀번호가 일치하지 않습니다",
    path: ["confirmPassword"],
});
```

그런 다음, `ui` segment에서 이 schema를 사용해 form으로부터 받은 데이터를 검증할 수 있습니다:

pages/login/ui/RegisterPage.tsx

```tsx
import { registrationData } from "../model/registration-schema";

function validate(formData: FormData) {
    const data = Object.fromEntries(formData.entries());
    try {
        registrationData.parse(data);
    } catch (error) {
        // TODO: Show error message to the user
    }
}

export function RegisterPage() {
    return (
        <form onSubmit={(e) => validate(new FormData(e.target))}>
            <label htmlFor="email">이메일</label>
            <input id="email" name="email" required />

            <label htmlFor="password">비밀번호 (최소 6자)</label>
            <input id="password" name="password" type="password" required />

            <label htmlFor="confirmPassword">비밀번호 확인</label>
            <input id="confirmPassword" name="confirmPassword" type="password" required />
        </form>
    )
}
```

## 2. Send credentials[​](#2-send-credentials "해당 헤딩으로 이동")

이 단계에서는 사용자가 입력한 **credentials**(e-mail, password 등)를<br /><!-- -->백엔드 **endpoint**로 전송하는 **request 함수**를 만듭니다.

이 함수는 다음과 같은 곳에서 호출할 수 있습니다.

* Zustand
* Redux Toolkit
* TanStack Query의 useMutation
* 기타 state 관리/요청 로직

즉, **어디에서나 재사용 가능한 로그인 요청 함수** 를 만든다고 보면 됩니다.

### 2-1. 함수 placement[​](#2-1-함수-placement "해당 헤딩으로 이동")

| 목적        | 권장 위치       | 이유                       |
| ----------- | --------------- | -------------------------- |
| 전역 재사용 | shared/api      | 모든 slice에서 import 가능 |
| 로그인 전용 | pages/login/api | slice 내부 capsule 유지    |

#### shared/api에 저장하기[​](#sharedapi에-저장하기 "해당 헤딩으로 이동")

로그인뿐 아니라 모든 API request를 shared/api에 모아두고,<br /><!-- -->각 요청을 endpoint별로 그룹화하는 방식입니다.

```
- 📂 shared
    - 📂 api
        - 📂 endpoints
            - 📄 login.ts
            - other endpoint functions…
        - 📄 client.ts
        - 📄 index.ts
```

`📄 client.ts`는 원시 request 함수(`fetch` 등)를 감싼 공용 API client로,<br />**기본 URL, 공통 헤더, request/response 직렬화** 등을 처리합니다.

shared/api/endpoints/login.ts

```ts
import { POST } from "../client";

export function login({ email, password }: { email: string, password: string }) {
    return POST("/login", { email, password });
}
```

shared/api/index.ts

```ts
export { login } from "./endpoints/login";
```

#### page의 api segment에 저장하기[​](#page의-api-segment에-저장하기 "해당 헤딩으로 이동")

로그인 request가 로그인 페이지에서만 사용된다면,<br /><!-- -->해당 페이지의 api segment에 login 함수를 두는 것도 가능합니다.

```
- 📂 pages
    - 📂 login
        - 📂 api
            - 📄 login.ts
        - 📂 ui
            - 📄 LoginPage.tsx
        - 📄 index.ts
    - other pages…
```

pages/login/api/login.ts

```ts
import { POST } from "shared/api";

export function login({ email, password }: { email: string, password: string }) {
    return POST("/login", { email, password });
}
```

> 이 함수는 로그인 페이지 내부에서만 사용하므로,<br /><!-- -->index.ts에서 다시 export할 필요는 없습니다.

### Two-Factor Auth (2FA)[​](#two-factor-auth-2fa "해당 헤딩으로 이동")

2단계 인증(2FA)을 사용하는 경우에는 로그인 플로우에 한 단계가 더 추가됩니다.

1. `/login` 응답에 `has2FA` 플래그가 있으면, `/login/2fa` 페이지로 redirect 합니다.
2. 2FA 페이지와 관련 API들은 모두 `pages/login` slice에 함께 둡니다.
3. `/2fa/verify`와 같이 별도의 endpoint를 호출하는 함수는 `shared/api` 또는 `pages/login/api`에 배치합니다.

이렇게 하면, 일반 로그인과 2FA 관련 로직을 **login slice 내부**에 모아둘 수 있습니다.

## Authenticated Requests를 위한 token 저장[​](#how-to-store-the-token-for-authenticated-requests "해당 헤딩으로 이동")

로그인, 비밀번호 변경, OAuth, 2단계 인증 등 어떤 방법으로 인증을 하든,<br /><!-- -->인증 API 호출의 **응답(response)** 으로 보통 token이 함께 내려옵니다.

이 token을 어딘가에 저장해 두면,<br /><!-- -->이후 **모든 인증이 필요한 API 요청(request)** 에 token을 자동으로 포함시켜 백엔드 인증을 통과할 수 있습니다.

웹 애플리케이션에서 token을 저장하는 방법 중 **가장 권장되는 방식은 cookie**입니다.

cookie를 사용하면, 브라우저가 요청마다 token을 자동으로 넣어 주기 때문에<br /><!-- -->프론트엔드에서 token을 직접 관리할 필요가 거의 없습니다.<br /><!-- -->따라서 프론트엔드 아키텍처 차원에서 신경 쓸 부분이 크게 줄어듭니다.

사용 중인 프레임워크가 서버 사이드 기능을 제공한다면(예: [Remix](https://remix.run)),<br /><!-- -->서버 측 cookie 관련 로직을 shared/api에 두는 것을 권장합니다.

Remix에서의 구현 예시는 [튜토리얼의 Authentication 섹션](/kr/docs/get-started/tutorial.md#authentication)을 참고하면 됩니다.

하지만 cookie를 사용할 수 없는 환경도 있습니다.<br /><!-- -->이 경우에는 token을 클라이언트에서 직접 저장하고, token 만료를 감지하고,<br /><!-- -->refresh token을 사용해 새 token을 발급받고 기존 요청을 다시 실행하는 등의 로직을 함께 구현해야 합니다.

FSD에서는 여기서 한 가지 추가 고민이 필요합니다.

token을 **어느 layer 또는 어느 segment에** 저장할지,<br /><!-- -->그렇게 저장한 token을 앱 전역에서 **어떻게** 사용할 수 있게 할지에 따라 전체 구조가 달라지기 때문입니다.

### 3-1. Shared[​](#3-1-shared "해당 헤딩으로 이동")

Shared layer에 token을 두는 방식은 shared/api에 정의된 **공용 API 클라이언트**와 자연스럽게 결합되는 패턴입니다.

token을 module scope나 어떤 reactive store에 저장해 두면,<br /><!-- -->인증이 필요한 다른 API 함수에서 이 token을 **그대로 참조**해 사용할 수 있습니다.

token 자동 재발급(refresh)은 API client의 **middleware**에서 담당합니다.

1. 로그인 시 **access token, refresh token**을 저장합니다.
2. 인증이 필요한 request를 보냅니다.
3. 응답에서 token 만료 코드를 받으면, refresh token으로 새 token을 발급해 저장한 뒤 실패한 request을 동일하게 다시 시도합니다.

#### Token 관리 분리 전략[​](#token-관리-분리-전략 "해당 헤딩으로 이동")

* **전담 segment 부재**<br /><!-- -->token 저장과 재발급 로직이 request 로직과 같은 파일에 뒤섞여 있으면, 코드가 많아질수록 유지보수가 점점 어려워집니다.<br /><!-- -->이런 경우에는 **request 함수와 client는 `shared/api`에 두고**,<br />**token 관리 로직은 `shared/auth` segment로 분리**하는 방식을 권장합니다.

* **token과 사용자 정보를 함께 받는 경우**<br /><!-- -->백엔드가 token과 동시에 **현재 사용자 정보**를 반환하는 API를 제공하는 경우도 있습니다.<br /><!-- -->이때는 다음 두 가지 방식 중 하나로 처리할 수 있습니다.

  1. 별도 store에 함께 저장하거나
  2. `/me`·`/users/current` 같은 endpoint를 따로 호출해 user 정보를 가져올 수 있습니다.

### 3-2. Entities[​](#3-2-entities "해당 헤딩으로 이동")

FSD 프로젝트에서는 보통 **User entity**(또는 **Current User entity**)를 두는 경우가 많습니다.<br /><!-- -->두 entity를 하나로 합쳐서 사용하는 것도 전혀 문제 없습니다.

note

**Current User**는 `viewer` 또는 `me`라고 부르기도 합니다.<br /><!-- -->이는 권한과 개인 정보가 있는 **현재 로그인한 단일 사용자**와,<br /><!-- -->공개적으로 표시되는 **여러 사용자 목록**을 구분하기 위해 쓰는 이름입니다.

#### Token을 User Entities에 저장하기[​](#token을-user-entities에-저장하기 "해당 헤딩으로 이동")

User entity의 model segment에 **reactive store**를 만들고,<br /><!-- -->이곳에 token과 user 객체를 함께 보관할 수 있습니다.

이렇게 하면: **현재 로그인한 사용자 정보** 와 **그 사용자가 가진 token**을 한 곳에서 관리할 수 있어서,<br /><!-- -->인증과 관련된 비즈니스 로직을 작성할 때 구조를 이해하기 쉬워집니다.

다만 API client는 보통 shared/api에 정의되거나,<br /><!-- -->여러 entity에 분산되어 있는 경우가 많습니다.

따라서 layer의 import 규칙([import rule on layers](/kr/docs/reference/layers.md#import-rule-on-layers))을 지키면서도 다른 request에서 이 token을 안전하게 사용할 수 있어야 합니다.

> Layer 규칙 — Slice의 module은 **자기보다 아래 layer**의 Slice만 import할 수 있습니다.

##### 해결 방법[​](#해결-방법 "해당 헤딩으로 이동")

1. **request마다 token을 직접 넘기기**

   * 구현은 단순하지만 코드가 반복되기 쉽고, 타입 안전성이 없으면 실수 가능성이 커집니다.
   * shared/api에 middleware pattern을 적용하기도 어렵습니다.

2. **앱 전역(Context / localStorage)에 노출**

   * token key는 shared/api에 두고, 실제 token 값이 담긴 store는 User entity에서 export 합니다.
   * Context Provider는 App layer에 배치합니다.
   * 설계 자유도가 높지만, 상위 layer에 **암묵적 의존성**이 생깁니다.
     <br />
     <!-- -->
     ⇒ Context나 localStorage가 누락된 경우 **명확한 에러**를 내도록 처리하는 것이 좋습니다.

3. **token이 바뀔 때마다 API 클라이언트에 업데이트**

   * store **subscription**으로 "token 변경 → 클라이언트 상태 업데이트”를 수행합니다.

   * 방법 2와 마찬가지로 암묵적 의존성이 있으나,

     <!-- -->

     * 방법 2는 필요할 때 값을 **가져오는(pull)** 방식이고,
     * 방법 3은 변경될 때 값을 **밀어넣는(push)** 방식입니다.

token을 이렇게 외부에서 사용할 수 있도록 노출한 뒤에는<br /><!-- -->model segment에 **비즈니스 로직**을 더 추가할 수 있습니다.

예를 들면, token 만료 시간에 맞춰 자동으로 갱신하거나,<br /><!-- -->일정 시간이 지나면 token을 자동으로 무효화하도록 만들 수 있습니다.

실제 백엔드 호출은 **User entity의 api segment** 또는 shared/api에서 수행합니다.

### 3-3. Pages / Widgets — 권장하지 않음[​](#3-3-pages--widgets--권장하지-않음 "해당 헤딩으로 이동")

다음과 같은 이유로 page layer나 widget layer에 token을 저장하는 것은 권장하지 않습니다.

page, widget layer에 token을 두면 전역에서 이 token에 의존하게 되는데,<br /><!-- -->이렇게 되면 다른 slice에서 재사용하기 어렵고, 구조가 쉽게 얽힙니다.

따라서 token 저장 위치는 Shared 또는 Entities 중 하나로 결정하는 것을 권장합니다.

## 4. Logout & Token Invalidation[​](#4-logout--token-invalidation "해당 헤딩으로 이동")

### 로그아웃과 token 무효화[​](#로그아웃과-token-무효화 "해당 헤딩으로 이동")

대부분의 애플리케이션에는 **로그아웃 전용 페이지**는 따로 두지 않습니다.<br /><!-- -->대신, 어느 화면에서든 호출할 수 있는 로그아웃 기능을 두는 것이 일반적입니다.

로그아웃은 일반적으로 다음 두 단계로 이루어집니다.

1. 백엔드에 인증된 로그아웃 request 보내기 (예: `POST /logout`)
2. token store reset (access token / refresh token 모두 제거)

> 모든 API request을 shared/api에 모아 관리하고 있다면,<br /><!-- -->로그아웃 API는 login() 근처, 예를 들어 shared/api/endpoints/logout.ts에 두는 것이 자연스럽습니다.
>
> 반대로 특정 UI(예: Header)에만 로그아웃 버튼이 있고,<br /><!-- -->그곳에서만 이 API를 호출한다면 widgets/header/api/logout.ts처럼<br /><!-- -->버튼이 위치한 widget 근처에 두는 것도 가능합니다.

token store reset은 실제로 로그아웃 버튼을 가진 UI에서 트리거됩니다.<br /><!-- -->로그아웃 request와 store reset을 같은 widget의 model segment에 함께 두어도 됩니다.

### 자동 로그아웃[​](#자동-로그아웃 "해당 헤딩으로 이동")

다음과 같은 경우에는 반드시 token store를 초기화해야 합니다.

* 로그아웃 request가 실패했을 때
* 로그인 token 갱신(`/refresh`)이 실패했을 때

이 상황에서 token이 그대로 남아 있으면,<br /><!-- -->화면 상으로는 **로그인된 것처럼** 보이지만 실제로는 대부분의 요청이 실패하는 애매한 상태가 될 수 있습니다.

> token을 Entities(User)에 보관했다면,<br /><!-- -->해당 entity의 model segment에 token 초기화 코드를 두는 것이 좋습니다.<br /><!-- -->Shared layer에서 token을 관리한다면, shared/auth segment로 분리해 두는 것도 좋은 선택입니다.


---

# Page layouts

여러 페이지에서 **같은 layout(header, sidebar, footer 등 공통 영역)** 을 사용하고,<br /><!-- -->그 안의 **Content 영역**(각 페이지에서 실제로 바뀌는 컴포넌트)만 달라질 때 사용하는 *page layout* 개념을 설명합니다.

info

더 궁금한 점이 있나요? 페이지 우측의 피드백 버튼을 눌러 의견을 남겨 주세요. 여러분의 제안은 이 문서를 개선하는 데 큰 도움이 됩니다!

## Simple layout[​](#simple-layout "해당 헤딩으로 이동")

먼저 가장 기본적인 **simple layout** 예시를 살펴보겠습니다.<br /><!-- -->이 layout은 다음과 같은 요소들로 구성됩니다.

* 상단 header
* 좌우에 위치한 두 개의 sidebar
* 외부 링크(GitHub, Twitter)가 포함된 footer

여기에는 복잡한 비즈니스 로직은 거의 없고,<br /><!-- -->레이아웃 자체에 필요한 최소한의 동작만 포함됩니다.

* **정적 요소**: 고정된 menu, logo, footer 등
* **동적 요소**: sidebar toggle, header 오른쪽의 theme switch button 등

이 Layout 컴포넌트는 보통 shared/ui 또는 app/layouts 같은 **common 폴더**에 두고 사용합니다.<br /><!-- -->이때, siblingPages(SiblingPageSidebar에서 사용할 데이터)와 headings(HeadingsSidebar에서 사용할 데이터)를 props로 받아서,<br /><!-- -->sidebar 내용은 **외부에서 주입(의존성 주입)** 받을 수 있도록 합니다.

shared/ui/layout/Layout.tsx

```tsx
import { Link, Outlet } from "react-router-dom";
import { useThemeSwitcher } from "./useThemeSwitcher";

export function Layout({ siblingPages, headings }) {
  const [theme, toggleTheme] = useThemeSwitcher();

  return (
    <div>
      <header>
        <nav>
          <ul>
            <li> <Link to="/">Home</Link> </li>
            <li> <Link to="/docs">Docs</Link> </li>
            <li> <Link to="/blog">Blog</Link> </li>
          </ul>
        </nav>
        <button onClick={toggleTheme}>{theme}</button>
      </header>
      <main>
        <SiblingPageSidebar siblingPages={siblingPages} />
        <Outlet /> {/* 여기에 주요 콘텐츠가 들어갑니다 */}
        <HeadingsSidebar headings={headings} />
      </main>
      <footer>
        <ul>
          <li>GitHub</li>
          <li>Twitter</li>
        </ul>
      </footer>
    </div>
  );
}
```

shared/ui/layout/useThemeSwitcher.ts

```ts
export function useThemeSwitcher() {
  const [theme, setTheme] = useState("light");

  function toggleTheme() {
    setTheme(theme === "light" ? "dark" : "light");
  }

  useEffect(() => {
    document.body.classList.remove("light", "dark");
    document.body.classList.add(theme);
  }, [theme]);

  return [theme, toggleTheme] as const;
}
```

위 예시에서 사이드바 UI 자체 구현 코드는 길어질 수 있으므로, 설명에서는 생략했습니다.<br /><!-- -->중요한 포인트는 layout이 **틀만 제공하고, 구체적인 내용은 props로 받아서 렌더링한다** 는 점입니다.

## layout에 widget 적용하기[​](#layout에-widget-적용하기 "해당 헤딩으로 이동")

layout 컴포넌트에서 인증 처리나 데이터 로딩 같은 **비즈니스 로직**을 수행해야 할 때가 있습니다.<br /><!-- -->예를 들어, [React Router](https://reactrouter.com/)의 deeply nested routes 구조에서는 `/users`, `/users/:id`, `/users/:id/settings` 처럼<br /><!-- -->공통된 URL prefix를 가진 여러 child routes가 존재합니다.

이 경우, 인증 확인이나 공통 데이터 로딩 같은 로직을<br /><!-- -->각 페이지마다 작성하기보다는 **layout 레벨에서 한 번에 처리**하는 방식이 훨씬 효율적입니다.

다만 이런 layout을 shared나 widgets 폴더에 두면 [layer에 대한 import 규칙](/kr/docs/reference/layers.md#import-rule-on-layers)을 위반할 수 있습니다.

> Slice의 module은 자신보다 **하위 layer**에 있는 Slice만 import할 수 있습니다.

즉, layout에서 entity/feature/page를 직접 불러오게 되면<br />**위에서 아래를 가져오는** 잘못된 의존성이 생길 수 있습니다.

그래서 먼저 아래와 같은 점을 고려하는 것이 좋습니다.

* *이 layout이 정말 필요한가?*
* *꼭 widget 형태로 만들 필요가 있는가?*

layout이 적용되는 페이지 수가 2\~3곳 정도라면,<br /><!-- -->이 layout이 사실상 **특정 페이지만을 위한 wrapper**일 수도 있으며 굳이 widget으로 승격시킬 필요가 없을 수 있습니다.

이런 상황에서는 아래 두 가지 대안을 먼저 고려하세요.

1. **App layer에서 inline으로 작성하기**<br /><!-- -->URL 패턴이 공통된 여러 경로를 Router의 nesting 기능으로 묶어 하나의 route group으로 만들 수 있습니다.<br /><!-- -->이 route group에 layout을 한 번만 지정하면, 해당 그룹 아래 모든 페이지에 자동으로 동일한 layout이 적용됩니다.

2. **코드 복사 & 붙여넣기**<br /><!-- -->layout은 자주 변경되는 코드가 아니므로, 필요한 페이지만 layout 코드를 복사해 사용해도 큰 문제가 없습니다.<br /><!-- -->수정이 필요할 때만 해당 layout들을 개별적으로 업데이트하면 되고, 페이지 간 관계를 주석으로 남겨 두면 누락을 방지할 수 있습니다.

***

위 방법들이 프로젝트에 맞지 않다면, layout 안에서 widget을 사용하는 다음 두 가지 해결책을 고려할 수 있습니다.

### 1. Render Props 또는 Slots 사용하기[​](#1-render-props-또는-slots-사용하기 "해당 헤딩으로 이동")

React에서는 [render props](https://www.patterns.dev/react/render-props-pattern/) 패턴을, Vue에서는 [slots](https://vuejs.org/guide/components/slots,) 기능을 사용합니다.

이 방식은 부모인 layout 컴포넌트가 **UI 틀을 제공하고**,<br /><!-- -->자식 컴포넌트가 전달한 UI를 layout 내부 특정 위치에 **주입(injection)** 하는 구조입니다.<br /><!-- -->Layout이 비즈니스 로직을 직접 수행하면서도, UI 구성은 외부에서 유연하게 가져올 수 있다는 장점이 있습니다.

### 2. layout을 App layer로 이동하기[​](#2-layout을-app-layer로-이동하기 "해당 헤딩으로 이동")

layout을 app/layouts 같은 상위 layer로 옮기면,<br /><!-- -->App layer는 아래 layer(entities, features, shared)를 자유롭게 import할 수 있기 때문에<br /><!-- -->Layer 규칙을 위반하지 않고 layout 안에서 widget을 사용할 수 있습니다.

## 참고 자료[​](#참고-자료 "해당 헤딩으로 이동")

React 및 Remix(React Router와 구조가 유사)의<br /><!-- -->인증 layout 구현 예시는 [튜토리얼](/kr/docs/get-started/tutorial.md) 문서에서 확인할 수 있습니다.


---

# Types

이 가이드는 TypeScript 같은 정적 타입 언어에서 **데이터를 어떻게 정의하고 활용할지**,<br /><!-- -->그리고 FSD 구조 안에서 **각 타입을 어디에 배치하는 것이 좋은지**를 설명합니다.

info

더 궁금한 점이 있나요?<br /><!-- -->페이지 우측의 피드백 버튼을 눌러 의견을 남겨 주세요.<br /><!-- -->여러분의 제안은 이 문서를 개선하는 데 큰 도움이 됩니다!

## 유틸리티 타입[​](#유틸리티-타입 "해당 헤딩으로 이동")

유틸리티 타입은 **그 자체로 큰 의미를 가지기보다는, 다른 타입과 함께 자주 사용되는 보조 타입**을 말합니다.<br /><!-- -->예를 들어, 배열에서 요소 타입만 추출하는 `ArrayValues` 같은 타입을 아래와 같이 정의할 수 있습니다.

```ts
type ArrayValues<T extends readonly unknown[]> = T[number];
```

Source: <https://github.com/sindresorhus/type-fest/blob/main/source/array-values.d.ts>

프로젝트 전체에서 유틸리티 타입을 사용하려면 두 가지 접근이 있습니다.

1. **외부 라이브러리 설치**<br /><!-- -->대표적으로 [`type-fest`](https://github.com/sindresorhus/type-fest)를 설치해서 사용합니다.

2. **내부 유틸리티 타입 라이브러리 구축**<br />`shared/lib/utility-types` 폴더를 만들고, README에 다음 내용을 명확히 적어 두세요.

   * 우리 팀에서 **유틸리티 타입**이라고 부르는 기준
   * 어떤 타입을 추가/제외할지에 대한 규칙

> 유틸리티 타입의 **재사용 가능성**을 과대평가하지 마세요.<br />**재사용 가능하다**는 이유만으로 꼭 전역(`shared`)에 둘 필요는 없습니다.

유틸리티 타입은 아래처럼 **실제 사용되는 위치 근처**에 두는 것이 오히려 유지보수에 유리한 경우가 많습니다.

```
- 📂 pages
    - 📂 home
        - 📂 api
            - 📄 ArrayValues.ts (유틸리티 타입)
            - 📄 getMemoryUsageMetrics.ts (유틸리티 타입을 사용하는 코드)
```

warning

`shared/types` 폴더를 만들거나, 각 slice 안에 `types` segment를 따로 두고 싶을 수 있습니다.<br /><!-- -->하지만 **types라는 이름만으로는 해당 코드의 “목적”이 드러나지 않습니다.**<br /><!-- -->segment나 폴더는 “무엇을 담는지”가 아니라 **왜 존재하는지(어떤 책임을 가지는지)** 를 보여 줘야 합니다.

## 비즈니스 entity와 상호 참조[​](#비즈니스-entity와-상호-참조 "해당 헤딩으로 이동")

앱에서 가장 중요한 타입은 **비즈니스 entity**, 즉 도메인 객체 타입입니다.<br /><!-- -->예를 들어, 음악 스트리밍 서비스를 만든다고 하면 *Song*, *Album* 같은 타입이 entity에 해당합니다.

### 1. 백엔드 Response 타입[​](#1-백엔드-response-타입 "해당 헤딩으로 이동")

먼저 백엔드에서 내려오는 데이터를 기준으로 타입을 정의합니다.<br /><!-- -->필요하다면 [Zod](https://zod.dev) 같은 **schema 기반 유효성 검사 라이브러리**를 사용해 추가적인 타입 안전성을 확보할 수도 있습니다.

shared/api/songs.ts

```ts
import type { Artist } from "./artists";

interface Song {
    id: number;
    title: string;
    artists: Array<Artist>;
}

export function listSongs() {
    return fetch("/api/songs").then(
        (res) => res.json() as Promise<Array<Song>>,
    );
}
```

예를 들어, `Song` 타입이 다른 entity인 `Artist`를 참조한다고 가정해 봅시다.

이때 **Request/Response 관련 코드를 Shared layer에 두면**,<br /><!-- -->이러한 상호 참조 관계를 한곳에서 관리할 수 있어서 유지보수가 훨씬 쉬워집니다.

반대로 이 Request 함수를 `entities/song/api` 내부에 두면 다음과 같은 문제가 생깁니다.

`entities/artist` slice에서 `Song` 타입을 **참조하고 싶어도**,<br /><!-- -->FSD의 [layer별 import 규칙](/kr/docs/reference/layers.md#import-rule-on-layers) 때문에 **동일 layer 간(import)** 의존은 금지됩니다.

* 규칙 요약:

  <!-- -->

  > *“한 slice의 모듈은 자신보다 **아래 layer**에 있는 slice만 import할 수 있다.”*

즉, 같은 layer에 있는 entity끼리는 직접 cross-import 할 수 없기 때문에 **Artist → Song** 의존을 바로 연결하기가 어렵습니다.<br /><!-- -->이런 경우에는 제네릭 타입 매개변수를 사용하거나, `@x` Public API 같은 패턴을 사용해 우회하는 전략이 필요합니다.

### 2. 상호 참조 해결 전략[​](#2-상호-참조-해결-전략 "해당 헤딩으로 이동")

entity끼리 서로를 참조해야 할 때 사용할 수 있는 대표적인 전략은 다음 두 가지입니다.

#### 1. 제네릭 타입 매개변수화[​](#1-제네릭-타입-매개변수화 "해당 헤딩으로 이동")

entity 간에 연결이 필요한 타입에 제네릭 타입 매개변수를 선언하고, 필요한 제약 조건을 부여합니다.<br /><!-- -->예를 들어, Song 타입에 `ArtistType`이라는 제네릭을 두고 제약을 걸 수 있습니다.

entities/song/model/song.ts

```ts
interface Song<ArtistType extends { id: string }> {
    id: number;
    title: string;
    artists: Array<ArtistType>;
}
```

이 방식은 `Cart = { items: Product[] }`처럼 구조가 비교적 단순한 타입과 잘 어울립니다.<br /><!-- -->반면, `Country-City`처럼 서로 강하게 결합된 구조는 깔끔하게 분리하기 어려울 수 있습니다.

#### 2. Cross-import (Public API(@x) 활용)[​](#2-cross-import-public-apix-활용 "해당 헤딩으로 이동")

FSD에서 entity 간 의존을 허용하려면,<br /><!-- -->참조 대상 entity 내부에 **다른 entity 전용 Public API**를 `@x` 디렉터리에 둡니다.

예를 들어 `artist`와 `playlist`가 모두 `song`을 참조해야 한다면,<br /><!-- -->다음과 같은 구조를 만들 수 있습니다.

```
- 📂 entities
    - 📂 song
        - 📂 @x
            - 📄 artist.ts (artist entity용 public API)
            - 📄 playlist.ts (playlist entity용 public API)
        - 📄 index.ts (기본 public API)
```

`📄 entities/song/@x/artist.ts` 파일의 내용은 `📄 entities/song/index.ts`와 매우 비슷하지만,<br />**artist에서 사용할 수 있는 부분**만 노출하는 역할을 합니다.

entities/song/@x/artist.ts

```ts
export type { Song } from "../model/song.ts";
```

이렇게 분리해 두면 `📄 entities/artist/model/artist.ts`에서 `Song`을 가져올 때,<br /><!-- -->다음과 같이 **의존 대상이 명확한 import**를 사용할 수 있습니다.

이 방식은 entity들의 의존 관계를 코드 구조 상에서 명확하게 보여 주고, 도메인 간 분리를 유지하는 데 도움이 됩니다.

entities/artist/model/artist.ts

```ts
import type { Song } from "entities/song/@x/artist";

export interface Artist {
    name: string;
    songs: Array<Song>;
}
```

## 데이터 전송 객체와 mappers[​](#data-transfer-objects-and-mappers "해당 헤딩으로 이동")

데이터 전송 객체(Data Transfer Object, DTO)는 **백엔드에서 전달되는 데이터 구조 그대로를 표현한 타입**입니다.

간단한 경우에는 DTO를 프론트엔드에서 그대로 사용해도 되지만, 실제 UI나 도메인 로직에서는 다루기 불편한 경우도 많습니다.<br /><!-- -->이럴 때 `mapper`를 사용해 DTO를 **프론트엔드 친화적인 형태**로 변환합니다.

### DTO 배치 위치[​](#dto-배치-위치 "해당 헤딩으로 이동")

DTO를 어디에 둘지는 백엔드와의 코드 공유 방식에 따라 달라집니다.

* 백엔드 타입을 별도 패키지로 공유하고 있다면 → 해당 패키지에서 DTO를 가져와서 사용하면 됩니다.
* 코드 공유가 없다면 → 프론트엔드 코드베이스 안 어딘가에 DTO를 정의해야 합니다.

Request 함수가 `shared/api`에 있다면, DTO도 가능한 한 **바로 옆**에 두는 것을 권장합니다.

shared/api/songs.ts

```ts
import type { ArtistDTO } from "./artists";

interface SongDTO {
    id: number;
    title: string;
    artist_ids: Array<ArtistDTO["id"]>;
}

export function listSongs() {
    return fetch("/api/songs").then(
        (res) => res.json() as Promise<Array<SongDTO>>,
    );
}
```

### mapper 배치 위치[​](#mapper-배치-위치 "해당 헤딩으로 이동")

mapper는 DTO를 인자로 받아 변환하는 함수이므로, DTO 정의와 **최대한 가까운 위치**에 두는 것이 좋습니다.

shared/api/songs.ts

```ts
import type { ArtistDTO } from "./artists";

interface SongDTO {
    id: number;
    title: string;
    disc_no: number;
    artist_ids: Array<ArtistDTO["id"]>;
}

interface Song {
    id: string;
    title: string;
    /** 디스크 번호까지 포함한 전체 제목 */
    fullTitle: string;
    artistIds: Array<string>;
}

function adaptSongDTO(dto: SongDTO): Song {
    return {
        id: String(dto.id),
        title: dto.title,
        fullTitle: `${dto.disc_no} / ${dto.title}`,
        artistIds: dto.artist_ids.map(String),
    };
}

export function listSongs() {
    return fetch("/api/songs").then(async (res) =>
        (await res.json()).map(adaptSongDTO),
    );
}
```

Request와 DTO가 `shared/api`에 있다면 → mapper도 `shared/api`에 둡니다.<br /><!-- -->Request와 store가 `entity slice` 내부에 있다면 → mapper도 해당 slice 안에 두되,<br /><!-- -->layer 간 cross-import 제한을 반드시 고려해야 합니다.

entities/song/api/dto.ts

```ts
import type { ArtistDTO } from "entities/artist/@x/song";

export interface SongDTO {
    id: number;
    title: string;
    disc_no: number;
    artist_ids: Array<ArtistDTO["id"]>;
}
```

entities/song/api/mapper.ts

```ts
import type { SongDTO } from "./dto";

export interface Song {
    id: string;
    title: string;
    /** 노래의 전체 제목, 디스크 번호까지 포함된 제목입니다. */
    fullTitle: string;
    artistIds: Array<string>;
}

export function adaptSongDTO(dto: SongDTO): Song {
    return {
        id: String(dto.id),
        title: dto.title,
        fullTitle: `${dto.disc_no} / ${dto.title}`,
        artistIds: dto.artist_ids.map(String),
    };
}
```

entities/song/api/listSongs.ts

```ts
import { adaptSongDTO } from "./mapper";

export function listSongs() {
    return fetch("/api/songs").then(async (res) =>
        (await res.json()).map(adaptSongDTO),
    );
}
```

entities/song/model/songs.ts

```ts
import { createSlice, createEntityAdapter } from "@reduxjs/toolkit";

import { listSongs } from "../api/listSongs";

export const fetchSongs = createAsyncThunk("songs/fetchSongs", listSongs);

const songAdapter = createEntityAdapter();
const songsSlice = createSlice({
    name: "songs",
    initialState: songAdapter.getInitialState(),
    reducers: {},
    extraReducers: (builder) => {
        builder.addCase(fetchSongs.fulfilled, (state, action) => {
            songAdapter.upsertMany(state, action.payload);
        });
    },
});
```

### 중첩 DTO 처리[​](#중첩-dto-처리 "해당 헤딩으로 이동")

하나의 백엔드 Response 안에 여러 entity가 함께 포함되는 경우도 있습니다.<br /><!-- -->예를 들어 곡 정보에 저자(Author) 객체 전체가 포함되는 식입니다.

이럴 때 entity들끼리는 **서로의 존재를 완전히 모른 채** DTO 안에서만 연결될 수도 있습니다.

이 경우 간접 연결(middleware 등)로 우회하는 것보다,<br />`@x` 표기법을 활용해 **명시적으로 cross-import**를 허용하는 편이 나을 때가 많습니다.<br /><!-- -->(예: Redux Toolkit + Normalizr를 조합해 사용하는 패턴)

entities/song/model/songs.ts

```ts
import {
    createSlice,
    createEntityAdapter,
    createAsyncThunk,
    createSelector,
} from "@reduxjs/toolkit";
import { normalize, schema } from "normalizr";

import { getSong } from "../api/getSong";

// Normalizr entity schema
export const artistEntity = new schema.Entity("artists");
export const songEntity = new schema.Entity("songs", {
    artists: [artistEntity],
});

const songAdapter = createEntityAdapter();

export const fetchSong = createAsyncThunk(
    "songs/fetchSong",
    async (id: string) => {
        const data = await getSong(id);
        // 데이터를 정규화하여 리듀서가 예측 가능한 payload를 로드할 수 있도록 합니다:
        const normalized = normalize(data, songEntity); // `action.payload = { songs: {}, artists: {} }`
        return normalized.entities;
    },
);

export const slice = createSlice({
    name: "songs",
    initialState: songAdapter.getInitialState(),
    reducers: {},
    extraReducers: (builder) => {
        builder.addCase(fetchSong.fulfilled, (state, action) => {
            songAdapter.upsertMany(state, action.payload.songs);
        });
    },
});

const reducer = slice.reducer;
export default reducer;
```

entities/song/@x/artist.ts

```ts
export { fetchSong } from "../model/songs";
```

entities/artist/model/artists.ts

```ts
import { createSlice, createEntityAdapter } from "@reduxjs/toolkit";

import { fetchSong } from "entities/song/@x/artist";

const artistAdapter = createEntityAdapter();

export const slice = createSlice({
    name: "users",
    initialState: artistAdapter.getInitialState(),
    reducers: {},
    extraReducers: (builder) => {
        builder.addCase(fetchSong.fulfilled, (state, action) => {
            // 같은 fetch 결과를 처리하며, 여기서 artists를 삽입합니다.
            artistAdapter.upsertMany(state, action.payload.artists);
        });
    },
});

const reducer = slice.reducer;
export default reducer;
```

이 방법을 사용하면 slice 간 **완전한 독립성**은 다소 줄어들지만,<br /><!-- -->어차피 강하게 묶여 있는 두 entity의 관계를 코드 상에서 명확하게 드러낼 수 있다는 장점이 있습니다.

즉, 나중에 둘 중 하나를 수정할 때 **연결된 entity까지 함께 리팩토링해야 한다는 사실**을 더 쉽게 인지할 수 있습니다.

## Global 타입과 Redux[​](#global-타입과-redux "해당 헤딩으로 이동")

Global 타입은 애플리케이션 전역에서 사용되는 타입을 말하며, 크게 두 가지 종류로 나눌 수 있습니다.

1. 애플리케이션에 특화되지 않은 **제너릭 타입**
2. 애플리케이션 전체가 알고 있어야 하는 **전역 도메인 타입**

### 1) 제너릭 타입[​](#1-제너릭-타입 "해당 헤딩으로 이동")

첫 번째 경우(특정 도메인에 묶이지 않은 제너릭 타입)는 `Shared` 폴더 안의 적절한 segment에 배치하면 됩니다.<br /><!-- -->예를 들어, **분석(analytics) 관련 전역 인터페이스**라면 `shared/analytics`에 두는 식입니다.

warning

`shared/types` 폴더는 만들지 않는 것을 권장합니다.<br />**타입이기 때문**이라는 이유 하나로 서로 무관한 타입들을 모아두면, 나중에 어떤 타입이 어디에 속하는지 찾기 어렵고,<br /><!-- -->구조도 쉽게 흐트러집니다.

### 2) 애플리케이션 Global 타입[​](#2-애플리케이션-global-타입 "해당 헤딩으로 이동")

이 부분은 특히 `Redux(순수 Redux + RTK 미사용)` 프로젝트에서 자주 등장합니다.<br /><!-- -->모든 reducer를 합쳐야 비로소 store 타입이 완성되는데, 이 타입은 애플리케이션 전역에서 selector에 필요하게 됩니다.

app/store/index.ts

```ts
import { combineReducers, createStore } from "redux";

import { songReducer } from "entities/song";
import { artistReducer } from "entities/artist";

const rootReducer = combineReducers(songReducer, artistReducer);
const store = createStore(rootReducer);

type RootState = ReturnType<typeof rootReducer>;
type AppDispatch = typeof store.dispatch;
```

이때, `shared/store`에서 `useAppDispatch`, `useAppSelector` 같은 커스텀 훅을 만들고 싶어도,<br />[import 규칙](/kr/docs/reference/layers.md#import-rule-on-layers)에 의해 App layer에 있는 `RootState`, `AppDispatch` 타입을 바로 가져올 수 없습니다.

> 한 slice의 module은 자신보다 하위 layer에 있는 slice만 import할 수 있습니다.

#### 권장 해결책[​](#권장-해결책 "해당 헤딩으로 이동")

이 경우에는 **Shared ↔ App layer 간에 한정된 암묵적 의존성을 허용**하는 것이 현실적인 해결책입니다.<br />`RootState`, `AppDispatch` 타입은 자주 바뀌지 않고, Redux 사용 경험이 있는 개발자에게는 매우 익숙한 개념이기 때문에,<br /><!-- -->이 정도의 의존성은 유지보수 부담이 크지 않습니다.

app/store/index.ts

```ts
/* 이전 코드 블록과 동일한 내용입니다… */

declare type RootState = ReturnType<typeof rootReducer>;
declare type AppDispatch = typeof store.dispatch;
```

shared/store/index.ts

```ts
import {
    useDispatch,
    useSelector,
    type TypedUseSelectorHook,
} from "react-redux";

export const useAppDispatch = useDispatch.withTypes<AppDispatch>();
export const useAppSelector: TypedUseSelectorHook<RootState> = useSelector;
```

## 열거형(enum)[​](#열거형enum "해당 헤딩으로 이동")

enum 타입은 다음 원칙에 따라 배치하는 것을 권장합니다.

* 가능한 한 **가장 가까운 사용 위치**에 정의합니다.

* 어떤 segment에 둘지는 **용도 기준**으로 결정합니다.

  <!-- -->

  * UI toast 상태를 표현하는 enum → `ui` segment
  * 백엔드 Response 상태를 표현하는 enum → `api` segment

프로젝트 전역에서 공통으로 쓰는 값(예: Response 상태, 디자인 토큰 등)은 `Shared` layer에 두고,<br /><!-- -->역할에 따라 `api`, `ui` 등 적절한 segment를 선택합니다.

## 타입 검증 Schema와 Zod[​](#타입-검증-schema와-zod "해당 헤딩으로 이동")

데이터의 형태와 제약 조건을 검증하려면 [Zod](https://zod.dev) 같은 라이브러리로 **validation schema**를 정의합니다.

schema의 위치는 **어디에서 쓰이는 데이터인지**에 따라 결정합니다.

* 백엔드 Response 검증 → `api` segment 근처
* 폼 입력 값 검증 → `ui` segment (또는 복잡한 경우 `model` segment)

검증 schema는 DTO를 받아 파싱하고, schema와 맞지 않으면 즉시 에러를 던집니다.<br /><!-- -->([Data transfer objects and mappers](#data-transfer-objects-and-mappers) 섹션도 참고하세요.)

특히 백엔드 Response가 예상한 schema와 일치하지 않을 때 request를 실패시키도록 구현하면,<br /><!-- -->버그를 비교적 이른 시점에 발견할 수 있습니다.

이 때문에 검증 schema는 보통 `api` segment에 두는 편이 일반적입니다.

## Component props, context 타입[​](#component-props-context-타입 "해당 헤딩으로 이동")

일반적으로 Component의 props 타입과 context 타입은 **해당 Component/Context를 정의한 파일과 같은 파일**에 둡니다.

만약 단일 파일(Vue·Svelte 등)에서 여러 Component가 같은 Interface를 공유해야 한다면,<br /><!-- -->같은 폴더(보통 `ui` segment)에 별도의 타입 파일을 만드는 방식도 사용할 수 있습니다.

pages/home/ui/RecentActions.tsx

```tsx
interface RecentActionsProps {
    actions: Array<{ id: string; text: string }>;
}

export function RecentActions({ actions }: RecentActionsProps) {
    /* … */
}
```

Vue에서 Interface를 별도 파일에 저장하는 패턴이 대표적인 예입니다.

pages/home/ui/RecentActionsProps.ts

```ts
export interface RecentActionsProps {
    actions: Array<{ id: string; text: string }>;
}
```

pages/home/ui/RecentActions.vue

```
<script setup lang="ts">
    import type { RecentActionsProps } from "./RecentActionsProps";

    const props = defineProps<RecentActionsProps>();
</script>
```

## Ambient 선언 파일(\*.d.ts)[​](#ambient-선언-파일dts "해당 헤딩으로 이동")

[Vite](https://vitejs.dev)나 [ts-reset](https://www.totaltypescript.com/ts-reset) 같은 일부 패키지는 전역 Ambient 선언이 필요합니다.<br /><!-- -->내용이 **단순하다면** `src/`에 바로 두어도 괜찮습니다.<br /><!-- -->디렉터리 구조를 **더 명확히** 하고 싶다면 `app/ambient/`에 두는 것도 좋습니다.

타입 정의가 없는 외부 패키지에 대해서는 `shared/lib/untyped-packages/%LIB%.d.ts` 파일을 만들고,<br /><!-- -->그 안에 직접 타입을 선언합니다.

### 타입이 없는 외부 패키지[​](#타입이-없는-외부-패키지 "해당 헤딩으로 이동")

타입 정의가 없는 외부 라이브러리는 `declare module`을 사용해 미타입으로 선언하거나 직접 타입을 정의해야 합니다.<br /><!-- -->이때 권장 위치는 `shared/lib/untyped-packages`입니다.

이 폴더 안에 **`%LIBRARY_NAME%.d.ts`** 파일을 만들고, 해당 라이브러리에 필요한 타입들을 선언하세요.

shared/lib/untyped-packages/use-react-screenshot.d.ts

```ts
// 공식 타입 정의가 없는 라이브러리 예시
declare module "use-react-screenshot";
```

## 타입 자동 생성[​](#타입-자동-생성 "해당 헤딩으로 이동")

외부 schema(OpenAPI 등)로부터 타입을 자동 생성하는 경우에는 전용 디렉터리를 두는 것이 좋습니다.<br /><!-- -->예를 들어 `shared/api/openapi`와 같은 폴더를 만들고, `README.md`에 다음 내용을 함께 기록해 두는 것을 추천합니다.

* 이 폴더에 있는 파일들의 용도
* 타입을 재생성하는 방법 (스크립트 명령어 등)



---

# Cross-import

Cross-import는 **같은 `layer` 내부에 있는 서로 다른 `slice` 간의 import**를 의미합니다.

예를 들어 `features/cart`에서 `features/product`를 import하거나,<br />`widgets/header`에서 `widgets/sidebar`를 import하는 경우입니다.

Cross-import는 code smell이며, slice 간의 결합도가 높아지고 있다는 경고 신호입니다.<br /><!-- -->불가피하게 사용해야 한다면, 단순히 가져다 쓰는 게 아닌 왜 필요한지 명확히 판단하고 사용해야 합니다.<br /><!-- -->그리고 이런 예외적인 의존 관계는 반드시 팀 내에서 서로 합의된 내용이어야 합니다.

note

`shared`와 `app` layer는 `slice` 개념이 없으므로, 해당 layer 내부 import는 cross-import로 보지 않습니다.

## Cross-import는 왜 code smell 인가요?[​](#cross-import는-왜-code-smell-인가요 "해당 헤딩으로 이동")

Cross-import는 단순히 코딩 스타일의 문제가 아닙니다.<br /><!-- -->도메인 간의 경계를 흐리고, 변경 사항이 어디까지 영향을 줄지 알 수 없게 만드는 위험 신호로 간주됩니다.

예를 들어 `cart` slice가 `product`의 비즈니스 로직에 직접 의존하는 상황을 생각해 봅시다.<br /><!-- -->당장은 구현이 편해 보일 수 있지만, 시간이 지나면 다음과 같은 문제들이 발생합니다.

1. **코드의 책임과 관리 주체가 모호해집니다**<br />`cart`가 `product` 내부 로직을 직접 가져다 쓰기 시작하면, 해당 로직의 '적절한 위치'가 어디인지 판단하기 어려워집니다.<br />`product` 내부 코드를 리팩토링하거나 로직을 바꿀 때, 그 로직을 `cart`도 함께 사용한다는 점을 놓치면 `cart`에서 런타임 오류나 동작 변경이 발생할 수 있습니다. 이런 숨은 의존성은 코드 탐색과 수정 난도를 올리고, 문제 발생 시 어느 `slice`에서 고쳐야 하는지 판단을 어렵게 만들어 결과적으로 리뷰/커뮤니케이션 비용을 키울 수 있습니다.

2. **독립적인 실행과 테스트가 어려워집니다**<br /><!-- -->Sliced Architecture의 가장 큰 장점은 각 Slice를 독립적으로 개발하고 테스트하며 배포할 수 있다는 점입니다.<br /><!-- -->하지만 Cross-import가 늘어나면 이 격리 상태가 깨집니다. `cart`만 테스트하고 싶어도 `product`의 정보를 불러와야 하며,<br /><!-- -->한 Slice에서의 수정이 다른 Slice의 기능이 예기치 않게 오작동하는 부작용이 발생할 수 있습니다

3. **코드 탐색 비용이 증가합니다.**<br />`cart`를 수정할 때 의존 중인 `product`의 설계와 동작 방식까지 모두 파악해야 합니다.<br /><!-- -->하나의 Slice 안에서 작업을 끝내지 못하고, 연관된 여러 Slice 파일을 오가며 로직의 흐름을 쫓아야 합니다.<br /><!-- -->작은 부분을 수정할 때도 여러 Slice의 맥락을 동시에 고려해야 하므로 실수가 잦아집니다.

4. **순환 의존성의 원인이 됩니다**<br /><!-- -->cross-import는 처음엔 A→B 단방향으로 시작하더라도 시간이 지나면서 B→A가 생겨 **양방향(순환) 의존성**이 되기 쉽습니다.<br /><!-- -->이렇게 되면 slice들이 사실상 하나로 묶여버리고, 의존성을 풀거나 리팩터링하는 비용이 크게 올라갑니다.

도메인 경계를 나누는 목적은 각 Slice가 자신의 책임에 집중하고 독립적으로 변화하게 만들기 위함입니다.<br /><!-- -->의존 관계가 느슨할수록 변경 영향을 예측하기 쉽고, 리뷰와 테스트 범위도 좁게 유지할 수 있습니다.<br /><!-- -->cross-import는 이 분리를 약화시키기 때문에, 일반적으로는 피하는 것이 좋은 의존성으로 다루는 편이 안전합니다.

## Entities Layer cross-imports[​](#entities-layer-cross-imports "해당 헤딩으로 이동")

`entities`에서 cross-import가 자주 보인다면, 우선 `entity` 경계를 너무 잘게 쪼갠 것은 아닌지 점검해야 합니다.<br />`@x` 패턴을 도입하기 전에, 분리된 Slice들을 하나로 병합하는 것이 설계상 더 자연스럽지 않은지 먼저 검토하세요.

일부 팀에서는 `entities` 간의 불가피한 교차 참조를 해결하기 위해 `@x`를 별도의 entry point로 운영하기도 합니다.<br /><!-- -->하지만 `@x`는 권장되는 패턴이라기보다 불가피한 타협에 가깝습니다.<br /><!-- -->따라서 다른 대안이 없을 때 선택하는 마지막 수단으로 취급하는 것이 좋습니다.

`@x`는 도메인 간의 피할 수 없는 의존 관계를 감추지 않고 명확히 드러내기 위한 공식 통로에 가깝습니다.<br /><!-- -->이를 남발하면 `entity` 경계가 서로 강하게 엮이고, 시간이 지날수록 리팩터링 비용이 커지기 쉽습니다.

`@x`에 대한 자세한 내용은 [Public API 문서](/kr/docs/reference/public-api.md)를 참고하세요.

비즈니스 `entity` 간 상호 참조(타입/관계)의 구체 예시는 아래 문서를 참고하세요:

* [Types 가이드 — 비즈니스 엔티티와 상호 참조](/kr/docs/guides/examples/types.md#business-entities-and-their-cross-references)
* [Layers 레퍼런스 — Entities](/kr/docs/reference/layers.md#entities)

## Features와 Widgets: 다양한 설계 전략[​](#features와-widgets-다양한-설계-전략 "해당 헤딩으로 이동")

`features`와 `widgets`에서는 cross-import를 항상 금지라고 선언하기보다,<br /><!-- -->실제로는 팀/도메인/제품 상황에 따라 선택 가능한 여러 전략이 있다고 보는 편이 현실적입니다.<br /><!-- -->이 섹션은 코드 자체보다, 상황에 따라 고를 수 있는 패턴 중심으로 설명합니다.

### Strategy A: Slice merge[​](#strategy-a-slice-merge "해당 헤딩으로 이동")

두 slice가 실제로 독립적이지 않고 항상 같이 변경된다면, 둘을 하나의 더 큰 slice로 합치는 방법이 있습니다.

예시 (before):

* `features/profile`
* `features/profileSettings`

서로 계속 cross-import하고 사실상 한 단위로 움직인다면, 사실상 하나의 기능에 가까울 가능성이 큽니다.<br /><!-- -->그 경우 `features/profile`로 합치는 편이 구조적으로 더 단순하고 유지보수도 쉬워지는 경우가 많습니다.

### Strategy B: 여러 `features`에서 공유하는 도메인 로직을 `entities`로 내리기[​](#strategy-b-여러-features에서-공유하는-도메인-로직을-entities로-내리기 "해당 헤딩으로 이동")

여러 `feature`가 같은 도메인 로직(예: 세션 검증)을 반복해서 사용한다면,<br /><!-- -->그 로직을 `entities` 내부의 도메인 slice(예: `entities/session`)로 옮길 수 있습니다.

**핵심 원칙**:

* `entities`에는 도메인 타입과 로직만 둡니다. (예: createSessionFromToken(), isSessionExpired())
* UI는 `features` / `widgets`에 유지합니다.
* 각 `feature`들은 `entities`의 도메인 로직을 import하여 재사용합니다.

예를 들어 `features/auth`와 `features/profile`이 모두 세션 검증이 필요하다면,<br /><!-- -->세션 관련 도메인 함수들을 `entities/session`에 두고 두 feature에서 공통으로 사용합니다.

자세한 예시는 [Layers reference — Entities](/kr/docs/reference/layers.md#entities)를 참고하세요.

### Strategy C: 상위 레이어(pages / app)에서 조립하기[​](#strategy-c-상위-레이어pages--app에서-조립하기 "해당 헤딩으로 이동")

같은 layer 내부에서 slice끼리 cross-import 하는 대신, 상위 `pages` / `app`에서 필요한 것들을 조립하는 방식입니다.<br /><!-- -->Slice들이 서로를 직접 참조하지 않도록 하고, 상위 layer가 화면/플로우를 구성하면서 연결을 담당하는 방식으로 **Inversion of Control (IoC)** 패턴을 적용합니다.

대표적인 IoC 기법은 아래와 같습니다.

* **Render props (React)**: Component 또는 render 함수를 props로 전달해 조립합니다
* **Slots (Vue)**: named slot을 사용해 부모가 콘텐츠를 주입합니다.
* **Dependency injection**: props 또는 Context로 의존성을 전달합니다.

#### Basic composition example (React)[​](#basic-composition-example-react "해당 헤딩으로 이동")

features/userProfile/index.ts

```ts
export { UserProfilePanel } from './ui/UserProfilePanel';
```

features/activityFeed/index.ts

```ts
export { ActivityFeed } from './ui/ActivityFeed';
```

pages/UserDashboardPage.tsx

```tsx
import React from 'react';
import { UserProfilePanel } from '@/features/userProfile';
import { ActivityFeed } from '@/features/activityFeed';

export function UserDashboardPage() {
    return (
        <div>
            <UserProfilePanel />
            <ActivityFeed />
        </div>
    );
}
```

이 구조에서는 `features/userProfile`와 `features/activityFeed`가 서로를 import하지 않습니다.<br /><!-- -->대신 `pages/UserDashboardPage`가 두 `feature`를 조합해 화면을 구성합니다.

#### Render props example (React)[​](#render-props-example-react "해당 헤딩으로 이동")

특정 feature가 다른 feature의 UI를 렌더링해야 하는 경우,<br /><!-- -->render props를 통해 렌더링을 주입함으로써 의존성을 상위 layer로 이동시킬 수 있습니다.

features/commentList/ui/CommentList.tsx

```tsx
interface CommentListProps {
    comments: Comment[];
    renderUserAvatar?: (userId: string) => React.ReactNode;
}

export function CommentList({ comments, renderUserAvatar }: CommentListProps) {
    return (
        <ul>
            {comments.map(comment => (
                <li key={comment.id}>
                    {renderUserAvatar?.(comment.userId)}
                    <span>{comment.text}</span>
                </li>
            ))}
        </ul>
    );
}
```

pages/PostPage.tsx

```tsx
import { CommentList } from '@/features/commentList';
import { UserAvatar } from '@/features/userProfile';

export function PostPage() {
    return (
        <CommentList
            comments={comments}
            renderUserAvatar={(userId) => <UserAvatar userId={userId} />}
        />
    );
}
```

이렇게 하면 `CommentList`는 `UserAvatar`를 직접 import하지 않습니다.<br /><!-- -->대신 `pages/PostPage`에서 `UserAvatar`를 import한 뒤, `renderUserAvatar` prop으로 전달합니다.

#### Slots example (Vue)[​](#slots-example-vue "해당 헤딩으로 이동")

Vue에서는 named slot으로 부모(pages)가 콘텐츠를 주입해 cross-import 없이 조립할 수 있습니다.

features/commentList/ui/CommentList.vue

```vue
<template>
    <ul>
        <li v-for="comment in comments" :key="comment.id">
            <slot name="avatar" :userId="comment.userId" />
            <span>{{ comment.text }}</span>
        </li>
    </ul>
</template>

<script setup lang="ts">
defineProps<{
    comments: Comment[];
}>();
</script>
```

pages/PostPage.vue

```vue
<template>
    <CommentList :comments="comments">
        <template #avatar="{ userId }">
            <UserAvatar :userId="userId" />
        </template>
    </CommentList>
</template>

<script setup lang="ts">
import { CommentList } from '@/features/commentList';
import { UserAvatar } from '@/features/userProfile';
</script>
```

`CommentList`는 `userProfile`을 import하지 않고, `PostPage`가 `slot`으로 조립합니다.

### Strategy D: Cross-feature 재사용은 Public API를 통해서만[​](#strategy-d-cross-feature-재사용은-public-api를-통해서만 "해당 헤딩으로 이동")

A–C는 cross-import 자체를 없애려는 전략입니다.<br /><!-- -->반면 D는 cross-import가 불가피한 경우, 공개된 Public API만 사용하게 제한해서 결합과 변경 영향을 관리하는 전략입니다.

cross-feature 재사용이 필요한 상황이라면, 다른 slice의 내부 구현(예: store/model/internal)에 직접 접근하지 말고,<br /><!-- -->Public API를 통해서만 사용하도록 제한합니다.

#### Example code:[​](#example-code "해당 헤딩으로 이동")

features/auth/index.ts

```ts
export { useAuth } from './model/useAuth';
export { AuthButton } from './ui/AuthButton';
```

features/profile/ui/ProfileMenu.tsx

```tsx

import React from 'react';
import { useAuth, AuthButton } from '@/features/auth';

export function ProfileMenu() {
    const { user } = useAuth();

    if (!user) {
        return <AuthButton />;
    }

    return <div>{user.name}</div>;
}
```

예를 들어 `features/profile`이 `features/auth/model/internal/*` 같은 경로에 직접 접근하지 않도록 합니다.<br />`features/auth`가 공식적으로 공개한 Public API만 사용하도록 제한합니다.

## cross-import를 문제로 간주해야 하는 경우[​](#cross-import를-문제로-간주해야-하는-경우 "해당 헤딩으로 이동")

위에서 여러 전략을 살펴봤다면, 이제 다음 질문이 생길 수 있습니다.

> cross-import를 그냥 두어도 되는 상황은 언제일까?<br /><!-- -->그리고 언제는 “이건 code smell이다”라고 보고 리팩터링을 검토해야 할까?

대표적인 경고 신호는 다음과 같습니다.

* 다른 slice의 store/model/비즈니스 로직에 직접 의존하는 경우
* slice들 간에 서로 직접 의존하는 **양방향 의존성**이 생긴 경우
* 하나의 slice 변경이 거의 항상 다른 slice를 함께 깨뜨리는 경우
* 원래는 상위 layer(`pages` / `app`)에서 조립해야 할 플로우를,
  <br />
  <!-- -->
  같은 layer의 cross-import로 억지로 구현하고 있는 경우

이런 신호들이 보인다면,<br /><!-- -->그 cross-import는 **code smell**로 보고 위에서 소개한 전략들 중 최소 하나는 적용할 수 있는지 검토해야 합니다.

## 적용 범위와 기준은 팀 및 프로젝트의 결정 사항입니다.[​](#적용-범위와-기준은-팀-및-프로젝트의-결정-사항입니다 "해당 헤딩으로 이동")

마지막으로, 다음 내용에서는 이 규칙들을 얼마나 엄격하게 적용할지는 팀과 프로젝트에 따라 달라진다는 점을 강조합니다.

예를 들어:

* **초기 단계 제품**처럼 요구사항 변동이 크고 빠른 반복이 잦은 서비스라면,
  <br />
  <!-- -->
  단기적인 개발 속도를 위해 어느 정도의 cross-import를 허용할 수도 있습니다.
* 반대로, **장기 운영이 전제되거나 규제 요구사항이 높은 시스템**은
  <br />
  <!-- -->
  더 엄격한 경계와 layer 설계를 통해 장기적인 안정성과 유지보수성을 얻는 편이 낫습니다.

우리는 cross-import를 **절대 금지 규칙**으로 보지 않습니다.<br /><!-- -->대신, **일반적으로는 피해야 하는 의존성**으로 취급합니다.

cross-import를 도입할 때에는, 그것이 **의도적이고 의식적인 설계 선택**인지 인지해야 합니다.<br /><!-- -->또한 이 선택을 문서화하고, 시스템이 진화함에 따라 주기적으로 다시 검토하는 것이 좋습니다.

팀은 다음과 같은 점들에 대해 서로 합의를 맞출 필요가 있습니다.

* 우리 팀/프로젝트에서 원하는 엄격함 수준은 어느 정도인지
* 그 엄격함을 lint, 코드 리뷰, 문서 등에 어떻게 반영할지
* 도메인과 아키텍처가 성숙해지면서 cross-import를 어떤 주기와 기준으로 다시 점검할지

## 참고 자료[​](#참고-자료 "해당 헤딩으로 이동")

* [(스레드) Cross-import가 불가피한 상황 논의](https://t.me/feature_sliced/4515)
* [(스레드) Entity에서 Cross-import 해결 방법](https://t.me/feature_sliced/3678)
* [(스레드) Cross-import와 책임 범위 관계](https://t.me/feature_sliced/3287)
* [(스레드) Segment 간 import 이슈 해결](https://t.me/feature_sliced/4021)
* [(스레드) Shared 내부 구조의 Cross-import 해결](https://t.me/feature_sliced/3618)


---

# Desegmentation

Desegmentation (also known as horizontal slicing or packaging by layer) is a code organization pattern where files are grouped by their technical roles rather than by the business domains they serve. This means code with similar technical functions is stored in the same place, regardless of the business logic it handles.

This approach is popular in meta-frameworks like Next and Nuxt due to its simplicity, as it's easy to get started and enables features like auto-imports and file-based routing:

* 📂 app

  <!-- -->

  * 📂 components

    <!-- -->

    * 📄 DeliveryCard.jsx
    * 📄 DeliveryChoice.jsx
    * 📄 RegionSelect.jsx
    * 📄 UserAvatar.jsx

  * 📂 actions

    <!-- -->

    * 📄 delivery.js
    * 📄 region.js
    * 📄 user.js

  * 📂 composables

    <!-- -->

    * 📄 delivery.js
    * 📄 region.js
    * 📄 user.js

  * 📂 constants

    <!-- -->

    * 📄 delivery.js
    * 📄 region.js
    * 📄 user.js

  * 📂 utils

    <!-- -->

    * 📄 delivery.js
    * 📄 region.js
    * 📄 user.js

  * 📂 stores

    <!-- -->

    * 📂 delivery

      <!-- -->

      * 📄 getters.js
      * 📄 actions.js

This pattern also occurs in FSD codebases, in the form of generic folders:

* 📂 features
  <!-- -->
  * 📂 delivery
    <!-- -->
    * 📂 ui
      <!-- -->
      * 📂 components ⚠️
* 📂 entities
  <!-- -->
  * 📂 recommendations
    <!-- -->
    * 📂 utils ⚠️

Files can also be a source of desegmentation. Files like `types.ts` can aggregate multiple domains, complicating navigation and future refactoring, especially in layers like `pages` or `widgets`:

* 📂 pages

  <!-- -->

  * 📂 delivery

    <!-- -->

    * 📄 index.ts

    * 📂 ui

      <!-- -->

      * 📄 DeliveryCard.tsx
      * 📄 DeliveryChoice.tsx
      * 📄 UserAvatar.tsx

    * 📂 model

      <!-- -->

      * 📄 types.ts ⚠️
      * 📄 utils.ts ⚠️

    * 📂 api
      <!-- -->
      * 📄 endpoints.ts ⚠️

- types.ts
- utils.ts
- endpoints.ts

pages/delivery/model/types.ts

```ts
// ❌ Bad: Mixed business domains in generic file
export interface DeliveryOption {
  id: string;
  name: string;
  price: number;
}

export interface UserInfo {
  id: string;
  name: string;
  avatar: string;
}
```

pages/delivery/model/utils.ts

```ts
// ❌ Bad: Mixed business domains in generic file
export function formatDeliveryPrice(price: number) {
  return `$${price.toFixed(2)}`;
}

export function getUserInitials(name: string) {
  return name.split(' ').map(n => n[0]).join('');
}
```

pages/delivery/api/endpoints.ts

```ts
// ❌ Bad: Mixed business domains in generic file
export async function fetchDeliveryOptions() { /* ... */ }
export async function fetchUserInfo() { /* ... */ }
```

## The Problem[​](#the-problem "해당 헤딩으로 이동")

While this structure is easy to start with, it can lead to scalability issues in larger projects:

* Low Cohesion: Modifying a single feature often requires editing files in multiple large folders, such as `pages`, `components`, and `stores`.

* Tight Coupling: Components can have unexpected dependencies, leading to complex and tangled dependency chains.

* Difficult Refactoring: It requires additional effort to manually extract code related to a specific domain.

## Solution[​](#solution "해당 헤딩으로 이동")

Group all code that relates to a specific domain in one place.

Avoid generic folder names such as `types`, `components`, `utils`, as well as generic file names like `types.ts`, `utils.ts`, or `helpers.ts`. Instead, use names that directly reflect the domain they represent.

Avoid generic file names like `types.ts` if possible, especially in slices with multiple domains:

* 📂 pages

  <!-- -->

  * 📂 delivery

    <!-- -->

    * 📄 index.tsx

    * 📂 ui

      <!-- -->

      * 📄 DeliveryPage.tsx
      * 📄 DeliveryCard.tsx
      * 📄 DeliveryChoice.tsx
      * 📄 UserInfo.tsx

    * 📂 model

      <!-- -->

      * 📄 delivery.ts
      * 📄 user.ts

## See Also[​](#see-also "해당 헤딩으로 이동")

* [(Article) About Low Coupling and High Cohesion clearly](https://enterprisecraftsmanship.com/posts/cohesion-coupling-difference/)
* [(Article) Low Coupling and High Cohesion. The Law of Demeter](https://medium.com/german-gorelkin/low-coupling-high-cohesion-d36369fb1be9)


---

# Excessive Entities

Feature-Sliced Design에서 `entities` Layer는 하위 Layer에 속하며, 재사용 가능한 도메인(비지니스) 로직을 담는 곳입니다.<br /><!-- -->이 Layer는 접근성이 높아서, `shared`를 제외한 거의 모든 Layer가 `entities`를 참조할 수 있어 접근 범위가 넓습니다.

다만 접근성이 높은 만큼 주의할 점도 있습니다.<br />`entities`에 코드가 추가/수정되거나 파일 경로가 바뀌면, 상위 Layer의 여러 Slice에서 그 변경을 함께 따라가야 할 수 있습니다.<br /><!-- -->그래서 리팩토링 비용이 커지기 전에, `entities`는 특히 경계와 역할을 더 명확하게 정의하고 관리하는 편이 좋습니다.

`entities`에 코드가 불필요하게 많이 쌓이면 보통 다음 문제가 같이 나타납니다.

* **경계가 모호해집니다**: “이 로직을 `entities`에 두는 게 맞나?” 같은 판단이 계속 필요해집니다.
* **결합도가 올라갑니다**: 여러 도메인이 서로 얽히면서 수정이 어려워집니다.
* **Import 딜레마가 생깁니다**: 코드가 동일 Layer의 다른 entity Slice로 흩어지면서, Import가 복잡해지고 선택이 어려워집니다.

## How to keep `entities` Layer clean[​](#how-to-keep-entities-layer-clean "해당 헤딩으로 이동")

### 0. `entities` Layer 없이 시작하는 것도 가능합니다[​](#0-entities-layer-없이-시작하는-것도-가능합니다 "해당 헤딩으로 이동")

`entities` Layer를 만들지 않으면 FSD가 아니라고 생각하기 쉽지만, 그렇지 않습니다.<br /><!-- -->애플리케이션에 `entities` Layer가 없어도 FSD 규칙이 깨지지 않습니다.<br /><!-- -->오히려 구조가 단순해지고, 나중에 규모가 커졌을 때 `entities`를 도입할 수 있도록 확장성을 확보할 수 있습니다.

예를 들어 애플리케이션이 **thin client**에 가깝다면, 대부분 `entities` Layer가 필요하지 않습니다.

What are thick and thin clients?

thick client와 thin client의 구분은 “데이터 처리와 비즈니스 로직을 어디서 처리하느냐”를 기준으로 합니다.

* **thin client**: 대부분의 처리를 백엔드에서 수행합니다. 클라이언트에서는 비즈니스 로직을 최소화하고, 주로 백엔드와 데이터를 주고받습니다.
* **thick client**: 클라이언트에서 의미 있는 비즈니스 로직을 많이 처리합니다. 이런 경우 `entities` Layer를 두면 도메인 로직을 구조적으로 정리하기가 더 수월합니다.

이 구분은 딱 둘 중 하나로만 나뉘지 않습니다.<br /><!-- -->같은 애플리케이션이라도 일부는 thick client처럼, 다른 일부는 thin client처럼 동작할 수 있습니다.

### 1. Slice를 처음부터 잘게 나누지 않습니다[​](#1-slice를-처음부터-잘게-나누지-않습니다 "해당 헤딩으로 이동")

FSD 2.1은 Slice를 미리 잘게 쪼개기보다, 필요해졌을 때 분리하는 접근을 권장합니다.<br /><!-- -->이 원칙은 `entities` Layer에도 그대로 적용됩니다.

처음에는 다음처럼 시작해도 됩니다.

1. page 또는 widget/feature Slice의 `model` Segment에 로직을 둡니다.
2. 요구사항이 어느 정도 안정되고, “이 로직은 여러 곳에서 재사용된다”가 분명해졌을 때 `entities`로 옮기는 리팩토링을 고려합니다.

여기서 중요한 점은 "언제 옮기느냐"입니다.<br /><!-- -->코드를 `entities`로 옮기는 시점이 늦을수록, 리팩토링 리스크가 줄어듭니다. `entities`의 코드는 `shared`를 제외한 모든 Layer에서 쓰일 수 있어서, 변경이 여러 곳의 동작에 영향을 줄 수 있기 때문입니다.

### 2. 불필요한 Entities를 만들지 않습니다[​](#2-불필요한-entities를-만들지-않습니다 "해당 헤딩으로 이동")

비즈니스 로직이 있다고 해서 항상 entity를 만들어야 하는 것은 아닙니다.<br /><!-- -->먼저 `shared/api`의 타입을 활용하고, 로직은 현재 Slice의 `model` Segment에 두는 방식을 우선 고려합니다.

재사용 가능한 비즈니스 로직이 정말 필요하다면, 다음처럼 역할을 나누는 편이 좋습니다.

* 데이터 정의(예: 백엔드 응답 타입)는 `shared/api`에 둡니다.
* 재사용 로직은 entity Slice의 `model` Segment에 둡니다.

```
📂 entities
  📂 order
    📄 index.ts
    📂 model
      📄 apply-discount.ts // Business logic using OrderDto from shared/api
📂 shared
  📂 api
    📄 index.ts
    📂 endpoints
      📄 order.ts
```

### 3. CRUD는 `entities`에 두지 않는 편이 좋습니다[​](#3-crud는-entities에-두지-않는-편이-좋습니다 "해당 헤딩으로 이동")

CRUD는 필수지만, 많은 경우 비즈니스 의미가 크지 않은 반복 코드가 됩니다.<br /><!-- -->이런 코드가 `entities`에 쌓이면 Layer가 지저분해지고, 중요한 로직이 눈에 잘 띄지 않게 됩니다.

```
📂 shared
  📂 api
    📄 client.ts
    📄 index.ts
    📂 endpoints
      📄 order.ts // Contains all order-related CRUD operations
      📄 products.ts
      📄 cart.ts
```

대신 CRUD는 `shared/api`에 둡니다.

CRUD가 단순 호출 수준을 넘어, 예를 들어 여러 요청을 묶어서 일관성을 보장해야 하거나, 실패 시 rollback, transaction 같은 처리가 필요한 경우에는 `entities`가 맞는지 다시 판단할 수 있지만, 신중하게 적용하는 편이 좋습니다.

### 4. 인증 데이터는 `shared`에 둡니다[​](#4-인증-데이터는-shared에-둡니다 "해당 헤딩으로 이동")

토큰이나 로그인 응답에 포함된 사용자 DTO처럼 인증 과정에서만 쓰이는 데이터는 `user` entity를 만들기보다 `shared`에 두는 편이 좋습니다.<br /><!-- -->이 데이터는 인증 Context에 종속적이며, 인증 범위를 벗어나 재사용될 가능성이 낮습니다.

* 로그인 응답은 상황에 따라 포함하는 정보가 달라질 수 있습니다(예: 공개/비공개 프로필).
* 이런 데이터를 entity로 올려버리면, 다른 곳에서 재사용하려다가 `shared`와 `entities` 사이 의존 관계가 꼬이거나,
  <br />
  <!-- -->
  cross-import를 표시하기 위한 `@x` 사용이 늘면서 구조가 더 복잡해질 수 있습니다.

따라서 인증과 직접 관련된 데이터는 `shared/auth` 또는 `shared/api`에 두는 방식을 권장합니다.

```
📂 shared
  📂 auth
    📄 use-auth.ts // authenticated user info or token
    📄 index.ts
  📂 api
    📄 client.ts
    📄 index.ts
    📂 endpoints
      📄 order.ts
```

인증 구현은 [Authentication 가이드](/kr/docs/guides/examples/auth.md)를 참고하세요.

### 5. Cross-import를 최소화합니다[​](#5-cross-import를-최소화합니다 "해당 헤딩으로 이동")

FSD는 `@x` 표기를 통해 cross-import를 허용하지만, 이 방식은 기술적 문제(예: 순환 의존)를 만들 수 있습니다.<br /><!-- -->이를 피하려면 entity를 서로 섞이지 않게 분리된 도메인 단위로 설계해 cross-import 자체가 필요 없도록 만드는 편이 좋습니다.

예를 들어 주문 아이템, 고객 정보처럼 항상 함께 움직이는 로직이 있다면, 이를 여러 entity로 쪼개기보다 order-info 같은 하나의 entity slice(모듈) 안에 캡슐화하는 방식이 더 낫습니다.

**Non-Isolated Business Context (Avoid):**

```
📂 entities
  📂 order
    📂 @x
    📂 model
  📂 order-item
    📂 @x
    📂 model
  📂 order-customer-info
    📂 @x
    📂 model
```

**Isolated Business Context (Preferred):**

```
📂 entities
  📂 order-info
    📄 index.ts
    📂 model
      📄 order-info.ts
```

이렇게 하면 관련 코드가 한 곳에 모여 구조가 단순해지고, 강하게 결합된 로직이 여러 모듈로 흩어져 생기는 **변경 여파**도 줄일 수 있습니다.<br /><!-- -->또한 강하게 결합된 로직을 외부에서 수정/변경해야 하는 상황을 줄일 수 있습니다.


---

# Routing

WIP

작성 진행 중

행을 앞당기고 싶다면 다음을 도와주세요:

* 📢 의견 공유 [글에 댓글·이모지 달기](https://github.com/feature-sliced/documentation/issues/169)
* 💬 자료 모으기 [채팅방에 관련 자료 남기기](https://t.me/feature_sliced)
* ⚒️ 기여하기 [다른 방식으로 기여](https://github.com/feature-sliced/documentation/blob/master/CONTRIBUTING.md)

<br />

*🍰 Stay tuned!*

## 상황[​](#상황 "해당 헤딩으로 이동")

Page의 URL이 하위 Layer에 하드코딩되어 있는 경우가 있습니다.

entities/post/card

```
<Card>
    <Card.Title 
        href={`/post/${data.id}`}
        title={data.name}
    />
    ...
</Card>
```

## 문제점[​](#문제점 "해당 헤딩으로 이동")

URL이 Page Layer에 집중되지 않고, 하위 Layer에 분산되어 관리됩니다.

## 무시했을 때의 결과[​](#무시했을-때의-결과 "해당 헤딩으로 이동")

URL 변경 시 Page Layer 외의 여러 하위 Layer에 있는 URL과 redirect 로직을 모두 고려해야 합니다.

결과적으로 단순한 Product Card 같은 Component도 Page의 책임을 가지게 되어, 프로젝트 구조가 불필요하게 복잡해집니다.

## 해결 방안[​](#해결-방안 "해당 헤딩으로 이동")

URL과 redirect 로직은 Page Layer와 그 상위 Layer에서만 다루도록 합니다.

이를 위해 composition, props 전달, Factory 패턴 등을 활용해 URL 정보를 하위 Layer에 전달합니다.

## 참고 자료[​](#참고-자료 "해당 헤딩으로 이동")

* [(스레드) Entity/Feature/Widget에서 Routing 처리의 영향](https://t.me/feature_sliced/4389)
* [(스레드) Page에서만 Route 로직을 다뤄야 하는 이유](https://t.me/feature_sliced/3756)


---

# 기존 아키텍처에서 FSD로의 마이그레이션

이 가이드는 기존 아키텍처를 **Feature-Sliced Design(FSD)** 으로 단계별 전환하는 방법을 설명합니다.<br /><!-- -->아래 폴더 구조를 예시로 살펴보세요. (파란 화살표를 클릭하면 펼쳐집니다).

📁 src

* 📁 actions

  * 📁 product
  * 📁 order

* 📁 api

* 📁 components

* 📁 containers

* 📁 constants

* 📁 i18n

* 📁 modules

* 📁 helpers

* 📁 routes

  * 📁 products.jsx
  * 📄 products.\[id].jsx

* 📁 utils

* 📁 reducers

* 📁 selectors

* 📁 styles

* 📄 App.jsx

* 📄 index.js

## 시작 전 체크리스트[​](#before-you-start "해당 헤딩으로 이동")

Feature-Sliced Design(FSD)이 **정말 필요한지 먼저 확인하세요.**<br /><!-- -->모든 프로젝트가 새로운 아키텍처를 요구하는 것은 아닙니다.

### 전환을 고려해야 할 징후[​](#전환을-고려해야-할-징후 "해당 헤딩으로 이동")

1. 신규 팀원이 프로젝트에 적응하기 어려워하는 경우
2. 코드 일부를 수정할 때, 관련 없는 다른 코드에 오류가 발생하는 경우가 **잦은** 경우
3. 새 기능을 추가할 때 고려해야 할 사항이 너무 많아 어려움을 겪는 경우

**팀의 합의 없이 FSD 전환을 시작하지 마세요.**<br /><!-- -->팀 리더라도 전환의 이점이 학습/전환 비용을 상회한다는 점을 먼저 설득해야 합니다.<br /><!-- -->또한, 개선 효과가 바로 눈에 띄지 않을 수 있으므로 **팀원** 및 **프로젝트 매니저(PM)** 의 승인을 사전에 확보하고 이점을 공유하세요.

PM 설득 시 고려할 사항

* FSD 전환은 단계적으로 진행할 수 있어 기존 기능 개발을 중단하지 않아도 됩니다.
* 명확한 아키텍처 구조는 신규 개발자 온보딩 시간을 단축합니다.
* 공식 문서를 활용하면 별도 문서 유지·관리 비용을 절감할 수 있습니다.

***

마이그레이션을 시작하기로 결정했다면, `📁 src` 폴더에 별칭(alias)을 설정하는 것을 첫 단계로 삼으세요.<br />

## 1단계: 페이지 단위로 코드 분리하기[​](#divide-code-by-pages "해당 헤딩으로 이동")

대부분의 커스텀 아키텍처는 규모와 관계없이 이미 어느 정도 페이지 단위로 코드를 나누고 있습니다.<br />`📁 pages` 폴더가 있다면 이 단계를 건너뛰어도 됩니다.

위에 예시 폴더처럼 `📁 routes`만 있다면 다음 순서를 따르세요.

1. `📁 pages` 폴더를 새로 만듭니다.
2. `📁 routes`에 있던 **페이지용 컴포넌트**를 가능한 한 모두 `📁 pages` 폴더로 옮깁니다.
3. 코드를 옮길 때마다 해당 페이지 전용 폴더를 만들고 그 안에 `index.tsx` 파일을 추가해 **진입점(entry point)** 를 노출합니다.

note

이 단계에서는 **Page A에서 Page B의 코드를 import**해도 괜찮습니다.<br /><!-- -->나중 단계에서 이러한 의존성을 분리할 예정이니, 우선 **페이지 폴더를 만드는 것**에 집중하세요.

**📁 Route File**

route file:src/routes/products.\[id].js

```
export { ProductPage as default } from "src/pages/product";
```

**📁 Page Index File**

src/pages/product/index.js

```
export { ProductPage } from "./ProductPage.jsx";
```

**📁 Page Component File**

src/pages/product/ProductPage.jsx

```
export function ProductPage(props) {
    return <div />;
}
```

## 2단계: 페이지 외부 코드를 분리하기[​](#separate-everything-else-from-pages "해당 헤딩으로 이동")

**📁 src/shared 폴더를 만들고,** 📁 pages 또는 📁 routes를 import하지 않는 모든(파일)은 이 폴더로 모읍니다.<br />**📁 src/app 폴더를 만들고,** 📁 pages 또는 📁 routes를 import하는 모듈과 라우트 정의 파일은 이 폴더에 배치합니다.

> **Shared layer는 slice 개념이 존재하지 않기 때문에,** 서로 다른 segment 간에도 자유롭게 import할 수 있습니다

이제 폴더 구조는 다음과 같아야 합니다:

📁 src

* 📁 app

  * 📁 routes

    * 📄 products.jsx
    * 📄 products.\[id].jsx

  * 📄 App.jsx

  * 📄 index.js

* 📁 pages

  * 📁 product

    * 📁 ui

      * 📄 ProductPage.jsx

    * 📄 index.js

  * 📁 catalog

* 📁 shared

  * 📁 actions
  * 📁 api
  * 📁 components
  * 📁 containers
  * 📁 constants
  * 📁 i18n
  * 📁 modules
  * 📁 helpers
  * 📁 utils
  * 📁 reducers
  * 📁 selectors
  * 📁 styles

## 3단계: 페이지 간 cross-imports 해결[​](#tackle-cross-imports-between-pages "해당 헤딩으로 이동")

한 페이지가 다른 페이지의 코드를 직접 import하고 있다면, 아래 두 가지 방식 중 하나로 의존성을 정리합니다.

| 방법                                | 사용 시점                                                      |
| ----------------------------------- | -------------------------------------------------------------- |
| **A. 코드 복사하여 독립시키기**     | 페이지별로 로직이 달라질 가능성이 높거나, 재사용성이 낮은 경우 |
| **B. Shared로 이동하여 공통화하기** | 여러 페이지에서 반복적으로 사용되는 경우                       |

* Shared 이동 위치 예시

  <!-- -->

  * UI 구성 요소 → `📁 shared/ui`
  * 설정 상수   → `📁 shared/config`
  * 백엔드 호출  → `📁 shared/api`

note

코드를 복사하는 것은 잘못이 아닙니다.<br /><!-- -->경우에 따라서는 **중복을 허용하더라도 페이지 간 의존성을 줄이는 것**이 더 중요합니다.<br /><!-- -->다만, 비즈니스 로직처럼 변경 가능성이 큰 핵심 부분은 중복을 피하고, 복사할 때에도 가능한 한 DRY 원칙을 고려합니다.

## 4단계: Shared Layer 정리하기[​](#unpack-shared-layer "해당 헤딩으로 이동")

**한 페이지에서만 사용되는 코드**는 해당 페이지의 **slice**로 이동합니다.<br />`actions, reducers, selectors` 역시 예외가 아니며, **사용되는 위치와 가까운 곳**에 두는 것이 가장 좋습니다.

Shared는 모든 layer가 의존할 수 있는 **공통 의존 지점이**기 때문에,<br /><!-- -->이곳에 코드를 과도하게 쌓아두지 않고 최소한으로 유지하는 것이 변경 위험을 줄이는 핵심 원칙입니다.

이 단계를 마치면 폴더 구조는 아래와 같은 형태가 되는 것이 자연스럽습니다:

📁 src

* 📁 app (unchanged)

* 📁 pages

  * 📁 product

    * 📁 actions

    * 📁 reducers

    * 📁 selectors

    * 📁 ui

      * 📄 Component.jsx
      * 📄 Container.jsx
      * 📄 ProductPage.jsx

    * 📄 index.js

  * 📁 catalog

* 📁 shared (only objects that are reused)

  * 📁 actions
  * 📁 api
  * 📁 components
  * 📁 containers
  * 📁 constants
  * 📁 i18n
  * 📁 modules
  * 📁 helpers
  * 📁 utils
  * 📁 reducers
  * 📁 selectors
  * 📁 styles

## 5단계: 기술적 목적별 segment 정리[​](#organize-by-technical-purpose "해당 헤딩으로 이동")

| segment  | 용도 예시                          |
| -------- | ---------------------------------- |
| `ui`     | Components, formatters, styles     |
| `api`    | Backend requests, DTOs, mappers    |
| `model`  | Store, schema, business logic      |
| `lib`    | Shared utilities / helpers         |
| `config` | Configuration files, feature flags |

> **무엇인지**가 아니라 **무엇을 위해 존재하는지**를 기준으로 폴더를 구분합니다.<br /><!-- -->따라서 `components`, `utils`, `types`처럼 목적이 모호한 폴더 이름은 지양합니다.

1. **각 페이지 내부**에서, 필요한 `segment(ui, model, api 등)`를 구성합니다.

2. **Shared 폴더는 공통 기능만 남기도록 정리합니다.**

   * `components/containers` → `shared/ui`
   * `helpers/utils` → `shared/lib` (기능별 그룹화 후)
   * `constants` → `shared/config`

## 선택 단계[​](#optional-steps "해당 헤딩으로 이동")

### 6단계: 여러 페이지에서 재사용되는 Redux slice를 Entities / Features layer로 분리하기[​](#form-entities-features-from-redux "해당 헤딩으로 이동")

여러 페이지에서 반복적으로 사용되는 Redux **slice**는 대부분 **product, user**처럼 명확한 **business entity**를 표현합니다.<br /><!-- -->이러한 slice는 **Entities layer**로 이동하며, **entity**마다 별도의 폴더를 구성합니다.<br /><!-- -->반대로, 댓글 작성처럼 **사용자의 특정 행동(action)** 을 중심으로 한 **slice**는 **Features layer**로 옮겨 독립적으로 관리합니다.

**Entities**와 **Features**는 서로 의존하지 않고 사용할 수 있도록 설계해야 합니다.<br /><!-- -->Entity 간의 관계가 필요하다면 [Business-Entities Cross-Relations 가이드](/kr/docs/guides/examples/types.md#business-entities-and-their-cross-references)를 참고해 구조화하면 됩니다.<br /><!-- -->해당 **slice**와 연관된 API 함수는 `📁 shared/api`에 그대로 두어도 괜찮습니다.

### 7단계: modules 폴더 리팩터링[​](#refactor-your-modules "해당 헤딩으로 이동")

`📁 modules`는 과거에 비즈니스 로직을 모아두던 공간으로, 성격상 **Features layer**와 비슷합니다.<br /><!-- -->다만, 앱 Header처럼 **large UI block**(예: global Header, Sidebar)이라면 **Widgets layer**로 옮기는 편이 좋습니다.

### 8단계: shared/ui에 presentational UI 기반 마련하기[​](#form-clean-ui-foundation "해당 헤딩으로 이동")

`📁 shared/ui`에는 비즈니스 로직이 전혀 없는, 재사용 가능한 presentational UI 컴포넌트만 남겨야 합니다.<br /><!-- -->기존 `📁 components / 📁 containers`에 있던 컴포넌트에서 비즈니스 로직을 분리해 상위 layer로 이동시킵니다.<br /><!-- -->여러 곳에서 쓰이지 않는 부분은 **복사(paste)** 해서 각 layer에서 독립적으로 관리해도 문제 없습니다.

## 참고 자료[​](#see-also "해당 헤딩으로 이동")

* [(러시아어 영상) Ilya Klimov — "끝없는 리팩터링의 악순환에서 벗어나기: 기술 부채가 동기와 제품에 미치는 영향](https://youtu.be/aOiJ3k2UvO4)


---

# Migration from v1 to v2

## v2 도입 배경[​](#v2-도입-배경 "해당 헤딩으로 이동")

**feature-slices** 개념은 2018년 [첫 발표](https://t.me/feature_slices)된 이후 다양한 프로젝트 경험과 커뮤니티 피드백을 통해 지속적으로 발전해 왔습니다.<br /><!-- -->그 과정에서도 **[기본 원칙](https://feature-sliced.design/featureslices.dev/v1.0.html)**-표준화된 프로젝트 구조, 비즈니스 로직 기반 분리, isolated features, Public API—는 그대로 유지되었습니다.

그러나 v1에는 다음과 같은 한계가 존재했습니다:

* 과도한 **boilerplate** 발생
* 추상화 규칙이 모호해 **코드베이스 복잡도** 상승
* 암묵적 설계로 **확장/온보딩 어려움**

이를 해결하기 위해 등장한 것이 **[v2](https://github.com/feature-sliced/documentation)** 입니다.<br /><!-- -->v2는 기존 장점을 유지하는 동시에 이러한 문제들을 보완하도록 설계되었습니다.<br /><!-- -->또한 [Oleg Isonen](https://github.com/kof)이 발표한 [feature-driven](https://github.com/feature-sliced/documentation/tree/rc/feature-driven) 등 유사 방법론의 장점을 반영해 더 **유연하고**, **명확하며**, **효율적인** 구조로 발전했습니다.

> 이 과정에서 방법론의 공식 명칭은 feature-slice에서 **feature-sliced**로 정식화되었습니다.

## v2 마이그레이션 이유[​](#v2-마이그레이션-이유 "해당 헤딩으로 이동")

> `WIP:` 문서는 계속 업데이트 중이며, 일부 내용은 변경될 수 있습니다.

### 직관적 구조 제공[​](#직관적-구조-제공 "해당 헤딩으로 이동")

v2는 **layer → slice → segment** 라는 세 가지 개념만 이해하면 구조적 결정을 쉽게 내릴 수 있습니다.<br /><!-- -->덕분에 신규 팀원이 **어디에 어디에 둘지** 고민할 필요가 줄어들어 온보딩 속도가 크게 향상됩니다.

### 유연한 모듈화[​](#유연한-모듈화 "해당 헤딩으로 이동")

* **독립 영역**은 slice 단위로, **전역 흐름**은 Processes layer로 분리해 확장성을 확보합니다.
* 새로운 module을 추가할 때 *(layer → slice → segment)* 규칙만 따르면 폴더 재배치나 리팩터링 부담이 크게 줄어듭니다.

#### 커뮤니티/도구 지원 확대[​](#커뮤니티도구-지원-확대 "해당 헤딩으로 이동")

v2는 **코어 팀** 과 커뮤니티가 함께 발전시키고 있으며, 다음과 같은 리소스도 제공됩니다.<br /><!-- -->다음 리소스를 활용해 보세요:

* **실제 사례 공유**: 다양한 프로젝트 환경에서의 적용 사례
* **단계별 가이드**: 설정·구성·운영 전 과정을 담은 튜토리얼
* **코드 템플릿 & 예제**: 시작부터 배포까지 참고할 수 있는 실전 코드
* **온보딩 문서**: 신규 개발자를 위한 개념 요약 및 학습 자료
* **검증 툴킷**: steiger CLI 등 정책 준수/lint를 지원하는 유틸리티

> v1도 계속 지원되지만, 새로운 기능과 개선은 **v2**에 우선 적용됩니다.<br /><!-- -->주요 업데이트 시 **안정적인 마이그레이션 경로**도 함께 제공합니다.

## 주요 변경 사항[​](#주요-변경-사항 "해당 헤딩으로 이동")

### Layer 구조 명확화[​](#layer-구조-명확화 "해당 헤딩으로 이동")

v2는 layer를 다음과 같이 명확히 구분합니다:

`/app` > `/processes` > **`/pages`** > **`/features`** > `/entities` > `/shared`

모든 모듈이 `pages, features`에만 속하지 않습니다.<br /><!-- -->이 구조는 [layer 의존 규칙](https://t.me/atomicdesign/18708)을 명확히 설정할 수 있도록 돕습니다.<br />**상위 layer**는 더 넓은 **context**를 제공하며, **하위 layer**는 더 낮은 **변경 리스크와 높은 재사용성**을 갖습니다.

### Shared 통합[​](#shared-통합 "해당 헤딩으로 이동")

`src` 루트에 흩어져 있던 UI, lib, API 인프라 추상화를 `/src/shared`로 통합했습니다.

* `shared/ui` - 공통 UI components(선택 사항)
  <!-- -->
  * *기존 `Atomic Design` 사용도 가능합니다.*
* `shared/lib` - 재사용 가능한 helper libraries
  <!-- -->
  * *무분별한 helper dump 지양*
* `shared/api` - API entry points
  <!-- -->
  * *각 feature/page 내 local 정의 가능하지만, 전역 entry point 집중을 권장*
* `shared` 폴더에는 **business logic** 의존을 두지 않습니다
  <!-- -->
  * *불가피할 경우 `entities` layer 이상으로 로직을 옮기세요.*

### Entities / Processes Layer 추가[​](#entities--processes-layer-추가 "해당 헤딩으로 이동")

v2에서는 로직 복잡성과 높은 결합을 줄이기 위한 **새로운 추상화**가 추가되었습니다.

* **`/entities`**
  <br />
  <!-- -->
  프론트엔드에서 사용되는 **business entities**(예: `user`, `order`, `i18n`, `blog`)를 담당하는 layer입니다.
* **`/processes`**
  <br />
  <!-- -->
  애플리케이션 전반에 걸친 **비즈니스 process**(예: `payment`, `auth`, `quick-tour`)를 캡슐화하는 선택적 layer입니다.
  <br />
  <!-- -->
  process *로직이 여러 페이지에 분산될 때* 도입을 권장합니다.

### 추상화/네이밍 가이드[​](#추상화네이밍-가이드 "해당 헤딩으로 이동")

아래는 v2 권장 네이밍과 이전 명칭 간의 대응 관계입니다.<br /><!-- -->아래에서는 v2 권장 layer·segment 명칭을 이전 명칭과 대응하여 정리했습니다.<br /><!-- -->추상화/네이밍 관련 상세 가이드는 [명확한 네이밍 권장사항](/kr/docs/about/understanding/naming.md)을 참고하세요.

#### Layer[​](#layer "해당 헤딩으로 이동")

* `/app` — **Application init**
  * *이전 명칭: `app`, `core`,`init`, `src/index` (가끔 사용됨)*
* `/processes` — [**Business process**](https://github.com/feature-sliced/documentation/discussions/20)
  * *이전 명칭: `processes`, `flows`, `workflows`*
* `/pages` — **Application page**
  * *이전 명칭: `pages`, `screens`, `views`, `layouts`, `components`, `containers`*
* `/features` — [**Feature module**](https://github.com/feature-sliced/documentation/discussions/23)
  * *이전 명칭: `features`, `components`, `containers`*
* `/entities` — [**Business entity**](https://github.com/feature-sliced/documentation/discussions/18#discussioncomment-422649)
  * *이전 명칭: `entities`, `models`, `shared`*
* `/shared` — [**Infrastructure**](https://github.com/feature-sliced/documentation/discussions/31#discussioncomment-453020) 🔥
  <!-- -->
  * *이전 명칭: `shared`, `common`, `lib`*

#### Segment[​](#segment "해당 헤딩으로 이동")

* `/ui` — [**UI segment**](https://github.com/feature-sliced/documentation/discussions/31#discussioncomment-453132) 🔥
  <!-- -->
  * *이전 명칭: `ui`, `components`, `view`*
* `/model` — [**비즈니스 로직 segment**](https://github.com/feature-sliced/documentation/discussions/31#discussioncomment-472645) 🔥
  <!-- -->
  * *이전 명칭: `model`, `store`, `state`, `services`, `controller`*
* `/lib` — **보조 코드 segment**
  * *이전 명칭: `lib`, `libs`, `utils`, `helpers`*
* `/api` — [**API segment**](https://github.com/feature-sliced/documentation/discussions/66)
  * *이전 명칭: `api`, `service`, `requests`, `queries`*
* `/config` — **애플리케이션 설정 segment**
  * *이전 명칭: `config`, `env`, `get-env`*

## 낮은 결합 원칙 강화[​](#낮은-결합-원칙-강화 "해당 헤딩으로 이동")

Layer 구조가 명확해지면서 [Zero-Coupling, High-Cohesion 원칙](/kr/docs/reference/slices-segments.md#zero-coupling-high-cohesion)을 보다 쉽게 지킬 수 있게 되었습니다.<br /><!-- -->완전한 분리가 어렵다면 Public API 등 명확하게 드러나는 인터페이스를 두어 경계를 명확히 하고,<br /><!-- -->가능한 한 하위 layer에서 의존성이 내려가도록 구조화할 것을 권장합니다.

## 참고 자료[​](#참고-자료 "해당 헤딩으로 이동")

* [React SPB Meetup #1 발표 노트](https://t.me/feature_slices)
* [React Berlin Talk - Oleg Isonen Feature Driven Architecture](https://www.youtube.com/watch?v=BWAeYuWFHhs)
* [v1↔v2 구조 비교(텔레그램)](https://t.me/feature_sliced/493)
* [v2에 대한 새로운 아이디어와 설명 (atomicdesign 채팅)](https://t.me/atomicdesign/18708)
* [v2 추상화·네이밍 공식 논의](https://github.com/feature-sliced/documentation/discussions/31)


---

# Migration from v2.0 to v2.1

v2.1의 핵심 변화는 Page 중심(Page-First) 접근 방식을 기반으로 인터페이스 구조를 재정비한 것입니다.

## v2.0 접근 방식[​](#v20-접근-방식 "해당 헤딩으로 이동")

v2.0에서는 애플리케이션을 **Entity**와 **Feature** 단위로 세분화하여 구성했습니다.<br /><!-- -->화면을 이루는 가장 작은 단위(entity 표현, 상호작용 요소 등)를 잘게 나눈 뒤,<br /><!-- -->이를 **Widget**으로 조합하고, 최종적으로 **Page**를 구성하는 방식이었습니다.

이 방식은 재사용성과 모듈화 측면에서 장점이 있었지만, 다음과 같은 문제가 발생했습니다:<br /><!-- -->비즈니스 로직이 대부분 **entity/feature** layer에 과도하게 집중되었고,<br /><!-- -->Page는 단순한 조합 계층으로 남아 고유한 책임이 약해지는 문제가 나타났습니다.

## v2.1 접근 방식[​](#v21-접근-방식 "해당 헤딩으로 이동")

v2.1은 **Pages-First** 사고방식을 도입합니다.<br /><!-- -->개발자가 실제로 코드베이스를 탐색할 때 Page 단위로 구조를 파악하는 것이 더 자연스럽고,<br /><!-- -->구성 요소를 찾는 출발점도 대부분 Page이기 때문입니다.

v2.1의 핵심 원칙은 다음과 같습니다:

* Page 내부에 주요 UI와 비즈니스 로직을 배치합니다.
* Shared layer에는 순수 재사용 요소만 유지합니다.
* 여러 Page에서 실제로 공유되는 로직만 Feature/Entity로 분리합니다.

이 접근 방식의 장점

1. **Page가 명확한 책임 단위**가 되어, 코드의 역할이 분명해집니다.
2. **Shared** layer가 불필요하게 비대해지는 것을 방지해 의존성이 간결해집니다.
3. 공통 로직을 실제로 재사용할 때만 분리하므로 과도한 추상화가 줄어듭니다.

또한 v2.1에서는 **Entity 간 cross-import**를 위한 `@x` 표기법이 **표준화**되었습니다.<br /><!-- -->이를 통해 import 경로를 더 명확하고 일관되게 관리할 수 있습니다.

## 마이그레이션 프로세스[​](#how-to-migrate "해당 헤딩으로 이동")

v2.1은 하위 호환성을 제공합니다.<br /><!-- -->즉, 기존 v2.0 프로젝트는 **수정 없이** 그대로 동작합니다.<br /><!-- -->다만 v2.1의 구조적 장점을 활용하려면 아래 단계를 차례로 적용하면 됩니다.

### 1. Slice 병합[​](#1-slice-병합 "해당 헤딩으로 이동")

v2.1 Page-First 모델에서는 **여러 Page에서 재사용되지 않는** slice는 Page 내부로 병합하는 것을 권장합니다.<br /><!-- -->이렇게 하면 코드 탐색이 빨라지고 유지보수 비용도 줄어듭니다.

#### Steiger로 자동 탐지하기[​](#steiger로-자동-탐지하기 "해당 헤딩으로 이동")

프로젝트 루트에서 [Steiger](https://github.com/feature-sliced/steiger)를 실행하면 v2.1 mental model에 맞추어 slice 사용 여부를 자동으로 분석해줍니다:

```
npx steiger src
```

* [`insignificant-slice`](https://github.com/feature-sliced/steiger/tree/master/packages/steiger-plugin-fsd/src/insignificant-slice)
  <br />
  <!-- -->
  단일 Page에서만 사용되는 slice를 탐지합니다. → **Page 내부로 병합하는 것을 권장**합니다.
* [`excessive-slicing`](https://github.com/feature-sliced/steiger/tree/master/packages/steiger-plugin-fsd/src/excessive-slicing)
  <br />
  <!-- -->
  지나치게 잘게 나뉜 slice를 찾아줍니다. → **유사한 slice를 통합하거나 그룹화하여 탐색성**을 높입니다.

이 명령으로 `한 번만 쓰이는 slice` 목록이 출력됩니다.<br /><!-- -->이제 각 slice의 재사용 여부를 검토하고, 과하다면 해당 page로 병합하거나 비슷한 역할끼리 묶어 보세요.

Slice 관리

Slice는 해당 layer의 namespace를 구성하는 요소입니다.<br /><!-- -->전역 변수를 최소화하듯, slice도 실제로 재사용되는 경우에만 독립 단위로 유지하세요.

한 곳에서만 쓰이는 slice → Page 또는 Feature 내부로 이동<br /><!-- -->여러 Page에서 재사용되는 slice → 그대로 유지

### 2. Cross Import 표준화[​](#2-cross-import-표준화 "해당 헤딩으로 이동")

v2.1에서는 Entity 간 cross-import를 위해 `@x-` 표기법을 사용합니다.

entities/B/some/file.ts

```ts
// v2.1 권장 방식
import type { EntityA } from "entities/A/@x/B";
```

자세한 내용은 [Public API for cross-imports](/kr/docs/reference/public-api.md#public-api-for-cross-imports) 문서를 참고하세요.





