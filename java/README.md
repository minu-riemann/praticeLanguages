# Java 언어 학습 가이드

Java 프로그래밍 언어를 단계별로 학습하는 커리큘럼과 가이드입니다.

## ☕ Java 언어 특성

### 언어 개요
- **타입**: 정적 타입 언어, 컴파일 언어 (JVM)
- **패러다임**: 객체지향 프로그래밍 (OOP)
- **특징**: 플랫폼 독립성 (Write Once, Run Anywhere), 가비지 컬렉션, 강력한 타입 시스템
- **용도**: 엔터프라이즈 애플리케이션, 안드로이드 앱, 웹 개발 (Spring), 빅데이터 등

### Java 특유의 개념
- JVM (Java Virtual Machine)
- 패키지 (Package)
- 접근 제어자 (public, private, protected, package-private)
- 인터페이스와 추상 클래스
- 제네릭 (Generics)
- 어노테이션 (Annotations)
- 람다 표현식과 스트림 (Java 8+)
- 모듈 시스템 (Java 9+)

## 📚 학습 커리큘럼

### 초급 (Beginner)

#### 학습 목표
- Java의 기본 문법과 구조를 이해한다
- 변수, 자료형, 연산자를 사용하여 계산을 수행할 수 있다
- 조건문과 반복문으로 프로그램 흐름을 제어할 수 있다
- 배열과 컬렉션을 다룰 수 있다
- 클래스와 객체의 기본 개념을 이해한다

#### 커리큘럼

1. **01_hello_world.java** - 첫 Java 프로그램
   - Java 프로그램 기본 구조
   - 클래스 정의: class 키워드
   - main 메서드: 프로그램 진입점
   - System.out.println()
   - 컴파일 및 실행 (javac, java)
   - [학습 목표] Java 프로그램의 기본 구조를 이해하고 실행할 수 있다

2. **02_variables.java** - 변수와 기본 개념
   - 변수 선언 및 초기화
   - 변수명 규칙 (식별자 규칙)
   - final 키워드: 상수
   - 변수 스코프
   - [선수 지식] 01_hello_world.java
   - [학습 목표] 변수를 선언하고 값을 저장할 수 있다

3. **03_data_types.java** - 자료형
   - 기본 자료형 (Primitive Types): byte, short, int, long, float, double, char, boolean
   - 참조 자료형 (Reference Types): String, 배열, 클래스
   - 래퍼 클래스: Integer, Double, Boolean 등
   - 오토박싱/언박싱
   - 타입 변환: 암시적 변환, 명시적 변환 (cast)
   - [선수 지식] 02_variables.java
   - [학습 목표] 각 자료형의 특성을 이해하고 적절히 사용할 수 있다

4. **04_operators.java** - 연산자
   - 산술 연산자: +, -, *, /, %
   - 증감 연산자: ++, -- (전위/후위)
   - 비교 연산자: ==, !=, <, >, <=, >=
   - 논리 연산자: &&, ||, !
   - 비트 연산자: &, |, ^, ~, <<, >>, >>>
   - 할당 연산자: =, +=, -=, *=, /=
   - 삼항 연산자: ? :
   - instanceof 연산자
   - 연산자 우선순위
   - [선수 지식] 03_data_types.java
   - [학습 목표] 다양한 연산자를 사용하여 계산과 비교를 수행할 수 있다

5. **05_conditionals.java** - 조건문
   - if 문 기본 구조
   - if-else 문
   - else-if를 사용한 다중 조건
   - 중첩 조건문
   - switch-case 문 (전통적, switch 표현식 Java 14+)
   - [선수 지식] 04_operators.java
   - [학습 목표] 조건에 따라 다른 코드를 실행할 수 있다

6. **06_loops.java** - 반복문
   - for 루프: 전통적 for, 향상된 for (for-each)
   - while 루프
   - do-while 루프
   - break와 continue
   - 레이블 break/continue
   - 중첩 루프
   - [선수 지식] 05_conditionals.java
   - [학습 목표] 반복 작업을 효율적으로 처리할 수 있다

7. **07_arrays.java** - 배열
   - 배열 선언 및 초기화
   - 배열 요소 접근: 인덱싱
   - 다차원 배열
   - 배열 길이: length 속성
   - 배열 복사: System.arraycopy()
   - Arrays 클래스 유틸리티
   - [선수 지식] 06_loops.java
   - [학습 목표] 배열을 사용하여 여러 데이터를 저장하고 처리할 수 있다

8. **08_strings.java** - 문자열
   - String 클래스: 불변 문자열
   - 문자열 생성 및 초기화
   - 문자열 메서드: length(), charAt(), substring(), indexOf(), replace(), split()
   - StringBuilder: 가변 문자열
   - StringBuffer: 스레드 안전한 가변 문자열
   - 문자열 비교: equals(), compareTo()
   - [선수 지식] 07_arrays.java
   - [학습 목표] 문자열을 다루고 조작할 수 있다

9. **09_methods.java** - 메서드
   - 메서드 정의 및 호출
   - 매개변수 전달: 값 전달 (call by value)
   - 반환값: return 문
   - 메서드 오버로딩
   - 가변 인자: varargs (...)
   - 재귀 메서드
   - [선수 지식] 08_strings.java
   - [학습 목표] 메서드를 정의하고 활용하여 코드를 모듈화할 수 있다

10. **10_classes_basic.java** - 클래스 기초
    - 클래스 정의: class 키워드
    - 필드 (멤버 변수)
    - 메서드 (멤버 함수)
    - 생성자: 기본 생성자, 매개변수 생성자
    - this 키워드
    - 접근 제어자: public, private, protected, package-private
    - 정적 멤버: static
    - [선수 지식] 09_methods.java
    - [학습 목표] 클래스를 정의하고 객체를 생성하여 사용할 수 있다

11. **11_packages.java** - 패키지
    - 패키지 선언: package 키워드
    - 패키지 import: import 키워드
    - 패키지 구조
    - 접근 제어자와 패키지
    - [선수 지식] 10_classes_basic.java
    - [학습 목표] 패키지를 사용하여 코드를 구조화할 수 있다

#### Java 초급 특성 가이드라인
- **네이밍**: PascalCase (클래스), camelCase (변수, 메서드), UPPER_SNAKE_CASE (상수)
- **패키지**: 소문자 사용, 도메인 역순 (com.example.project)
- **가비지 컬렉션**: 메모리 관리가 자동으로 이루어짐
- **플랫폼 독립성**: JVM에서 실행되므로 플랫폼 독립적
- **컴파일**: javac로 컴파일 후 java로 실행

### 중급 (Intermediate)

#### 학습 목표
- 객체지향 프로그래밍의 핵심 개념을 이해하고 활용할 수 있다
- 상속과 다형성을 구현할 수 있다
- 인터페이스와 추상 클래스를 사용할 수 있다
- 제네릭을 이해하고 활용할 수 있다
- 예외 처리를 구현할 수 있다
- 컬렉션 프레임워크를 활용할 수 있다

#### 커리큘럼

1. **01_inheritance.java** - 상속
   - 클래스 상속: extends 키워드
   - super 키워드: 부모 클래스 접근
   - 메서드 오버라이딩
   - 접근 제어자와 상속
   - 생성자 호출 순서
   - [선수 지식] 초급 과정 완료
   - [학습 목표] 상속을 활용하여 코드 재사용성을 높일 수 있다

2. **02_polymorphism.java** - 다형성
   - 다형성 개념
   - 업캐스팅과 다운캐스팅
   - instanceof 연산자
   - 가상 메서드 호출
   - [선수 지식] 01_inheritance.java
   - [학습 목표] 다형성을 활용하여 유연한 코드를 작성할 수 있다

3. **03_abstract_classes.java** - 추상 클래스
   - 추상 클래스 정의: abstract 키워드
   - 추상 메서드
   - 추상 클래스 vs 일반 클래스
   - 추상 클래스 상속
   - [선수 지식] 02_polymorphism.java
   - [학습 목표] 추상 클래스를 사용하여 공통 기능을 정의할 수 있다

4. **04_interfaces.java** - 인터페이스
   - 인터페이스 정의: interface 키워드
   - 인터페이스 구현: implements 키워드
   - 다중 인터페이스 구현
   - 인터페이스 상속
   - 디폴트 메서드 (Java 8+)
   - 정적 메서드 (Java 8+)
   - 함수형 인터페이스 (Java 8+)
   - [선수 지식] 03_abstract_classes.java
   - [학습 목표] 인터페이스를 사용하여 계약을 정의할 수 있다

5. **05_generics.java** - 제네릭
   - 제네릭 클래스: <T>
   - 제네릭 메서드
   - 제네릭 인터페이스
   - 와일드카드: ?, ? extends, ? super
   - 제네릭 제약 조건
   - 타입 소거 (Type Erasure)
   - [선수 지식] 04_interfaces.java
   - [학습 목표] 제네릭을 사용하여 타입 안전한 코드를 작성할 수 있다

6. **06_collections.java** - 컬렉션 프레임워크
   - Collection 인터페이스
   - List: ArrayList, LinkedList
   - Set: HashSet, TreeSet, LinkedHashSet
   - Map: HashMap, TreeMap, LinkedHashMap
   - Iterator와 향상된 for 루프
   - Collections 유틸리티 클래스
   - [선수 지식] 05_generics.java
   - [학습 목표] 적절한 컬렉션을 선택하고 사용할 수 있다

7. **07_exceptions.java** - 예외 처리
   - 예외 개념: Exception, Error
   - try-catch 블록
   - finally 블록
   - throw로 예외 발생
   - throws로 예외 선언
   - 체크 예외 vs 언체크 예외
   - 커스텀 예외 클래스
   - try-with-resources (Java 7+)
   - [선수 지식] 06_collections.java
   - [학습 목표] 예외를 처리하여 안정적인 프로그램을 작성할 수 있다

8. **08_file_io.java** - 파일 입출력
   - File 클래스
   - FileReader와 FileWriter
   - BufferedReader와 BufferedWriter
   - FileInputStream과 FileOutputStream
   - NIO.2: Path, Files (Java 7+)
   - [선수 지식] 07_exceptions.java
   - [학습 목표] 파일을 읽고 쓸 수 있다

9. **09_lambda.java** - 람다 표현식 (Java 8+)
   - 람다 표현식 기본: -> 연산자
   - 함수형 인터페이스
   - 메서드 참조: ::
   - 람다와 컬렉션
   - [선수 지식] 08_file_io.java
   - [학습 목표] 람다를 활용하여 간결한 코드를 작성할 수 있다

10. **10_streams.java** - 스트림 API (Java 8+)
    - Stream 인터페이스
    - 스트림 생성: stream(), Stream.of()
    - 중간 연산: filter, map, sorted, distinct
    - 최종 연산: forEach, collect, reduce, findFirst
    - Optional 클래스
    - [선수 지식] 09_lambda.java
    - [학습 목표] 스트림을 사용하여 함수형 스타일로 데이터를 처리할 수 있다

#### Java 중급 특성 가이드라인
- **인터페이스**: 다중 상속 대신 인터페이스 활용
- **제네릭**: 타입 안전성 보장, 와일드카드 적절히 사용
- **컬렉션**: ArrayList, HashMap 등 적절한 컬렉션 선택
- **예외 처리**: 체크 예외는 명시적으로 처리, 언체크 예외는 신중히 사용
- **스트림**: 반복문보다 스트림 사용 권장 (가독성)

### 고급 (Advanced)

#### 학습 목표
- 멀티스레딩과 동시성을 구현할 수 있다
- 리플렉션과 어노테이션을 활용할 수 있다
- JVM 내부 동작을 이해할 수 있다
- 성능 최적화 기법을 적용할 수 있다
- 디자인 패턴을 Java스럽게 구현할 수 있다

#### 커리큘럼

1. **01_multithreading.java** - 멀티스레딩
   - Thread 클래스: 스레드 생성 및 실행
   - Runnable 인터페이스
   - 스레드 상태: NEW, RUNNABLE, BLOCKED, WAITING, TERMINATED
   - 동기화: synchronized 키워드
   - wait()와 notify()
   - [선수 지식] 중급 과정 완료
   - [학습 목표] 멀티스레드 프로그램을 작성할 수 있다

2. **02_concurrency.java** - 동시성 고급
   - java.util.concurrent 패키지
   - ExecutorService: 스레드 풀
   - Future와 Callable
   - Lock 인터페이스: ReentrantLock
   - 동시성 컬렉션: ConcurrentHashMap, BlockingQueue
   - CountDownLatch, CyclicBarrier, Semaphore
   - [선수 지식] 01_multithreading.java
   - [학습 목표] 동시성 문제를 안전하게 해결할 수 있다

3. **03_reflection.java** - 리플렉션
   - Class 클래스: 클래스 정보 조회
   - Constructor, Method, Field
   - 동적 인스턴스 생성
   - 동적 메서드 호출
   - 어노테이션 조회
   - [선수 지식] 02_concurrency.java
   - [학습 목표] 리플렉션을 활용하여 동적 프로그래밍을 할 수 있다

4. **04_annotations.java** - 어노테이션
   - 어노테이션 사용: @AnnotationName
   - 내장 어노테이션: @Override, @Deprecated, @SuppressWarnings
   - 커스텀 어노테이션 정의
   - 메타 어노테이션: @Retention, @Target
   - 리플렉션과 어노테이션
   - [선수 지식] 03_reflection.java
   - [학습 목표] 어노테이션을 정의하고 활용할 수 있다

5. **05_design_patterns.java** - 디자인 패턴
   - 싱글톤 패턴: 스레드 안전한 싱글톤 구현, enum 싱글톤
   - 팩토리 패턴: 팩토리 메서드 패턴, 추상 팩토리 패턴
   - 옵저버 패턴: java.util.Observer 활용, 커스텀 옵저버 구현
   - 전략 패턴: 인터페이스 기반 전략, 람다 표현식 활용
   - 빌더 패턴: 복잡한 객체 생성, StringBuilder 패턴
   - Java 특화 패턴: 의존성 주입 (DI), Spring 프레임워크 기초
   - [선수 지식] 04_annotations.java
   - [학습 목표] 디자인 패턴을 Java스럽게 구현하고 실전에 적용할 수 있다

6. **06_jvm.java** - JVM 이해
   - JVM 구조: 클래스 로더 (로딩, 링킹, 초기화)
   - 실행 엔진: 인터프리터, JIT 컴파일러, 가비지 컬렉터
   - 런타임 데이터 영역: 메서드 영역, 힙, 스택, PC 레지스터, 네이티브 메서드 스택
   - 메모리 영역: 힙 (Young, Old), 스택 (프레임), 메서드 영역 (메타데이터)
   - 가비지 컬렉션: GC 알고리즘 (Serial, Parallel, CMS, G1, ZGC)
   - GC 로그 분석: -Xlog:gc 옵션
   - JVM 옵션: -Xmx (최대 힙), -Xms (초기 힙), -XX:NewRatio
   - [선수 지식] 05_design_patterns.java
   - [학습 목표] JVM 동작을 이해하고 메모리 설정을 최적화할 수 있다

7. **07_memory_management.java** - 메모리 관리
   - 힙 메모리 이해: 객체 할당 위치, 세대별 GC
   - 가비지 컬렉션 최적화: GC 알고리즘 선택, 힙 크기 튜닝
   - 메모리 누수 방지: 참조 해제, 리스너 제거, 캐시 크기 제한
   - 약한 참조: WeakReference (GC 대상), SoftReference (메모리 부족 시)
   - PhantomReference: 객체 소멸 시점 알림
   - ReferenceQueue: 참조 객체 정리
   - 메모리 프로파일링: VisualVM 힙 덤프, 메모리 누수 감지
   - [선수 지식] 06_jvm.java
   - [학습 목표] 메모리를 효율적으로 관리하고 누수를 방지할 수 있다

8. **08_performance.java** - 성능 최적화
   - 프로파일링: JProfiler CPU/메모리 프로파일링
   - VisualVM: CPU 샘플링, 메모리 히스토그램
   - 문자열 최적화: String vs StringBuilder vs StringBuffer
   - 불변 객체 재사용, 문자열 풀 (String Pool) 이해
   - 컬렉션 선택 최적화: ArrayList vs LinkedList, HashMap vs TreeMap
   - 초기 용량 설정, 로드 팩터 튜닝
   - 캐싱 전략: LRU 캐시 구현, 캐시 무효화 전략
   - 병렬 스트림: parallelStream() 사용 시기, 포크-조인 프레임워크
   - [선수 지식] 07_memory_management.java
   - [학습 목표] 프로파일링 도구를 사용하여 성능 병목을 찾고 최적화할 수 있다

9. **09_modules.java** - 모듈 시스템 (Java 9+)
   - 모듈 정의: module-info.java 파일 작성
   - 모듈 선언: module 키워드, 모듈 이름 규칙
   - requires: 의존성 선언, 전이적 의존성
   - exports: 패키지 공개, exports to (제한적 공개)
   - opens: 리플렉션 접근 허용
   - 모듈 경로: --module-path (-p), --add-modules
   - 모듈화된 애플리케이션 구조 설계
   - [선수 지식] 08_performance.java
   - [학습 목표] 모듈 시스템을 사용하여 대규모 애플리케이션을 구조화하고 의존성을 관리할 수 있다

10. **10_advanced_features.java** - 고급 기능
    - Records (Java 14+): 불변 데이터 클래스, 자동 생성 메서드
    - record 선언, 커스텀 메서드 추가
    - Sealed Classes (Java 17+): 상속 제한, permits 키워드
    - sealed class와 패턴 매칭 조합
    - Pattern Matching (Java 14+): instanceof 패턴 매칭
    - switch 표현식에서 패턴 매칭
    - Text Blocks (Java 15+): 멀티라인 문자열, """ 구문
    - 들여쓰기 처리, 이스케이프 시퀀스
    - Switch Expressions (Java 14+): 값을 반환하는 switch
    - yield 키워드, 화살표 구문
    - [선수 지식] 09_modules.java
    - [학습 목표] 최신 Java 기능을 활용하여 간결하고 안전한 코드를 작성할 수 있다

#### Java 고급 특성 가이드라인
- **동시성**: synchronized, java.util.concurrent 패키지 활용
- **메모리**: 가비지 컬렉션 이해, 메모리 프로파일링
- **성능**: 프로파일링 후 최적화, 조기 최적화 지양
- **모던 Java**: Java 8+ 기능 활용, 레거시 코드와의 호환성 고려
- **JVM**: JVM 옵션 튜닝, GC 알고리즘 선택

## 🎯 학습 방법

1. **순차적 학습**: 각 레벨의 번호 순서대로 학습
2. **실습 중심**: 각 주제마다 직접 코드 작성 및 실행
3. **JVM 이해**: 컴파일과 실행 과정 이해
4. **컬렉션 활용**: 적절한 컬렉션 선택 습관화
5. **프로젝트 적용**: 학습한 내용을 실제 프로젝트에 적용

## 📖 참고 자료

- [Java 공식 문서](https://docs.oracle.com/javase/)
- [Java 튜토리얼](https://docs.oracle.com/javase/tutorial/)
- [Effective Java](https://www.oracle.com/java/technologies/effective-java.html)
- [Baeldung Java](https://www.baeldung.com/java-tutorial)

## 🔧 개발 환경 설정

### 필수 도구
- JDK (Java Development Kit) 11 이상
- IDE: IntelliJ IDEA, Eclipse, VS Code
- 빌드 도구: Maven, Gradle

### 컴파일 및 실행
```bash
# 컴파일
javac HelloWorld.java

# 실행
java HelloWorld

# 클래스패스 지정
java -cp .:lib/* MainClass
```

### 권장 도구
- 빌드 도구: Maven, Gradle
- 테스트 프레임워크: JUnit, TestNG
- 프로파일러: JProfiler, VisualVM
- 린터: Checkstyle, SpotBugs

