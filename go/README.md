# Go 언어 학습 가이드

Go 프로그래밍 언어를 단계별로 학습하는 커리큘럼과 가이드입니다.

## 🐹 Go 언어 특성

### 언어 개요
- **타입**: 정적 타입 언어, 컴파일 언어
- **패러다임**: 절차적, 객체지향 (제한적), 함수형 (제한적)
- **특징**: 간결한 문법, 빠른 컴파일, 가비지 컬렉션, 동시성 지원 (고루틴), 간단한 타입 시스템
- **용도**: 백엔드 서버, 마이크로서비스, 클라우드 네이티브, DevOps 도구, 분산 시스템 등

### Go 특유의 개념
- 고루틴 (Goroutines): 경량 스레드
- 채널 (Channels): 고루틴 간 통신
- 인터페이스: 암시적 구현
- 슬라이스 (Slices): 동적 배열
- 맵 (Maps): 해시 테이블
- defer 문: 지연 실행
- 패키지 시스템: 간단하고 효율적
- 포인터: 메모리 주소 직접 접근

## 📚 학습 커리큘럼

### 초급 (Beginner)

#### 학습 목표
- Go의 기본 문법과 구조를 이해한다
- 변수, 자료형, 연산자를 사용하여 계산을 수행할 수 있다
- 조건문과 반복문으로 프로그램 흐름을 제어할 수 있다
- 함수를 정의하고 호출할 수 있다
- 슬라이스와 맵을 다룰 수 있다

#### 커리큘럼

1. **01_hello_world.go** - 첫 Go 프로그램
   - Go 프로그램 기본 구조
   - package 선언
   - import 문
   - main 함수: 프로그램 진입점
   - fmt.Println()
   - go run과 go build
   - [학습 목표] Go 프로그램의 기본 구조를 이해하고 실행할 수 있다

2. **02_variables.go** - 변수와 기본 개념
   - 변수 선언: var 키워드
   - 짧은 변수 선언: :=
   - 변수명 규칙 (camelCase)
   - 상수: const 키워드
   - iota: 열거형 상수
   - [선수 지식] 01_hello_world.go
   - [학습 목표] 변수를 선언하고 값을 저장할 수 있다

3. **03_data_types.go** - 자료형
   - 기본 자료형: int, int8, int16, int32, int64
   - 부호 없는 정수: uint, uint8, uint16, uint32, uint64
   - 실수형: float32, float64
   - 복소수: complex64, complex128
   - 불린: bool
   - 문자열: string (불변)
   - 바이트: byte (uint8의 별칭)
   - 룬: rune (int32의 별칭, 유니코드 코드 포인트)
   - 타입 변환: 명시적 변환만 가능
   - [선수 지식] 02_variables.go
   - [학습 목표] 각 자료형의 특성을 이해하고 적절히 사용할 수 있다

4. **04_operators.go** - 연산자
   - 산술 연산자: +, -, *, /, %
   - 증감 연산자: ++, -- (후위만)
   - 비교 연산자: ==, !=, <, >, <=, >=
   - 논리 연산자: &&, ||, !
   - 비트 연산자: &, |, ^, &^, <<, >>
   - 할당 연산자: =, +=, -=, *=, /=
   - 연산자 우선순위
   - [선수 지식] 03_data_types.go
   - [학습 목표] 다양한 연산자를 사용하여 계산과 비교를 수행할 수 있다

5. **05_conditionals.go** - 조건문
   - if 문 기본 구조
   - if-else 문
   - else-if를 사용한 다중 조건
   - if 문에서 변수 선언
   - switch 문: case, default
   - switch 표현식 없이 사용
   - 타입 switch
   - [선수 지식] 04_operators.go
   - [학습 목표] 조건에 따라 다른 코드를 실행할 수 있다

6. **06_loops.go** - 반복문
   - for 루프: 전통적 for (초기화, 조건, 후처리)
   - 조건만 있는 for (while처럼)
   - 무한 루프: for {}
   - range를 사용한 for: 배열, 슬라이스, 맵 순회
   - break와 continue
   - 레이블 break/continue
   - [선수 지식] 05_conditionals.go
   - [학습 목표] 반복 작업을 효율적으로 처리할 수 있다

7. **07_arrays_slices.go** - 배열과 슬라이스
   - 배열: 고정 길이, [n]type
   - 배열 초기화
   - 슬라이스: 동적 배열, []type
   - 슬라이스 생성: make(), 슬라이스 리터럴
   - 슬라이스 조작: append(), copy()
   - 슬라이스 슬라이싱: [start:end]
   - 슬라이스 용량과 길이: len(), cap()
   - [선수 지식] 06_loops.go
   - [학습 목표] 배열과 슬라이스를 사용하여 여러 데이터를 저장하고 처리할 수 있다

8. **08_maps.go** - 맵
   - 맵 생성: make(), 맵 리터럴
   - 맵 요소 추가, 수정, 삭제
   - 맵 요소 접근
   - 맵 존재 확인: 두 값 할당 (value, ok)
   - 맵 순회: range
   - [선수 지식] 07_arrays_slices.go
   - [학습 목표] 맵을 사용하여 키-값 데이터를 관리할 수 있다

9. **09_strings.go** - 문자열
   - 문자열 리터럴: "", ``
   - 문자열 연결: +
   - 문자열은 바이트 슬라이스
   - strings 패키지: Contains, HasPrefix, HasSuffix, Index, Replace, Split, Join
   - strconv 패키지: 문자열 변환
   - [선수 지식] 08_maps.go
   - [학습 목표] 문자열을 다루고 조작할 수 있다

10. **10_functions.go** - 함수
    - 함수 정의: func 키워드
    - 함수 호출
    - 매개변수와 반환값
    - 다중 반환값
    - 명명된 반환값
    - 가변 인자: ...type
    - 함수는 일급 객체
    - [선수 지식] 09_strings.go
    - [학습 목표] 함수를 정의하고 활용하여 코드를 모듈화할 수 있다

11. **11_pointers.go** - 포인터 기초
    - 포인터 개념: *type
    - 주소 연산자: &
    - 역참조 연산자: *
    - nil 포인터
    - 포인터와 함수: 참조 전달
    - [선수 지식] 10_functions.go
    - [학습 목표] 포인터를 사용하여 메모리를 직접 다룰 수 있다

#### Go 초급 특성 가이드라인
- **네이밍**: PascalCase (exported), camelCase (unexported)
- **패키지**: 모든 파일은 패키지에 속함, main 패키지는 실행 가능
- **가비지 컬렉션**: 메모리 관리가 자동으로 이루어짐
- **컴파일**: 빠른 컴파일 속도, 단일 실행 파일 생성
- **간결성**: 불필요한 기능 제거, 명확한 문법

### 중급 (Intermediate)

#### 학습 목표
- 구조체와 메서드를 사용할 수 있다
- 인터페이스를 이해하고 활용할 수 있다
- 에러 처리를 구현할 수 있다
- 고루틴과 채널을 사용할 수 있다
- 패키지를 만들고 사용할 수 있다

#### 커리큘럼

1. **01_structs.go** - 구조체
   - 구조체 정의: type ... struct
   - 구조체 필드
   - 구조체 리터럴
   - 구조체 포인터
   - 익명 구조체
   - 구조체 임베딩
   - [선수 지식] 초급 과정 완료
   - [학습 목표] 구조체를 사용하여 관련 데이터를 그룹화할 수 있다

2. **02_methods.go** - 메서드
   - 메서드 정의: 리시버 (receiver)
   - 값 리시버 vs 포인터 리시버
   - 메서드 호출
   - 메서드 집합
   - [선수 지식] 01_structs.go
   - [학습 목표] 메서드를 정의하여 구조체에 기능을 추가할 수 있다

3. **03_interfaces.go** - 인터페이스
   - 인터페이스 정의: type ... interface
   - 인터페이스 구현: 암시적 구현
   - 빈 인터페이스: interface{}
   - 타입 단언: type assertion
   - 타입 switch
   - [선수 지식] 02_methods.go
   - [학습 목표] 인터페이스를 사용하여 다형성을 구현할 수 있다

4. **04_errors.go** - 에러 처리
   - error 인터페이스
   - 에러 생성: errors.New(), fmt.Errorf()
   - 에러 반환 및 확인
   - 커스텀 에러 타입
   - 에러 래핑: fmt.Errorf()와 %w
   - errors.Is(), errors.As()
   - [선수 지식] 03_interfaces.go
   - [학습 목표] 에러를 적절히 처리할 수 있다

5. **05_packages.go** - 패키지
   - 패키지 생성
   - 패키지 import
   - Exported vs Unexported: 대문자/소문자
   - 패키지 초기화: init() 함수
   - 표준 라이브러리: fmt, os, io, net/http 등
   - [선수 지식] 04_errors.go
   - [학습 목표] 패키지를 만들고 사용할 수 있다

6. **06_goroutines.go** - 고루틴
   - 고루틴 개념: go 키워드
   - 고루틴 생성 및 실행
   - 고루틴과 main 함수
   - sync.WaitGroup: 고루틴 동기화
   - [선수 지식] 05_packages.go
   - [학습 목표] 고루틴을 사용하여 동시성을 구현할 수 있다

7. **07_channels.go** - 채널
   - 채널 생성: make(chan type)
   - 채널 송수신: <- 연산자
   - 버퍼링된 채널
   - 채널 닫기: close()
   - range와 채널
   - select 문: 다중 채널 처리
   - [선수 지식] 06_goroutines.go
   - [학습 목표] 채널을 사용하여 고루틴 간 통신할 수 있다

8. **08_concurrency_patterns.go** - 동시성 패턴
   - Worker Pool 패턴
   - Fan-out/Fan-in 패턴
   - Pipeline 패턴
   - Context 패키지: 취소 및 타임아웃
   - [선수 지식] 07_channels.go
   - [학습 목표] 동시성 패턴을 활용하여 효율적인 프로그램을 작성할 수 있다

9. **09_file_io.go** - 파일 입출력
   - 파일 읽기: os.Open(), ioutil.ReadFile()
   - 파일 쓰기: os.Create(), ioutil.WriteFile()
   - 파일 스캔: bufio.Scanner
   - JSON 처리: encoding/json
   - [선수 지식] 08_concurrency_patterns.go
   - [학습 목표] 파일을 읽고 쓸 수 있다

10. **10_standard_library.go** - 표준 라이브러리
    - fmt: 포맷팅 및 입출력
    - os: 운영체제 인터페이스
    - io: 입출력 유틸리티
    - net/http: HTTP 클라이언트/서버
    - time: 시간 처리
    - strings: 문자열 유틸리티
    - [선수 지식] 09_file_io.go
    - [학습 목표] 표준 라이브러리를 활용하여 다양한 작업을 수행할 수 있다

#### Go 중급 특성 가이드라인
- **인터페이스**: 작고 구체적인 인터페이스 선호
- **에러 처리**: 명시적 에러 처리, 에러 래핑으로 컨텍스트 제공
- **고루틴**: 고루틴 누수 방지, 적절한 동기화
- **채널**: 채널을 통한 통신으로 공유 메모리 사용 최소화
- **패키지**: 작고 응집력 있는 패키지 설계

### 고급 (Advanced)

#### 학습 목표
- 리플렉션을 이해하고 활용할 수 있다
- 고급 동시성 패턴을 구현할 수 있다
- 성능 최적화 기법을 적용할 수 있다
- 테스트를 작성할 수 있다
- Go의 내부 동작을 이해할 수 있다

#### 커리큘럼

1. **01_reflection.go** - 리플렉션
   - reflect 패키지
   - Type과 Value
   - 타입 정보 조회
   - 값 조회 및 설정
   - 동적 함수 호출
   - [선수 지식] 중급 과정 완료
   - [학습 목표] 리플렉션을 활용하여 동적 프로그래밍을 할 수 있다

2. **02_advanced_concurrency.go** - 고급 동시성
   - sync.Mutex: 뮤텍스
   - sync.RWMutex: 읽기-쓰기 뮤텍스
   - sync.Once: 한 번만 실행
   - atomic 패키지: 원자적 연산
   - 데드락 방지
   - [선수 지식] 01_reflection.go
   - [학습 목표] 복잡한 동시성 문제를 안전하게 해결할 수 있다

3. **03_context.go** - Context 패키지
   - context.Context 개념
   - context.Background(), context.TODO()
   - context.WithCancel()
   - context.WithTimeout(), context.WithDeadline()
   - context.WithValue()
   - [선수 지식] 02_advanced_concurrency.go
   - [학습 목표] Context를 사용하여 요청 생명주기를 관리할 수 있다

4. **04_testing.go** - 테스트
   - 테스트 작성: TestXxx 함수, testing.T 매개변수
   - 테스트 실행: go test, go test -v (상세 출력)
   - 테이블 기반 테스트: 여러 케이스를 테이블로 정의
   - 서브테스트: t.Run()으로 테스트 그룹화
   - 벤치마크 테스트: BenchmarkXxx 함수, testing.B 매개변수
   - 벤치마크 실행: go test -bench=., -benchmem (메모리 통계)
   - 예제 테스트: ExampleXxx 함수, Output 주석으로 검증
   - 테스트 커버리지: go test -cover, go test -coverprofile
   - 커버리지 리포트: go tool cover -html
   - 테스트 픽스처: 테스트 데이터 준비 및 정리
   - [선수 지식] 03_context.go
   - [학습 목표] 단위 테스트와 벤치마크 테스트를 작성하고 커버리지를 확인할 수 있다

5. **05_http_server.go** - HTTP 서버
   - net/http 패키지: http.ListenAndServe()
   - HTTP 핸들러: http.Handler 인터페이스, ServeHTTP() 메서드
   - HandlerFunc: 함수를 핸들러로 변환
   - http.Handle(), http.HandleFunc(): 경로와 핸들러 연결
   - 라우팅: gorilla/mux 라이브러리, 경로 변수, 쿼리 매개변수
   - 미들웨어: 핸들러를 감싸는 함수, 체이닝 패턴
   - 요청 컨텍스트: r.Context(), 컨텍스트 전달
   - JSON API 작성: encoding/json 패키지, json.Marshal(), json.Unmarshal()
   - HTTP 상태 코드: http.StatusOK, http.StatusNotFound 등
   - CORS 처리: Access-Control-Allow-Origin 헤더
   - [선수 지식] 04_testing.go
   - [학습 목표] RESTful API를 작성하고 미들웨어를 활용할 수 있다

6. **06_database.go** - 데이터베이스
   - database/sql 패키지: 데이터베이스 추상화 계층
   - SQL 드라이버 연결: sql.Open(), 드라이버 등록
   - 연결 풀: SetMaxOpenConns(), SetMaxIdleConns()
   - 쿼리 실행: db.Query() (여러 행), db.QueryRow() (단일 행)
   - db.Exec(): INSERT, UPDATE, DELETE 실행
   - Prepared Statement: db.Prepare(), 보안과 성능 향상
   - 트랜잭션: db.Begin(), tx.Commit(), tx.Rollback()
   - 트랜잭션 격리 수준 이해
   - 에러 처리: sql.ErrNoRows 체크
   - 스캔: rows.Scan(), 컬럼을 변수에 매핑
   - [선수 지식] 05_http_server.go
   - [학습 목표] 데이터베이스와 안전하게 상호작용하고 트랜잭션을 관리할 수 있다

7. **07_performance.go** - 성능 최적화
   - 프로파일링: pprof 패키지, _ "net/http/pprof" 임포트
   - HTTP 엔드포인트: /debug/pprof/ 접근
   - 메모리 프로파일링: go tool pprof http://localhost:6060/debug/pprof/heap
   - CPU 프로파일링: go tool pprof http://localhost:6060/debug/pprof/profile
   - 고루틴 프로파일링: /debug/pprof/goroutine
   - 벤치마크 최적화: 벤치마크 결과 분석, 병목 지점 찾기
   - 메모리 할당 최소화: 객체 풀링, 슬라이스 재사용
   - 컴파일러 최적화: 인라인 함수, 불필요한 할당 제거
   - 동시성 최적화: 고루틴 수 조절, 채널 버퍼 크기 최적화
   - [선수 지식] 06_database.go
   - [학습 목표] pprof를 사용하여 성능 병목을 찾고 최적화할 수 있다

8. **08_generics.go** - 제네릭 (Go 1.18+)
   - 제네릭 함수: [T any] 타입 매개변수
   - 타입 제약: comparable (비교 가능), constraints.Ordered
   - 여러 타입 매개변수: [T any, U any]
   - 제네릭 타입: 구조체와 인터페이스에 타입 매개변수
   - 타입 제약 인터페이스: constraints 패키지 활용
   - 타입 추론: 컴파일러가 타입 자동 추론
   - 제네릭과 인터페이스: 제네릭 타입이 인터페이스 구현
   - 실전 활용: 컬렉션, 유틸리티 함수 작성
   - [선수 지식] 07_performance.go
   - [학습 목표] 제네릭을 사용하여 타입 안전하고 재사용 가능한 코드를 작성할 수 있다

9. **09_modules.go** - 모듈 시스템
   - go.mod 파일: 모듈 선언, Go 버전, 의존성 목록
   - 모듈 초기화: go mod init <module-path>
   - 모듈 의존성 관리: require 지시어, 간접 의존성
   - go get: 패키지 추가, 버전 지정 (@v1.2.3, @latest)
   - go mod tidy: 사용하지 않는 의존성 제거, 누락된 의존성 추가
   - go mod download: 의존성 다운로드
   - 버전 관리: 시맨틱 버전 (v1.2.3), 메이저 버전 업그레이드
   - go.sum 파일: 의존성 체크섬, 보안 검증
   - 프록시 설정: GOPROXY 환경 변수
   - [선수 지식] 08_generics.go
   - [학습 목표] 모듈을 사용하여 의존성을 관리하고 버전을 제어할 수 있다

10. **10_best_practices.go** - 베스트 프랙티스
    - Go 코드 스타일: gofmt 자동 포맷팅, goimports
    - 네이밍 규칙: Exported (대문자), unexported (소문자)
    - 에러 처리 패턴: 명시적 에러 반환, 에러 래핑 (fmt.Errorf, %w)
    - 에러 체크: if err != nil { return err }
    - 동시성 패턴: "공유 메모리를 통한 통신보다는 통신을 통한 메모리 공유"
    - 채널 선택: select 문으로 다중 채널 처리
    - 컨텍스트 활용: 요청 취소, 타임아웃 전파
    - 패키지 설계: 작고 응집력 있는 패키지, 순환 의존성 방지
    - 문서화: godoc 주석, 패키지/함수/타입 설명
    - 예제 코드: Example 함수로 사용법 제시
    - [선수 지식] 09_modules.go
    - [학습 목표] Go의 철학에 맞는 간결하고 명확한 코드를 작성할 수 있다

#### Go 고급 특성 가이드라인
- **동시성**: 고루틴과 채널 적절히 사용, 공유 메모리 최소화
- **에러 처리**: 명시적 에러 처리, 에러 래핑으로 컨텍스트 제공
- **성능**: 프로파일링 후 최적화, 조기 최적화 지양
- **테스트**: 테이블 기반 테스트, 커버리지 유지
- **Go 철학**: 간결함, 명확함, 효율성

## 🎯 학습 방법

1. **순차적 학습**: 각 레벨의 번호 순서대로 학습
2. **실습 중심**: 각 주제마다 직접 코드 작성 및 실행
3. **Go 철학**: 간결함과 명확함 이해
4. **동시성**: 고루틴과 채널을 통한 동시성 패턴 학습
5. **프로젝트 적용**: 학습한 내용을 실제 프로젝트에 적용

## 📖 참고 자료

- [Go 공식 문서](https://go.dev/doc/)
- [Go Tour](https://go.dev/tour/)
- [Effective Go](https://go.dev/doc/effective_go)
- [Go by Example](https://gobyexample.com/)

## 🔧 개발 환경 설정

### 필수 도구
- Go 설치 (1.18 이상)
- 텍스트 에디터: VS Code, GoLand
- go 명령어

### 프로젝트 설정
```bash
# Go 모듈 초기화
go mod init example.com/project

# 코드 실행
go run main.go

# 빌드
go build

# 테스트 실행
go test
```

### 권장 도구
- 린터: golangci-lint
- 포맷터: gofmt, goimports
- 디버거: Delve
- 프로파일러: pprof

