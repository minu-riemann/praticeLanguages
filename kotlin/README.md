# Kotlin 언어 학습 가이드

Kotlin 프로그래밍 언어를 단계별로 학습하는 커리큘럼과 가이드입니다.

## 🎯 Kotlin 언어 특성

### 언어 개요
- **타입**: 정적 타입 언어, JVM/Android/Native/JS 컴파일
- **패러다임**: 다중 패러다임 (객체지향, 함수형, 제네릭)
- **특징**: Java와의 상호 운용성, null 안전성, 간결한 문법, 코루틴
- **용도**: Android 앱 개발, 백엔드 서버, 크로스 플랫폼 개발 등

### Kotlin 특유의 개념
- Null 안전성: nullable 타입 (?), non-null 타입
- 확장 함수 (Extension Functions)
- 데이터 클래스 (Data Classes)
- 스마트 캐스트 (Smart Cast)
- 코루틴 (Coroutines): 비동기 프로그래밍
- 프로퍼티 (Properties)
- 위임 (Delegation)

## 📚 학습 커리큘럼

### 초급 (Beginner)

#### 학습 목표
- Kotlin의 기본 문법과 구조를 이해한다
- 변수, 자료형, 연산자를 사용할 수 있다
- 조건문과 반복문으로 프로그램 흐름을 제어할 수 있다
- 함수와 클래스를 사용할 수 있다
- null 안전성을 이해한다

#### 커리큘럼

1. **01_hello_world.kt** - 첫 Kotlin 프로그램
   - Kotlin 프로그램 기본 구조
   - fun main() 함수
   - println() 함수
   - IntelliJ IDEA 또는 온라인 Kotlin 플레이그라운드 사용
   - [학습 목표] Kotlin 프로그램의 기본 구조를 이해하고 실행할 수 있다

2. **02_variables.kt** - 변수와 기본 개념
   - 변수 선언: val (불변), var (가변)
   - 타입 추론: 컴파일러가 타입 자동 추론
   - 타입 명시: : Type 문법
   - 변수명 규칙 (camelCase)
   - [선수 지식] 01_hello_world.kt
   - [학습 목표] 변수를 선언하고 값을 저장할 수 있다

3. **03_data_types.kt** - 자료형
   - 기본 자료형: Int, Long, Short, Byte
   - 실수형: Float, Double
   - 문자: Char
   - 불린: Boolean
   - 문자열: String (불변)
   - 배열: Array<T>, arrayOf()
   - 타입 변환: toInt(), toDouble() 등
   - [선수 지식] 02_variables.kt
   - [학습 목표] 각 자료형의 특성을 이해하고 적절히 사용할 수 있다

4. **04_null_safety.kt** - Null 안전성
   - Nullable 타입: Type? (예: String?)
   - Non-null 타입: Type (예: String)
   - 안전 호출 연산자: ?. (Safe Call)
   - 엘비스 연산자: ?: (Elvis Operator)
   - !! 연산자: Non-null 단언 (주의해서 사용)
   - [선수 지식] 03_data_types.kt
   - [학습 목표] null 안전성을 이해하고 null을 안전하게 처리할 수 있다

5. **05_operators.kt** - 연산자
   - 산술 연산자: +, -, *, /, %
   - 비교 연산자: ==, !=, <, >, <=, >=
   - 논리 연산자: &&, ||, !
   - 범위 연산자: .., until, downTo
   - in 연산자: 컬렉션 포함 여부 확인
   - 할당 연산자: =, +=, -=, *=, /=
   - [선수 지식] 04_null_safety.kt
   - [학습 목표] 다양한 연산자를 사용하여 계산과 비교를 수행할 수 있다

6. **06_conditionals.kt** - 조건문
   - if 표현식: 값을 반환하는 if
   - if-else 문
   - when 표현식: switch의 강화 버전
   - when과 범위, 타입 체크
   - 스마트 캐스트: 타입 체크 후 자동 캐스팅
   - [선수 지식] 05_operators.kt
   - [학습 목표] 조건에 따라 다른 코드를 실행할 수 있다

7. **07_loops.kt** - 반복문
   - for 루프: 범위와 컬렉션 순회
   - while 루프
   - do-while 루프
   - break와 continue
   - 레이블 break/continue: @label
   - [선수 지식] 06_conditionals.kt
   - [학습 목표] 반복 작업을 효율적으로 처리할 수 있다

8. **08_collections.kt** - 컬렉션
   - List: listOf(), mutableListOf()
   - Set: setOf(), mutableSetOf()
   - Map: mapOf(), mutableMapOf()
   - 컬렉션 연산: filter, map, forEach
   - [선수 지식] 07_loops.kt
   - [학습 목표] 적절한 컬렉션을 선택하고 사용할 수 있다

9. **09_functions.kt** - 함수
   - 함수 정의: fun 키워드
   - 매개변수와 반환값
   - 기본 매개변수: = 기본값
   - 명명된 매개변수
   - 단일 표현식 함수: = 표현식
   - 확장 함수: fun Type.functionName()
   - [선수 지식] 08_collections.kt
   - [학습 목표] 함수를 정의하고 확장 함수를 사용할 수 있다

10. **10_classes.kt** - 클래스
    - 클래스 정의: class 키워드
    - 생성자: 주 생성자, 보조 생성자
    - 프로퍼티: val, var
    - 초기화 블록: init {}
    - [선수 지식] 09_functions.kt
    - [학습 목표] 클래스를 정의하고 객체를 생성할 수 있다

#### Kotlin 초급 특성 가이드라인
- **불변성**: val을 기본으로 사용, var는 필요한 경우만
- **Null 안전성**: nullable 타입 적극 활용
- **타입 추론**: 명시적 타입 선언이 불필요한 경우 생략
- **간결성**: 세미콜론 불필요, 간결한 문법 활용

### 중급 (Intermediate)

#### 학습 목표
- 객체지향 프로그래밍의 핵심 개념을 이해하고 활용할 수 있다
- 데이터 클래스와 위임을 사용할 수 있다
- 제네릭을 이해하고 활용할 수 있다
- 예외 처리를 구현할 수 있다
- 고차 함수와 람다를 활용할 수 있다

#### 커리큘럼

1. **01_data_classes.kt** - 데이터 클래스
   - data class 키워드: 자동 생성 메서드
   - equals(), hashCode(), toString(), copy()
   - 구조 분해 선언: val (name, age) = person
   - [선수 지식] 초급 과정 완료
   - [학습 목표] 데이터 클래스를 사용하여 불변 데이터를 모델링할 수 있다

2. **02_inheritance.kt** - 상속
   - 클래스 상속: : SuperClass()
   - open 키워드: 상속 가능한 클래스
   - 메서드 오버라이딩: override 키워드
   - 추상 클래스: abstract class
   - 인터페이스: interface 키워드
   - [선수 지식] 01_data_classes.kt
   - [학습 목표] 상속과 인터페이스를 활용할 수 있다

3. **03_delegation.kt** - 위임
   - 클래스 위임: by 키워드
   - 프로퍼티 위임: lazy, observable, vetoable
   - lazy 초기화: 지연 초기화
   - 커스텀 위임: ReadWriteProperty 인터페이스
   - [선수 지식] 02_inheritance.kt
   - [학습 목표] 위임 패턴을 활용하여 코드 재사용성을 높일 수 있다

4. **04_generics.kt** - 제네릭
   - 제네릭 함수: <T>
   - 제네릭 클래스
   - 타입 제약: <T : SuperType>
   - 공변성과 반공변성: out, in 키워드
   - 스타 프로젝션: *
   - [선수 지식] 03_delegation.kt
   - [학습 목표] 제네릭을 사용하여 타입 안전한 코드를 작성할 수 있다

5. **05_lambdas.kt** - 람다와 고차 함수
   - 람다 표현식: { 매개변수 -> 본문 }
   - 고차 함수: 함수를 매개변수로 받거나 반환
   - it: 단일 매개변수 람다의 암시적 이름
   - 클로저: 외부 변수 캡처
   - 인라인 함수: inline 키워드
   - [선수 지식] 04_generics.kt
   - [학습 목표] 람다와 고차 함수를 활용하여 함수형 스타일 코드를 작성할 수 있다

6. **06_exceptions.kt** - 예외 처리
   - try-catch-finally
   - throw로 예외 발생
   - 예외 타입: Exception, RuntimeException
   - 커스텀 예외 클래스
   - checked exception 없음 (Java와 차이)
   - [선수 지식] 05_lambdas.kt
   - [학습 목표] 예외를 적절히 처리할 수 있다

7. **07_scope_functions.kt** - 스코프 함수
   - let: null 체크 및 변환
   - run: 객체 초기화 및 계산
   - with: 객체 멤버 접근
   - apply: 객체 설정 후 반환
   - also: 부수 효과 수행
   - 각 함수의 사용 시기
   - [선수 지식] 06_exceptions.kt
   - [학습 목표] 스코프 함수를 적절히 선택하여 사용할 수 있다

8. **08_sealed_classes.kt** - 봉인된 클래스
   - sealed class: 제한된 상속
   - sealed class와 when 표현식
   - enum class와의 차이
   - [선수 지식] 07_scope_functions.kt
   - [학습 목표] 봉인된 클래스를 사용하여 타입 안전성을 높일 수 있다

9. **09_extensions.kt** - 확장 함수 고급
   - 확장 함수 심화
   - 확장 프로퍼티
   - 수신 객체 타입: 확장 함수 내부에서 this
   - 확장 함수와 멤버 함수 우선순위
   - [선수 지식] 08_sealed_classes.kt
   - [학습 목표] 확장 함수를 활용하여 기존 클래스를 확장할 수 있다

10. **10_standard_library.kt** - 표준 라이브러리
    - 컬렉션 연산: filter, map, reduce, fold
    - 문자열 처리: 문자열 템플릿, 다중 라인 문자열
    - 범위와 진행: Range, Progression
    - [선수 지식] 09_extensions.kt
    - [학습 목표] 표준 라이브러리를 활용하여 다양한 작업을 수행할 수 있다

#### Kotlin 중급 특성 가이드라인
- **확장 함수**: 기존 클래스를 확장하여 기능 추가
- **데이터 클래스**: 불변 데이터 모델링
- **위임**: 코드 재사용성 향상
- **스코프 함수**: 코드 가독성 향상

### 고급 (Advanced)

#### 학습 목표
- 코루틴을 사용하여 비동기 프로그래밍을 할 수 있다
- 리플렉션을 활용할 수 있다
- 인라인 함수와 리ified 타입 매개변수를 이해할 수 있다
- 성능 최적화 기법을 적용할 수 있다
- 디자인 패턴을 Kotlin스럽게 구현할 수 있다

#### 커리큘럼

1. **01_coroutines.kt** - 코루틴
   - 코루틴 개념: 경량 스레드
   - suspend 함수: 비동기 함수 정의
   - 코루틴 빌더: launch, async, runBlocking
   - 코루틴 스코프: CoroutineScope
   - 취소와 타임아웃: cancel(), withTimeout()
   - 코루틴 컨텍스트: Dispatchers
   - [선수 지식] 중급 과정 완료
   - [학습 목표] 코루틴을 사용하여 비동기 프로그램을 작성할 수 있다

2. **02_coroutines_advanced.kt** - 코루틴 고급
   - 채널: Channel, SendChannel, ReceiveChannel
   - 플로우: Flow, StateFlow, SharedFlow
   - 플로우 연산자: map, filter, collect
   - 코루틴 예외 처리: try-catch, SupervisorJob
   - [선수 지식] 01_coroutines.kt
   - [학습 목표] 복잡한 비동기 시나리오를 처리할 수 있다

3. **03_reflection.kt** - 리플렉션
   - kotlin-reflect 라이브러리
   - KClass: 클래스 정보
   - KFunction, KProperty: 멤버 정보
   - 동적 인스턴스 생성: createInstance()
   - 동적 메서드 호출: call()
   - [선수 지식] 02_coroutines_advanced.kt
   - [학습 목표] 리플렉션을 활용하여 동적 프로그래밍을 할 수 있다

4. **04_inline_functions.kt** - 인라인 함수
   - inline 함수: 함수 호출 오버헤드 제거
   - noinline: 특정 람다를 인라인하지 않음
   - crossinline: 비로컬 return 방지
   - reified 타입 매개변수: 타입 정보 보존
   - [선수 지식] 03_reflection.kt
   - [학습 목표] 인라인 함수를 사용하여 성능을 최적화할 수 있다

5. **05_dsl.kt** - 도메인 특화 언어 (DSL)
   - DSL 개념: 타입 안전한 빌더
   - 수신 객체 지정 람다: DSL 스타일 API
   - HTML 빌더, SQL 빌더 예제
   - [선수 지식] 04_inline_functions.kt
   - [학습 목표] DSL을 설계하고 구현할 수 있다

6. **06_design_patterns.kt** - 디자인 패턴
   - 싱글톤 패턴: object 키워드
   - 팩토리 패턴: companion object 활용
   - 옵저버 패턴: 델리게이트 프로퍼티
   - 빌더 패턴: DSL 스타일 빌더
   - [선수 지식] 05_dsl.kt
   - [학습 목표] 디자인 패턴을 Kotlin스럽게 구현할 수 있다

7. **07_performance.kt** - 성능 최적화
   - 프로파일링: JProfiler, Android Profiler
   - 인라인 함수 활용
   - 컬렉션 최적화: 지연 평가, 시퀀스
   - 메모리 최적화: 객체 풀링
   - [선수 지식] 06_design_patterns.kt
   - [학습 목표] 성능 병목을 찾고 최적화할 수 있다

8. **08_interoperability.kt** - 상호 운용성
   - Java와의 상호 운용: @JvmStatic, @JvmOverloads
   - null 안전성과 Java 호출
   - 컬렉션 변환: Java 컬렉션과 Kotlin 컬렉션
   - [선수 지식] 07_performance.kt
   - [학습 목표] Java 코드와 Kotlin 코드를 함께 사용할 수 있다

9. **09_multiplatform.kt** - 멀티플랫폼 (선택)
   - Kotlin Multiplatform 개념
   - 공통 코드 작성
   - 플랫폼별 구현: expect/actual
   - [선수 지식] 08_interoperability.kt
   - [학습 목표] 멀티플랫폼 프로젝트를 이해할 수 있다

10. **10_best_practices.kt** - 베스트 프랙티스
    - Kotlin 코드 스타일
    - 코딩 컨벤션 준수
    - 에러 처리 패턴
    - 문서화: KDoc 주석
    - [선수 지식] 09_multiplatform.kt
    - [학습 목표] Kotlin다운 코드를 작성할 수 있다

#### Kotlin 고급 특성 가이드라인
- **코루틴**: 비동기 프로그래밍의 핵심, 적절히 활용
- **인라인**: 성능 최적화, reified 타입 매개변수 활용
- **DSL**: 타입 안전한 빌더 패턴
- **상호 운용성**: Java와의 호환성 고려

## 🎯 학습 방법

1. **순차적 학습**: 각 레벨의 번호 순서대로 학습
2. **실습 중심**: 각 주제마다 직접 코드 작성 및 실행
3. **Kotlin 플레이그라운드**: 온라인에서 빠르게 테스트
4. **Android 개발**: 실제 프로젝트에 적용
5. **Java 비교**: Java와의 차이점 이해

## 📖 참고 자료

- [Kotlin 공식 문서](https://kotlinlang.org/docs/home.html)
- [Kotlin Koans](https://play.kotlinlang.org/koans)
- [Kotlin Style Guide](https://kotlinlang.org/docs/coding-conventions.html)

## 🔧 개발 환경 설정

### 필수 도구
- IntelliJ IDEA (Community Edition 이상)
- Kotlin 플러그인 (IntelliJ에 기본 포함)
- JDK 8 이상

### 온라인 환경
- [Kotlin Playground](https://play.kotlinlang.org/)

### 프로젝트 설정
```bash
# Gradle 프로젝트에서 Kotlin 사용
plugins {
    kotlin("jvm") version "1.9.0"
}
```

