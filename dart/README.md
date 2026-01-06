# Dart 언어 학습 가이드

Dart 프로그래밍 언어를 단계별로 학습하는 커리큘럼과 가이드입니다.

## 🎯 Dart 언어 특성

### 언어 개요
- **타입**: 정적 타입 언어 (타입 추론 지원), 컴파일 언어
- **패러다임**: 객체지향 프로그래밍
- **특징**: Flutter 프레임워크, 비동기 프로그래밍, null 안전성
- **용도**: Flutter 앱 개발, 웹 개발, 서버 사이드 개발

### Dart 특유의 개념
- Null 안전성: null-safety
- 비동기 프로그래밍: async/await, Future, Stream
- 믹스인 (Mixins): 다중 상속 효과
- 제네릭과 타입 추론
- Isolates: 동시성 모델

## 📚 학습 커리큘럼

### 초급 (Beginner)

#### 학습 목표
- Dart의 기본 문법과 구조를 이해한다
- 변수, 자료형, 연산자를 사용할 수 있다
- 조건문과 반복문으로 프로그램 흐름을 제어할 수 있다
- 함수와 클래스를 사용할 수 있다
- null 안전성을 이해한다

#### 커리큘럼

1. **01_hello_world.dart** - 첫 Dart 프로그램
   - Dart 프로그램 기본 구조
   - main() 함수: 프로그램 진입점
   - print() 함수: 출력
   - dart run으로 실행
   - [학습 목표] Dart 프로그램의 기본 구조를 이해하고 실행할 수 있다

2. **02_variables.dart** - 변수와 기본 개념
   - 변수 선언: var (타입 추론), 타입 명시
   - final: 런타임 상수
   - const: 컴파일 타임 상수
   - late: 지연 초기화
   - 변수명 규칙 (camelCase)
   - [선수 지식] 01_hello_world.dart
   - [학습 목표] 변수를 선언하고 값을 저장할 수 있다

3. **03_data_types.dart** - 자료형
   - 기본 자료형: int, double, num
   - 불린: bool
   - 문자열: String
   - 리스트: List<T>
   - 맵: Map<K, V>
   - 타입 확인: is, is!
   - 타입 변환: as, .toInt(), .toString()
   - [선수 지식] 02_variables.dart
   - [학습 목표] 각 자료형의 특성을 이해하고 적절히 사용할 수 있다

4. **04_null_safety.dart** - Null 안전성
   - Nullable 타입: Type? (예: String?)
   - Non-nullable 타입: Type (예: String)
   - null 체크: if (변수 != null)
   - null 단언: ! 연산자
   - null 병합: ?? 연산자
   - [선수 지식] 03_data_types.dart
   - [학습 목표] null 안전성을 이해하고 null을 안전하게 처리할 수 있다

5. **05_operators.dart** - 연산자
   - 산술 연산자: +, -, *, /, %, ~/
   - 비교 연산자: ==, !=, <, >, <=, >=
   - 논리 연산자: &&, ||, !
   - 타입 검사: is, is!, as
   - 할당 연산자: =, +=, -=, *=, /=
   - null 병합: ??, ??=
   - 조건부 접근: ?.
   - [선수 지식] 04_null_safety.dart
   - [학습 목표] 다양한 연산자를 사용할 수 있다

6. **06_conditionals.dart** - 조건문
   - if-else 문
   - switch-case 문: break 불필요 (fall-through 없음)
   - switch 표현식 (Dart 3.0+)
   - 삼항 연산자: ? :
   - [선수 지식] 05_operators.dart
   - [학습 목표] 조건에 따라 다른 코드를 실행할 수 있다

7. **07_loops.dart** - 반복문
   - for 루프: for (변수 in 컬렉션)
   - for 루프 (전통적): for (초기화; 조건; 증감)
   - while 루프
   - do-while 루프
   - break와 continue
   - [선수 지식] 06_conditionals.dart
   - [학습 목표] 반복 작업을 효율적으로 처리할 수 있다

8. **08_collections.dart** - 컬렉션
   - List: 고정 길이, 가변 길이
   - Set: 중복 없는 집합
   - Map: 키-값 쌍
   - 컬렉션 리터럴: [], {}, {key: value}
   - 컬렉션 메서드: forEach, map, where
   - [선수 지식] 07_loops.dart
   - [학습 목표] 적절한 컬렉션을 선택하고 사용할 수 있다

9. **09_functions.dart** - 함수
   - 함수 정의: 반환타입 함수명(매개변수) { }
   - 화살표 함수: => 표현식
   - 선택적 매개변수: [매개변수]
   - 명명된 매개변수: {매개변수}
   - 기본값: = 기본값
   - [선수 지식] 08_collections.dart
   - [학습 목표] 함수를 정의하고 다양한 매개변수를 사용할 수 있다

10. **10_classes.dart** - 클래스 기초
    - 클래스 정의: class 키워드
    - 생성자: 클래스명() 또는 클래스명.이름()
    - 필드와 메서드
    - this 키워드
    - 객체 생성: new 키워드 (선택적)
    - [선수 지식] 09_functions.dart
    - [학습 목표] 클래스를 정의하고 객체를 생성할 수 있다

#### Dart 초급 특성 가이드라인
- **Null 안전성**: nullable 타입 적극 활용
- **타입 추론**: var 사용 시 타입 추론
- **const**: 컴파일 타임 상수 활용
- **명명된 매개변수**: 가독성 향상

### 중급 (Intermediate)

#### 학습 목표
- 객체지향 프로그래밍을 이해하고 활용할 수 있다
- 상속과 믹스인을 사용할 수 있다
- 제네릭을 이해하고 활용할 수 있다
- 예외 처리를 구현할 수 있다
- 비동기 프로그래밍을 할 수 있다

#### 커리큘럼

1. **01_constructors.dart** - 생성자
   - 기본 생성자
   - 명명된 생성자: 클래스명.이름()
   - 팩토리 생성자: factory 키워드
   - const 생성자
   - 초기화 리스트: : super(), : this()
   - [선수 지식] 초급 과정 완료
   - [학습 목표] 다양한 생성자를 정의할 수 있다

2. **02_inheritance.dart** - 상속
   - 클래스 상속: extends 키워드
   - 메서드 오버라이딩: @override
   - super 키워드: 부모 클래스 접근
   - 추상 클래스: abstract class
   - 추상 메서드: abstract 메서드
   - [선수 지식] 01_constructors.dart
   - [학습 목표] 상속을 활용할 수 있다

3. **03_interfaces.dart** - 인터페이스
   - 인터페이스 개념: 클래스가 인터페이스 역할
   - implements 키워드: 인터페이스 구현
   - 다중 인터페이스 구현
   - [선수 지식] 02_inheritance.dart
   - [학습 목표] 인터페이스를 사용하여 계약을 정의할 수 있다

4. **04_mixins.dart** - 믹스인
   - mixin 키워드: 믹스인 정의
   - with 키워드: 믹스인 사용
   - 다중 믹스인: with Mixin1, Mixin2
   - 믹스인 제약: on 키워드
   - [선수 지식] 03_interfaces.dart
   - [학습 목표] 믹스인을 사용하여 코드를 재사용할 수 있다

5. **05_generics.dart** - 제네릭
   - 제네릭 클래스: class ClassName<T>
   - 제네릭 메서드: <T> 반환타입 메서드()
   - 타입 제약: <T extends SuperType>
   - 제네릭 컬렉션: List<T>, Map<K, V>
   - [선수 지식] 04_mixins.dart
   - [학습 목표] 제네릭을 사용하여 타입 안전한 코드를 작성할 수 있다

6. **06_exceptions.dart** - 예외 처리
   - try-catch-finally
   - throw: 예외 발생
   - 예외 타입: Exception, Error
   - 커스텀 예외 클래스
   - on 키워드: 특정 예외 타입 캐치
   - [선수 지식] 05_generics.dart
   - [학습 목표] 예외를 적절히 처리할 수 있다

7. **07_async.dart** - 비동기 프로그래밍
   - Future: 비동기 작업 결과
   - async/await: 비동기 함수
   - Future 생성: Future.value(), Future.error()
   - Future 메서드: then(), catchError()
   - [선수 지식] 06_exceptions.dart
   - [학습 목표] 비동기 프로그래밍을 할 수 있다

8. **08_streams.dart** - 스트림
   - Stream: 비동기 데이터 시퀀스
   - Stream 생성: Stream.fromIterable()
   - listen(): 스트림 구독
   - Stream 메서드: map, where, listen
   - async*: 제너레이터 함수
   - yield: 값 생성
   - [선수 지식] 07_async.dart
   - [학습 목표] 스트림을 사용하여 비동기 데이터를 처리할 수 있다

9. **09_enums.dart** - 열거형
   - enum 키워드: 열거형 정의
   - 열거형 값 사용
   - 열거형 메서드
   - [선수 지식] 08_streams.dart
   - [학습 목표] 열거형을 사용하여 관련 값들을 그룹화할 수 있다

10. **10_extensions.dart** - 확장 메서드
    - extension 키워드: 기존 타입 확장
    - 확장 메서드 정의
    - 확장 프로퍼티
    - [선수 지식] 09_enums.dart
    - [학습 목표] 확장 메서드로 기존 타입에 기능을 추가할 수 있다

#### Dart 중급 특성 가이드라인
- **비동기**: async/await 적극 활용
- **Null 안전성**: nullable 타입 적절히 사용
- **믹스인**: 다중 상속 효과
- **제네릭**: 타입 안전성 보장

### 고급 (Advanced)

#### 학습 목표
- 고급 비동기 패턴을 활용할 수 있다
- Isolates로 동시성을 구현할 수 있다
- Flutter 기초를 이해할 수 있다
- 성능 최적화를 할 수 있다
- 패키지를 개발할 수 있다

#### 커리큘럼

1. **01_advanced_async.dart** - 고급 비동기
   - Future.wait(): 여러 Future 대기
   - Future.any(): 첫 번째 완료 Future
   - StreamController: 스트림 제어
   - StreamSubscription: 구독 관리
   - [선수 지식] 중급 과정 완료
   - [학습 목표] 복잡한 비동기 시나리오를 처리할 수 있다

2. **02_isolates.dart** - Isolates
   - Isolate 개념: 격리된 실행 환경
   - Isolate.spawn(): 새 Isolate 생성
   - 메시지 전달: SendPort, ReceivePort
   - compute(): 간단한 Isolate 사용
   - [선수 지식] 01_advanced_async.dart
   - [학습 목표] Isolates로 동시성을 구현할 수 있다

3. **03_flutter_basics.dart** - Flutter 기초 (선택)
   - Flutter 개념: 위젯 기반 UI
   - 위젯 트리
   - StatelessWidget, StatefulWidget
   - [선수 지식] 02_isolates.dart
   - [학습 목표] Flutter의 기본 개념을 이해할 수 있다

4. **04_advanced_classes.dart** - 고급 클래스
   - 연산자 오버로딩: operator 키워드
   - 캐스케이드 연산자: ..
   - getter와 setter
   - [선수 지식] 03_flutter_basics.dart
   - [학습 목표] 고급 클래스 기능을 활용할 수 있다

5. **05_reflection.dart** - 리플렉션
   - dart:mirrors 패키지 (제한적)
   - 타입 정보 조회
   - [선수 지식] 04_advanced_classes.dart
   - [학습 목표] 리플렉션을 이해할 수 있다

6. **06_ffi.dart** - 외부 함수 인터페이스
   - dart:ffi 패키지
   - C 함수 호출
   - [선수 지식] 05_reflection.dart
   - [학습 목표] C 라이브러리와 상호 운용할 수 있다

7. **07_testing.dart** - 테스트
   - test 패키지: 단위 테스트
   - 테스트 작성: test() 함수
   - 그룹화: group()
   - 모킹: mockito
   - [선수 지식] 06_ffi.dart
   - [학습 목표] 테스트를 작성하고 실행할 수 있다

8. **08_packages.dart** - 패키지 개발
   - pubspec.yaml: 패키지 매니페스트
   - 패키지 구조
   - 패키지 게시: pub.dev
   - [선수 지식] 07_testing.dart
   - [학습 목표] 재사용 가능한 패키지를 만들 수 있다

9. **09_performance.dart** - 성능 최적화
   - 프로파일링: Observatory, DevTools
   - const 최적화
   - Isolates 활용
   - [선수 지식] 08_packages.dart
   - [학습 목표] 성능 병목을 찾고 최적화할 수 있다

10. **10_best_practices.dart** - 베스트 프랙티스
    - Dart 스타일 가이드
    - Effective Dart 가이드라인
    - null 안전성 활용
    - 문서화: /// 주석
    - [선수 지식] 09_performance.dart
    - [학습 목표] Dart다운 코드를 작성할 수 있다

#### Dart 고급 특성 가이드라인
- **비동기**: Future와 Stream 적절히 활용
- **Isolates**: CPU 집약적 작업에 활용
- **Flutter**: 위젯 기반 UI 개발
- **성능**: const 활용, 불필요한 객체 생성 방지

## 🎯 학습 방법

1. **순차적 학습**: 각 레벨의 번호 순서대로 학습
2. **실습 중심**: 각 주제마다 직접 코드 작성 및 실행
3. **DartPad**: 온라인에서 빠르게 테스트
4. **Flutter 학습**: 모바일 앱 개발로 실전 적용
5. **비동기 이해**: Future와 Stream 패턴 학습

## 📖 참고 자료

- [Dart 공식 문서](https://dart.dev/guides)
- [Effective Dart](https://dart.dev/guides/language/effective-dart)
- [Flutter 문서](https://flutter.dev/docs)

## 🔧 개발 환경 설정

### 필수 도구
- Dart SDK 설치
- IDE: VS Code (Dart 확장), Android Studio, IntelliJ IDEA

### 온라인 환경
- [DartPad](https://dartpad.dev/)

### 프로젝트 설정
```bash
# 새 프로젝트 생성
dart create my_project

# 프로젝트 실행
dart run

# 패키지 설치
dart pub get
```

### 권장 도구
- 린터: dart analyze
- 포맷터: dart format
- 테스트: test 패키지

