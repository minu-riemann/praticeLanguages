# C++ 언어 학습 가이드

C++ 프로그래밍 언어를 단계별로 학습하는 커리큘럼과 가이드입니다.

## ⚙️ C++ 언어 특성

### 언어 개요
- **타입**: 정적 타입 언어, 컴파일 언어
- **패러다임**: 다중 패러다임 (절차적, 객체지향, 제네릭, 함수형)
- **특징**: C의 확장, 객체지향, 템플릿, STL, RAII, 스마트 포인터
- **용도**: 시스템 프로그래밍, 게임 개발, 고성능 애플리케이션, 임베디드 등

### C++ 특유의 개념
- 클래스와 객체지향 프로그래밍
- 템플릿과 제네릭 프로그래밍
- STL (Standard Template Library)
- RAII (Resource Acquisition Is Initialization)
- 스마트 포인터 (unique_ptr, shared_ptr)
- 네임스페이스
- 연산자 오버로딩
- 예외 처리

## 📚 학습 커리큘럼

### 초급 (Beginner)

#### 학습 목표
- C++의 기본 문법과 C와의 차이점을 이해한다
- 변수, 자료형, 연산자를 사용하여 계산을 수행할 수 있다
- 조건문과 반복문으로 프로그램 흐름을 제어할 수 있다
- 함수와 기본 입출력을 사용할 수 있다
- 클래스의 기본 개념을 이해한다

#### 커리큘럼

1. **01_hello_world.cpp** - 첫 C++ 프로그램
   - C++ 프로그램 기본 구조
   - #include 전처리기 (iostream)
   - std 네임스페이스
   - cout, cin, endl 사용
   - 컴파일 및 실행
   - [학습 목표] C++ 프로그램의 기본 구조를 이해하고 실행할 수 있다

2. **02_variables.cpp** - 변수와 기본 개념
   - 변수 선언 및 초기화
   - C++11 초기화 문법 ({} 초기화)
   - auto 키워드 (타입 추론)
   - const와 constexpr
   - 변수명 규칙
   - [선수 지식] 01_hello_world.cpp
   - [학습 목표] 변수를 선언하고 값을 저장할 수 있다

3. **03_data_types.cpp** - 자료형
   - 기본 자료형: int, char, float, double, bool
   - 정수형 변형: short, long, long long, unsigned
   - 문자형: char, wchar_t, char16_t, char32_t
   - 실수형: float, double, long double
   - bool 타입 (true, false)
   - sizeof 연산자
   - 타입 변환: static_cast, C 스타일 캐스팅
   - [선수 지식] 02_variables.cpp
   - [학습 목표] 각 자료형의 특성을 이해하고 적절히 사용할 수 있다

4. **04_operators.cpp** - 연산자
   - 산술 연산자: +, -, *, /, %
   - 증감 연산자: ++, -- (전위/후위)
   - 비교 연산자: ==, !=, <, >, <=, >=
   - 논리 연산자: &&, ||, !
   - 비트 연산자: &, |, ^, ~, <<, >>
   - 할당 연산자: =, +=, -=, *=, /=
   - 삼항 연산자: ? :
   - 연산자 우선순위
   - [선수 지식] 03_data_types.cpp
   - [학습 목표] 다양한 연산자를 사용하여 계산과 비교를 수행할 수 있다

5. **05_conditionals.cpp** - 조건문
   - if 문 기본 구조
   - if-else 문
   - else-if를 사용한 다중 조건
   - 중첩 조건문
   - switch-case 문
   - switch 표현식 (C++17)
   - [선수 지식] 04_operators.cpp
   - [학습 목표] 조건에 따라 다른 코드를 실행할 수 있다

6. **06_loops.cpp** - 반복문
   - for 루프: 전통적 for, 범위 기반 for (C++11)
   - while 루프
   - do-while 루프
   - break와 continue
   - 중첩 루프
   - [선수 지식] 05_conditionals.cpp
   - [학습 목표] 반복 작업을 효율적으로 처리할 수 있다

7. **07_arrays.cpp** - 배열과 벡터
   - C 스타일 배열: 선언, 초기화, 접근
   - 배열 크기 계산
   - 다차원 배열
   - std::array (C++11): 안전한 배열
   - std::vector: 동적 배열
   - 벡터 기본 연산: push_back, size, at
   - [선수 지식] 06_loops.cpp
   - [학습 목표] 배열과 벡터를 사용하여 여러 데이터를 저장하고 처리할 수 있다

8. **08_strings.cpp** - 문자열
   - C 스타일 문자열 (char 배열)
   - std::string 클래스
   - 문자열 연산: +, +=, 비교
   - 문자열 메서드: length, substr, find, replace
   - 문자열 입력: getline()
   - [선수 지식] 07_arrays.cpp
   - [학습 목표] 문자열을 다루고 조작할 수 있다

9. **09_functions.cpp** - 함수
   - 함수 정의 및 선언
   - 함수 오버로딩
   - 기본 매개변수 (default parameters)
   - 인라인 함수
   - 함수 프로토타입
   - 재귀 함수
   - [선수 지식] 08_strings.cpp
   - [학습 목표] 함수를 정의하고 활용하여 코드를 모듈화할 수 있다

10. **10_classes_basic.cpp** - 클래스 기초
    - 클래스 정의: class 키워드
    - 접근 지정자: public, private, protected
    - 객체 생성 및 멤버 접근
    - 생성자와 소멸자
    - 멤버 함수 정의
    - [선수 지식] 09_functions.cpp
    - [학습 목표] 클래스를 정의하고 객체를 생성하여 사용할 수 있다

#### C++ 초급 특성 가이드라인
- **네임스페이스**: std 네임스페이스 이해, using 선언 주의
- **입출력**: cin/cout 사용, C 스타일 printf/scanf와 차이
- **타입 안전성**: C 스타일 캐스팅보다 static_cast 선호
- **STL 사용**: C 스타일 배열보다 std::vector, std::string 사용 권장
- **컴파일**: g++ 또는 clang++ 사용, C++11 이상 표준 사용 권장

### 중급 (Intermediate)

#### 학습 목표
- 객체지향 프로그래밍의 핵심 개념을 이해하고 활용할 수 있다
- 포인터와 참조를 사용할 수 있다
- 템플릿의 기본 개념을 이해한다
- STL 컨테이너와 알고리즘을 활용할 수 있다
- 예외 처리를 구현할 수 있다

#### 커리큘럼

1. **01_classes_advanced.cpp** - 클래스 고급
   - 생성자 오버로딩
   - 복사 생성자와 복사 할당 연산자
   - 이동 생성자와 이동 할당 연산자 (C++11)
   - this 포인터
   - 정적 멤버 (static)
   - const 멤버 함수
   - [선수 지식] 초급 과정 완료
   - [학습 목표] 클래스의 고급 기능을 활용할 수 있다

2. **02_inheritance.cpp** - 상속
   - 단일 상속
   - protected 접근 지정자
   - 상속과 생성자/소멸자 호출 순서
   - 메서드 오버라이딩
   - 가상 함수 (virtual)
   - 순수 가상 함수와 추상 클래스
   - [선수 지식] 01_classes_advanced.cpp
   - [학습 목표] 상속을 활용하여 코드 재사용성을 높일 수 있다

3. **03_polymorphism.cpp** - 다형성
   - 가상 함수 테이블 (vtable)
   - 동적 바인딩
   - override와 final 키워드 (C++11)
   - 가상 소멸자
   - 다형성 활용
   - [선수 지식] 02_inheritance.cpp
   - [학습 목표] 다형성을 활용하여 유연한 코드를 작성할 수 있다

4. **04_pointers_references.cpp** - 포인터와 참조
   - 포인터 기본: 선언, 역참조, 주소 연산자
   - 참조: 선언, 초기화, 사용
   - 포인터 vs 참조
   - 참조 매개변수 (call by reference)
   - const 참조
   - 포인터와 참조 반환
   - [선수 지식] 03_polymorphism.cpp
   - [학습 목표] 포인터와 참조를 적절히 사용할 수 있다

5. **05_memory_management.cpp** - 메모리 관리
   - new와 delete 연산자
   - 배열 동적 할당: new[], delete[]
   - 메모리 누수 방지
   - 스마트 포인터 기초: unique_ptr, shared_ptr, weak_ptr
   - RAII 패턴
   - [선수 지식] 04_pointers_references.cpp
   - [학습 목표] 메모리를 안전하게 관리할 수 있다

6. **06_operator_overloading.cpp** - 연산자 오버로딩
   - 연산자 오버로딩 기본
   - 이항 연산자 오버로딩
   - 단항 연산자 오버로딩
   - 입출력 연산자 오버로딩 (<<, >>)
   - 대입 연산자 오버로딩
   - 인덱스 연산자 오버로딩 []
   - [선수 지식] 05_memory_management.cpp
   - [학습 목표] 연산자를 오버로딩하여 직관적인 코드를 작성할 수 있다

7. **07_templates.cpp** - 템플릿 기초
   - 함수 템플릿: 정의 및 사용
   - 클래스 템플릿: 정의 및 사용
   - 템플릿 특수화
   - 템플릿 매개변수
   - [선수 지식] 06_operator_overloading.cpp
   - [학습 목표] 템플릿을 사용하여 제네릭 코드를 작성할 수 있다

8. **08_stl_containers.cpp** - STL 컨테이너
   - 시퀀스 컨테이너: vector, list, deque
   - 연관 컨테이너: set, map, unordered_set, unordered_map
   - 컨테이너 어댑터: stack, queue, priority_queue
   - 반복자 (iterator): begin, end, 범위 기반 for
   - 컨테이너 선택 기준
   - [선수 지식] 07_templates.cpp
   - [학습 목표] 적절한 STL 컨테이너를 선택하고 사용할 수 있다

9. **09_stl_algorithms.cpp** - STL 알고리즘
   - 알고리즘 헤더: <algorithm>
   - 검색 알고리즘: find, find_if, count
   - 정렬 알고리즘: sort, stable_sort
   - 변환 알고리즘: transform, for_each
   - 람다 표현식 (C++11)
   - 함수 객체 (functor)
   - [선수 지식] 08_stl_containers.cpp
   - [학습 목표] STL 알고리즘을 활용하여 효율적인 코드를 작성할 수 있다

10. **10_exceptions.cpp** - 예외 처리
    - try-catch 블록
    - throw로 예외 발생
    - 예외 타입 지정
    - 표준 예외 클래스: std::exception
    - 커스텀 예외 클래스
    - 예외 안전성 보장
    - noexcept 지정자 (C++11)
    - [선수 지식] 09_stl_algorithms.cpp
    - [학습 목표] 예외를 처리하여 안정적인 프로그램을 작성할 수 있다

#### C++ 중급 특성 가이드라인
- **스마트 포인터**: raw 포인터보다 스마트 포인터 사용 권장
- **const 정확성**: const를 적절히 사용하여 불변성 보장
- **RAII**: 리소스 관리를 생성자/소멸자에 위임
- **STL 활용**: 직접 구현보다 STL 사용 권장
- **예외 안전성**: 예외 발생 시에도 리소스가 안전하게 해제되도록 보장

### 고급 (Advanced)

#### 학습 목표
- 고급 템플릿 기법을 활용할 수 있다
- 메타프로그래밍을 이해하고 활용할 수 있다
- 동시성 프로그래밍을 구현할 수 있다
- 성능 최적화 기법을 적용할 수 있다
- 모던 C++ (C++11/14/17/20) 기능을 활용할 수 있다

#### 커리큘럼

1. **01_templates_advanced.cpp** - 템플릿 고급
   - 템플릿 특수화와 부분 특수화
   - 가변 인자 템플릿 (variadic templates, C++11)
   - 템플릿 메타프로그래밍 기초
   - SFINAE (Substitution Failure Is Not An Error)
   - type_traits 활용
   - [선수 지식] 중급 과정 완료
   - [학습 목표] 고급 템플릿 기법을 활용할 수 있다

2. **02_lambda.cpp** - 람다 표현식 고급
   - 람다 캡처: 값 캡처, 참조 캡처, 초기화 캡처 (C++14)
   - 제네릭 람다 (C++14)
   - 람다와 함수 포인터
   - std::function
   - [선수 지식] 01_templates_advanced.cpp
   - [학습 목표] 람다를 활용하여 함수형 스타일 코드를 작성할 수 있다

3. **03_move_semantics.cpp** - 이동 의미론
   - lvalue와 rvalue
   - 이동 생성자와 이동 할당 연산자
   - std::move
   - 완벽한 전달 (perfect forwarding)
   - std::forward
   - [선수 지식] 02_lambda.cpp
   - [학습 목표] 이동 의미론을 활용하여 성능을 최적화할 수 있다

4. **04_smart_pointers.cpp** - 스마트 포인터 고급
   - unique_ptr 심화: 소유권 이전
   - shared_ptr 심화: 참조 카운팅, 순환 참조 문제
   - weak_ptr: 순환 참조 해결
   - 커스텀 삭제자 (deleter)
   - [선수 지식] 03_move_semantics.cpp
   - [학습 목표] 스마트 포인터를 적절히 선택하고 사용할 수 있다

5. **05_multithreading.cpp** - 멀티스레딩
   - <thread> 헤더: std::thread
   - 스레드 생성 및 관리
   - 뮤텍스: std::mutex, std::lock_guard
   - 조건 변수: std::condition_variable
   - std::atomic: 원자적 연산
   - std::async와 std::future
   - [선수 지식] 04_smart_pointers.cpp
   - [학습 목표] 멀티스레드 프로그램을 안전하게 작성할 수 있다

6. **06_concurrency.cpp** - 동시성 고급
   - std::promise와 std::future: 비동기 작업 결과 전달
   - promise.set_value(), future.get() 사용
   - std::packaged_task: 함수를 비동기 작업으로 래핑
   - packaged_task와 future 연결
   - 스레드 풀 구현: 작업 큐와 워커 스레드 관리
   - 스레드 풀 패턴: 작업 분산 및 부하 균형
   - 동시성 패턴: 생산자-소비자, 읽기-쓰기 락 패턴
   - 데드락 방지: 락 순서 일관성, 타임아웃 사용
   - std::lock(): 여러 뮤텍스 동시 잠금
   - [선수 지식] 05_multithreading.cpp
   - [학습 목표] 복잡한 동시성 문제를 안전하게 해결할 수 있다

7. **07_modern_cpp.cpp** - 모던 C++ 기능
   - auto 키워드: 타입 추론, 반복자 선언 간소화
   - decltype: 표현식의 타입 추론
   - 범위 기반 for 루프: 컨테이너 순회 간소화
   - 초기화 리스트: uniform initialization, {} 초기화
   - nullptr: NULL 대신 사용, 타입 안전성 향상
   - enum class: 스코프가 있는 열거형, 암시적 변환 방지
   - constexpr: 컴파일 타임 상수, constexpr 함수
   - if constexpr: 컴파일 타임 분기 (C++17)
   - 구조화된 바인딩: 튜플/구조체 분해 (C++17)
   - [선수 지식] 06_concurrency.cpp
   - [학습 목표] 모던 C++ 기능을 활용하여 간결하고 안전한 코드를 작성할 수 있다

8. **08_design_patterns.cpp** - 디자인 패턴
   - 싱글톤 패턴: 스레드 안전한 싱글톤 구현
   - 팩토리 패턴: 객체 생성 캡슐화, 팩토리 메서드와 추상 팩토리
   - 옵저버 패턴: 이벤트 기반 통신, std::function 활용
   - 전략 패턴: 알고리즘 교체, 함수 객체와 람다 활용
   - RAII 패턴: 리소스 관리를 생성자/소멸자에 위임
   - 스마트 포인터를 활용한 RAII
   - C++ 특화 패턴: CRTP (Curiously Recurring Template Pattern)
   - CRTP를 활용한 정적 다형성
   - [선수 지식] 07_modern_cpp.cpp
   - [학습 목표] 디자인 패턴을 C++스럽게 구현하고 템플릿을 활용할 수 있다

9. **09_performance.cpp** - 성능 최적화
   - 프로파일링: gprof 사용법, 호출 그래프 분석
   - perf 도구: 하드웨어 성능 카운터 활용
   - 컴파일러 최적화 옵션: -O0, -O1, -O2, -O3, -Os 차이점
   - 최적화 레벨별 성능 및 코드 크기 트레이드오프
   - 인라인 함수: inline 키워드, 컴파일러 인라인 힌트
   - 함수 템플릿의 인라인 최적화
   - 캐시 친화적 코드: 데이터 지역성, 캐시 라인 크기 고려
   - 메모리 접근 패턴 최적화
   - 메모리 풀: 커스텀 할당자 구현, 할당 오버헤드 감소
   - [선수 지식] 08_design_patterns.cpp
   - [학습 목표] 프로파일링 도구를 사용하여 성능 병목을 찾고 최적화할 수 있다

10. **10_advanced_features.cpp** - 고급 기능
    - 친구 함수와 친구 클래스: private 멤버 접근 권한 부여
    - friend 선언, friend 함수 정의
    - 중첩 클래스: 클래스 내부 클래스 정의
    - 중첩 클래스의 접근 권한과 사용
    - 지역 클래스: 함수 내부 클래스 정의
    - 지역 클래스의 제약사항
    - 익명 네임스페이스: 내부 링크 보장
    - static 키워드와의 차이점
    - 링크 지정: extern "C"로 C 함수 호출
    - C/C++ 상호 운용성
    - [선수 지식] 09_performance.cpp
    - [학습 목표] C++의 고급 기능을 이해하고 적절히 활용할 수 있다

#### C++ 고급 특성 가이드라인
- **모던 C++**: C++11 이상 표준 사용, 레거시 코드와의 호환성 고려
- **성능**: 이동 의미론, 인라인, 컴파일러 최적화 활용
- **안전성**: 스마트 포인터, RAII, 예외 안전성 보장
- **템플릿**: 복잡한 템플릿 코드의 가독성 고려
- **동시성**: 스레드 안전성, 데드락 방지, 원자적 연산 활용

## 🎯 학습 방법

1. **순차적 학습**: 각 레벨의 번호 순서대로 학습
2. **실습 중심**: 각 주제마다 직접 코드 작성 및 컴파일
3. **STL 활용**: 직접 구현보다 STL 사용 습관화
4. **모던 C++**: 최신 표준 기능 학습 및 활용
5. **프로젝트 적용**: 학습한 내용을 실제 프로젝트에 적용

## 📖 참고 자료

- [C++ 표준 문서](https://isocpp.org/)
- [cppreference.com](https://en.cppreference.com/)
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/)
- [Learn C++](https://www.learncpp.com/)

## 🔧 개발 환경 설정

### 필수 도구
- C++ 컴파일러: GCC (g++), Clang (clang++), MSVC
- 빌드 시스템: Make, CMake
- IDE: Visual Studio, CLion, Code::Blocks, Qt Creator

### 컴파일 명령어
```bash
# g++ 사용 예시
g++ -std=c++17 -o program program.cpp

# 디버깅 정보 포함
g++ -g -std=c++17 -o program program.cpp

# 최적화 옵션
g++ -O2 -std=c++17 -o program program.cpp

# 경고 메시지 표시
g++ -Wall -Wextra -std=c++17 -o program program.cpp
```

### 권장 도구
- 린터: cppcheck, clang-tidy
- 포맷터: clang-format
- 디버거: GDB, LLDB
- 프로파일러: gprof, perf, Valgrind

