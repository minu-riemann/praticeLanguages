# C# 언어 학습 가이드

C# 프로그래밍 언어를 단계별로 학습하는 커리큘럼과 가이드입니다.

## 💎 C# 언어 특성

### 언어 개요
- **타입**: 정적 타입 언어, 컴파일 언어 (.NET)
- **패러다임**: 다중 패러다임 (객체지향, 함수형, 제네릭)
- **특징**: .NET 플랫폼, 가비지 컬렉션, 강력한 타입 시스템, LINQ
- **용도**: 웹 개발 (ASP.NET), 데스크톱 앱, 게임 개발 (Unity), 모바일 앱 (Xamarin) 등

### C# 특유의 개념
- 프로퍼티 (Properties)
- 이벤트와 델리게이트
- LINQ (Language Integrated Query)
- async/await 비동기 프로그래밍
- 어트리뷰트 (Attributes)
- 리플렉션 (Reflection)
- 제네릭과 제약 조건

## 📚 학습 커리큘럼

### 초급 (Beginner)

#### 학습 목표
- C#의 기본 문법과 구조를 이해한다
- 변수, 자료형, 연산자를 사용하여 계산을 수행할 수 있다
- 조건문과 반복문으로 프로그램 흐름을 제어할 수 있다
- 배열과 컬렉션을 다룰 수 있다
- 클래스와 객체의 기본 개념을 이해한다

#### 커리큘럼

1. **01_hello_world.cs** - 첫 C# 프로그램
   - C# 프로그램 기본 구조
   - using 지시어
   - 네임스페이스 (namespace)
   - Main 메서드
   - Console.WriteLine(), Console.ReadLine()
   - 컴파일 및 실행 (dotnet CLI)
   - [학습 목표] C# 프로그램의 기본 구조를 이해하고 실행할 수 있다

2. **02_variables.cs** - 변수와 기본 개념
   - 변수 선언 및 초기화
   - var 키워드 (타입 추론)
   - const와 readonly
   - 변수명 규칙 (PascalCase, camelCase)
   - [선수 지식] 01_hello_world.cs
   - [학습 목표] 변수를 선언하고 값을 저장할 수 있다

3. **03_data_types.cs** - 자료형
   - 값 타입: int, long, float, double, decimal, bool, char
   - 참조 타입: string, object
   - 숫자형: 정수형, 실수형
   - bool 타입: true, false
   - char와 string
   - object 타입: 모든 타입의 기본 클래스
   - 타입 변환: 암시적 변환, 명시적 변환 (cast)
   - [선수 지식] 02_variables.cs
   - [학습 목표] 각 자료형의 특성을 이해하고 적절히 사용할 수 있다

4. **04_operators.cs** - 연산자
   - 산술 연산자: +, -, *, /, %
   - 증감 연산자: ++, -- (전위/후위)
   - 비교 연산자: ==, !=, <, >, <=, >=
   - 논리 연산자: &&, ||, !
   - 비트 연산자: &, |, ^, ~, <<, >>
   - 할당 연산자: =, +=, -=, *=, /=
   - null 병합 연산자: ??, ??=
   - 조건 연산자: ? :
   - 연산자 우선순위
   - [선수 지식] 03_data_types.cs
   - [학습 목표] 다양한 연산자를 사용하여 계산과 비교를 수행할 수 있다

5. **05_conditionals.cs** - 조건문
   - if 문 기본 구조
   - if-else 문
   - else-if를 사용한 다중 조건
   - 중첩 조건문
   - switch-case 문 (패턴 매칭 C# 7.0+)
   - switch 표현식 (C# 8.0+)
   - [선수 지식] 04_operators.cs
   - [학습 목표] 조건에 따라 다른 코드를 실행할 수 있다

6. **06_loops.cs** - 반복문
   - for 루프
   - while 루프
   - do-while 루프
   - foreach 루프 (컬렉션 순회)
   - break와 continue
   - 중첩 루프
   - [선수 지식] 05_conditionals.cs
   - [학습 목표] 반복 작업을 효율적으로 처리할 수 있다

7. **07_arrays.cs** - 배열
   - 배열 선언 및 초기화
   - 배열 요소 접근: 인덱싱
   - 다차원 배열
   - 가변 배열 (jagged array)
   - 배열 메서드: Length, GetLength
   - Array 클래스 메서드
   - [선수 지식] 06_loops.cs
   - [학습 목표] 배열을 사용하여 여러 데이터를 저장하고 처리할 수 있다

8. **08_collections.cs** - 컬렉션
   - List<T>: 동적 배열
   - Dictionary<TKey, TValue>: 키-값 쌍
   - HashSet<T>: 중복 없는 집합
   - Queue<T>: 큐
   - Stack<T>: 스택
   - 컬렉션 초기화 구문
   - [선수 지식] 07_arrays.cs
   - [학습 목표] 적절한 컬렉션을 선택하고 사용할 수 있다

9. **09_strings.cs** - 문자열
   - string 클래스
   - 문자열 보간: $"{variable}"
   - 문자열 메서드: Length, Substring, IndexOf, Replace, Split, Join
   - StringBuilder: 효율적인 문자열 조작
   - 문자열 포맷팅: string.Format()
   - [선수 지식] 08_collections.cs
   - [학습 목표] 문자열을 다루고 조작할 수 있다

10. **10_methods.cs** - 메서드
    - 메서드 정의 및 호출
    - 매개변수 전달: 값 전달, 참조 전달 (ref, out)
    - 반환값: return 문
    - 메서드 오버로딩
    - 선택적 매개변수와 명명된 매개변수
    - params 키워드: 가변 인자
    - [선수 지식] 09_strings.cs
    - [학습 목표] 메서드를 정의하고 활용하여 코드를 모듈화할 수 있다

11. **11_classes_basic.cs** - 클래스 기초
    - 클래스 정의: class 키워드
    - 접근 한정자: public, private, protected, internal
    - 필드와 메서드
    - 생성자와 소멸자
    - this 키워드
    - 정적 멤버 (static)
    - [선수 지식] 10_methods.cs
    - [학습 목표] 클래스를 정의하고 객체를 생성하여 사용할 수 있다

#### C# 초급 특성 가이드라인
- **네이밍**: PascalCase (클래스, 메서드), camelCase (변수, 매개변수)
- **네임스페이스**: 코드를 논리적으로 그룹화
- **가비지 컬렉션**: 메모리 관리가 자동으로 이루어짐
- **타입 안전성**: 강력한 타입 시스템 활용
- **.NET 표준**: .NET 6.0 이상 사용 권장

### 중급 (Intermediate)

#### 학습 목표
- 객체지향 프로그래밍의 핵심 개념을 이해하고 활용할 수 있다
- 프로퍼티와 인덱서를 사용할 수 있다
- 제네릭을 이해하고 활용할 수 있다
- 예외 처리를 구현할 수 있다
- LINQ를 사용하여 데이터를 쿼리할 수 있다

#### 커리큘럼

1. **01_properties.cs** - 프로퍼티
   - 프로퍼티 기본: get, set 접근자
   - 자동 프로퍼티 (auto-property)
   - 읽기 전용 프로퍼티
   - 프로퍼티 초기화
   - 계산된 프로퍼티
   - 프로퍼티 vs 필드
   - [선수 지식] 초급 과정 완료
   - [학습 목표] 프로퍼티를 사용하여 캡슐화를 구현할 수 있다

2. **02_inheritance.cs** - 상속
   - 클래스 상속: : 기호
   - base 키워드: 부모 클래스 접근
   - 메서드 오버라이딩: virtual, override
   - sealed 키워드: 상속 방지
   - 추상 클래스: abstract
   - 추상 메서드
   - [선수 지식] 01_properties.cs
   - [학습 목표] 상속을 활용하여 코드 재사용성을 높일 수 있다

3. **03_polymorphism.cs** - 다형성
   - 가상 메서드와 오버라이딩
   - 동적 바인딩
   - 인터페이스: interface 키워드
   - 인터페이스 구현: implicit, explicit
   - 다중 인터페이스 구현
   - [선수 지식] 02_inheritance.cs
   - [학습 목표] 다형성을 활용하여 유연한 코드를 작성할 수 있다

4. **04_generics.cs** - 제네릭
   - 제네릭 메서드: <T>
   - 제네릭 클래스
   - 제네릭 제약 조건: where T : class, new()
   - 제네릭 컬렉션 사용
   - 제네릭 vs object
   - [선수 지식] 03_polymorphism.cs
   - [학습 목표] 제네릭을 사용하여 타입 안전한 코드를 작성할 수 있다

5. **05_delegates.cs** - 델리게이트와 이벤트
   - 델리게이트 선언 및 사용
   - 델리게이트 인스턴스화
   - 멀티캐스트 델리게이트
   - 이벤트: event 키워드
   - 이벤트 구독 및 발생
   - Action과 Func 델리게이트
   - [선수 지식] 04_generics.cs
   - [학습 목표] 델리게이트와 이벤트를 사용하여 콜백을 구현할 수 있다

6. **06_lambda.cs** - 람다 표현식
   - 람다 표현식 기본: => 연산자
   - 람다와 델리게이트
   - 람다와 LINQ
   - 식 람다와 문 람다
   - 클로저 (closure)
   - [선수 지식] 05_delegates.cs
   - [학습 목표] 람다를 활용하여 간결한 코드를 작성할 수 있다

7. **07_linq.cs** - LINQ 기초
   - LINQ 쿼리 구문: from, where, select
   - LINQ 메서드 구문: Where, Select, OrderBy
   - 필터링: Where
   - 프로젝션: Select
   - 정렬: OrderBy, OrderByDescending
   - 그룹화: GroupBy
   - 집계: Count, Sum, Average, Max, Min
   - [선수 지식] 06_lambda.cs
   - [학습 목표] LINQ를 사용하여 데이터를 쿼리하고 변환할 수 있다

8. **08_exceptions.cs** - 예외 처리
   - try-catch 블록
   - finally 블록
   - throw로 예외 발생
   - 예외 타입 지정
   - 표준 예외 클래스: Exception, ArgumentException 등
   - 커스텀 예외 클래스
   - using 문: 리소스 관리
   - [선수 지식] 07_linq.cs
   - [학습 목표] 예외를 처리하여 안정적인 프로그램을 작성할 수 있다

9. **09_file_io.cs** - 파일 입출력
   - 파일 읽기/쓰기: File 클래스
   - StreamReader와 StreamWriter
   - FileStream: 바이너리 파일
   - 경로 처리: Path 클래스
   - 디렉토리 작업: Directory 클래스
   - JSON 처리: System.Text.Json
   - [선수 지식] 08_exceptions.cs
   - [학습 목표] 파일을 읽고 쓸 수 있다

10. **10_attributes.cs** - 어트리뷰트와 리플렉션
    - 어트리뷰트 사용: [AttributeName]
    - 내장 어트리뷰트: [Obsolete], [Serializable]
    - 커스텀 어트리뷰트 정의
    - 리플렉션: Type 클래스
    - 런타임 타입 정보 조회
    - [선수 지식] 09_file_io.cs
    - [학습 목표] 어트리뷰트와 리플렉션을 활용할 수 있다

#### C# 중급 특성 가이드라인
- **프로퍼티**: 필드보다 프로퍼티 사용 권장
- **인터페이스**: 다중 상속 대신 인터페이스 활용
- **LINQ**: 반복문보다 LINQ 사용 권장 (가독성)
- **예외 처리**: 적절한 예외 타입 사용, 예외 메시지 명확히
- **리소스 관리**: using 문으로 IDisposable 리소스 관리

### 고급 (Advanced)

#### 학습 목표
- 비동기 프로그래밍을 구현할 수 있다
- 고급 LINQ 기법을 활용할 수 있다
- 리플렉션과 동적 프로그래밍을 이해할 수 있다
- 성능 최적화 기법을 적용할 수 있다
- 디자인 패턴을 C#스럽게 구현할 수 있다

#### 커리큘럼

1. **01_async_await.cs** - 비동기 프로그래밍
   - async/await 키워드
   - Task와 Task<T>
   - 비동기 메서드 정의
   - await 사용
   - Task.Run: 백그라운드 작업
   - 비동기 메서드 체이닝
   - [선수 지식] 중급 과정 완료
   - [학습 목표] async/await를 사용하여 비동기 프로그램을 작성할 수 있다

2. **02_async_advanced.cs** - 비동기 프로그래밍 고급
   - Task.WhenAll, Task.WhenAny
   - CancellationToken: 작업 취소
   - ConfigureAwait: 데드락 방지
   - 비동기 스트림: IAsyncEnumerable (C# 8.0)
   - [선수 지식] 01_async_await.cs
   - [학습 목표] 복잡한 비동기 시나리오를 처리할 수 있다

3. **03_linq_advanced.cs** - LINQ 고급
   - 지연 실행 (deferred execution)
   - 즉시 실행 (immediate execution)
   - 쿼리 최적화
   - 커스텀 확장 메서드
   - IQueryable vs IEnumerable
   - [선수 지식] 02_async_advanced.cs
   - [학습 목표] LINQ를 효율적으로 활용할 수 있다

4. **04_reflection.cs** - 리플렉션 고급
   - Type 정보 조회: typeof(), GetType(), Type.GetType()
   - 어셈블리에서 타입 로드: Assembly.GetTypes()
   - 멤버 정보: MethodInfo, PropertyInfo, FieldInfo, ConstructorInfo
   - GetMethod(), GetProperty(), GetField()로 멤버 조회
   - 동적 인스턴스 생성: Activator.CreateInstance()
   - 제네릭 타입 인스턴스 생성: MakeGenericType()
   - 동적 메서드 호출: MethodInfo.Invoke()
   - 속성/필드 값 설정 및 조회: SetValue(), GetValue()
   - 어트리뷰트 조회: GetCustomAttributes(), Attribute.GetCustomAttribute()
   - 리플렉션 성능 고려사항: 캐싱 전략
   - [선수 지식] 03_linq_advanced.cs
   - [학습 목표] 리플렉션을 활용하여 동적 프로그래밍을 하고 성능을 고려할 수 있다

5. **05_dynamic.cs** - 동적 타입
   - dynamic 키워드: 런타임 타입 바인딩
   - dynamic vs object: 타입 안전성 차이
   - DLR (Dynamic Language Runtime): 동적 언어 런타임 이해
   - 동적 멤버 호출: 런타임에 메서드/속성 호출
   - ExpandoObject: 동적 속성 추가/제거
   - IDynamicMetaObjectProvider 인터페이스
   - 커스텀 동적 타입 구현
   - 동적 타입의 성능 영향 이해
   - [선수 지식] 04_reflection.cs
   - [학습 목표] 동적 타입을 적절히 활용하고 성능 트레이드오프를 이해할 수 있다

6. **06_expression_trees.cs** - 식 트리
   - Expression<T> 타입: 람다 표현식을 데이터로 표현
   - 식 트리 생성: Expression.Constant(), Expression.Parameter()
   - 이항 연산: Expression.Add(), Expression.Multiply()
   - 메서드 호출: Expression.Call()
   - 조건식: Expression.Conditional()
   - 식 트리 컴파일: Compile() 메서드로 델리게이트 생성
   - LINQ to SQL과 식 트리: IQueryable에서 SQL 변환
   - 식 트리 수정: ExpressionVisitor 패턴
   - [선수 지식] 05_dynamic.cs
   - [학습 목표] 식 트리를 이해하고 LINQ 공급자를 구현할 수 있다

7. **07_design_patterns.cs** - 디자인 패턴
   - 싱글톤 패턴: 스레드 안전한 구현, Lazy<T> 활용
   - 팩토리 패턴: 팩토리 메서드, 추상 팩토리, 단순 팩토리
   - 옵저버 패턴: 이벤트와 델리게이트 활용, IObservable<T> 인터페이스
   - 전략 패턴: 델리게이트와 람다 표현식 활용
   - 리포지토리 패턴: 데이터 접근 추상화, IRepository<T> 인터페이스
   - C# 특화 패턴: 의존성 주입 (DI), IServiceProvider, ServiceCollection
   - 옵션 패턴: IOptions<T>, 설정 관리
   - [선수 지식] 06_expression_trees.cs
   - [학습 목표] 디자인 패턴을 C#스럽게 구현하고 .NET 생태계 패턴을 활용할 수 있다

8. **08_memory_management.cs** - 메모리 관리
   - 가비지 컬렉션 이해: 세대별 GC (Gen 0, 1, 2)
   - GC 알고리즘: 마크 앤 스위프, 압축
   - GC.Collect(): 수동 GC 호출 (일반적으로 권장하지 않음)
   - IDisposable 패턴: Dispose() 메서드 구현
   - using 문: 자동 Dispose 호출, IDisposable 리소스 관리
   - using 선언 (C# 8.0): 스코프 종료 시 자동 Dispose
   - 메모리 프로파일링: dotMemory, PerfView 힙 분석
   - 약한 참조: WeakReference<T>, GC 대상이 될 수 있는 참조
   - 메모리 누수 방지: 이벤트 구독 해제, IDisposable 구현
   - [선수 지식] 07_design_patterns.cs
   - [학습 목표] 메모리를 효율적으로 관리하고 누수를 방지할 수 있다

9. **09_performance.cs** - 성능 최적화
   - 프로파일링: dotTrace CPU/메모리 프로파일링
   - PerfView: ETW 기반 성능 분석
   - StringBuilder vs string concatenation: 문자열 연결 성능 비교
   - String.Intern(): 문자열 풀 활용
   - 컬렉션 선택 최적화: List vs Array, Dictionary vs SortedDictionary
   - 초기 용량 설정: List/Array/Dictionary 생성자에 용량 지정
   - 캐싱 전략: MemoryCache, LRU 캐시 구현
   - 병렬 처리: Parallel.ForEach(), Parallel.Invoke()
   - PLINQ: AsParallel()로 쿼리 병렬화
   - [선수 지식] 08_memory_management.cs
   - [학습 목표] 프로파일링 도구를 사용하여 성능 병목을 찾고 최적화할 수 있다

10. **10_advanced_features.cs** - 고급 기능
    - nullable 참조 타입 (C# 8.0): #nullable enable, 참조 타입에 null 허용 표시
    - null-forgiving 연산자: ! 연산자
    - 패턴 매칭 고급 (C# 8.0+): switch 표현식, 패턴 가드
    - 타입 패턴, 상수 패턴, 속성 패턴, 관계 패턴
    - 레코드 타입 (C# 9.0): record 키워드, 불변 데이터 클래스
    - with 표현식: 레코드 복사 및 수정
    - init 접근자 (C# 9.0): 객체 초기화 전용 setter
    - 파일 스코프 네임스페이스 (C# 10.0): 파일 전체에 네임스페이스 적용
    - 전역 using 지시어: using global
    - 파일 로컬 타입: file 접근 한정자
    - [선수 지식] 09_performance.cs
    - [학습 목표] 최신 C# 기능을 활용하여 간결하고 안전한 코드를 작성할 수 있다

#### C# 고급 특성 가이드라인
- **비동기**: async/await 적절히 사용, ConfigureAwait 고려
- **LINQ**: 지연 실행 이해, 성능 고려
- **메모리**: IDisposable 패턴, using 문 활용
- **성능**: 프로파일링 후 최적화, 조기 최적화 지양
- **모던 C#**: 최신 C# 기능 활용, 레거시 코드와의 호환성 고려

## 🎯 학습 방법

1. **순차적 학습**: 각 레벨의 번호 순서대로 학습
2. **실습 중심**: 각 주제마다 직접 코드 작성 및 실행
3. **.NET 문서**: 공식 문서 적극 활용
4. **LINQ 활용**: 반복문보다 LINQ 사용 습관화
5. **프로젝트 적용**: 학습한 내용을 실제 프로젝트에 적용

## 📖 참고 자료

- [C# 공식 문서](https://docs.microsoft.com/dotnet/csharp/)
- [.NET 문서](https://docs.microsoft.com/dotnet/)
- [C# 가이드](https://docs.microsoft.com/dotnet/csharp/tour-of-csharp/)
- [LINQ 문서](https://docs.microsoft.com/dotnet/csharp/programming-guide/concepts/linq/)

## 🔧 개발 환경 설정

### 필수 도구
- .NET SDK (6.0 이상)
- IDE: Visual Studio, Visual Studio Code, Rider
- dotnet CLI

### 프로젝트 생성
```bash
# 새 콘솔 프로젝트 생성
dotnet new console -n MyProject

# 프로젝트 실행
dotnet run

# 프로젝트 빌드
dotnet build
```

### 권장 도구
- 린터: Roslyn Analyzers
- 포맷터: dotnet format
- 테스트 프레임워크: xUnit, NUnit, MSTest
- 프로파일러: dotTrace, PerfView

