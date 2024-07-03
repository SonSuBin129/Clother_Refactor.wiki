# 개발환경 및 컨벤션
> 본 개발 프로세스 전까지 규칙은 유연하게 변경될 수 있습니다.

## commitlint
> [commitlint](https://commitlint.js.org/)란, 커밋 컨벤션을 강제화하는 일종의 툴입니다. 

> 협업을 하는 경우 커밋 컨벤션을 정의해도 지키기 쉽지 않습니다. 이러한 커밋 컨벤션의 통일성을 더욱 확고하게 하기 위해서 도입합니다.

Clother_Refactoring에서는 아래와 같은 구조의 커밋 메시지를 작성해야 합니다.
```
$ <type>(scope?): <subject>          -- 헤더
  <BLANK>                    -- 빈줄
  <body>                     -- 본문
```
- `<type>`은 commit prefix에 해당합니다. (e.g. feat, style, fix, ...)
- `<subject>`는 해당 commit에서 중점적으로 수행한 작업 내용에 해당합니다. (e.g. OAuth 로그인 기능 추가)
- `<BLANK>`는 빈 줄에 해당합니다.
- `<body>`는 세부적인 작업 내용에 해당합니다.
- `(scope?)`는 유저 서비스와 어드민 서비스의 커밋 내역을 분리하기 위해 사용합니다. 어드민 서비스 작업 시에만 사용되며, `(admin)`으로 통일합니다.
### 지켜야하는 commit rule
1. 헤더를 작성 한 후, `<body>`를 작성하기 전 반드시 빈 줄을 추가해야 합니다(=Enter)
2. `<type>`은 항상 소문자여야 하며, 반드시 작성해야 합니다.
3. `<type>`에 작성할 수 있는 타입은 commit prefix와 동일합니다.(`feat, style, fix, refactor, merge, chore, test, docs`)
4. `<subject>`는 빈 값일 수 없으며, `.`으로 끝나서는 안됩니다.

### commit msg 예시
```
// 틀린 예시 ❌
Feat: 로그인 기능 추가. // type은 항상 소문자로 시작해야 하며, subject는 .으로 끝나면 안됩니다.

feat: 로그인 기능 추가. // subject는 .으로 끝나면 안됩니다.

feat: // subject는 반드시 작성해야 합니다.

로그인 기능 추가 // type은 반드시 작성해야 합니다.

build: 빌드 테스트 // type에는 설정된 commit prefix만 올 수 있으며, body는 한 줄 띄어야 합니다.
- OAuth 로그인 기능으로 변경
```

```
// 올바른 예시 ✅
feat: 로그인 기능 추가 

feat: 로그인 기능 추가

- OAuth 로그인 기능으로 변경
```
## commit & PR prefix
| prefix   | description                                              |
| -------- | -------------------------------------------------------- |
| feat     | 새로운 기능 추가                                                |
| style    | 디자인(css, 레이아웃)추가 및 변경                                    |
| fix      | 버그, 오류 수정 및 변경된 기능 수정                                    |
| refactor | 기능 추가에 해당되지 않는 코드 리팩토링                                   |
| merge    | pull 과정 중 현재 commit과 자동병합이 일어날때 필수적으로 적어줘야하는 commit에 적어줌 |
| chore    | 패키지 매니저 업데이트, 빌드 관련 등 자잘한 변경사항                           |
| test     | 테스트 코드 추가, 수정                                            |
| docs     | README 등 문서 수정                                           |

## Type of Merge
**squash & merge** 방식을 사용합니다.
### Why?
일반 merge를 사용하면, 작업한 브랜치의 커밋 기록이 그대로 base 브랜치에 적용됩니다.
반면 squash & merge는 작업한 브랜치의 커밋 기록을 하나로 묶어서 base 브랜치에 적용되어, 커밋 기록을 깔끔하게 유지할 수 있습니다.

## 브랜치 전략
**Git Flow**: `main ← dev ← prefix#이슈번호`

## 브랜치 네이밍 컨벤션
`prefix/#이슈번호`
- 네이밍 하는 데에 걸리는 비용 해소
- 다만, 브랜치의 역할을 파악하기 위해서는 파악은 이슈로 가야함


## issue & PR Convention
- 이슈 & PR 제목: `prefix: 작업내용`

```jsx
// 이슈 컨벤션 깃허브에 저장할 컨벤션
# 📌 작업 내용
- task 1
```
- PR 제목: 이슈 제목과 같음(`[prefix] 작업내용 요약`)

```jsx
// PR 컨벤션
# 📌 작업 내용
// 구현 내용 및 작업 했던 내역, 사진필요한 경우 선택적으로 첨부
- [x] 작업 내용

# 🚦 특이 사항
//주의깊게 봐야하는 PR 포인트 & 말하고 싶은 점
```

## prettier setting

<aside>
💡 vscode의 save시 prettier가 적용되게 설정하면 편합니다!
</aside>

```jsx
module.exports = {
  printWidth: 80, // 한 줄 최대 문자 수
  tabWidth: 2, // 들여쓰기 시, 탭 너비 (js 표준인 2 indent를 권장함)
  useTabs: false, // 스페이스 대신 탭 사용
  semi: true, // 문장 끝 세미콜론 사용
  singleQuote: false, // 작은 따옴표 사용
  trailingComma: "all", // 꼬리 콤마 사용
  bracketSpacing: true, // 중괄호 내에 공백 사용
  arrowParens: "avoid", // 화살표 함수 단일 인자 시, 괄호 생략
  proseWrap: "preserve", // 마크다운(ex.readme.md) 포매팅 제외
  endOfLine: "auto", // 개행문자 유지 (혼합일 경우, 첫 줄 개행문자로 통일)
  jsxSingleQuote: false, // JSX에 single Quotation 사용 여부
  plugins: ["prettier-plugin-tailwindcss"] // tailwindcss 정렬
};
```

## eslint setting
**파일 내 import 순서**
- **eslint**로 import 순서 설정
```jsx
types
hooks
components
utils
constants
```
## husky setting
일부 에러를 잡아내지 못하는 현상 발생

## directory structure
```bash
├── src
│   └── assets (이미지 등 에셋 폴더)
│   └── components (라우트 전반적으로 공통으로 사용되는 컴포넌트 폴더)
│       ├── ui (shadcn에서 사용하는 폴더)
│   ├── lib (shadcn에서 사용하는 폴더)
│   └── utils (유틸 함수 폴더)
│   └── constants (상수 폴더)
│   └── store (전역 상태 관리 폴더)
│   └── api (api 호출 함수 관련 폴더)
│   └── hooks (커스텀 훅 폴더)
│   └── pages (라우트 폴더)
│       ├── index.tsx
│       ├── _components
│   └── blog (예시 라우트)
│       ├── index.tsx  
│       ├── _components (페이지에서 사용하는 컴포넌트)
└── public
```

## development convention
> e.g. 함수 export 방식 / 변수 명 camelCase, PascalCase / alias 설정 / type 분리 / 대문자 상수
> 
1. 줄임말은 쓰지않는다. (ex. `event` => `e` 금지!)
2. 함수 export 방식: `선언 후 export`
3. 컴포넌트는 `const`로 선언 후 `export` 합니다.
- 예:
```jsx
const Component() { ... } // const로 컴포넌트 선언
export default Component; // 선언 후 export
```
4. tsx를 반환한다면 확장자 이름을 .tsx를 사용합니다.
5. ASI를 이용하지 않고 세미콜론을 필수적으로 써줍니다. (prettier로 관리).
6. 리터럴 값은 상수로 만들어서 사용합니다. 상수는 스네이크 케이스를 사용합니다.
  - `e.g. BASE_URL, DUMMY_DATA, ERROR_INSTANCE, ...`
7. 변수명은 **camelCase**로 작성합니다.
  - `e.g. isHydrated, buttonConfig, ...`
8. 페이지, 컴포넌트 등의 파일은 **PascalCase**를 사용합니다.
  - `e.g. LoginPage.tsx, Home.tsx, Navbar.tsx, ...`
9. alias를 이용해서 파일 절대 경로로 `import, export` 사용합니다. (단, depth가 깊지 않은 경우 ..을 사용해도 됩니다.)
  - `e.g. @/components/Button, @/components/Navbar`
10. export 할때 barrel export 방식을 사용하지 않습니다.
  - 예시
```tsx
// 해당 코드가 barrel export 방식입니다. 사용을 지양합니다.
export * from './foo';
export * from './bar';
export * from './baz';
```
11. 타입을 분리할 경우(여러 곳에서 타입이 생성될 경우(2군데 이상)) `types` 디렉토리에 관리합니다. -> 공통으로 사용되는 타입을 관리하기 위함입니다.
12. 최대한 코드에 대한 설명 주석은 적지 않습니다. 이름만 읽어도 무슨 일을 하는 함수인지 알 수 있어야합니다.
13. 이벤트 핸들러를 정의할때 `handle + 메서드명`로 정의합니다.
  - `e.g. handleClickResetButton, handleSubmitForm, ...`
14. `on` 접두사가 붙은 경우, 이 Prop에 실제 이벤트가 연결되어 있다는 걸 뜻하고, `handle` 접두사가 붙은 경우, 이벤트가 발생했을 때 호출되는 실제 Function을 의미합니다.
- 예시
```jsx
function DateTypeToggleButton ({ onClick }) {
	return <button onClick={onClick} />
}
function ModalButton ({ onClick }) {
	return <button onClick={onClick} />
}
function Calendar () {
	const handleClickDateType = () => {} // handle + 메서드명
        const handleModalOpen = () => {}

	/*
		주의!!
		컴포넌트의 props로 핸들러를 넘길때도 handle 접두사를 사용해야 합니다.
	*/
	return (
		<>
			<DateTypeToggleButton onClick={handleClickDateType} /> // props는 on 접두사를 사용합니다.
			<ModalButton onClick={handleModalOpen} />
		</>
	)
}
```
15. 컴포넌트 `props` 네이밍
```ts
interface CommentListItemProps {...} const CommentListItem = ({ id, author, loginId, createdAt, comment, isMyComment }: CommentListItemProps) => { ... }
```

16. 컴포넌트 `props` 지정 방식
- 예시
```ts
interface CommentListItemProps{...}

const CommentListItem = ({ id, author, loginId, createdAt, comment, isMyComment }: CommentListItemProps) => { ... }
}
```

17. image, svg등의 asset은 카멜케이스를 사용하여 네이밍합니다.(ex. `eraseCheck.svg`)