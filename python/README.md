# Python 학습 가이드

Python 프로그래밍 언어를 단계별로 학습하는 커리큘럼과 가이드입니다.

## 🐍 Python 언어 특성

### 언어 개요
- **타입**: 동적 타입 언어 (Duck Typing)
- **패러다임**: 다중 패러다임 (절차적, 객체지향, 함수형)
- **특징**: 간결하고 읽기 쉬운 문법, 풍부한 표준 라이브러리
- **용도**: 웹 개발, 데이터 분석, AI/ML, 자동화, 스크립팅 등

### Python 특유의 개념
- 들여쓰기 기반 블록 구조
- 리스트 컴프리헨션
- 데코레이터
- 제너레이터
- 컨텍스트 매니저
- 동적 타입 시스템

## 📚 학습 커리큘럼

### 초급 (Beginner)

#### 학습 목표
- Python의 기본 문법과 구조를 이해한다
- 변수, 자료형, 연산자를 활용하여 간단한 계산을 수행할 수 있다
- 조건문과 반복문을 사용하여 프로그램 흐름을 제어할 수 있다
- 기본 자료구조(리스트, 딕셔너리)를 생성하고 조작할 수 있다
- 간단한 입출력 프로그램을 작성할 수 있다

#### 커리큘럼

1. **01_hello_world.py** - 첫 Python 프로그램
   - Python 프로그램 실행 방법
   - print() 함수 기본 사용법
   - 주석 작성법 (한 줄 주석 #, 여러 줄 주석 """)
   - 들여쓰기 기반 블록 구조 이해
   - [학습 목표] Python 프로그램의 기본 구조를 이해하고 실행할 수 있다

2. **02_variables.py** - 변수와 기본 개념
   - 변수 선언 및 값 할당
   - 변수명 규칙 (영문자, 숫자, 언더스코어, 대소문자 구분)
   - 동적 타입 시스템 이해 (타입 선언 불필요)
   - 변수 재할당
   - [선수 지식] 01_hello_world.py
   - [학습 목표] 변수를 선언하고 값을 저장할 수 있다

3. **03_data_types.py** - 기본 자료형
   - 숫자형: int (정수), float (실수), complex (복소수)
   - 문자열: str (문자열 생성, 기본 연산)
   - 불린: bool (True, False)
   - None 타입
   - 타입 확인: type(), isinstance() 함수
   - 타입 변환: int(), float(), str(), bool()
   - [선수 지식] 02_variables.py
   - [학습 목표] 각 자료형의 특성을 이해하고 적절히 사용할 수 있다

4. **04_operators.py** - 연산자
   - 산술 연산자: +, -, *, /, //, %, **
   - 비교 연산자: ==, !=, <, >, <=, >=
   - 논리 연산자: and, or, not
   - 할당 연산자: =, +=, -=, *=, /=
   - 멤버십 연산자: in, not in
   - 식별 연산자: is, is not (객체 동일성)
   - 연산자 우선순위
   - [선수 지식] 03_data_types.py
   - [학습 목표] 다양한 연산자를 사용하여 계산과 비교를 수행할 수 있다

5. **05_conditionals.py** - 조건문
   - if 문 기본 구조
   - elif를 사용한 다중 조건
   - else를 사용한 기본 케이스
   - 중첩 조건문
   - 삼항 연산자 (조건부 표현식)
   - [선수 지식] 04_operators.py
   - [학습 목표] 조건에 따라 다른 코드를 실행할 수 있다

6. **06_loops.py** - 반복문
   - for 루프: range(), enumerate() 사용
   - while 루프: 조건 기반 반복
   - break: 루프 즉시 종료
   - continue: 현재 반복 건너뛰기
   - 중첩 루프
   - else 절 (for/while 루프와 함께 사용)
   - [선수 지식] 05_conditionals.py
   - [학습 목표] 반복 작업을 효율적으로 처리할 수 있다

7. **07_input_output.py** - 입출력
   - input() 함수로 사용자 입력 받기
   - print() 함수 고급 사용법 (sep, end 매개변수)
   - 문자열 포맷팅: % 포맷팅, format() 메서드, f-string
   - [선수 지식] 06_loops.py
   - [학습 목표] 사용자와 상호작용하는 프로그램을 작성할 수 있다

8. **08_strings.py** - 문자열 다루기
   - 문자열 메서드: upper(), lower(), strip(), split(), join()
   - 문자열 슬라이싱: [start:end:step]
   - 문자열 검색: find(), index(), count()
   - 문자열 치환: replace()
   - 문자열 포맷팅 심화
   - [선수 지식] 07_input_output.py
   - [학습 목표] 문자열을 다양한 방법으로 조작할 수 있다

9. **09_lists.py** - 리스트
   - 리스트 생성: [], list()
   - 리스트 요소 접근: 인덱싱, 슬라이싱
   - 리스트 메서드: append(), extend(), insert(), remove(), pop()
   - 리스트 정렬: sort(), sorted()
   - 리스트 컴프리헨션 기초
   - 리스트 복사 (얕은 복사 vs 깊은 복사)
   - [선수 지식] 08_strings.py
   - [학습 목표] 리스트를 생성하고 조작할 수 있다

10. **10_dictionaries.py** - 딕셔너리
    - 딕셔너리 생성: {}, dict()
    - 키-값 쌍 추가, 수정, 삭제
    - 딕셔너리 메서드: keys(), values(), items(), get()
    - 딕셔너리 컴프리헨션
    - 중첩 딕셔너리
    - [선수 지식] 09_lists.py
    - [학습 목표] 딕셔너리를 사용하여 키-값 데이터를 관리할 수 있다

11. **11_tuples_sets.py** - 튜플과 집합
    - 튜플: 불변 시퀀스, 생성 및 사용법
    - 집합: set 생성, 집합 연산 (union, intersection, difference)
    - frozenset: 불변 집합
    - 튜플 언패킹
    - [선수 지식] 10_dictionaries.py
    - [학습 목표] 튜플과 집합의 특성을 이해하고 활용할 수 있다

#### Python 초급 특성 가이드라인
- **들여쓰기**: 반드시 일관된 들여쓰기 사용 (스페이스 4개 또는 탭)
- **명명 규칙**: snake_case 사용 (변수, 함수명)
- **타입 힌트**: 선택적이지만 사용 권장 (from typing import ...)
- **문서화**: docstring 사용 (""")
- **PEP 8**: Python 코딩 컨벤션 준수

### 중급 (Intermediate)

#### 학습 목표
- 함수를 정의하고 활용하여 코드를 재사용할 수 있다
- 클래스와 객체를 사용하여 객체지향 프로그래밍을 할 수 있다
- 모듈과 패키지를 활용하여 코드를 구조화할 수 있다
- 예외 처리를 통해 안정적인 프로그램을 작성할 수 있다
- 파일 입출력과 표준 라이브러리를 활용할 수 있다

#### 커리큘럼

1. **01_functions.py** - 함수
   - 함수 정의: def 키워드
   - 함수 호출 및 매개변수 전달
   - 위치 인자와 키워드 인자
   - 기본값 매개변수
   - 가변 인자: *args (튜플), **kwargs (딕셔너리)
   - 반환값: return 문, 다중 값 반환
   - 람다 함수: lambda 표현식
   - 함수는 일급 객체 (변수 할당, 매개변수 전달 가능)
   - [선수 지식] 초급 과정 완료
   - [학습 목표] 함수를 정의하고 활용하여 코드를 모듈화할 수 있다

2. **02_classes.py** - 클래스와 객체
   - 클래스 정의: class 키워드
   - 인스턴스 생성 및 속성 접근
   - 인스턴스 메서드 정의
   - __init__ 메서드: 생성자
   - __str__과 __repr__: 문자열 표현
   - 클래스 변수 vs 인스턴스 변수
   - 클래스 메서드와 정적 메서드 (@classmethod, @staticmethod)
   - [선수 지식] 01_functions.py
   - [학습 목표] 클래스를 정의하고 객체를 생성하여 사용할 수 있다

3. **03_inheritance.py** - 상속
   - 단일 상속: 부모 클래스 상속
   - 메서드 오버라이딩: 부모 메서드 재정의
   - super() 함수: 부모 클래스 접근
   - 다중 상속: 여러 부모 클래스 상속
   - MRO (Method Resolution Order): 메서드 탐색 순서
   - isinstance()와 issubclass(): 타입 확인
   - [선수 지식] 02_classes.py
   - [학습 목표] 상속을 활용하여 코드 재사용성을 높일 수 있다

4. **04_modules.py** - 모듈과 패키지
   - 모듈 import: import, from ... import
   - 모듈 생성 및 사용
   - 패키지 구조: 폴더 기반 모듈 그룹화
   - __init__.py의 역할
   - 표준 라이브러리: os, sys, datetime, math 등
   - 모듈 검색 경로: sys.path
   - [선수 지식] 03_inheritance.py
   - [학습 목표] 모듈과 패키지를 사용하여 코드를 구조화할 수 있다

5. **05_exceptions.py** - 예외 처리
   - try-except: 예외 캐치
   - except 구체적 예외 타입 지정
   - except 여러 예외 처리
   - else 절: 예외가 발생하지 않았을 때 실행
   - finally 절: 항상 실행되는 코드
   - raise: 예외 발생시키기
   - 커스텀 예외 클래스 정의
   - with 문 기초: 컨텍스트 매니저 (파일 처리 등)
   - [선수 지식] 04_modules.py
   - [학습 목표] 예외를 처리하여 안정적인 프로그램을 작성할 수 있다

6. **06_collections.py** - 컬렉션 모듈
   - collections.deque: 양방향 큐
   - collections.Counter: 요소 개수 세기
   - collections.defaultdict: 기본값이 있는 딕셔너리
   - collections.namedtuple: 이름이 있는 튜플
   - collections.OrderedDict: 순서가 있는 딕셔너리
   - set과 frozenset 심화
   - tuple 언패킹 심화
   - [선수 지식] 05_exceptions.py
   - [학습 목표] 다양한 컬렉션 자료구조를 활용할 수 있다

7. **07_file_io.py** - 파일 입출력
   - 파일 열기: open() 함수, 모드 (r, w, a, r+, w+, a+)
   - 파일 읽기: read(), readline(), readlines()
   - 파일 쓰기: write(), writelines()
   - 파일 닫기: close(), with 문 사용
   - 텍스트 파일과 바이너리 파일
   - JSON 파일: json.load(), json.dump()
   - CSV 파일: csv 모듈 사용
   - [선수 지식] 06_collections.py
   - [학습 목표] 파일을 읽고 쓸 수 있다

8. **08_list_comprehensions.py** - 리스트 컴프리헨션 심화
   - 기본 리스트 컴프리헨션
   - 조건부 컴프리헨션: if 절 사용
   - 중첩 리스트 컴프리헨션
   - 딕셔너리 컴프리헨션
   - 집합 컴프리헨션
   - 제너레이터 표현식 (메모리 효율)
   - [선수 지식] 07_file_io.py
   - [학습 목표] 컴프리헨션을 활용하여 간결한 코드를 작성할 수 있다

9. **09_iterators.py** - 이터레이터와 이터러블
   - 이터러블 객체: 반복 가능한 객체
   - 이터레이터 프로토콜: __iter__, __next__
   - iter() 함수: 이터레이터 생성
   - next() 함수: 다음 요소 가져오기
   - StopIteration 예외
   - 커스텀 이터레이터 클래스 작성
   - 제너레이터와의 관계
   - [선수 지식] 08_list_comprehensions.py
   - [학습 목표] 이터레이터 프로토콜을 이해하고 커스텀 이터레이터를 만들 수 있다

10. **10_standard_library.py** - 표준 라이브러리 활용
    - os 모듈: 운영체제 인터페이스 (경로, 환경변수 등)
    - sys 모듈: 시스템 관련 (인자, 경로 등)
    - datetime 모듈: 날짜와 시간 처리
    - random 모듈: 난수 생성
    - re 모듈: 정규표현식 기초 (match, search, findall)
    - json 모듈: JSON 데이터 처리
    - math 모듈: 수학 함수
    - [선수 지식] 09_iterators.py
    - [학습 목표] 표준 라이브러리를 활용하여 다양한 작업을 수행할 수 있다

#### Python 중급 특성 가이드라인
- **함수형 프로그래밍**: map, filter, reduce 활용
- **매직 메서드**: __init__, __str__, __len__ 등 활용
- **프로퍼티**: @property 데코레이터 사용
- **네임스페이스**: 전역/지역 네임스페이스 이해
- **가비지 컬렉션**: 참조 카운팅 이해

### 고급 (Advanced)

#### 학습 목표
- 데코레이터와 제너레이터 등 Python 고급 기능을 활용할 수 있다
- 비동기 프로그래밍과 동시성 처리를 이해하고 구현할 수 있다
- 메타프로그래밍 기법을 이해하고 활용할 수 있다
- 디자인 패턴을 Pythonic하게 구현할 수 있다
- 성능 최적화와 테스트를 통해 프로덕션 수준의 코드를 작성할 수 있다

#### 커리큘럼

1. **01_decorators.py** - 데코레이터
   - 데코레이터 기본 개념: 함수를 감싸는 함수
   - 함수 데코레이터: @decorator 문법
   - 데코레이터 함수 작성
   - functools.wraps: 메타데이터 보존
   - 데코레이터 체이닝: 여러 데코레이터 적용
   - 클래스 데코레이터
   - 매개변수를 받는 데코레이터 (데코레이터 팩토리)
   - [선수 지식] 중급 과정 완료, 함수가 일급 객체임을 이해
   - [학습 목표] 데코레이터를 사용하여 함수의 동작을 확장하거나 수정할 수 있다

2. **02_generators.py** - 제너레이터
   - 제너레이터 함수: yield 키워드 사용
   - 제너레이터 표현식: () 사용
   - 제너레이터의 지연 평가 (Lazy Evaluation)
   - 제너레이터 메서드: send(), throw(), close()
   - yield from: 서브 제너레이터 위임
   - 제너레이터를 사용한 메모리 효율적 처리
   - [선수 지식] 01_decorators.py, 이터레이터 이해
   - [학습 목표] 제너레이터를 사용하여 메모리 효율적인 코드를 작성할 수 있다

3. **03_context_managers.py** - 컨텍스트 매니저
   - with 문 심화 이해
   - 컨텍스트 매니저 프로토콜: __enter__, __exit__
   - 커스텀 컨텍스트 매니저 클래스 작성
   - contextlib 모듈: @contextmanager 데코레이터
   - contextlib.ExitStack: 여러 컨텍스트 매니저 관리
   - [선수 지식] 02_generators.py, 예외 처리 이해
   - [학습 목표] 컨텍스트 매니저를 사용하여 리소스를 안전하게 관리할 수 있다

4. **04_multithreading.py** - 멀티스레딩
   - threading 모듈: Thread 클래스
   - 스레드 생성 및 시작: start(), join()
   - 스레드 동기화: Lock, RLock, Semaphore, Event
   - 스레드 안전한 데이터 공유
   - Queue 모듈: 스레드 간 통신
   - GIL (Global Interpreter Lock) 이해 및 영향
   - [선수 지식] 03_context_managers.py, 기본 동시성 개념
   - [학습 목표] 멀티스레딩을 사용하여 동시 작업을 처리할 수 있다

5. **05_multiprocessing.py** - 멀티프로세싱
   - multiprocessing 모듈: Process 클래스
   - 프로세스 생성 및 관리
   - Pool 클래스: 프로세스 풀 패턴
   - 프로세스 간 통신: Queue, Pipe
   - 공유 메모리: Value, Array
   - 프로세스 vs 스레드 선택 기준
   - [선수 지식] 04_multithreading.py
   - [학습 목표] 멀티프로세싱을 사용하여 CPU 집약적 작업을 병렬 처리할 수 있다

6. **06_async_await.py** - 비동기 프로그래밍
   - async/await 문법: 비동기 함수 정의
   - asyncio 모듈: 이벤트 루프 관리
   - 코루틴: async 함수
   - Task: 비동기 작업 스케줄링
   - Future: 비동기 작업 결과
   - 비동기 컨텍스트 매니저: async with
   - 비동기 반복자: async for
   - 동시 실행: asyncio.gather(), asyncio.create_task()
   - [선수 지식] 05_multiprocessing.py, 비동기 프로그래밍 개념
   - [학습 목표] async/await를 사용하여 비동기 프로그램을 작성할 수 있다

7. **07_metaclasses.py** - 메타클래스
   - 메타클래스 개념: 클래스를 만드는 클래스
   - type() 함수: 클래스 생성
   - __new__ 메서드: 객체 생성 전 처리
   - 커스텀 메타클래스 작성
   - __metaclass__ 속성
   - 메타클래스 활용 사례 (ORM, 검증 등)
   - [선수 지식] 06_async_await.py, 클래스 심화 이해
   - [학습 목표] 메타클래스를 사용하여 클래스 생성 과정을 제어할 수 있다

8. **08_descriptors.py** - 디스크립터
   - 디스크립터 프로토콜: __get__, __set__, __delete__
   - 데이터 디스크립터 vs 비데이터 디스크립터
   - 프로퍼티 구현 원리 (@property 내부 동작)
   - 커스텀 디스크립터 작성
   - 디스크립터 활용 사례 (타입 검증, 지연 로딩 등)
   - [선수 지식] 07_metaclasses.py
   - [학습 목표] 디스크립터를 사용하여 속성 접근을 제어할 수 있다

9. **09_design_patterns.py** - 디자인 패턴
   - 싱글톤 패턴: 단일 인스턴스 보장
   - 팩토리 패턴: 객체 생성 캡슐화
   - 옵저버 패턴: 이벤트 기반 통신
   - 전략 패턴: 알고리즘 교체
   - 어댑터 패턴: 인터페이스 변환
   - Pythonic한 패턴 구현 (Python 고유 방식)
   - [선수 지식] 08_descriptors.py, 객체지향 프로그래밍 심화
   - [학습 목표] 디자인 패턴을 Pythonic하게 구현할 수 있다

10. **10_optimization.py** - 성능 최적화
    - 프로파일링: cProfile 모듈 사용
    - 메모리 프로파일링: memory_profiler
    - 알고리즘 최적화: 시간 복잡도 개선
    - 자료구조 선택 최적화
    - Cython 기초: C 확장 작성
    - numba: JIT 컴파일러 사용
    - 캐싱: functools.lru_cache
    - [선수 지식] 09_design_patterns.py
    - [학습 목표] 성능 병목을 찾고 최적화할 수 있다

11. **11_testing.py** - 테스트
    - unittest 모듈: 테스트 프레임워크
    - 테스트 케이스 작성: TestCase 클래스
    - setUp, tearDown: 테스트 픽스처
    - pytest 사용: 더 간결한 테스트 작성
    - 모킹: unittest.mock 모듈
    - 패치: @patch 데코레이터
    - 테스트 커버리지: coverage 도구
    - 테스트 주도 개발 (TDD) 개념
    - [선수 지식] 10_optimization.py
    - [학습 목표] 단위 테스트와 통합 테스트를 작성할 수 있다

12. **12_packaging.py** - 패키징 및 배포
    - setup.py 작성: 패키지 메타데이터
    - pyproject.toml: 현대적 패키징 설정
    - 패키지 구조 설계: 모듈 조직화
    - __init__.py 활용
    - pip 설치 가능한 패키지 만들기
    - 가상환경 관리: venv, virtualenv
    - requirements.txt: 의존성 관리
    - 패키지 배포: PyPI 업로드
    - [선수 지식] 11_testing.py
    - [학습 목표] 재사용 가능한 패키지를 만들고 배포할 수 있다

#### Python 고급 특성 가이드라인
- **Pythonic 코드**: Python다운 코딩 스타일 (PEP 20: The Zen of Python)
- **성능 고려**: 리스트 컴프리헨션, 제너레이터 활용
- **메모리 효율**: 제너레이터로 메모리 절약
- **타입 힌트**: typing 모듈 적극 활용
- **문서화**: docstring과 타입 힌트로 자동 문서화

## 🎯 학습 방법

1. **순차적 학습**: 각 레벨의 번호 순서대로 학습
2. **실습 중심**: 각 주제마다 직접 코드 작성
3. **공식 문서 참고**: [Python 공식 문서](https://docs.python.org/ko/3/) 적극 활용
4. **PEP 읽기**: PEP 8 (스타일 가이드), PEP 20 (Python 철학) 등 읽어보기
5. **프로젝트 적용**: 학습한 내용을 실제 프로젝트에 적용

## 📖 참고 자료

- [Python 공식 문서](https://docs.python.org/ko/3/)
- [Python 튜토리얼](https://docs.python.org/ko/3/tutorial/)
- [PEP 8 - Style Guide](https://pep8.org/)
- [Real Python](https://realpython.com/)
- [Python Weekly](https://www.pythonweekly.com/)

## 🔧 개발 환경 설정

### 필수 도구
- Python 3.8 이상
- pip (패키지 관리자)
- 가상환경 (venv)

### 권장 도구
- IDE: PyCharm, VS Code
- 린터: pylint, flake8
- 포맷터: black, autopep8
- 타입 체커: mypy

### 가상환경 사용
```bash
# 가상환경 생성
python -m venv venv

# 가상환경 활성화 (Windows)
venv\Scripts\activate

# 가상환경 활성화 (Linux/Mac)
source venv/bin/activate
```
