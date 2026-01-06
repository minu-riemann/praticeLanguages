# Ruby 언어 학습 가이드

Ruby 프로그래밍 언어를 단계별로 학습하는 커리큘럼과 가이드입니다.

## 💎 Ruby 언어 특성

### 언어 개요
- **타입**: 동적 타입 언어, 인터프리터 언어
- **패러다임**: 다중 패러다임 (객체지향, 함수형, 절차적)
- **특징**: 간결하고 읽기 쉬운 문법, 모든 것이 객체, 메타프로그래밍
- **용도**: 웹 개발 (Ruby on Rails), 스크립팅, 자동화, DevOps 도구 등

### Ruby 특유의 개념
- 모든 것이 객체: 숫자, 문자열도 객체
- 블록 (Blocks): 코드 블록 전달
- 심볼 (Symbols): 불변 문자열
- 메타프로그래밍: 코드 생성 코드
- 믹스인 (Mixins): 모듈을 클래스에 포함
- 단일 상속과 모듈

## 📚 학습 커리큘럼

### 초급 (Beginner)

#### 학습 목표
- Ruby의 기본 문법과 구조를 이해한다
- 변수, 자료형, 연산자를 사용할 수 있다
- 조건문과 반복문으로 프로그램 흐름을 제어할 수 있다
- 배열과 해시를 다룰 수 있다
- 메서드를 정의하고 호출할 수 있다

#### 커리큘럼

1. **01_hello_world.rb** - 첫 Ruby 프로그램
   - Ruby 프로그램 기본 구조
   - puts와 print 함수
   - irb (Interactive Ruby) 사용
   - [학습 목표] Ruby 프로그램의 기본 구조를 이해하고 실행할 수 있다

2. **02_variables.rb** - 변수와 기본 개념
   - 변수 선언: 변수명 = 값
   - 변수명 규칙: snake_case
   - 지역 변수, 전역 변수 ($), 인스턴스 변수 (@), 클래스 변수 (@@)
   - 상수: 대문자로 시작
   - [선수 지식] 01_hello_world.rb
   - [학습 목표] 변수를 선언하고 값을 저장할 수 있다

3. **03_data_types.rb** - 자료형
   - 숫자: Integer, Float
   - 문자열: String (작은따옴표, 큰따옴표)
   - 불린: true, false, nil
   - 심볼: :symbol_name
   - 범위: Range (1..10, 1...10)
   - 타입 확인: .class 메서드
   - 타입 변환: .to_i, .to_s, .to_f
   - [선수 지식] 02_variables.rb
   - [학습 목표] 각 자료형의 특성을 이해하고 적절히 사용할 수 있다

4. **04_operators.rb** - 연산자
   - 산술 연산자: +, -, *, /, %, **
   - 비교 연산자: ==, !=, <, >, <=, >=, <=>
   - 논리 연산자: &&, ||, !, and, or, not
   - 할당 연산자: =, +=, -=, *=, /=
   - 범위 연산자: .. (포함), ... (제외)
   - [선수 지식] 03_data_types.rb
   - [학습 목표] 다양한 연산자를 사용할 수 있다

5. **05_conditionals.rb** - 조건문
   - if-elsif-else 문
   - unless 문: if의 반대
   - case-when 문: switch와 유사
   - 삼항 연산자: ? :
   - [선수 지식] 04_operators.rb
   - [학습 목표] 조건에 따라 다른 코드를 실행할 수 있다

6. **06_loops.rb** - 반복문
   - for 루프: for 변수 in 범위
   - while 루프
   - until 루프: while의 반대
   - each 메서드: 컬렉션 순회
   - times, upto, downto 메서드
   - break와 next
   - [선수 지식] 05_conditionals.rb
   - [학습 목표] 반복 작업을 효율적으로 처리할 수 있다

7. **07_arrays.rb** - 배열
   - 배열 생성: [], Array.new
   - 배열 요소 접근: [인덱스]
   - 배열 메서드: push, pop, shift, unshift
   - 배열 순회: each, map, select
   - 배열 슬라이싱: [start..end]
   - [선수 지식] 06_loops.rb
   - [학습 목표] 배열을 생성하고 조작할 수 있다

8. **08_hashes.rb** - 해시
   - 해시 생성: {}, Hash.new
   - 키-값 쌍 접근: [키] 또는 fetch
   - 해시 메서드: keys, values, each
   - 심볼 키: :key => value 또는 key: value
   - [선수 지식] 07_arrays.rb
   - [학습 목표] 해시를 사용하여 키-값 데이터를 관리할 수 있다

9. **09_strings.rb** - 문자열
   - 문자열 보간: "#{변수}"
   - 문자열 메서드: length, upcase, downcase, strip, split, gsub
   - 문자열 연결: + 또는 <<
   - 다중 라인 문자열: <<-HEREDOC
   - [선수 지식] 08_hashes.rb
   - [학습 목표] 문자열을 다루고 조작할 수 있다

10. **10_methods.rb** - 메서드
    - 메서드 정의: def 키워드
    - 메서드 호출: 메서드명()
    - 매개변수와 기본값
    - 가변 인자: *args
    - 키워드 인자: key: value
    - 반환값: return 또는 마지막 표현식
    - [선수 지식] 09_strings.rb
    - [학습 목표] 메서드를 정의하고 사용할 수 있다

11. **11_blocks.rb** - 블록
    - 블록 개념: { } 또는 do...end
    - yield: 블록 호출
    - 블록 매개변수: |변수|
    - each와 블록
    - [선수 지식] 10_methods.rb
    - [학습 목표] 블록을 이해하고 사용할 수 있다

12. **12_classes.rb** - 클래스 기초
    - 클래스 정의: class 키워드
    - 인스턴스 변수: @변수
    - 인스턴스 메서드
    - initialize: 생성자
    - 객체 생성: .new
    - [선수 지식] 11_blocks.rb
    - [학습 목표] 클래스를 정의하고 객체를 생성할 수 있다

#### Ruby 초급 특성 가이드라인
- **간결성**: 읽기 쉬운 문법, 자연어와 유사
- **모든 것이 객체**: 숫자, 문자열도 메서드 호출 가능
- **블록**: 코드 블록을 매개변수로 전달
- **snake_case**: 변수와 메서드명에 사용

### 중급 (Intermediate)

#### 학습 목표
- 객체지향 프로그래밍을 이해하고 활용할 수 있다
- 모듈과 믹스인을 사용할 수 있다
- 예외 처리를 구현할 수 있다
- 정규표현식을 사용할 수 있다
- 파일 입출력을 수행할 수 있다

#### 커리큘럼

1. **01_classes_advanced.rb** - 클래스 고급
   - 접근 제어: public, private, protected
   - 클래스 변수: @@변수
   - 클래스 메서드: self.메서드명
   - attr_accessor, attr_reader, attr_writer
   - [선수 지식] 초급 과정 완료
   - [학습 목표] 클래스의 고급 기능을 활용할 수 있다

2. **02_inheritance.rb** - 상속
   - 클래스 상속: < SuperClass
   - super: 부모 클래스 메서드 호출
   - 메서드 오버라이딩
   - [선수 지식] 01_classes_advanced.rb
   - [학습 목표] 상속을 활용할 수 있다

3. **03_modules.rb** - 모듈
   - 모듈 정의: module 키워드
   - 모듈 포함: include (믹스인)
   - 모듈 확장: extend
   - 네임스페이스: 모듈::클래스
   - [선수 지식] 02_inheritance.rb
   - [학습 목표] 모듈을 사용하여 코드를 재사용할 수 있다

4. **04_exceptions.rb** - 예외 처리
   - begin-rescue-end: try-catch와 유사
   - raise: 예외 발생
   - 예외 타입: StandardError, ArgumentError 등
   - ensure: 항상 실행되는 코드
   - retry: 재시도
   - [선수 지식] 03_modules.rb
   - [학습 목표] 예외를 적절히 처리할 수 있다

5. **05_regex.rb** - 정규표현식
   - 정규표현식 생성: /패턴/ 또는 %r{패턴}
   - =~ 연산자: 매칭
   - match 메서드: MatchData 객체
   - gsub와 정규표현식: 치환
   - [선수 지식] 04_exceptions.rb
   - [학습 목표] 정규표현식을 사용하여 문자열을 처리할 수 있다

6. **06_file_io.rb** - 파일 입출력
   - 파일 읽기: File.read(), File.readlines()
   - 파일 쓰기: File.write()
   - 파일 열기: File.open() { |file| }
   - 디렉토리 작업: Dir 클래스
   - [선수 지식] 05_regex.rb
   - [학습 목표] 파일을 읽고 쓸 수 있다

7. **07_enumerables.rb** - Enumerable 모듈
   - each, map, select, reject
   - find, detect: 조건 만족 요소 찾기
   - inject, reduce: 누적 연산
   - all?, any?, none?: 조건 검사
   - group_by, partition: 그룹화
   - [선수 지식] 06_file_io.rb
   - [학습 목표] Enumerable 메서드를 활용할 수 있다

8. **08_blocks_procs.rb** - 블록과 Proc
   - Proc 객체: 블록을 객체로
   - lambda: Proc의 한 종류
   - Proc vs lambda 차이
   - & 연산자: 블록을 Proc으로
   - [선수 지식] 07_enumerables.rb
   - [학습 목표] 블록과 Proc을 고급 기법으로 활용할 수 있다

9. **09_metaprogramming.rb** - 메타프로그래밍 기초
   - define_method: 동적 메서드 정의
   - method_missing: 존재하지 않는 메서드 처리
   - send: 동적 메서드 호출
   - eval: 코드 실행 (주의해서 사용)
   - [선수 지식] 08_blocks_procs.rb
   - [학습 목표] 메타프로그래밍 기초를 이해할 수 있다

10. **10_gems.rb** - Gem 패키지
    - Gem 개념: Ruby 패키지
    - Gemfile: 의존성 관리
    - bundle install: Gem 설치
    - require: Gem 로드
    - [선수 지식] 09_metaprogramming.rb
    - [학습 목표] Gem을 사용하여 기능을 확장할 수 있다

#### Ruby 중급 특성 가이드라인
- **모듈**: 믹스인으로 다중 상속 효과
- **블록**: Ruby의 핵심 기능, 적극 활용
- **Enumerable**: 컬렉션 조작의 핵심
- **메타프로그래밍**: 동적 코드 생성

### 고급 (Advanced)

#### 학습 목표
- 고급 메타프로그래밍을 활용할 수 있다
- Ruby on Rails 기초를 이해할 수 있다
- 성능 최적화를 할 수 있다
- 테스트를 작성할 수 있다
- 디자인 패턴을 Ruby스럽게 구현할 수 있다

#### 커리큘럼

1. **01_advanced_metaprogramming.rb** - 고급 메타프로그래밍
   - 클래스 메서드 정의 패턴
   - 싱글톤 클래스: eigenclass
   - prepend: 모듈 앞에 포함
   - refine: 모듈 정제
   - [선수 지식] 중급 과정 완료
   - [학습 목표] 고급 메타프로그래밍 기법을 활용할 수 있다

2. **02_rails_basics.rb** - Ruby on Rails 기초 (선택)
   - Rails 개념: MVC 프레임워크
   - 모델, 뷰, 컨트롤러
   - ActiveRecord: ORM
   - 라우팅: routes.rb
   - [선수 지식] 01_advanced_metaprogramming.rb
   - [학습 목표] Rails의 기본 개념을 이해할 수 있다

3. **03_testing.rb** - 테스트
   - Minitest: 기본 테스트 프레임워크
   - RSpec: BDD 스타일 테스트
   - describe, it, expect
   - 모킹과 스텁
   - [선수 지식] 02_rails_basics.rb
   - [학습 목표] 테스트를 작성하고 실행할 수 있다

4. **04_design_patterns.rb** - 디자인 패턴
   - 싱글톤 패턴
   - 팩토리 패턴
   - 옵저버 패턴
   - 전략 패턴
   - Ruby 특화 패턴: DSL 작성
   - [선수 지식] 03_testing.rb
   - [학습 목표] 디자인 패턴을 Ruby스럽게 구현할 수 있다

5. **05_performance.rb** - 성능 최적화
   - 프로파일링: ruby-prof
   - 메모리 프로파일링
   - 벤치마크: Benchmark 모듈
   - GC 튜닝
   - [선수 지식] 04_design_patterns.rb
   - [학습 목표] 성능 병목을 찾고 최적화할 수 있다

6. **06_concurrency.rb** - 동시성
   - Thread: 스레드 생성
   - Mutex: 동기화
   - Fiber: 경량 동시성
   - [선수 지식] 05_performance.rb
   - [학습 목표] 동시성 프로그램을 작성할 수 있다

7. **07_serialization.rb** - 직렬화
   - JSON: json gem
   - YAML: yaml gem
   - Marshal: Ruby 객체 직렬화
   - [선수 지식] 06_concurrency.rb
   - [학습 목표] 데이터를 직렬화하고 역직렬화할 수 있다

8. **08_networking.rb** - 네트워킹
   - HTTP 요청: net/http, httparty
   - 소켓 프로그래밍: socket
   - [선수 지식] 07_serialization.rb
   - [학습 목표] 네트워크 통신을 할 수 있다

9. **09_dsl.rb** - 도메인 특화 언어 (DSL)
   - DSL 개념: 내부 DSL
   - 메서드 체이닝
   - 블록 기반 DSL
   - [선수 지식] 08_networking.rb
   - [학습 목표] DSL을 설계하고 구현할 수 있다

10. **10_best_practices.rb** - 베스트 프랙티스
    - Ruby 스타일 가이드
    - 코드 리뷰 체크리스트
    - 문서화: RDoc, YARD
    - [선수 지식] 09_dsl.rb
    - [학습 목표] Ruby다운 코드를 작성할 수 있다

#### Ruby 고급 특성 가이드라인
- **메타프로그래밍**: 동적 코드 생성, DSL 작성
- **Rails**: 웹 개발 프레임워크 활용
- **테스트**: TDD/BDD 실천
- **Ruby 철학**: "최소한의 놀람" 원칙

## 🎯 학습 방법

1. **순차적 학습**: 각 레벨의 번호 순서대로 학습
2. **실습 중심**: 각 주제마다 직접 코드 작성 및 실행
3. **irb 활용**: 대화형 셸로 빠른 실험
4. **Rails 학습**: 웹 개발로 실전 적용
5. **커뮤니티**: Ruby 커뮤니티 참여

## 📖 참고 자료

- [Ruby 공식 문서](https://www.ruby-lang.org/ko/documentation/)
- [Ruby Style Guide](https://rubystyle.guide/)
- [Ruby on Rails 가이드](https://guides.rubyonrails.org/)

## 🔧 개발 환경 설정

### 필수 도구
- Ruby 설치 (최신 안정 버전)
- Bundler: Gem 의존성 관리

### 설치
```bash
# Ruby 설치 확인
ruby -v

# Bundler 설치
gem install bundler

# Gemfile 생성
bundle init
```

### 권장 도구
- 텍스트 에디터: VS Code, RubyMine
- 버전 관리: rbenv, rvm

