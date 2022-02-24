해당 문서에서는 Linter로 검출되지 않는 부분에 대한 컨벤션을 작성합니다.

# **목차**

# 들여쓰기

**Space와 Tab을 혼용하지 않습니다**

IDE에 따라 Tab과 Space의 들여쓰기가 다르게 보일 수 있기 때문에 반드시 통일하여야 합니다.

> 들여쓰기는 Space 2칸으로 해주시기 바랍니다. ESlint에 설정할 수 있습니다.
> 

# 문장의 종료

**한줄에 하나의 문장만 허용하며, 문장 종료 시 반드시 세미콜론(;)을 사용합니다.**

문법적으로 간제되는 사항은 아니지만 문장의 맺고 끊음을 확실하게 하고 예상치 못한 디버깅 에러를 방지하기 위해 세미콜론을 반드시 사용해 주시기 바랍니다.

# 명명 규칙

**`CamelCase` 를 사용합니다.**

카멜케이스, 스네이크케이스, 파스칼 표기, 헝가리안 표기 등이 있으나, 본 프로젝트에서는 카멜 케이스를 사용합니다.

**예약어를 사용하지 않습니다.**

```jsx
// Dont
let class;
let enum
let extends;
...
```

**상수(Constant)는 영문 대문자 스네이크 케이스를 사용합니다.**

```jsx
SYMBOLIC_CONSTANTS;
```

**생성자는 대문자 카멜 케이스를 사용합니다.**

```jsx
class ConstructorName{
	...
};
```

**변수, 함수에는 카멜 케이스를 사용합니다.**

```jsx
// 숫자, 문자, Boolean
let dog;
let variableName;

// 배열은 복수형 이름을 사용합니다.
const dogs = [];

// 정규표현식은 'r'로 시작합니다.
const rDesc = /.*/;

// 함수
function getPropertyName() {
	...
};

// 이벤트 핸들러는 'on'으로 시작합니다.
const onClick = () => {};
const onKeyPress = () => {};

// boolean 반환 함수는 'is'로 시작합니다.
let isAvailable() {
	...
	return boolean;
};
```

**지역변수 또는 private변수명은 ‘_’로 시작한다.**

```jsx
let _privateVariableName;
let _privateFunctionName;

// 객체인 경우
const customObjectName = {};
customObjectName.propertyName;
customObjectName._privatePropertyName;
_privateCustomObjectName;
_privateCustomObjectName._privatePropertyName;
```

**URL, HTML같은 범용적인 대문자 약어는 그대로 사용합니다.**

```jsx
parseHTML
parseXML
```

# 전역변수

**전역변수는 사용하지 않습니다.**

자바스크립트는 전역 변수를 선언하면 프로그램의 모든 부분에서 접근 가능하기 때문에 치명적인 오류를 발생시킬 수 있으므로 `절대로` 전역변수는 사용하지 않습니다.

**암묵적 전역변수를 사용하지 않습니다.**

```jsx
// Bad
function sum(x, y) {
  result = x + y;
  return result;
}
// Bad
function foo() {
  let a = b = 0; // let a = (b = 0);와 같다. b가 암묵적 전역이 된다.
}

// Good
function sum(x, y) {
  let result = x + y;
  return result;
}
// Good
function foo() {
  let a, b;
  a = b = 0;
}
```

# 선언과 할당

## 변수

**값이 변하지 않는 변수는 `const` 를, 값이 변하는 변수는 `let`을 사용하여 선업합니다. `var` 는 절대로 사용하지 않습니다.**

`const`를 우선하여 선언하면 "이 변수는 결코 재 할당되지 않습니다"라고 알려줌으로써 코드를 읽기 쉽게 하여 유지보수에 도움이 됩니다. `let`은 블록 범위로 할당되기 때문에 다른 많은 프로그래밍 언어에서와 같은 규칙으로 적용되어 실수를 피하는데 도움이 됩니다.

**const를 let보다 위에 선언합니다.**

```jsx
// Bad - 그룹화 없음
let foo;
let i = 0;
const len = this._array.length;
let bar;

// Good
const len = this._array.length;
const len2 = this._array2.length;
let i = 0;
let j = 0;
let foo, bar;
```

**const와 let은 사용 시점에 선언 및 할당을 합니다.**

`const`와 `let`으로 선언한 변수는 블록 스코프이므로 호이스팅(hoisting) 되지 않습니다.

```jsx
// Bad - 블록 스코프 밖에서 변수 선언
function foo() {
  const len = this._array.length;
  let i = 0;
  let j = 0;
  let len2, item;

  for (; i < len; i += 1) {
      ...
  }
  len2 = this._array2.length;
  for (j = 0, len2 = this._array2.length; j < len2; j += 1) {
      item = this._array2[j];
      ...
  }
}

// Good 
function foo() {
  const len = this._array.length;
  for (let i = 0; i < len; i += 1) {
      ...
  }
  // 사용 시점에 선언 및 할당
  const len2 = this._array2.length;
  for (let j = 0; j < len2; j += 1) {
      const item = this._array2[j];
      ...
  }
}
```

**외부 모듈과 내부 모듈을 구분하여 사용합니다.**

외부 모듈과 내부 모듈을 변수 참조할 때, 선언 사이에 공백을 두면 가독성이 좋아집니다.

```jsx
const lodash = require('lodash');
const $ = require(jquery);
const handlebars = require('handlebars');
const d3 = require('d3');

const pluginFactory from '../../factories/pluginFactory';
const predicate from '../../helpers/predicate';
const raphaelRenderUtil from '../../plugins/raphaelRenderUtil';
```

## 배열과 객체

**배열과 객체는 반드시 리터럴로 선언합니다.**

리터럴 표기법은 생성자 함수보다 짧고 명확하며 실수를 줄일 수 있습니다.

```jsx
// Bad
const emptyArr = new Array();
const arr = new Array(1, 2, 3, 4, 5);

// Bad - 객체 생성자 사용
const emptyObj = new Object();
const obj = new Object();

// Good
const emptyArr = [];
const arr = [1, 2, 3, 4, 5];

// Good
const emptyObj = {};
const obj = {
  pro1: 'val1', 
  pro2: 'val2'
};
```

## 함수

**함수 생성자를 사용하여 선언하지 않습니다.**

문자열로 전달되는 파라미터가 수행 시점에 `eval`로 처리되어 실행 속도가 느려집니다.

```jsx
// Bad - 함수 생성자 사용
const doSomething = new Function('param1', 'param2', 'return param1 + param2;');

// Good - 함수 선언식 사용
function doSomething(param1, param2) {
  return param1 + param2;
}

// Good - 함수 표현식 사용
const doSomething = function(param1, param2) {
  return param1 + param2;
};
```

## 화살표 함수

**함수 표현식 대신 화살표 함수를 사용합니다.**

화살표 함수는 별도의 this 바인딩 없이 상위 컨텍스트에 바인딩되기 때문에 함수 표현식보다 혼란이 적으며 덜 장황하고 추론이 쉽습니다.

```jsx
// Bad
[1, 2, 3].map(function (x) {
  const y = x + 1;
  return x * y;
});

// Good
[1, 2, 3].map(x => {
  const y = x + 1;
  return x * y;
});
```

# 블록 구문

**한 줄짜리 블록일 경우라도 {}를 생략하지 않으며 명확히 줄 바꿈 하여 사용합니다.**

한 줄짜리 블록일 경우 {}를 생략할 수 있지만, 이는 코드 구조를 애매하게 만듭니다. 당장은 두 줄을 줄일 수 있겠지만 이후 오류 발생 확률이 높아 잠재된 위험 요소가 됩니다.

```jsx
// Bad
if (condition) doSomething();
else doAnything();

// Good
if (condition) {
  ...
} else {
  ...
}
```

**키워드와 조건문 사이에 빈칸을 사용합니다.**

키워드와 조건문 사이가 빼곡하면 코드를 읽기 어렵습니다.

```jsx
// Bad
var i = 0;
for(;i<100;i+=1) {
  someIterativeFn();
} 

// Good
var i = 0;
for(; i < 100; i+=1) {
  someIterativeFn();
}
```

# 조건 확인하기

**삼중 등호 연산자인 `===`, `!==`만 사용합니다.**

이중 등호 연산자인 `==`이나 `!=`는 암묵적 캐스팅으로 타입에 관계없이 판단되어 조건문의 의도를 파악하기 어렵고 버그로 이어집니다.

```jsx
const numberB = 777;

// Bad
if (numberB == '777') {
  ...
}

// Good
if (numberB === 777) {
  ...
}
```

# 주석

**주석은 설명하려는 구문에 맞춰 들여쓰기 합니다.**

```jsx
// Bad
function someFunction() {
  ...

// statement에 관한 주석
  statements
}

// Good
function someFunction() {
  ...

  // statement에 관한 주석
  statements
}
```

**문장 끝에 주석을 작성할 경우, `한 줄 주석`을 사용하며, 공백을 추가합니다.**

```jsx
// Bad
var someValue = data1;//주석 표시 전후 공백

// Bad
var someValue = data1; /* 여러 줄 주석 */

// Good
var someValue = data1; // 주석 표시 전후 공백
```