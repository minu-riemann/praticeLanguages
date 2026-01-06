# Swift 언어 학습 가이드

Swift 프로그래밍 언어를 단계별로 학습하는 커리큘럼과 가이드입니다.

## 🍎 Swift 언어 특성

### 언어 개요
- **타입**: 정적 타입 언어, 컴파일 언어
- **패러다임**: 다중 패러다임 (객체지향, 함수형, 프로토콜 지향)
- **특징**: 안전성, 성능, 현대적 문법, 옵셔널, 프로토콜
- **용도**: iOS/macOS/watchOS/tvOS 앱 개발, 서버 사이드 개발

### Swift 특유의 개념
- 옵셔널 (Optionals): nil 안전성
- 프로토콜 (Protocols): 인터페이스와 유사하지만 더 강력
- 값 타입과 참조 타입: struct vs class
- 프로토콜 지향 프로그래밍
- 제네릭과 프로토콜 조합
- ARC (Automatic Reference Counting)

## 📚 학습 커리큘럼

### 초급 (Beginner)

#### 학습 목표
- Swift의 기본 문법과 구조를 이해한다
- 변수, 자료형, 연산자를 사용할 수 있다
- 조건문과 반복문으로 프로그램 흐름을 제어할 수 있다
- 옵셔널을 이해하고 사용할 수 있다
- 함수와 구조체를 사용할 수 있다

#### 커리큘럼

1. **01_hello_world.swift** - 첫 Swift 프로그램
   - Swift 프로그램 기본 구조
   - import Foundation
   - print() 함수
   - Xcode Playground 또는 온라인 Swift 사용
   - [학습 목표] Swift 프로그램의 기본 구조를 이해하고 실행할 수 있다

2. **02_variables.swift** - 변수와 기본 개념
   - 변수 선언: var (가변), let (불변)
   - 타입 추론: 컴파일러가 타입 자동 추론
   - 타입 명시: : Type 문법
   - 변수명 규칙 (camelCase)
   - [선수 지식] 01_hello_world.swift
   - [학습 목표] 변수를 선언하고 값을 저장할 수 있다

3. **03_data_types.swift** - 자료형
   - 정수형: Int, Int8, Int16, Int32, Int64, UInt
   - 실수형: Float, Double
   - 불린: Bool
   - 문자: Character
   - 문자열: String
   - 타입 변환: Int(), Double(), String()
   - 타입 별칭: typealias
   - [선수 지식] 02_variables.swift
   - [학습 목표] 각 자료형의 특성을 이해하고 적절히 사용할 수 있다

4. **04_optionals.swift** - 옵셔널
   - 옵셔널 타입: Type? (예: String?)
   - nil: 값 없음 표현
   - 옵셔널 바인딩: if let, guard let
   - 옵셔널 체이닝: ?. 연산자
   - nil 병합 연산자: ?? 연산자
   - 강제 언래핑: ! 연산자 (주의해서 사용)
   - [선수 지식] 03_data_types.swift
   - [학습 목표] 옵셔널을 이해하고 nil을 안전하게 처리할 수 있다

5. **05_operators.swift** - 연산자
   - 산술 연산자: +, -, *, /, %
   - 비교 연산자: ==, !=, <, >, <=, >=
   - 논리 연산자: &&, ||, !
   - 범위 연산자: ... (닫힌 범위), ..< (반열린 범위)
   - 할당 연산자: =, +=, -=, *=, /=
   - 삼항 연산자: ? :
   - [선수 지식] 04_optionals.swift
   - [학습 목표] 다양한 연산자를 사용하여 계산과 비교를 수행할 수 있다

6. **06_conditionals.swift** - 조건문
   - if 문
   - if-else 문
   - if-else-if 문
   - switch 문: 패턴 매칭, 범위 매칭
   - where 절: 추가 조건
   - 튜플 매칭
   - [선수 지식] 05_operators.swift
   - [학습 목표] 조건에 따라 다른 코드를 실행할 수 있다

7. **07_loops.swift** - 반복문
   - for-in 루프: 범위와 컬렉션 순회
   - while 루프
   - repeat-while 루프
   - break와 continue
   - 레이블 break/continue: label:
   - [선수 지식] 06_conditionals.swift
   - [학습 목표] 반복 작업을 효율적으로 처리할 수 있다

8. **09_collections.swift** - 컬렉션
   - 배열: Array<T>, [T] 축약형
   - 딕셔너리: Dictionary<Key, Value>, [Key: Value]
   - 집합: Set<T>
   - 컬렉션 조작: append, insert, remove
   - [선수 지식] 07_loops.swift
   - [학습 목표] 적절한 컬렉션을 선택하고 사용할 수 있다

9. **09_functions.swift** - 함수
   - 함수 정의: func 키워드
   - 매개변수와 반환값
   - 외부 매개변수 이름: 매개변수 레이블
   - 기본 매개변수: = 기본값
   - 가변 매개변수: ... (Variadic Parameters)
   - inout 매개변수: 참조 전달
   - [선수 지식] 08_collections.swift
   - [학습 목표] 함수를 정의하고 다양한 매개변수를 사용할 수 있다

10. **10_structs.swift** - 구조체
    - 구조체 정의: struct 키워드
    - 저장 프로퍼티: var, let
    - 계산 프로퍼티: get, set
    - 구조체는 값 타입: 복사 시 값 복사
    - [선수 지식] 09_functions.swift
    - [학습 목표] 구조체를 사용하여 값 타입을 정의할 수 있다

#### Swift 초급 특성 가이드라인
- **불변성**: let을 기본으로 사용, var는 필요한 경우만
- **옵셔널**: nil 안전성, 옵셔널 바인딩 적극 활용
- **타입 추론**: 명시적 타입 선언이 불필요한 경우 생략
- **값 타입**: struct를 선호, 참조 타입(class)은 필요한 경우만

### 중급 (Intermediate)

#### 학습 목표
- 클래스와 상속을 이해하고 활용할 수 있다
- 프로토콜을 사용할 수 있다
- 제네릭을 이해하고 활용할 수 있다
- 에러 처리를 구현할 수 있다
- 클로저를 활용할 수 있다

#### 커리큘럼

1. **01_classes.swift** - 클래스
   - 클래스 정의: class 키워드
   - 저장 프로퍼티와 계산 프로퍼티
   - 메서드: 인스턴스 메서드, 타입 메서드
   - 초기화: init() 메서드
   - deinit: 소멸자
   - 클래스는 참조 타입: 참조 복사
   - [선수 지식] 초급 과정 완료
   - [학습 목표] 클래스를 정의하고 참조 타입을 이해할 수 있다

2. **02_inheritance.swift** - 상속
   - 클래스 상속: : SuperClass
   - 메서드 오버라이딩: override 키워드
   - super 키워드: 부모 클래스 접근
   - final 키워드: 상속/오버라이딩 방지
   - [선수 지식] 01_classes.swift
   - [학습 목표] 상속을 활용하여 코드 재사용성을 높일 수 있다

3. **03_protocols.swift** - 프로토콜
   - 프로토콜 정의: protocol 키워드
   - 프로토콜 요구사항: 메서드, 프로퍼티
   - 프로토콜 채택: : ProtocolName
   - 프로토콜 확장: extension ProtocolName
   - 기본 구현 제공
   - [선수 지식] 02_inheritance.swift
   - [학습 목표] 프로토콜을 사용하여 계약을 정의하고 구현할 수 있다

4. **04_extensions.swift** - 확장
   - extension 키워드: 기존 타입 확장
   - 확장으로 메서드 추가
   - 확장으로 계산 프로퍼티 추가
   - 프로토콜 확장
   - [선수 지식] 03_protocols.swift
   - [학습 목표] 확장을 사용하여 기존 타입에 기능을 추가할 수 있다

5. **05_generics.swift** - 제네릭
   - 제네릭 함수: <T>
   - 제네릭 타입
   - 타입 제약: <T: Protocol>
   - where 절: 추가 타입 제약
   - 연관 타입: associatedtype
   - [선수 지식] 04_extensions.swift
   - [학습 목표] 제네릭을 사용하여 타입 안전한 코드를 작성할 수 있다

6. **06_closures.swift** - 클로저
   - 클로저 표현식: { 매개변수 in 본문 }
   - 후행 클로저: 함수 마지막 매개변수 생략
   - 축약 인수 이름: $0, $1
   - 캡처: 외부 변수 캡처
   - @escaping: 탈출 클로저
   - [선수 지식] 05_generics.swift
   - [학습 목표] 클로저를 활용하여 함수형 스타일 코드를 작성할 수 있다

7. **07_enums.swift** - 열거형
   - enum 정의: enum 키워드
   - 원시 값: rawValue
   - 연관 값: associated values
   - 메서드와 계산 프로퍼티
   - [선수 지식] 06_closures.swift
   - [학습 목표] 열거형을 사용하여 관련 값들을 그룹화할 수 있다

8. **08_errors.swift** - 에러 처리
   - Error 프로토콜: 에러 타입 정의
   - throw로 에러 발생
   - do-catch: 에러 캐치
   - try, try?, try!: 에러 처리 방식
   - defer: 정리 작업
   - [선수 지식] 07_enums.swift
   - [학습 목표] 에러를 적절히 처리할 수 있다

9. **09_memory_management.swift** - 메모리 관리
   - ARC (Automatic Reference Counting)
   - 강한 참조: 기본 참조
   - 약한 참조: weak
   - 미소유 참조: unowned
   - 순환 참조와 해결
   - [선수 지식] 08_errors.swift
   - [학습 목표] 메모리를 효율적으로 관리하고 순환 참조를 방지할 수 있다

10. **10_access_control.swift** - 접근 제어
    - 접근 수준: open, public, internal, fileprivate, private
    - 접근 수준 선택 기준
    - [선수 지식] 09_memory_management.swift
    - [학습 목표] 적절한 접근 수준을 선택하여 캡슐화를 구현할 수 있다

#### Swift 중급 특성 가이드라인
- **프로토콜 지향**: 상속보다 프로토콜 선호
- **값 타입**: struct를 기본으로 사용
- **ARC**: 메모리 관리 이해, 순환 참조 방지
- **옵셔널**: nil 안전성 유지

### 고급 (Advanced)

#### 학습 목표
- 고급 프로토콜 기능을 활용할 수 있다
- 제네릭과 프로토콜을 조합할 수 있다
- 고급 패턴 매칭을 사용할 수 있다
- 성능 최적화 기법을 적용할 수 있다
- 동시성 프로그래밍을 할 수 있다

#### 커리큘럼

1. **01_advanced_protocols.swift** - 고급 프로토콜
   - 프로토콜 상속: 프로토콜이 프로토콜 상속
   - 프로토콜 조합: Protocol1 & Protocol2
   - 타입으로서의 프로토콜: 다형성
   - 프로토콜과 제네릭 조합
   - [선수 지식] 중급 과정 완료
   - [학습 목표] 고급 프로토콜 기능을 활용하여 유연한 코드를 작성할 수 있다

2. **02_advanced_generics.swift** - 고급 제네릭
   - 제네릭과 프로토콜: where 절 활용
   - 타입 소거: Any 타입 사용
   - 제네릭 제약 조합
   - [선수 지식] 01_advanced_protocols.swift
   - [학습 목표] 복잡한 제네릭 시나리오를 처리할 수 있다

3. **03_pattern_matching.swift** - 패턴 매칭 고급
   - switch 고급 사용: 튜플, 열거형, 타입
   - if case: 간단한 패턴 매칭
   - guard case: 옵셔널 패턴 매칭
   - for case: 루프에서 패턴 매칭
   - [선수 지식] 02_advanced_generics.swift
   - [학습 목표] 패턴 매칭을 활용하여 간결한 코드를 작성할 수 있다

4. **04_property_wrappers.swift** - 프로퍼티 래퍼
   - @propertyWrapper: 커스텀 프로퍼티 래퍼
   - wrappedValue: 래핑된 값
   - projectedValue: 투영된 값
   - @State, @Binding (SwiftUI)
   - [선수 지식] 03_pattern_matching.swift
   - [학습 목표] 프로퍼티 래퍼를 정의하고 사용할 수 있다

5. **05_result_builders.swift** - 결과 빌더
   - @resultBuilder: DSL 생성
   - buildBlock, buildExpression
   - SwiftUI에서의 사용
   - [선수 지식] 04_property_wrappers.swift
   - [학습 목표] 결과 빌더를 이해하고 DSL을 만들 수 있다

6. **06_concurrency.swift** - 동시성 (Swift 5.5+)
   - async/await: 비동기 함수
   - Task: 비동기 작업
   - async let: 병렬 실행
   - Actor: 스레드 안전 타입
   - [선수 지식] 05_result_builders.swift
   - [학습 목표] async/await를 사용하여 비동기 프로그램을 작성할 수 있다

7. **07_performance.swift** - 성능 최적화
   - 프로파일링: Instruments 사용
   - 최적화 플래그: -O
   - 인라인 함수: @inlinable
   - 값 타입 최적화
   - [선수 지식] 06_concurrency.swift
   - [학습 목표] 성능 병목을 찾고 최적화할 수 있다

8. **08_design_patterns.swift** - 디자인 패턴
   - 싱글톤: static let shared
   - 팩토리 패턴: 프로토콜 활용
   - 옵저버 패턴: NotificationCenter, Combine
   - Swift 특화 패턴: 프로토콜 지향 설계
   - [선수 지식] 07_performance.swift
   - [학습 목표] 디자인 패턴을 Swift스럽게 구현할 수 있다

9. **09_swiftui.swift** - SwiftUI 기초 (선택)
   - SwiftUI 개념: 선언적 UI
   - View 프로토콜
   - @State, @Binding
   - 기본 컴포넌트
   - [선수 지식] 08_design_patterns.swift
   - [학습 목표] SwiftUI의 기본 개념을 이해할 수 있다

10. **10_best_practices.swift** - 베스트 프랙티스
    - Swift 코드 스타일
    - Swift API Design Guidelines 준수
    - 에러 처리 패턴
    - 문서화: /// 주석
    - [선수 지식] 09_swiftui.swift
    - [학습 목표] Swift다운 코드를 작성할 수 있다

#### Swift 고급 특성 가이드라인
- **프로토콜 지향**: 상속보다 프로토콜과 확장 활용
- **값 타입**: struct 기본 사용, 성능 이점 활용
- **동시성**: async/await, Actor 활용
- **타입 안전성**: 옵셔널과 제네릭 적극 활용

## 🎯 학습 방법

1. **순차적 학습**: 각 레벨의 번호 순서대로 학습
2. **실습 중심**: 각 주제마다 직접 코드 작성 및 실행
3. **Xcode Playground**: 빠른 실험과 테스트
4. **iOS 개발**: 실제 프로젝트에 적용
5. **프로토콜 지향**: 프로토콜 중심 사고

## 📖 참고 자료

- [Swift 공식 문서](https://docs.swift.org/swift-book/)
- [Swift.org](https://www.swift.org/)
- [Swift API Design Guidelines](https://www.swift.org/documentation/api-design-guidelines/)

## 🔧 개발 환경 설정

### 필수 도구
- Xcode (macOS 필수)
- Swift Playgrounds (iPad/iPhone)
- 온라인: [Swift Playground](https://swiftfiddle.com/)

### 프로젝트 설정
```bash
# Swift 패키지 생성
swift package init --type executable

# 빌드
swift build

# 실행
swift run
```

### 권장 도구
- IDE: Xcode
- 린터: SwiftLint
- 포맷터: SwiftFormat

