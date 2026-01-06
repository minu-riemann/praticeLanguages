# Rust 언어 학습 가이드

Rust 프로그래밍 언어를 단계별로 학습하는 커리큘럼과 가이드입니다.

## 🦀 Rust 언어 특성

### 언어 개요
- **타입**: 정적 타입 언어, 컴파일 언어
- **패러다임**: 다중 패러다임 (시스템 프로그래밍, 함수형, 객체지향)
- **특징**: 메모리 안전성 보장, 데이터 레이스 없는 동시성, 소유권 시스템, 제로 코스트 추상화
- **용도**: 시스템 프로그래밍, 웹 서버, 임베디드, 게임 엔진, 블록체인 등

### Rust 특유의 개념
- 소유권 (Ownership): 메모리 안전성의 핵심
- 빌림 (Borrowing): 참조와 생명주기
- 생명주기 (Lifetimes): 참조의 유효성 보장
- 패턴 매칭: match 표현식
- 열거형 (Enums): Option, Result
- 트레이트 (Traits): 인터페이스와 유사
- 매크로: 선언적 매크로와 절차적 매크로
- 불변성 기본: mut 키워드로 가변성

## 📚 학습 커리큘럼

### 초급 (Beginner)

#### 학습 목표
- Rust의 기본 문법과 구조를 이해한다
- 소유권과 빌림의 기본 개념을 이해한다
- 변수, 자료형, 연산자를 사용할 수 있다
- 조건문과 반복문으로 프로그램 흐름을 제어할 수 있다
- 함수와 구조체를 사용할 수 있다

#### 커리큘럼

1. **01_hello_world.rs** - 첫 Rust 프로그램
   - Rust 프로그램 기본 구조
   - fn main() 함수
   - println!() 매크로
   - cargo new로 프로젝트 생성
   - cargo run으로 실행
   - [학습 목표] Rust 프로그램의 기본 구조를 이해하고 실행할 수 있다

2. **02_variables.rs** - 변수와 기본 개념
   - 변수 선언: let 키워드
   - 불변성 기본: 변수는 기본적으로 불변
   - 가변 변수: mut 키워드
   - 변수명 규칙 (snake_case)
   - 섀도잉 (Shadowing)
   - 상수: const 키워드
   - [선수 지식] 01_hello_world.rs
   - [학습 목표] 변수를 선언하고 값을 저장할 수 있다

3. **03_data_types.rs** - 자료형
   - 정수형: i8, i16, i32, i64, i128, isize / u8, u16, u32, u64, u128, usize
   - 실수형: f32, f64
   - 불린: bool
   - 문자: char (4바이트, 유니코드)
   - 튜플: (type1, type2, ...)
   - 배열: [type; length]
   - 타입 어노테이션
   - 타입 변환: as 키워드
   - [선수 지식] 02_variables.rs
   - [학습 목표] 각 자료형의 특성을 이해하고 적절히 사용할 수 있다

4. **04_operators.rs** - 연산자
   - 산술 연산자: +, -, *, /, %
   - 비교 연산자: ==, !=, <, >, <=, >=
   - 논리 연산자: &&, ||, !
   - 비트 연산자: &, |, ^, !, <<, >>
   - 할당 연산자: =, +=, -=, *=, /=
   - [선수 지식] 03_data_types.rs
   - [학습 목표] 다양한 연산자를 사용하여 계산과 비교를 수행할 수 있다

5. **05_conditionals.rs** - 조건문
   - if 표현식
   - if-else
   - else-if를 사용한 다중 조건
   - if를 표현식으로 사용 (반환값)
   - [선수 지식] 04_operators.rs
   - [학습 목표] 조건에 따라 다른 코드를 실행할 수 있다

6. **06_loops.rs** - 반복문
   - loop: 무한 루프, break로 종료
   - while: 조건 기반 루프
   - for: 범위와 컬렉션 순회
   - break와 continue
   - 루프 레이블: 'label
   - [선수 지식] 05_conditionals.rs
   - [학습 목표] 반복 작업을 효율적으로 처리할 수 있다

7. **07_ownership.rs** - 소유권 기초
   - 소유권 개념: 값의 소유자
   - 이동 (Move): 소유권 이전
   - 복사 (Copy): Copy 트레이트
   - 스코프와 소유권
   - [선수 지식] 06_loops.rs
   - [학습 목표] 소유권의 기본 개념을 이해할 수 있다

8. **08_references.rs** - 참조와 빌림
   - 참조: & 연산자
   - 불변 참조 vs 가변 참조: &mut
   - 빌림 (Borrowing) 개념
   - 댕글링 참조 방지
   - [선수 지식] 07_ownership.rs
   - [학습 목표] 참조와 빌림을 사용할 수 있다

9. **09_slices.rs** - 슬라이스
   - 슬라이스 타입: &[T]
   - 문자열 슬라이스: &str
   - 배열 슬라이스
   - 슬라이스 범위: [start..end]
   - [선수 지식] 08_references.rs
   - [학습 목표] 슬라이스를 사용하여 데이터의 일부를 참조할 수 있다

10. **10_structs.rs** - 구조체
    - 구조체 정의: struct 키워드
    - 구조체 인스턴스 생성
    - 필드 접근
    - 필드 초기화 축약
    - 튜플 구조체
    - 단위 구조체
    - [선수 지식] 09_slices.rs
    - [학습 목표] 구조체를 사용하여 관련 데이터를 그룹화할 수 있다

11. **11_enums.rs** - 열거형
    - 열거형 정의: enum 키워드
    - 열거형 값
    - Option 열거형: Some, None
    - Result 열거형: Ok, Err
    - [선수 지식] 10_structs.rs
    - [학습 목표] 열거형을 사용하여 데이터를 모델링할 수 있다

12. **12_match.rs** - 패턴 매칭
    - match 표현식
    - match와 열거형
    - match와 Option
    - match와 Result
    - if let: 간단한 패턴 매칭
    - while let
    - [선수 지식] 11_enums.rs
    - [학습 목표] match를 사용하여 패턴을 매칭할 수 있다

13. **13_functions.rs** - 함수
    - 함수 정의: fn 키워드
    - 함수 매개변수
    - 반환값: -> type, return 또는 표현식
    - 함수는 표현식
    - [선수 지식] 12_match.rs
    - [학습 목표] 함수를 정의하고 활용하여 코드를 모듈화할 수 있다

#### Rust 초급 특성 가이드라인
- **소유권**: Rust의 핵심 개념, 반드시 이해해야 함
- **불변성**: 기본적으로 불변, mut로 가변성 명시
- **타입 안전성**: 강력한 타입 시스템 활용
- **컴파일러**: 컴파일러 오류 메시지를 읽고 이해하는 연습
- **패턴 매칭**: match 표현식 적극 활용

### 중급 (Intermediate)

#### 학습 목표
- 소유권과 생명주기를 완전히 이해할 수 있다
- 구조체와 열거형에 메서드를 구현할 수 있다
- 트레이트를 이해하고 활용할 수 있다
- 에러 처리를 구현할 수 있다
- 제네릭을 사용할 수 있다

#### 커리큘럼

1. **01_methods.rs** - 메서드
   - impl 블록: 메서드 구현
   - &self, &mut self, self
   - 연관 함수: Self::new()
   - [선수 지식] 초급 과정 완료
   - [학습 목표] 메서드를 정의하여 구조체와 열거형에 기능을 추가할 수 있다

2. **02_lifetimes.rs** - 생명주기
   - 생명주기 개념: 'a
   - 생명주기 어노테이션
   - 함수에서 생명주기
   - 구조체에서 생명주기
   - 생명주기 생략 규칙
   - [선수 지식] 01_methods.rs
   - [학습 목표] 생명주기를 이해하고 명시할 수 있다

3. **03_generics.rs** - 제네릭
   - 제네릭 함수: <T>
   - 제네릭 구조체
   - 제네릭 열거형
   - 제네릭 메서드
   - 성능: 단형성화 (Monomorphization)
   - [선수 지식] 02_lifetimes.rs
   - [학습 목표] 제네릭을 사용하여 타입 안전한 코드를 작성할 수 있다

4. **04_traits.rs** - 트레이트
   - 트레이트 정의: trait 키워드
   - 트레이트 구현: impl ... for ...
   - 기본 구현
   - 트레이트 매개변수: impl Trait
   - 트레이트 바운드: <T: Trait>
   - 여러 트레이트 바운드: + 연산자
   - [선수 지식] 03_generics.rs
   - [학습 목표] 트레이트를 사용하여 다형성을 구현할 수 있다

5. **05_error_handling.rs** - 에러 처리
   - Result<T, E> 열거형
   - match로 에러 처리
   - ? 연산자: 에러 전파
   - panic! 매크로
   - unwrap()과 expect()
   - 커스텀 에러 타입
   - [선수 지식] 04_traits.rs
   - [학습 목표] 에러를 적절히 처리할 수 있다

6. **06_collections.rs** - 컬렉션
   - Vec<T>: 벡터
   - String: 문자열
   - HashMap<K, V>: 해시 맵
   - 컬렉션 메서드
   - [선수 지식] 05_error_handling.rs
   - [학습 목표] 적절한 컬렉션을 선택하고 사용할 수 있다

7. **07_iterators.rs** - 반복자
   - Iterator 트레이트
   - 반복자 메서드: next(), map(), filter(), collect()
   - 반복자 어댑터
   - 소비 어댑터
   - 커스텀 반복자
   - [선수 지식] 06_collections.rs
   - [학습 목표] 반복자를 활용하여 함수형 스타일로 데이터를 처리할 수 있다

8. **08_modules.rs** - 모듈 시스템
   - mod 키워드: 모듈 정의
   - 모듈 트리
   - pub 키워드: 공개
   - use 키워드: 경로 가져오기
   - 모듈 파일 분리
   - [선수 지식] 07_iterators.rs
   - [학습 목표] 모듈을 사용하여 코드를 구조화할 수 있다

9. **09_packages.rs** - 패키지와 크레이트
   - Cargo.toml: 패키지 매니페스트
   - 크레이트: 라이브러리와 바이너리
   - 의존성 관리
   - 크레이트 게시
   - [선수 지식] 08_modules.rs
   - [학습 목표] 패키지를 만들고 의존성을 관리할 수 있다

10. **10_testing.rs** - 테스트
    - 테스트 함수: #[test]
    - assert! 매크로
    - assert_eq!, assert_ne!
    - 테스트 실행: cargo test
    - 단위 테스트와 통합 테스트
    - [선수 지식] 09_packages.rs
    - [학습 목표] 테스트를 작성하고 실행할 수 있다

#### Rust 중급 특성 가이드라인
- **생명주기**: 컴파일러가 추론하지 못할 때 명시
- **트레이트**: 인터페이스와 유사하지만 더 강력함
- **에러 처리**: Result 사용, panic은 복구 불가능한 에러에만
- **반복자**: for 루프보다 반복자 사용 권장
- **모듈**: 명확한 모듈 구조 설계

### 고급 (Advanced)

#### 학습 목표
- 고급 소유권 패턴을 이해할 수 있다
- 동시성 프로그래밍을 구현할 수 있다
- 고급 트레이트 기능을 활용할 수 있다
- 매크로를 작성할 수 있다
- 성능 최적화 기법을 적용할 수 있다

#### 커리큘럼

1. **01_advanced_ownership.rs** - 고급 소유권
   - Rc<T>: 참조 카운팅
   - RefCell<T>: 내부 가변성
   - Rc<RefCell<T>> 조합
   - 순환 참조와 메모리 누수
   - Weak<T>: 약한 참조
   - [선수 지식] 중급 과정 완료
   - [학습 목표] 고급 소유권 패턴을 이해하고 활용할 수 있다

2. **02_concurrency.rs** - 동시성
   - 스레드 생성: thread::spawn()
   - 메시지 전달: mpsc 채널
   - 공유 상태: Mutex<T>
   - Arc<T>: 원자적 참조 카운팅
   - Send와 Sync 트레이트
   - [선수 지식] 01_advanced_ownership.rs
   - [학습 목표] 동시성 프로그램을 안전하게 작성할 수 있다

3. **03_advanced_traits.rs** - 고급 트레이트
   - 연관 타입: type
   - 기본 제네릭 매개변수
   - 트레이트 객체: dyn Trait
   - 고급 트레이트 바운드: where 절
   - [선수 지식] 02_concurrency.rs
   - [학습 목표] 고급 트레이트 기능을 활용할 수 있다

4. **04_macros.rs** - 매크로
   - 매크로 개념: 코드 생성 도구, 컴파일 타임 확장
   - 선언적 매크로: macro_rules! 매크로 정의
   - 매크로 패턴: 매칭 규칙, $(...)* 반복
   - 매크로 사용: println!(), vec![], format!() 등
   - 매크로 vs 함수: 가변 인자, 코드 생성
   - 절차적 매크로 기초: proc_macro 크레이트
   - derive 매크로: #[derive(Debug, Clone)] 자동 구현
   - 속성 매크로: #[attribute] 형태
   - 함수형 매크로: macro_name!() 형태
   - 매크로 디버깅: cargo expand로 확장된 코드 확인
   - [선수 지식] 03_advanced_traits.rs
   - [학습 목표] 매크로를 이해하고 선언적 매크로를 작성할 수 있다

5. **05_unsafe.rs** - Unsafe Rust
   - unsafe 키워드: 안전성 보장 해제, 신중하게 사용
   - unsafe 블록: unsafe { ... } 안에서만 허용되는 작업
   - 원시 포인터: *const T (불변), *mut T (가변)
   - 포인터 역참조: *ptr (unsafe 블록 내에서만)
   - unsafe 함수 호출: FFI 함수, 시스템 콜
   - unsafe 트레이트 구현: 안전하지 않은 트레이트 구현
   - 외부 함수 인터페이스 (FFI): extern "C" 블록
   - C 함수 호출: libc 크레이트 사용
   - 안전한 래퍼: unsafe 코드를 안전한 API로 감싸기
   - [선수 지식] 04_macros.rs
   - [학습 목표] unsafe Rust를 이해하고 안전한 래퍼를 제공할 수 있다

6. **06_async.rs** - 비동기 프로그래밍
   - async/await 문법: async fn, .await 키워드
   - Future 트레이트: 비동기 작업을 나타내는 트레이트
   - 비동기 함수: async fn 정의, Future 반환
   - tokio 런타임: 비동기 런타임, #[tokio::main]
   - 비동기 태스크: tokio::spawn()으로 태스크 생성
   - 비동기 I/O: tokio::fs, tokio::net 모듈
   - 비동기 채널: tokio::sync::mpsc
   - 동시 실행: tokio::join!, tokio::try_join!
   - select! 매크로: 여러 Future 중 먼저 완료된 것 선택
   - 스트림: Stream 트레이트, 비동기 반복
   - [선수 지식] 05_unsafe.rs
   - [학습 목표] tokio를 사용하여 비동기 프로그램을 작성할 수 있다

7. **07_performance.rs** - 성능 최적화
   - 프로파일링: perf 도구, Linux 성능 분석
   - flamegraph: 시각적 프로파일링 결과
   - 벤치마크: criterion 크레이트, #[bench] 속성
   - cargo bench: 벤치마크 실행
   - 인라인 힌트: #[inline], #[inline(always)], #[inline(never)]
   - Copy vs Clone: Copy는 비트 복사, Clone은 명시적 복사
   - Copy 트레이트: 작은 타입에만 구현
   - 메모리 레이아웃 최적화: 구조체 필드 순서, 패딩 최소화
   - #[repr(C)]: C 호환 레이아웃
   - 불필요한 할당 방지: 슬라이스 재사용, 인라인화
   - [선수 지식] 06_async.rs
   - [학습 목표] 프로파일링 도구를 사용하여 성능 병목을 찾고 최적화할 수 있다

8. **08_design_patterns.rs** - 디자인 패턴
   - 빌더 패턴: 복잡한 객체 생성, 메서드 체이닝
   - 옵저버 패턴: 이벤트 기반 통신, 트레이트 객체 활용
   - 상태 패턴: 상태 머신 구현, enum과 match 활용
   - Rust 특화 패턴: Newtype 패턴 (타입 래핑)
   - Newtype으로 타입 안전성 향상, 단위 검증
   - RAII 패턴: Drop 트레이트로 리소스 관리
   - 전략 패턴: 클로저와 함수 포인터 활용
   - [선수 지식] 07_performance.rs
   - [학습 목표] 디자인 패턴을 Rust스럽게 구현하고 소유권 시스템을 활용할 수 있다

9. **09_ffi.rs** - 외부 함수 인터페이스
   - C와의 상호 운용: extern "C" 블록
   - C 함수 선언: extern "C" { fn function_name() -> return_type; }
   - C 타입 매핑: c_int, c_char 등 libc 타입
   - bindgen 사용: C 헤더 파일에서 Rust 바인딩 자동 생성
   - bindgen 크레이트: build.rs에서 사용
   - 안전한 래퍼: unsafe FFI 함수를 안전한 Rust API로 감싸기
   - 메모리 관리: C 문자열 처리, CString 사용
   - 콜백 함수: C에서 Rust 함수 호출
   - [선수 지식] 08_design_patterns.rs
   - [학습 목표] C 라이브러리와 상호 운용하고 안전한 래퍼를 제공할 수 있다

10. **10_best_practices.rs** - 베스트 프랙티스
    - Rust 코드 스타일: rustfmt 자동 포맷팅, cargo fmt
    - 네이밍 규칙: snake_case (변수, 함수), PascalCase (타입)
    - 에러 처리 패턴: Result<T, E> 반환, ? 연산자 활용
    - 커스텀 에러 타입: thiserror, anyhow 크레이트
    - 에러 전파: 에러 래핑, 컨텍스트 추가
    - 소유권 패턴: 참조 vs 소유권, Cow (Clone on Write)
    - 문서화: /// 주석 (공개 API), //! 주석 (모듈 문서)
    - 문서 테스트: 코드 예제가 자동으로 테스트됨
    - 테스트: #[cfg(test)] 모듈, 단위 테스트와 통합 테스트
    - 린팅: clippy로 코드 품질 향상, cargo clippy
    - [선수 지식] 09_ffi.rs
    - [학습 목표] Rust의 철학에 맞는 안전하고 효율적인 코드를 작성할 수 있다

#### Rust 고급 특성 가이드라인
- **소유권**: Rc, RefCell 등 적절히 사용, 순환 참조 주의
- **동시성**: 메시지 전달 선호, 공유 메모리 최소화
- **성능**: 제로 코스트 추상화 활용, 프로파일링 후 최적화
- **안전성**: unsafe 최소화, 안전한 추상화 제공
- **Rust 철학**: 안전성, 성능, 생산성의 균형

## 🎯 학습 방법

1. **순차적 학습**: 각 레벨의 번호 순서대로 학습
2. **소유권 이해**: Rust의 핵심, 반드시 완전히 이해해야 함
3. **컴파일러 활용**: 컴파일러 오류 메시지를 읽고 이해하는 연습
4. **실습 중심**: 각 주제마다 직접 코드 작성 및 컴파일
5. **프로젝트 적용**: 학습한 내용을 실제 프로젝트에 적용

## 📖 참고 자료

- [Rust 공식 문서](https://www.rust-lang.org/learn)
- [The Rust Book](https://doc.rust-lang.org/book/)
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/)
- [Rustlings](https://github.com/rust-lang/rustlings)

## 🔧 개발 환경 설정

### 필수 도구
- Rust 설치: rustup
- Cargo: 패키지 관리자 및 빌드 도구
- 텍스트 에디터: VS Code + rust-analyzer

### 프로젝트 생성
```bash
# 새 프로젝트 생성
cargo new my_project

# 프로젝트 실행
cargo run

# 프로젝트 빌드
cargo build

# 릴리스 빌드
cargo build --release

# 테스트 실행
cargo test
```

### 권장 도구
- 린터: clippy (cargo clippy)
- 포맷터: rustfmt (cargo fmt)
- 디버거: lldb, gdb
- 프로파일러: perf, flamegraph

