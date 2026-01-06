# JavaScript/TypeScript 학습 가이드

JavaScript와 TypeScript 프로그래밍 언어를 단계별로 학습하는 커리큘럼과 가이드입니다.

## 🚀 JavaScript/TypeScript 언어 특성

### 언어 개요
- **타입**: JavaScript는 동적 타입, TypeScript는 정적 타입
- **패러다임**: 다중 패러다임 (프로토타입 기반, 함수형, 객체지향)
- **특징**: 인터프리터 언어, 이벤트 기반, 비동기 프로그래밍, 프로토타입 상속
- **용도**: 웹 개발 (프론트엔드/백엔드), 모바일 앱 (React Native), 데스크톱 앱 (Electron) 등

### JavaScript/TypeScript 특유의 개념
- 프로토타입과 프로토타입 체인
- 클로저 (Closure)
- 호이스팅 (Hoisting)
- 이벤트 루프와 비동기 처리
- Promise와 async/await
- 모듈 시스템 (ES6 Modules, CommonJS)
- 타입 시스템 (TypeScript)
- 데코레이터 (TypeScript)

## 📚 학습 커리큘럼

### 초급 (Beginner)

#### 학습 목표
- JavaScript의 기본 문법과 구조를 이해한다
- 변수, 자료형, 연산자를 사용하여 계산을 수행할 수 있다
- 조건문과 반복문으로 프로그램 흐름을 제어할 수 있다
- 함수를 정의하고 호출할 수 있다
- 배열과 객체를 다룰 수 있다

#### 커리큘럼

1. **01_hello_world.js** - 첫 JavaScript 프로그램
   - JavaScript 프로그램 기본 구조
   - console.log() 사용
   - 브라우저 콘솔과 Node.js 실행
   - 스크립트 태그로 HTML에 포함
   - [학습 목표] JavaScript 프로그램의 기본 구조를 이해하고 실행할 수 있다

2. **02_variables.js** - 변수와 기본 개념
   - var, let, const 키워드
   - 변수 선언 및 할당
   - 변수명 규칙 (camelCase)
   - 호이스팅 개념
   - let/const의 블록 스코프
   - [선수 지식] 01_hello_world.js
   - [학습 목표] 변수를 선언하고 값을 저장할 수 있다

3. **03_data_types.js** - 자료형
   - 기본 자료형: number, string, boolean, undefined, null, symbol (ES6)
   - 참조 자료형: object, array, function
   - 타입 확인: typeof 연산자
   - 동적 타입 시스템
   - 타입 변환: 암시적 변환, 명시적 변환
   - [선수 지식] 02_variables.js
   - [학습 목표] 각 자료형의 특성을 이해하고 적절히 사용할 수 있다

4. **04_operators.js** - 연산자
   - 산술 연산자: +, -, *, /, %, **
   - 증감 연산자: ++, --
   - 비교 연산자: ==, ===, !=, !==, <, >, <=, >=
   - 논리 연산자: &&, ||, !
   - 비트 연산자: &, |, ^, ~, <<, >>, >>>
   - 할당 연산자: =, +=, -=, *=, /=
   - nullish 병합 연산자: ?? (ES2020)
   - 옵셔널 체이닝: ?. (ES2020)
   - 삼항 연산자: ? :
   - [선수 지식] 03_data_types.js
   - [학습 목표] 다양한 연산자를 사용하여 계산과 비교를 수행할 수 있다

5. **05_conditionals.js** - 조건문
   - if 문 기본 구조
   - if-else 문
   - else-if를 사용한 다중 조건
   - 중첩 조건문
   - switch-case 문
   - 삼항 연산자 활용
   - [선수 지식] 04_operators.js
   - [학습 목표] 조건에 따라 다른 코드를 실행할 수 있다

6. **06_loops.js** - 반복문
   - for 루프: 전통적 for, for...in, for...of (ES6)
   - while 루프
   - do-while 루프
   - break와 continue
   - 중첩 루프
   - 배열 메서드: forEach, map, filter
   - [선수 지식] 05_conditionals.js
   - [학습 목표] 반복 작업을 효율적으로 처리할 수 있다

7. **07_arrays.js** - 배열
   - 배열 생성: [], new Array()
   - 배열 요소 접근: 인덱싱
   - 배열 메서드: push, pop, shift, unshift, splice, slice
   - 배열 순회: forEach, map, filter, reduce
   - 배열 검색: indexOf, find, includes
   - 다차원 배열
   - [선수 지식] 06_loops.js
   - [학습 목표] 배열을 사용하여 여러 데이터를 저장하고 처리할 수 있다

8. **08_objects.js** - 객체
   - 객체 리터럴: {}
   - 속성 접근: 점 표기법, 대괄호 표기법
   - 속성 추가, 수정, 삭제
   - 객체 메서드
   - this 키워드
   - 객체 순회: for...in
   - [선수 지식] 07_arrays.js
   - [학습 목표] 객체를 생성하고 조작할 수 있다

9. **09_functions.js** - 함수
   - 함수 선언: function 키워드
   - 함수 표현식
   - 화살표 함수 (ES6): =>
   - 매개변수와 인자
   - 기본 매개변수 (ES6)
   - 나머지 매개변수: ...rest (ES6)
   - 반환값: return 문
   - 함수는 일급 객체
   - [선수 지식] 08_objects.js
   - [학습 목표] 함수를 정의하고 활용하여 코드를 모듈화할 수 있다

10. **10_strings.js** - 문자열
    - 문자열 생성: '', "", ``
    - 템플릿 리터럴 (ES6): 백틱과 ${}
    - 문자열 메서드: length, charAt, substring, slice, indexOf, replace, split, join
    - 문자열 검색: includes, startsWith, endsWith
    - [선수 지식] 09_functions.js
    - [학습 목표] 문자열을 다루고 조작할 수 있다

11. **11_dom_basics.js** - DOM 기초 (브라우저)
    - DOM 개념
    - 요소 선택: getElementById, querySelector
    - 요소 조작: textContent, innerHTML
    - 이벤트 리스너: addEventListener
    - [선수 지식] 10_strings.js
    - [학습 목표] DOM을 조작하여 웹 페이지를 동적으로 변경할 수 있다

#### JavaScript 초급 특성 가이드라인
- **변수 선언**: var보다 let/const 사용 권장
- **타입 비교**: ==보다 === 사용 (엄격한 비교)
- **함수**: 화살표 함수와 일반 함수의 차이 이해
- **배열 메서드**: 반복문보다 배열 메서드 사용 권장
- **모던 JavaScript**: ES6+ 기능 활용

### 중급 (Intermediate)

#### 학습 목표
- 클로저와 스코프를 이해할 수 있다
- 프로토타입과 상속을 이해할 수 있다
- 비동기 프로그래밍을 구현할 수 있다
- 모듈 시스템을 사용할 수 있다
- TypeScript 기본을 이해할 수 있다

#### 커리큘럼

1. **01_scope_closures.js** - 스코프와 클로저
   - 전역 스코프와 지역 스코프
   - 함수 스코프와 블록 스코프
   - 렉시컬 스코프
   - 클로저 개념과 활용
   - 클로저 활용 예제
   - [선수 지식] 초급 과정 완료
   - [학습 목표] 스코프와 클로저를 이해하고 활용할 수 있다

2. **02_prototypes.js** - 프로토타입
   - 프로토타입 개념
   - 프로토타입 체인
   - 프로토타입 속성 추가
   - Object.create()
   - 생성자 함수
   - [선수 지식] 01_scope_closures.js
   - [학습 목표] 프로토타입을 이해하고 활용할 수 있다

3. **03_classes.js** - 클래스 (ES6)
   - class 키워드
   - 생성자: constructor
   - 메서드 정의
   - 상속: extends
   - super 키워드
   - 정적 메서드: static
   - [선수 지식] 02_prototypes.js
   - [학습 목표] 클래스를 사용하여 객체지향 프로그래밍을 할 수 있다

4. **04_this_binding.js** - this 바인딩
   - this의 동작 방식
   - 함수 호출 방식에 따른 this
   - bind, call, apply 메서드
   - 화살표 함수의 this
   - [선수 지식] 03_classes.js
   - [학습 목표] this 바인딩을 이해하고 제어할 수 있다

5. **05_promises.js** - Promise
   - Promise 개념
   - Promise 생성: new Promise()
   - then, catch, finally
   - Promise 체이닝
   - Promise.all, Promise.race
   - [선수 지식] 04_this_binding.js
   - [학습 목표] Promise를 사용하여 비동기 작업을 처리할 수 있다

6. **06_async_await.js** - async/await
   - async 함수
   - await 키워드
   - 에러 처리: try-catch
   - async/await와 Promise
   - 병렬 처리: Promise.all
   - [선수 지식] 05_promises.js
   - [학습 목표] async/await를 사용하여 비동기 코드를 작성할 수 있다

7. **07_modules.js** - 모듈 시스템
   - ES6 Modules: import, export
   - default export와 named export
   - CommonJS: require, module.exports
   - 모듈 번들러 개념 (Webpack, Vite)
   - [선수 지식] 06_async_await.js
   - [학습 목표] 모듈을 사용하여 코드를 구조화할 수 있다

8. **08_destructuring.js** - 구조 분해 할당 (ES6)
   - 배열 구조 분해
   - 객체 구조 분해
   - 기본값 설정
   - 나머지 요소: ...rest
   - [선수 지식] 07_modules.js
   - [학습 목표] 구조 분해 할당을 활용하여 간결한 코드를 작성할 수 있다

9. **09_higher_order_functions.js** - 고차 함수
   - 고차 함수 개념
   - map, filter, reduce 심화
   - 함수를 반환하는 함수
   - 커링 (Currying)
   - 함수 합성
   - [선수 지식] 08_destructuring.js
   - [학습 목표] 고차 함수를 활용하여 함수형 프로그래밍을 할 수 있다

10. **10_typescript_basics.ts** - TypeScript 기초
    - TypeScript 설치 및 설정
    - 타입 어노테이션: : type
    - 기본 타입: number, string, boolean, array, object
    - 인터페이스: interface
    - 타입 별칭: type
    - 컴파일: tsc
    - [선수 지식] 09_higher_order_functions.js
    - [학습 목표] TypeScript 기본 문법을 이해하고 사용할 수 있다

#### JavaScript/TypeScript 중급 특성 가이드라인
- **클로저**: 메모리 누수 주의, 적절한 활용
- **비동기**: Promise와 async/await 적절히 선택
- **모듈**: ES6 Modules 사용 권장
- **타입 안전성**: TypeScript 사용 시 타입 명시
- **함수형**: 불변성 유지, 순수 함수 작성

### 고급 (Advanced)

#### 학습 목표
- 고급 TypeScript 기능을 활용할 수 있다
- 디자인 패턴을 JavaScript/TypeScript스럽게 구현할 수 있다
- 성능 최적화 기법을 적용할 수 있다
- 테스트를 작성할 수 있다
- 프레임워크와 라이브러리를 이해할 수 있다

#### 커리큘럼

1. **01_typescript_advanced.ts** - TypeScript 고급
   - 제네릭: <T>
   - 유니온 타입과 인터섹션 타입
   - 타입 가드: typeof, instanceof, in
   - 조건부 타입
   - 매핑 타입
   - 유틸리티 타입: Partial, Pick, Omit
   - [선수 지식] 중급 과정 완료
   - [학습 목표] 고급 TypeScript 기능을 활용할 수 있다

2. **02_design_patterns.js** - 디자인 패턴
   - 싱글톤 패턴
   - 팩토리 패턴
   - 옵저버 패턴
   - 모듈 패턴
   - 프로토타입 패턴
   - JavaScript 특화 패턴: 즉시 실행 함수 (IIFE)
   - [선수 지식] 01_typescript_advanced.ts
   - [학습 목표] 디자인 패턴을 JavaScript스럽게 구현할 수 있다

3. **03_event_loop.js** - 이벤트 루프
   - 이벤트 루프 개념
   - 호출 스택 (Call Stack)
   - 콜백 큐 (Callback Queue)
   - 마이크로태스크 큐
   - setTimeout, setInterval
   - [선수 지식] 02_design_patterns.js
   - [학습 목표] 이벤트 루프를 이해하고 비동기 동작을 예측할 수 있다

4. **04_error_handling.js** - 에러 처리
   - try-catch-finally: 에러 캐치 및 정리 작업
   - throw로 에러 발생: Error 객체 생성 및 던지기
   - 커스텀 에러 클래스: Error 상속, name과 message 속성
   - Error 타입: TypeError, ReferenceError, SyntaxError 등
   - Promise 에러 처리: .catch() 메서드, 체이닝에서 에러 전파
   - async/await 에러 처리: try-catch로 비동기 에러 캐치
   - 에러 경계 (Error Boundary): React에서 컴포넌트 트리 에러 처리
   - 전역 에러 핸들러: window.onerror, unhandledrejection 이벤트
   - [선수 지식] 03_event_loop.js
   - [학습 목표] 동기/비동기 에러를 적절히 처리하고 사용자에게 피드백을 제공할 수 있다

5. **05_performance.js** - 성능 최적화
   - 프로파일링: Chrome DevTools Performance 탭
   - CPU 프로파일링, 메모리 힙 스냅샷
   - 메모리 누수 방지: 클로저 참조 해제, 이벤트 리스너 제거
   - WeakMap, WeakSet 활용: 약한 참조로 메모리 누수 방지
   - 디바운싱: 연속 호출을 마지막 호출만 실행 (검색 입력 등)
   - 쓰로틀링: 일정 시간 간격으로 호출 제한 (스크롤 이벤트 등)
   - requestAnimationFrame: 애니메이션 최적화
   - 가상화 (Virtualization): 긴 리스트 렌더링 최적화 (react-window 등)
   - 코드 스플리팅: 동적 import(), React.lazy()
   - 번들 크기 최적화: tree shaking, 코드 분할
   - [선수 지식] 04_error_handling.js
   - [학습 목표] 프로파일링 도구를 사용하여 성능 병목을 찾고 최적화할 수 있다

6. **06_testing.js** - 테스트
   - 테스트 개념: 단위 테스트, 통합 테스트, E2E 테스트
   - Jest 프레임워크: 설치 및 설정, jest.config.js
   - 테스트 작성: describe() 블록, it() 또는 test() 함수
   - expect() 어설션: toBe(), toEqual(), toContain() 등
   - 모킹: jest.mock()으로 모듈 모킹
   - jest.fn(): 함수 모킹, mockReturnValue(), mockResolvedValue()
   - 비동기 테스트: async/await, done 콜백, resolves/rejects
   - 테스트 픽스처: beforeEach, afterEach, beforeAll, afterAll
   - 스냅샷 테스트: toMatchSnapshot()
   - 커버리지: --coverage 옵션
   - [선수 지식] 05_performance.js
   - [학습 목표] 단위 테스트와 통합 테스트를 작성하고 TDD를 실천할 수 있다

7. **07_web_apis.js** - Web API 활용
   - Fetch API: fetch() 함수, Request/Response 객체
   - HTTP 메서드: GET, POST, PUT, DELETE
   - 헤더 설정: Headers 객체, Content-Type 설정
   - 에러 처리: response.ok 체크, HTTP 상태 코드 처리
   - LocalStorage와 SessionStorage: setItem(), getItem(), removeItem()
   - 스토리지 이벤트: storage 이벤트 리스너
   - Geolocation API: getCurrentPosition(), watchPosition()
   - Canvas API 기초: getContext('2d'), 그리기 메서드
   - Web Workers: Worker 생성, postMessage(), onmessage
   - SharedWorker: 여러 페이지 간 공유 워커
   - Service Worker: 오프라인 지원, 캐싱 전략
   - [선수 지식] 06_testing.js
   - [학습 목표] 다양한 Web API를 활용하여 풍부한 웹 애플리케이션을 만들 수 있다

8. **08_nodejs.js** - Node.js 기초
   - Node.js 개념: V8 엔진, 이벤트 루프, 비동기 I/O
   - 파일 시스템: fs 모듈, readFile(), writeFile(), readFileSync()
   - 스트림: createReadStream(), createWriteStream(), pipe()
   - HTTP 서버: http 모듈, createServer(), listen()
   - 요청/응답 처리: req.url, req.method, res.writeHead(), res.end()
   - npm 패키지 관리: package.json, npm install, npm scripts
   - 의존성 관리: dependencies vs devDependencies
   - Express.js 기초: app.get(), app.post(), 미들웨어
   - 라우팅: Router 객체, 경로 매개변수, 쿼리 문자열
   - 미들웨어: next() 함수, 에러 처리 미들웨어
   - [선수 지식] 07_web_apis.js
   - [학습 목표] Node.js로 서버 사이드 프로그래밍을 하고 RESTful API를 만들 수 있다

9. **09_frameworks.js** - 프레임워크 기초
   - React 기초: 함수형 컴포넌트, JSX 문법
   - Props: 부모에서 자식으로 데이터 전달
   - State: useState() 훅, 상태 관리
   - useEffect() 훅: 사이드 이펙트 처리
   - 컴포넌트 생명주기: 마운트, 업데이트, 언마운트
   - Vue.js 기초: 컴포넌트 정의, 템플릿 문법
   - 반응성: data(), computed, watch
   - 상태 관리 개념: 전역 상태, Props drilling 문제
   - Context API (React): 전역 상태 관리
   - Vuex (Vue): 상태 관리 라이브러리
   - [선수 지식] 08_nodejs.js
   - [학습 목표] 프레임워크의 기본 개념을 이해하고 간단한 컴포넌트를 만들 수 있다

10. **10_build_tools.js** - 빌드 도구
    - Webpack 기초: entry, output, loader, plugin
    - webpack.config.js 설정 파일
    - 개발 서버: webpack-dev-server, HMR (Hot Module Replacement)
    - Babel: 트랜스파일링, .babelrc 설정
    - 프리셋: @babel/preset-env, @babel/preset-react
    - 플러그인: @babel/plugin-proposal-class-properties
    - ESLint: 린팅 규칙 설정, .eslintrc.js
    - Prettier: 코드 포맷팅, .prettierrc 설정
    - Vite: 빠른 빌드 도구, HMR 지원
    - 번들 최적화: 코드 분할, 압축, 트리 쉐이킹
    - [선수 지식] 09_frameworks.js
    - [학습 목표] 빌드 도구를 설정하고 사용하여 프로덕션 빌드를 만들 수 있다

#### JavaScript/TypeScript 고급 특성 가이드라인
- **타입 안전성**: TypeScript 적극 활용, any 사용 최소화
- **비동기**: 이벤트 루프 이해, Promise/async-await 적절히 사용
- **성능**: 프로파일링 후 최적화, 불필요한 리렌더링 방지
- **테스트**: TDD 접근, 테스트 커버리지 유지
- **모던 JavaScript**: ES6+ 기능 활용, 트랜스파일러 이해

## 🎯 학습 방법

1. **순차적 학습**: 각 레벨의 번호 순서대로 학습
2. **실습 중심**: 각 주제마다 직접 코드 작성 및 실행
3. **브라우저 콘솔**: 개발자 도구 적극 활용
4. **비동기 이해**: 이벤트 루프와 비동기 동작 시각화
5. **프로젝트 적용**: 학습한 내용을 실제 프로젝트에 적용

## 📖 참고 자료

- [MDN Web Docs](https://developer.mozilla.org/ko/docs/Web/JavaScript)
- [TypeScript 공식 문서](https://www.typescriptlang.org/docs/)
- [JavaScript.info](https://ko.javascript.info/)
- [You Don't Know JS](https://github.com/getify/You-Dont-Know-JS)

## 🔧 개발 환경 설정

### 필수 도구
- Node.js (LTS 버전)
- npm 또는 yarn
- 브라우저 개발자 도구
- 텍스트 에디터: VS Code

### 프로젝트 설정
```bash
# npm 프로젝트 초기화
npm init -y

# TypeScript 설치
npm install -D typescript @types/node

# TypeScript 설정 파일 생성
npx tsc --init
```

### 권장 도구
- 패키지 관리자: npm, yarn, pnpm
- 번들러: Webpack, Vite, Parcel
- 린터: ESLint
- 포맷터: Prettier
- 테스트 프레임워크: Jest, Mocha

