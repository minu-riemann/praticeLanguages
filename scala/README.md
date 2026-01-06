# Scala 언어 학습 가이드

Scala 프로그래밍 언어를 단계별로 학습하는 커리큘럼과 가이드입니다.

## ⚡ Scala 언어 특성

### 언어 개요
- **타입**: 정적 타입 언어, JVM 컴파일
- **패러다임**: 다중 패러다임 (객체지향, 함수형, 제네릭)
- **특징**: Java와의 상호 운용성, 함수형 프로그래밍, 타입 추론, 불변성
- **용도**: 빅데이터 (Spark), 엔터프라이즈 애플리케이션, 함수형 프로그래밍 학습

### Scala 특유의 개념
- 불변성: val 기본 사용
- 케이스 클래스 (Case Classes)
- 패턴 매칭 (Pattern Matching)
- 고차 함수와 컬렉션
- 타입 추론
- 트레이트 (Traits): 다중 상속
- 암시적 변환 (Implicit Conversions)

## 📚 학습 커리큘럼

### 초급 (Beginner)

#### 학습 목표
- Scala의 기본 문법과 구조를 이해한다
- 변수, 자료형, 연산자를 사용할 수 있다
- 조건문과 반복문으로 프로그램 흐름을 제어할 수 있다
- 함수를 정의하고 호출할 수 있다
- 컬렉션을 다룰 수 있다

#### 커리큘럼

1. **01_hello_world.scala** - 첫 Scala 프로그램
   - Scala 프로그램 기본 구조
   - object 키워드: 싱글톤 객체
   - def main(): 프로그램 진입점
   - println() 함수
   - scalac 컴파일, scala 실행
   - [학습 목표] Scala 프로그램의 기본 구조를 이해하고 실행할 수 있다

2. **02_variables.scala** - 변수와 기본 개념
   - 변수 선언: val (불변), var (가변)
   - 타입 추론: 컴파일러가 타입 자동 추론
   - 타입 명시: : Type 문법
   - 변수명 규칙 (camelCase)
   - [선수 지식] 01_hello_world.scala
   - [학습 목표] 변수를 선언하고 값을 저장할 수 있다

3. **03_data_types.scala** - 자료형
   - 기본 자료형: Int, Long, Short, Byte, Double, Float
   - 문자: Char
   - 불린: Boolean
   - 문자열: String
   - Unit: void와 유사
   - 타입 변환: .toInt, .toDouble, .toString
   - [선수 지식] 02_variables.scala
   - [학습 목표] 각 자료형의 특성을 이해하고 적절히 사용할 수 있다

4. **04_operators.scala** - 연산자
   - 산술 연산자: +, -, *, /, %
   - 비교 연산자: ==, !=, <, >, <=, >=
   - 논리 연산자: &&, ||, !
   - 할당 연산자: =, +=, -=, *=, /=
   - 모든 연산자는 메서드 호출
   - [선수 지식] 03_data_types.scala
   - [학습 목표] 다양한 연산자를 사용할 수 있다

5. **05_conditionals.scala** - 조건문
   - if-else 문: 표현식으로 사용 가능
   - if 표현식: 값을 반환
   - match 표현식: 패턴 매칭 기초
   - [선수 지식] 04_operators.scala
   - [학습 목표] 조건에 따라 다른 코드를 실행할 수 있다

6. **06_loops.scala** - 반복문
   - for 표현식: for (변수 <- 범위)
   - for 필터링: if 가드
   - for yield: 컬렉션 변환
   - while 루프
   - break와 continue (scala.util.control.Breaks)
   - [선수 지식] 05_conditionals.scala
   - [학습 목표] 반복 작업을 효율적으로 처리할 수 있다

7. **07_functions.scala** - 함수
   - 함수 정의: def 키워드
   - 함수 표현식: = 표현식
   - 매개변수와 반환값
   - 기본 매개변수
   - 가변 인자: *args
   - 이름으로 매개변수 전달
   - [선수 지식] 06_loops.scala
   - [학습 목표] 함수를 정의하고 사용할 수 있다

8. **08_collections.scala** - 컬렉션
   - List: 불변 리스트
   - Vector: 인덱스 접근 최적화
   - Set: 중복 없는 집합
   - Map: 키-값 쌍
   - 컬렉션 메서드: map, filter, foreach
   - [선수 지식] 07_functions.scala
   - [학습 목표] 적절한 컬렉션을 선택하고 사용할 수 있다

9. **09_tuples.scala** - 튜플
   - 튜플 생성: (값1, 값2, ...)
   - 튜플 접근: ._1, ._2
   - 튜플 패턴 매칭
   - [선수 지식] 08_collections.scala
   - [학습 목표] 튜플을 사용하여 여러 값을 그룹화할 수 있다

10. **10_classes.scala** - 클래스 기초
    - 클래스 정의: class 키워드
    - 생성자: 클래스 매개변수
    - 필드와 메서드
    - 객체 생성: new 키워드
    - [선수 지식] 09_tuples.scala
    - [학습 목표] 클래스를 정의하고 객체를 생성할 수 있다

#### Scala 초급 특성 가이드라인
- **불변성**: val을 기본으로 사용
- **타입 추론**: 명시적 타입 선언이 불필요한 경우 생략
- **함수형**: 함수를 값으로 취급
- **표현식**: 대부분의 구문이 값을 반환

### 중급 (Intermediate)

#### 학습 목표
- 객체지향 프로그래밍을 이해하고 활용할 수 있다
- 케이스 클래스와 패턴 매칭을 사용할 수 있다
- 트레이트를 활용할 수 있다
- 고차 함수를 사용할 수 있다
- 제네릭을 이해하고 활용할 수 있다

#### 커리큘럼

1. **01_case_classes.scala** - 케이스 클래스
   - case class 키워드: 불변 데이터 클래스
   - 자동 생성 메서드: equals, hashCode, toString, copy
   - 패턴 매칭과 케이스 클래스
   - [선수 지식] 초급 과정 완료
   - [학습 목표] 케이스 클래스를 사용하여 불변 데이터를 모델링할 수 있다

2. **02_pattern_matching.scala** - 패턴 매칭
   - match 표현식: switch의 강화 버전
   - 타입 패턴: case 변수: 타입
   - 케이스 클래스 패턴 매칭
   - 가드: case if 조건
   - 부분 함수: PartialFunction
   - [선수 지식] 01_case_classes.scala
   - [학습 목표] 패턴 매칭을 활용하여 간결한 코드를 작성할 수 있다

3. **03_traits.scala** - 트레이트
   - trait 키워드: 인터페이스와 유사하지만 더 강력
   - 트레이트 믹스인: with 키워드
   - 다중 트레이트 상속
   - 트레이트에 구현 포함 가능
   - [선수 지식] 02_pattern_matching.scala
   - [학습 목표] 트레이트를 사용하여 다중 상속 효과를 낼 수 있다

4. **04_inheritance.scala** - 상속
   - 클래스 상속: extends 키워드
   - 메서드 오버라이딩: override 키워드
   - super 키워드: 부모 클래스 접근
   - 추상 클래스: abstract class
   - [선수 지식] 03_traits.scala
   - [학습 목표] 상속을 활용할 수 있다

5. **05_generics.scala** - 제네릭
   - 제네릭 클래스: [T]
   - 제네릭 메서드
   - 타입 제약: <: (상한), >: (하한)
   - 공변성과 반공변성: +T, -T
   - [선수 지식] 04_inheritance.scala
   - [학습 목표] 제네릭을 사용하여 타입 안전한 코드를 작성할 수 있다

6. **06_higher_order_functions.scala** - 고차 함수
   - 함수를 매개변수로 받는 함수
   - 함수를 반환하는 함수
   - 익명 함수: (매개변수) => 표현식
   - 부분 적용 함수: _ 사용
   - 커링: 여러 매개변수를 하나씩 받는 함수
   - [선수 지식] 05_generics.scala
   - [학습 목표] 고차 함수를 활용하여 함수형 스타일 코드를 작성할 수 있다

7. **07_collections_advanced.scala** - 컬렉션 고급
   - map, flatMap: 변환
   - filter, filterNot: 필터링
   - fold, reduce: 누적 연산
   - groupBy, partition: 그룹화
   - zip: 두 컬렉션 결합
   - [선수 지식] 06_higher_order_functions.scala
   - [학습 목표] 컬렉션을 함수형 스타일로 조작할 수 있다

8. **08_options.scala** - Option 타입
   - Option[T]: Some(value) 또는 None
   - null 대신 Option 사용
   - Option 메서드: map, flatMap, getOrElse
   - for-comprehension과 Option
   - [선수 지식] 07_collections_advanced.scala
   - [학습 목표] Option을 사용하여 null 안전성을 보장할 수 있다

9. **09_exceptions.scala** - 예외 처리
   - try-catch-finally
   - throw: 예외 발생
   - 예외 타입: Exception, RuntimeException
   - Either: 성공/실패 표현
   - Try: 예외를 값으로
   - [선수 지식] 08_options.scala
   - [학습 목표] 예외를 함수형 스타일로 처리할 수 있다

10. **10_implicits.scala** - 암시적 변환
    - implicit 키워드: 암시적 변환, 암시적 매개변수
    - 암시적 변환 함수
    - 암시적 클래스: 확장 메서드
    - 암시적 매개변수: 타입 클래스 패턴
    - [선수 지식] 09_exceptions.scala
    - [학습 목표] 암시적 변환을 이해하고 사용할 수 있다

#### Scala 중급 특성 가이드라인
- **함수형**: 불변성, 고차 함수 적극 활용
- **패턴 매칭**: if-else보다 match 표현식 선호
- **Option**: null 대신 Option 사용
- **컬렉션**: 함수형 메서드 활용

### 고급 (Advanced)

#### 학습 목표
- 고급 타입 시스템을 이해할 수 있다
- 타입 클래스를 활용할 수 있다
- 동시성 프로그래밍을 할 수 있다
- Spark 기초를 이해할 수 있다
- 고급 함수형 패턴을 활용할 수 있다

#### 커리큘럼

1. **01_advanced_types.scala** - 고급 타입
   - 타입 별칭: type 키워드
   - 구조적 타입: 구조 기반 타입
   - 존재 타입: 존재량화
   - 고차 타입: 타입 생성자
   - [선수 지식] 중급 과정 완료
   - [학습 목표] 고급 타입 기능을 이해하고 활용할 수 있다

2. **02_type_classes.scala** - 타입 클래스
   - 타입 클래스 개념: 암시적 매개변수 패턴
   - 타입 클래스 정의: trait
   - 타입 클래스 인스턴스: implicit object
   - 컨텍스트 바운드: : 타입 클래스
   - [선수 지식] 01_advanced_types.scala
   - [학습 목표] 타입 클래스를 활용하여 다형성을 구현할 수 있다

3. **03_futures.scala** - Future와 비동기
   - Future: 비동기 계산
   - Future 생성: Future { }
   - Future 조합: map, flatMap, for-comprehension
   - Promise: Future 완료 제어
   - [선수 지식] 02_type_classes.scala
   - [학습 목표] 비동기 프로그래밍을 할 수 있다

4. **04_actors.scala** - Actor 모델
   - Akka 라이브러리: actor 시스템
   - Actor 생성: class extends Actor
   - 메시지 전달: ! 연산자
   - Actor 생명주기
   - [선수 지식] 03_futures.scala
   - [학습 목표] Actor 모델로 동시성 프로그래밍을 할 수 있다

5. **05_spark.scala** - Apache Spark 기초 (선택)
   - Spark 개념: 분산 데이터 처리
   - RDD (Resilient Distributed Dataset)
   - Spark SQL: DataFrame API
   - [선수 지식] 04_actors.scala
   - [학습 목표] Spark의 기본 개념을 이해할 수 있다

6. **06_cats.scala** - Cats 라이브러리 (선택)
   - 함수형 프로그래밍 라이브러리
   - Functor, Applicative, Monad
   - 타입 클래스 활용
   - [선수 지식] 05_spark.scala
   - [학습 목표] 함수형 프로그래밍 라이브러리를 활용할 수 있다

7. **07_macros.scala** - 매크로 (고급)
   - 매크로 개념: 컴파일 타임 코드 생성
   - def macro: 매크로 정의
   - [선수 지식] 06_cats.scala
   - [학습 목표] 매크로를 이해하고 사용할 수 있다

8. **08_design_patterns.scala** - 디자인 패턴
   - 함수형 디자인 패턴
   - 모나드 패턴
   - 빌더 패턴
   - [선수 지식] 07_macros.scala
   - [학습 목표] 디자인 패턴을 함수형 스타일로 구현할 수 있다

9. **09_performance.scala** - 성능 최적화
   - 프로파일링: JProfiler
   - 특화화: @specialized
   - 인라인: @inline
   - [선수 지식] 08_design_patterns.scala
   - [학습 목표] 성능 병목을 찾고 최적화할 수 있다

10. **10_best_practices.scala** - 베스트 프랙티스
    - Scala 스타일 가이드
    - 함수형 vs 객체지향 균형
    - 문서화: Scaladoc
    - [선수 지식] 09_performance.scala
    - [학습 목표] Scala다운 코드를 작성할 수 있다

#### Scala 고급 특성 가이드라인
- **함수형**: 불변성, 고차 함수, 모나드 패턴
- **타입 시스템**: 강력한 타입 시스템 활용
- **동시성**: Future, Actor 모델 활용
- **Spark**: 빅데이터 처리 프레임워크

## 🎯 학습 방법

1. **순차적 학습**: 각 레벨의 번호 순서대로 학습
2. **함수형 사고**: 객체지향에서 함수형으로 전환
3. **Java 비교**: Java와의 차이점 이해
4. **실습 중심**: 각 주제마다 직접 코드 작성
5. **Spark 학습**: 빅데이터로 실전 적용

## 📖 참고 자료

- [Scala 공식 문서](https://docs.scala-lang.org/)
- [Scala School](https://twitter.github.io/scala_school/)
- [Scala Style Guide](https://docs.scala-lang.org/style/)

## 🔧 개발 환경 설정

### 필수 도구
- JDK 8 이상
- Scala 설치
- sbt (Scala Build Tool)

### 프로젝트 설정
```bash
# sbt 프로젝트 생성
sbt new scala/scala-seed.g8

# 프로젝트 실행
sbt run

# REPL 실행
sbt console
```

### 권장 도구
- IDE: IntelliJ IDEA (Scala 플러그인)
- 빌드 도구: sbt, Maven, Gradle

