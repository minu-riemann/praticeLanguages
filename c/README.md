# C 언어 학습 가이드

C 프로그래밍 언어를 단계별로 학습하는 커리큘럼과 가이드입니다.

## 🔧 C 언어 특성

### 언어 개요
- **타입**: 정적 타입 언어, 컴파일 언어
- **패러다임**: 절차적 프로그래밍
- **특징**: 저수준 접근 가능, 포인터, 메모리 직접 관리, 빠른 실행 속도
- **용도**: 시스템 프로그래밍, 임베디드, 운영체제, 게임 엔진 등

### C 언어 특유의 개념
- 포인터와 메모리 주소
- 메모리 직접 관리 (malloc, free)
- 배열과 포인터의 관계
- 구조체와 공용체
- 전처리기 (#include, #define, 매크로)
- 함수 포인터

## 📚 학습 커리큘럼

### 초급 (Beginner)

#### 학습 목표
- C 언어의 기본 문법과 구조를 이해한다
- 변수, 자료형, 연산자를 사용하여 계산을 수행할 수 있다
- 조건문과 반복문으로 프로그램 흐름을 제어할 수 있다
- 배열과 문자열을 다룰 수 있다
- 함수를 정의하고 호출할 수 있다

#### 커리큘럼

1. **01_hello_world.c** - 첫 C 프로그램
   - C 프로그램 기본 구조 (main 함수)
   - #include 전처리기 지시어
   - printf() 함수 사용
   - 컴파일 및 실행 과정
   - [학습 목표] C 프로그램의 기본 구조를 이해하고 실행할 수 있다

2. **02_variables.c** - 변수와 기본 개념
   - 변수 선언 및 초기화
   - 변수명 규칙 (식별자 규칙)
   - 변수의 메모리 개념
   - const 키워드
   - [선수 지식] 01_hello_world.c
   - [학습 목표] 변수를 선언하고 값을 저장할 수 있다

3. **03_data_types.c** - 자료형
   - 기본 자료형: int, char, float, double
   - 정수형 변형: short, long, unsigned
   - 문자형: char
   - 실수형: float, double, long double
   - sizeof 연산자
   - 타입 변환 (형 변환)
   - [선수 지식] 02_variables.c
   - [학습 목표] 각 자료형의 특성을 이해하고 적절히 사용할 수 있다

4. **04_operators.c** - 연산자
   - 산술 연산자: +, -, *, /, %
   - 증감 연산자: ++, --
   - 비교 연산자: ==, !=, <, >, <=, >=
   - 논리 연산자: &&, ||, !
   - 비트 연산자: &, |, ^, ~, <<, >>
   - 할당 연산자: =, +=, -=, *=, /=
   - 삼항 연산자: ? :
   - 연산자 우선순위
   - [선수 지식] 03_data_types.c
   - [학습 목표] 다양한 연산자를 사용하여 계산과 비교를 수행할 수 있다

5. **05_conditionals.c** - 조건문
   - if 문 기본 구조
   - if-else 문
   - else-if를 사용한 다중 조건
   - 중첩 조건문
   - switch-case 문
   - break와 default 사용
   - [선수 지식] 04_operators.c
   - [학습 목표] 조건에 따라 다른 코드를 실행할 수 있다

6. **06_loops.c** - 반복문
   - for 루프: 초기화, 조건, 증감
   - while 루프: 조건 기반 반복
   - do-while 루프: 최소 한 번 실행
   - break: 루프 즉시 종료
   - continue: 현재 반복 건너뛰기
   - 중첩 루프
   - [선수 지식] 05_conditionals.c
   - [학습 목표] 반복 작업을 효율적으로 처리할 수 있다

7. **07_arrays.c** - 배열
   - 배열 선언 및 초기화
   - 배열 요소 접근: 인덱싱
   - 다차원 배열
   - 배열의 메모리 배치
   - 배열 크기 계산
   - [선수 지식] 06_loops.c
   - [학습 목표] 배열을 사용하여 여러 데이터를 저장하고 처리할 수 있다

8. **08_strings.c** - 문자열
   - 문자열: char 배열로 표현
   - 문자열 초기화 방법
   - 문자열 함수: strlen(), strcpy(), strcat(), strcmp()
   - 문자열 입력: scanf(), gets(), fgets()
   - 널 종료 문자 (\0)
   - [선수 지식] 07_arrays.c
   - [학습 목표] 문자열을 다루고 조작할 수 있다

9. **09_functions.c** - 함수
   - 함수 정의 및 선언
   - 함수 호출
   - 매개변수 전달: 값 전달 (call by value)
   - 반환값: return 문
   - 함수 프로토타입
   - 재귀 함수 기초
   - [선수 지식] 08_strings.c
   - [학습 목표] 함수를 정의하고 활용하여 코드를 모듈화할 수 있다

10. **10_input_output.c** - 입출력
    - printf() 고급 사용: 포맷 지정자
    - scanf() 함수: 입력 받기
    - getchar(), putchar()
    - 파일 입출력 기초: FILE 포인터
    - [선수 지식] 09_functions.c
    - [학습 목표] 다양한 방법으로 입출력을 처리할 수 있다

#### C 초급 특성 가이드라인
- **메모리 개념**: 변수는 메모리 주소에 저장됨을 이해
- **명명 규칙**: snake_case 또는 camelCase 사용 (일관성 유지)
- **포맷 지정자**: printf/scanf에서 올바른 포맷 지정자 사용 (%d, %f, %c, %s)
- **컴파일 오류**: 컴파일 오류 메시지를 읽고 이해하는 연습
- **디버깅**: printf를 사용한 디버깅 기법

### 중급 (Intermediate)

#### 학습 목표
- 포인터를 이해하고 활용할 수 있다
- 동적 메모리 할당을 사용할 수 있다
- 구조체와 공용체를 사용할 수 있다
- 파일 입출력을 수행할 수 있다
- 전처리기와 매크로를 활용할 수 있다

#### 커리큘럼

1. **01_pointers.c** - 포인터
   - 포인터 개념: 메모리 주소
   - 포인터 선언 및 초기화
   - 역참조 연산자: *
   - 주소 연산자: &
   - 포인터와 배열의 관계
   - 포인터 산술 연산
   - [선수 지식] 초급 과정 완료
   - [학습 목표] 포인터를 사용하여 메모리를 직접 다룰 수 있다

2. **02_pointers_advanced.c** - 포인터 심화
   - 포인터의 포인터 (이중 포인터)
   - 함수 매개변수로 포인터 전달 (call by reference)
   - 포인터와 함수
   - 배열 포인터와 포인터 배열
   - const 포인터
   - void 포인터
   - [선수 지식] 01_pointers.c
   - [학습 목표] 고급 포인터 기법을 활용할 수 있다

3. **03_memory_management.c** - 동적 메모리 관리
   - malloc(): 메모리 할당
   - calloc(): 초기화된 메모리 할당
   - realloc(): 메모리 재할당
   - free(): 메모리 해제
   - 메모리 누수 방지
   - 동적 배열 생성
   - [선수 지식] 02_pointers_advanced.c
   - [학습 목표] 동적 메모리를 할당하고 관리할 수 있다

4. **04_strings_advanced.c** - 문자열 고급
   - 포인터를 사용한 문자열 처리
   - 문자열 함수 구현
   - 동적 문자열 할당
   - 문자열 배열 (char**)
   - [선수 지식] 03_memory_management.c
   - [학습 목표] 포인터를 활용하여 문자열을 효율적으로 처리할 수 있다

5. **05_structures.c** - 구조체
   - 구조체 정의: struct 키워드
   - 구조체 변수 선언 및 초기화
   - 구조체 멤버 접근: . 연산자
   - 구조체 포인터: -> 연산자
   - 구조체 배열
   - 중첩 구조체
   - [선수 지식] 04_strings_advanced.c
   - [학습 목표] 구조체를 사용하여 관련 데이터를 그룹화할 수 있다

6. **06_unions.c** - 공용체와 열거형
   - 공용체 (union): 메모리 공유
   - 열거형 (enum): 상수 정의
   - typedef: 타입 별칭
   - 구조체 vs 공용체
   - [선수 지식] 05_structures.c
   - [학습 목표] 공용체와 열거형을 적절히 활용할 수 있다

7. **07_file_io.c** - 파일 입출력
   - 파일 열기/닫기: fopen(), fclose()
   - 파일 읽기: fread(), fscanf(), fgets()
   - 파일 쓰기: fwrite(), fprintf(), fputs()
   - 파일 모드: r, w, a, r+, w+, a+
   - 파일 위치 제어: fseek(), ftell(), rewind()
   - 바이너리 파일 처리
   - [선수 지식] 06_unions.c
   - [학습 목표] 파일을 읽고 쓸 수 있다

8. **08_preprocessor.c** - 전처리기
   - #include: 헤더 파일 포함
   - #define: 매크로 정의
   - 매크로 함수
   - 조건부 컴파일: #if, #ifdef, #ifndef, #endif
   - #pragma 지시어
   - 헤더 가드 (header guard)
   - [선수 지식] 07_file_io.c
   - [학습 목표] 전처리기를 활용하여 코드를 효율적으로 작성할 수 있다

9. **09_function_pointers.c** - 함수 포인터
   - 함수 포인터 선언
   - 함수 포인터 사용
   - 함수 포인터 배열
   - 콜백 함수
   - qsort()와 함수 포인터
   - [선수 지식] 08_preprocessor.c
   - [학습 목표] 함수 포인터를 사용하여 유연한 코드를 작성할 수 있다

10. **10_standard_library.c** - 표준 라이브러리
    - stdlib.h: malloc, free, rand, srand 등
    - string.h: 문자열 함수들
    - math.h: 수학 함수들
    - time.h: 시간 관련 함수들
    - ctype.h: 문자 분류 함수들
    - [선수 지식] 09_function_pointers.c
    - [학습 목표] 표준 라이브러리를 활용하여 다양한 작업을 수행할 수 있다

#### C 중급 특성 가이드라인
- **포인터 이해**: 메모리 주소와 값의 차이를 명확히 이해
- **메모리 관리**: 할당한 메모리는 반드시 해제 (메모리 누수 방지)
- **안전성**: 배열 범위 체크, NULL 포인터 체크
- **디버깅**: gdb 사용법 학습 권장
- **코드 구조**: 헤더 파일과 소스 파일 분리

### 고급 (Advanced)

#### 학습 목표
- 고급 포인터 기법을 마스터할 수 있다
- 메모리 안전한 코드를 작성할 수 있다
- 알고리즘과 자료구조를 구현할 수 있다
- 시스템 프로그래밍 기초를 이해할 수 있다
- 성능 최적화 기법을 적용할 수 있다

#### 커리큘럼

1. **01_advanced_pointers.c** - 고급 포인터
   - 함수 포인터 배열
   - 복잡한 포인터 선언 해석
   - 포인터와 const 조합
   - 포인터 캐스팅
   - [선수 지식] 중급 과정 완료
   - [학습 목표] 복잡한 포인터 구조를 이해하고 사용할 수 있다

2. **02_data_structures.c** - 자료구조 구현
   - 연결 리스트 (Linked List): 단일 연결 리스트, 이중 연결 리스트 구현
   - 노드 구조체 설계: 데이터와 포인터 필드
   - 리스트 연산: 삽입, 삭제, 검색, 순회
   - 스택 (Stack): 배열 기반 스택, 연결 리스트 기반 스택
   - 스택 연산: push, pop, peek, isEmpty
   - 큐 (Queue): 배열 기반 큐, 원형 큐, 연결 리스트 기반 큐
   - 큐 연산: enqueue, dequeue, front, isEmpty
   - 이진 트리 (Binary Tree) 기초: 노드 구조, 트리 순회 (전위, 중위, 후위)
   - [선수 지식] 01_advanced_pointers.c
   - [학습 목표] 기본 자료구조를 직접 구현하고 활용할 수 있다

3. **03_algorithms.c** - 알고리즘 구현
   - 정렬 알고리즘: 버블 정렬 (Bubble Sort), 선택 정렬 (Selection Sort)
   - 삽입 정렬 (Insertion Sort), 퀵 정렬 (Quick Sort), 병합 정렬 (Merge Sort)
   - 각 정렬 알고리즘의 시간 복잡도 분석
   - 검색 알고리즘: 선형 검색 (Linear Search), 이진 검색 (Binary Search)
   - 재귀 알고리즘: 재귀 함수 작성, 재귀 호출 스택 이해
   - 재귀 vs 반복: 성능 비교 및 선택 기준
   - [선수 지식] 02_data_structures.c
   - [학습 목표] 기본 알고리즘을 구현하고 시간 복잡도를 분석할 수 있다

4. **04_memory_optimization.c** - 메모리 최적화
   - 메모리 풀 (Memory Pool): 고정 크기 메모리 풀 구현
   - 메모리 풀의 장점: 할당/해제 오버헤드 감소
   - 메모리 정렬 (Alignment): 구조체 패딩, 메모리 정렬 규칙
   - 캐시 친화적 코드 작성: 지역성 원리, 데이터 접근 패턴 최적화
   - 메모리 프로파일링: Valgrind massif 사용
   - 메모리 누수 감지 및 해결
   - [선수 지식] 03_algorithms.c
   - [학습 목표] 메모리 효율적이고 캐시 친화적인 코드를 작성할 수 있다

5. **05_error_handling.c** - 에러 처리
   - errno 변수: 시스템 에러 코드 저장
   - perror() 함수: 에러 메시지 출력
   - strerror() 함수: 에러 코드를 문자열로 변환
   - 반환값 기반 에러 처리 패턴: 성공/실패 반환값 설계
   - 에러 코드 정의: 커스텀 에러 코드 enum
   - 안전한 함수 작성: NULL 포인터 체크, 범위 검사
   - 에러 전파: 함수 체인에서 에러 전달
   - [선수 지식] 04_memory_optimization.c
   - [학습 목표] 견고하고 안전한 에러 처리를 구현할 수 있다

6. **06_multithreading.c** - 멀티스레딩 (pthread)
   - pthread 라이브러리: pthread.h 헤더, 컴파일 옵션 (-pthread)
   - 스레드 생성: pthread_create() 함수
   - 스레드 종료 대기: pthread_join() 함수
   - 스레드 분리: pthread_detach() 함수
   - 뮤텍스 (Mutex): pthread_mutex_t, lock/unlock
   - 데드락 방지: 뮤텍스 순서 일관성 유지
   - 조건 변수 (Condition Variable): pthread_cond_t, wait/signal
   - 생산자-소비자 패턴 구현
   - 동기화 문제: 경쟁 조건 (Race Condition) 이해
   - [선수 지식] 05_error_handling.c
   - [학습 목표] 스레드 안전한 멀티스레드 프로그램을 작성할 수 있다

7. **07_system_programming.c** - 시스템 프로그래밍 기초
   - 시스템 콜 이해: 사용자 공간과 커널 공간
   - 파일 디스크립터: 표준 입출력 (0, 1, 2)
   - 파일 디스크립터 테이블 이해
   - 프로세스 관리 기초: fork()로 프로세스 생성
   - 프로세스 ID: getpid(), getppid()
   - exec 계열 함수: 프로세스 이미지 교체
   - wait()와 waitpid(): 자식 프로세스 종료 대기
   - 시그널 처리 기초: signal() 함수, 시그널 핸들러 등록
   - 주요 시그널: SIGINT, SIGTERM, SIGKILL
   - [선수 지식] 06_multithreading.c
   - [학습 목표] 시스템 레벨 프로그래밍을 이해하고 프로세스를 관리할 수 있다

8. **08_network_programming.c** - 네트워크 프로그래밍 기초
   - 소켓 프로그래밍 기초: socket() 함수
   - 소켓 주소 구조체: sockaddr, sockaddr_in
   - 바이트 순서 변환: htons(), ntohs(), htonl(), ntohl()
   - TCP 소켓: 연결 지향 통신, bind(), listen(), accept(), connect()
   - UDP 소켓: 비연결 통신, sendto(), recvfrom()
   - 클라이언트-서버 통신: 에코 서버 구현
   - 네트워크 바이트 순서 이해
   - 포트 번호와 IP 주소 처리
   - [선수 지식] 07_system_programming.c
   - [학습 목표] TCP/UDP 소켓을 사용하여 네트워크 통신 프로그램을 작성할 수 있다

9. **09_code_organization.c** - 코드 구조화
   - 헤더 파일 설계: 함수 선언, 구조체 정의, 매크로 정의
   - 헤더 가드 (Header Guard): #ifndef, #define, #endif
   - 전방 선언 (Forward Declaration): 불완전 타입 사용
   - 모듈화 기법: 기능별 파일 분리, 응집도 높은 모듈 설계
   - 정적 라이브러리 생성: ar 명령어, .a 파일 생성
   - 라이브러리 링크: -L 옵션, -l 옵션
   - Makefile 작성: 타겟, 의존성, 명령어 규칙
   - 변수와 매크로 사용: CC, CFLAGS, LDFLAGS
   - 자동 변수: $@, $<, $^
   - [선수 지식] 08_network_programming.c
   - [학습 목표] 대규모 프로젝트를 체계적으로 구조화하고 빌드할 수 있다

10. **10_performance.c** - 성능 최적화
    - 프로파일링: gprof 사용법, 프로파일 데이터 분석
    - 컴파일러 최적화 옵션: -O0 (최적화 없음), -O1, -O2, -O3, -Os
    - 최적화 레벨별 차이점 이해
    - 인라인 함수: inline 키워드, 함수 호출 오버헤드 제거
    - 루프 최적화: 루프 언롤링, 루프 융합
    - 불필요한 메모리 접근 최소화
    - 분기 예측 최적화: if 문 최적화
    - 캐시 미스 최소화 전략
    - [선수 지식] 09_code_organization.c
    - [학습 목표] 프로파일링 도구를 사용하여 성능 병목을 찾고 최적화할 수 있다

#### C 고급 특성 가이드라인
- **메모리 안전성**: 버퍼 오버플로우 방지, NULL 체크
- **성능**: 알고리즘 복잡도 고려, 캐시 효율성
- **코드 품질**: 가독성과 유지보수성 고려
- **표준 준수**: C 표준 (C11, C17) 준수
- **도구 활용**: gdb, valgrind, gprof 등 디버깅/프로파일링 도구 사용

## 🎯 학습 방법

1. **순차적 학습**: 각 레벨의 번호 순서대로 학습
2. **실습 중심**: 각 주제마다 직접 코드 작성 및 컴파일
3. **메모리 이해**: 포인터와 메모리 개념을 시각화하며 학습
4. **디버깅 연습**: 오류를 만나고 해결하는 과정에서 학습
5. **프로젝트 적용**: 학습한 내용을 실제 프로젝트에 적용

## 📖 참고 자료

- [C 표준 문서](https://www.open-std.org/jtc1/sc22/wg14/)
- [GNU C 매뉴얼](https://www.gnu.org/software/gnu-c-manual/)
- [C 프로그래밍 튜토리얼](https://www.tutorialspoint.com/cprogramming/index.htm)

## 🔧 개발 환경 설정

### 필수 도구
- C 컴파일러: GCC, Clang, MSVC
- 텍스트 에디터 또는 IDE: VS Code, Code::Blocks, Dev-C++
- 디버거: GDB (GNU Debugger)

### 컴파일 명령어
```bash
# GCC 사용 예시
gcc -o program program.c

# 디버깅 정보 포함
gcc -g -o program program.c

# 최적화 옵션
gcc -O2 -o program program.c

# 경고 메시지 표시
gcc -Wall -o program program.c
```

### 권장 도구
- 린터: cppcheck, splint
- 메모리 체커: Valgrind
- 프로파일러: gprof, perf

