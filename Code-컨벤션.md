
<br>


## 클린코딩

많은 방법들이 있지만 적용하지는 않을 것이며 어떤 코드가 읽기 좋을지 정도로만 작성하며 고민해보고 서로 피드백해봅시다

아래의 룰들도 지키도록 노력해보자는 의미로 작성해보았습니다.

<br>

## 변수명

- camelCase

- 상수: SNAKE_CASE_RO_JAK_SUNG

- boolean: `is` + `대상` + `상태` => `isUploadSuccess`

- 변수의 이름이 의도를 잘 드러내나 고민해볼 것

<br>

## 함수명

- camelCase

- 동사로 시작할 것.

- 함수 이름이 본인의 책임을 잘 대표하는지 고민해볼 것

- 함수 하나가 너무 많은 책임을 가지고 있지는 않은지 고민해볼 것

<br>

## 컴포넌트

> 다음과 같은 순서로 구성할 것

- import
- 컴포넌트
- styled-component
- export


<br>

## 파일이름

- 폴더 이름은 소문자로 작성
- 컴포넌트는 `jsx` 확장자를 사용할 것


<br>

## Directory 구조 예시

```bash
├── root
│   ├── public # public
│   ├── server # json-server
│   └── src
│       ├── components # components
│       ├── hooks # custom hooks
│       ├── apis # axios apis, axios instance
│       ├── redux
│       ├── routes # page
│       ├── styles # 공통 스타일
│       ├── utils # 두루 사용될 공공재 함수
│       └── constants # 두루 사용될 공공재 상수
``` 

<br>

## components 폴더 구조 예시

```bash
├── components
│   ├── common # 2개 이상의 페이지에서 사용되는 공공재 컴포넌트
│       ├── modal # 필요시 중첩 폴더 구조도 괜찮다.
│       ├── layout # 공통 레이아웃 컴포넌트
│   ├── post # 게시물 전용 컴포넌트
│   ├── comment # 댓글 전용 컴포넌트
``` 

<br>

폴더는 필요하다면 우선 생성하여 사용하고 추후 필요 시 리팩터링, 구조 재조정

<br>

## Eslint & Prettier

**eslint**

```
module.exports = {
  env: {
    browser: true,
    node: true,
    es2020: true,
    jest: true,
  },
  parserOptions: {
    sourceType: 'module',
    allowImportExportEverywhere: true,
  },
  extends: [
    'eslint:recommended',
    'plugin:import/errors',
    'plugin:import/warnings',
    'plugin:react/recommended',
    'prettier',
  ],

  rules: {
    'react/react-in-jsx-scope': 'off',
    'react/prop-types': 'off',
    'react/jsx-filename-extension': [1, { extensions: ['jsx'] }],
    'import/no-unresolved': 'off',
  },
};
```

<br>

**prettier**

```
{
  "singleQuote": true,
  "semi": true,
  "tabWidth": 2,
  "trailingComma": "all",
  "printWidth": 100,
  "arrowParens": "avoid",
  "bracketSpacing": true
}

```