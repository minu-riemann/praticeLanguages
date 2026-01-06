# R 언어 학습 가이드

R 프로그래밍 언어를 단계별로 학습하는 커리큘럼과 가이드입니다.

## 📊 R 언어 특성

### 언어 개요
- **타입**: 동적 타입 언어, 인터프리터 언어
- **패러다임**: 함수형 프로그래밍, 벡터 연산 중심
- **특징**: 통계 분석, 데이터 시각화, 벡터화 연산, 풍부한 통계 패키지
- **용도**: 통계 분석, 데이터 과학, 머신러닝, 데이터 시각화, 생물정보학 등

### R 특유의 개념
- 벡터화 연산: 요소별 연산
- 데이터 프레임: 테이블 형태 데이터 구조
- 팩터 (Factor): 범주형 데이터
- 리스트: 다양한 타입을 담는 컬렉션
- apply 계열 함수: 함수형 프로그래밍
- tidyverse: 현대적 R 패키지 생태계

## 📚 학습 커리큘럼

### 초급 (Beginner)

#### 학습 목표
- R의 기본 문법과 구조를 이해한다
- 벡터와 데이터 구조를 다룰 수 있다
- 데이터를 읽고 쓸 수 있다
- 기본적인 통계 분석을 수행할 수 있다

#### 커리큘럼

1. **01_hello_world.R** - 첫 R 프로그램
   - R 프로그램 기본 구조
   - RStudio 또는 R 콘솔 사용
   - print() 함수
   - 주석: # 기호
   - [학습 목표] R 프로그램의 기본 구조를 이해하고 실행할 수 있다

2. **02_variables.R** - 변수와 기본 개념
   - 변수 할당: <- 또는 = 연산자
   - 변수명 규칙 (점 허용, camelCase 또는 snake_case)
   - 변수 출력: 변수명만 입력
   - ls(): 변수 목록 확인
   - rm(): 변수 삭제
   - [선수 지식] 01_hello_world.R
   - [학습 목표] 변수를 선언하고 값을 저장할 수 있다

3. **03_data_types.R** - 자료형
   - 기본 자료형: numeric, integer, character, logical, complex
   - 타입 확인: class(), typeof(), is.numeric()
   - 타입 변환: as.numeric(), as.character(), as.logical()
   - 특수 값: NA (결측값), NULL, Inf, NaN
   - [선수 지식] 02_variables.R
   - [학습 목표] 각 자료형의 특성을 이해하고 적절히 사용할 수 있다

4. **04_vectors.R** - 벡터
   - 벡터 생성: c() 함수
   - 벡터 연산: 요소별 연산 (벡터화)
   - 벡터 인덱싱: [ ] 연산자
   - 벡터 슬라이싱: 범위 선택
   - 논리 인덱싱: 조건으로 요소 선택
   - 벡터 함수: length(), names(), sort()
   - [선수 지식] 03_data_types.R
   - [학습 목표] 벡터를 생성하고 조작할 수 있다

5. **05_matrices.R** - 행렬
   - 행렬 생성: matrix() 함수
   - 행렬 인덱싱: [행, 열]
   - 행렬 연산: 행렬 곱셈 (%*%)
   - 행/열 이름: rownames(), colnames()
   - 행렬 함수: dim(), nrow(), ncol()
   - [선수 지식] 04_vectors.R
   - [학습 목표] 행렬을 생성하고 연산할 수 있다

6. **06_arrays_lists.R** - 배열과 리스트
   - 배열: array() 함수, 다차원 데이터
   - 리스트: list() 함수, 다양한 타입 저장
   - 리스트 접근: [[ ]] 또는 $ 연산자
   - 리스트 요소 추가/수정
   - [선수 지식] 05_matrices.R
   - [학습 목표] 배열과 리스트를 사용할 수 있다

7. **07_data_frames.R** - 데이터 프레임
   - 데이터 프레임 생성: data.frame()
   - 데이터 프레임 접근: $, [ ], [[ ]]
   - 데이터 프레임 조작: subset(), merge()
   - 데이터 프레임 함수: head(), tail(), str(), summary()
   - [선수 지식] 06_arrays_lists.R
   - [학습 목표] 데이터 프레임을 생성하고 조작할 수 있다

8. **08_factors.R** - 팩터
   - 팩터 생성: factor() 함수
   - 팩터 레벨: levels()
   - 팩터 순서: ordered factor
   - 팩터 변환: as.factor(), as.character()
   - [선수 지식] 07_data_frames.R
   - [학습 목표] 범주형 데이터를 팩터로 표현할 수 있다

9. **09_operators.R** - 연산자
   - 산술 연산자: +, -, *, /, %%, %/%, ^
   - 비교 연산자: ==, !=, <, >, <=, >=
   - 논리 연산자: &, |, !, &&, ||
   - 할당 연산자: <-, =, <<-
   - [선수 지식] 08_factors.R
   - [학습 목표] 다양한 연산자를 사용할 수 있다

10. **10_conditionals_loops.R** - 조건문과 반복문
    - if-else 문
    - ifelse() 함수: 벡터화된 조건문
    - for 루프: for (변수 in 범위)
    - while 루프
    - break와 next (continue)
    - [선수 지식] 09_operators.R
    - [학습 목표] 조건문과 반복문으로 프로그램 흐름을 제어할 수 있다

11. **11_functions.R** - 함수
    - 함수 정의: function() 키워드
    - 함수 매개변수: 기본값 설정
    - 반환값: return() 또는 마지막 표현식
    - 함수 스코프: 전역/지역 변수
    - [선수 지식] 10_conditionals_loops.R
    - [학습 목표] 함수를 정의하고 사용할 수 있다

12. **12_file_io.R** - 파일 입출력
    - CSV 읽기: read.csv(), read.csv2()
    - CSV 쓰기: write.csv()
    - 텍스트 파일: readLines(), writeLines()
    - R 데이터 저장: save(), load()
    - [선수 지식] 11_functions.R
    - [학습 목표] 파일을 읽고 쓸 수 있다

#### R 초급 특성 가이드라인
- **벡터화**: 반복문보다 벡터 연산 사용
- **데이터 프레임**: 테이블 데이터의 핵심 구조
- **결측값**: NA 처리 방법 이해
- **R 스타일**: <- 할당 연산자 선호

### 중급 (Intermediate)

#### 학습 목표
- apply 계열 함수를 활용할 수 있다
- 데이터 조작과 변환을 할 수 있다
- 통계 분석을 수행할 수 있다
- 데이터 시각화를 할 수 있다

#### 커리큘럼

1. **01_apply_functions.R** - apply 계열 함수
   - apply(): 행렬에 함수 적용
   - lapply(): 리스트에 함수 적용
   - sapply(): 간소화된 결과
   - vapply(): 타입 안전한 적용
   - mapply(): 여러 벡터에 함수 적용
   - tapply(): 그룹별 함수 적용
   - [선수 지식] 초급 과정 완료
   - [학습 목표] apply 계열 함수로 함수형 프로그래밍을 할 수 있다

2. **02_data_manipulation.R** - 데이터 조작
   - 데이터 선택: subset()
   - 데이터 정렬: order(), sort()
   - 데이터 집계: aggregate()
   - 데이터 병합: merge(), cbind(), rbind()
   - 중복 제거: unique(), duplicated()
   - [선수 지식] 01_apply_functions.R
   - [학습 목표] 데이터를 조작하고 변환할 수 있다

3. **03_dplyr.R** - dplyr 패키지
   - dplyr 설치 및 로드: library(dplyr)
   - filter(): 행 필터링
   - select(): 열 선택
   - mutate(): 새 변수 생성
   - arrange(): 정렬
   - summarize(): 집계
   - 파이프 연산자: %>%
   - [선수 지식] 02_data_manipulation.R
   - [학습 목표] dplyr로 데이터를 효율적으로 조작할 수 있다

4. **04_statistics.R** - 통계 분석
   - 기술 통계: mean(), median(), sd(), var()
   - 상관 분석: cor(), cov()
   - t-검정: t.test()
   - 카이제곱 검정: chisq.test()
   - 회귀 분석: lm() 함수
   - [선수 지식] 03_dplyr.R
   - [학습 목표] 기본적인 통계 분석을 수행할 수 있다

5. **05_visualization.R** - 데이터 시각화
   - 기본 그래프: plot(), hist(), boxplot()
   - ggplot2 패키지: library(ggplot2)
   - ggplot() 함수: 레이어 구조
   - geom_point(), geom_line(), geom_bar()
   - aes(): 미적 매핑
   - facet_wrap(), facet_grid(): 패싯
   - [선수 지식] 04_statistics.R
   - [학습 목표] 데이터를 시각화할 수 있다

6. **06_string_manipulation.R** - 문자열 처리
   - stringr 패키지: library(stringr)
   - str_detect(): 패턴 매칭
   - str_extract(), str_extract_all(): 추출
   - str_replace(), str_replace_all(): 치환
   - str_split(): 분할
   - 정규표현식 활용
   - [선수 지식] 05_visualization.R
   - [학습 목표] 문자열을 처리하고 정규표현식을 사용할 수 있다

7. **07_dates_times.R** - 날짜와 시간
   - Date 클래스: as.Date()
   - POSIXct, POSIXlt: 날짜시간
   - lubridate 패키지: library(lubridate)
   - 날짜 파싱: ymd(), mdy(), dmy()
   - 날짜 연산: 날짜 차이 계산
   - [선수 지식] 06_string_manipulation.R
   - [학습 목표] 날짜와 시간 데이터를 처리할 수 있다

8. **08_packages.R** - 패키지 관리
   - 패키지 설치: install.packages()
   - 패키지 로드: library(), require()
   - 패키지 정보: packageDescription()
   - CRAN 패키지 검색
   - [선수 지식] 07_dates_times.R
   - [학습 목표] 패키지를 설치하고 사용할 수 있다

9. **09_control_structures.R** - 제어 구조 고급
   - switch() 함수
   - repeat 루프
   - 중첩 루프
   - 조건부 실행 패턴
   - [선수 지식] 08_packages.R
   - [학습 목표] 복잡한 제어 구조를 사용할 수 있다

10. **10_functions_advanced.R** - 함수 고급
    - 클로저: 함수 내부 함수
    - 함수를 반환하는 함수
    - ... 매개변수: 가변 인자
    - 함수 환경: 환경 이해
    - [선수 지식] 09_control_structures.R
    - [학습 목표] 고급 함수 기법을 활용할 수 있다

#### R 중급 특성 가이드라인
- **tidyverse**: 현대적 R 패키지 생태계 활용
- **벡터화**: 반복문보다 벡터 연산과 apply 함수
- **데이터 파이프라인**: %>% 연산자로 체이닝
- **함수형**: apply 계열 함수 적극 활용

### 고급 (Advanced)

#### 학습 목표
- 고급 데이터 조작을 할 수 있다
- 머신러닝 모델을 구축할 수 있다
- R 패키지를 개발할 수 있다
- 성능 최적화를 할 수 있다

#### 커리큘럼

1. **01_advanced_dplyr.R** - dplyr 고급
   - group_by(): 그룹화
   - window 함수: lag(), lead(), cumsum()
   - across(): 여러 열에 함수 적용
   - case_when(): 복잡한 조건문
   - [선수 지식] 중급 과정 완료
   - [학습 목표] 복잡한 데이터 변환을 수행할 수 있다

2. **02_tidyr.R** - tidyr 패키지
   - gather(), spread(): 데이터 형태 변환
   - pivot_longer(), pivot_wider(): 현대적 방법
   - separate(), unite(): 열 분할/결합
   - [선수 지식] 01_advanced_dplyr.R
   - [학습 목표] 데이터를 tidy 형태로 변환할 수 있다

3. **03_machine_learning.R** - 머신러닝
   - caret 패키지: library(caret)
   - 데이터 분할: createDataPartition()
   - 교차 검증: trainControl()
   - 모델 학습: train()
   - 예측: predict()
   - 모델 평가: confusionMatrix()
   - [선수 지식] 02_tidyr.R
   - [학습 목표] 머신러닝 모델을 구축하고 평가할 수 있다

4. **04_advanced_visualization.R** - 고급 시각화
   - ggplot2 고급: 테마, 스케일
   - 인터랙티브 시각화: plotly
   - 지도 시각화: leaflet, maps
   - [선수 지식] 03_machine_learning.R
   - [학습 목표] 고급 시각화를 만들 수 있다

5. **05_performance.R** - 성능 최적화
   - 벡터화 최적화
   - data.table 패키지: 고성능 데이터 조작
   - 병렬 처리: parallel 패키지
   - 프로파일링: Rprof()
   - [선수 지식] 04_advanced_visualization.R
   - [학습 목표] 성능 병목을 찾고 최적화할 수 있다

6. **06_package_development.R** - 패키지 개발
   - 패키지 구조: DESCRIPTION, NAMESPACE
   - 함수 문서화: roxygen2
   - 패키지 빌드: devtools::build()
   - 패키지 테스트: testthat
   - [선수 지식] 05_performance.R
   - [학습 목표] 재사용 가능한 R 패키지를 만들 수 있다

7. **07_shiny.R** - Shiny 웹 앱 (선택)
   - Shiny 패키지: library(shiny)
   - UI와 Server 함수
   - 반응형 프로그래밍
   - [선수 지식] 06_package_development.R
   - [학습 목표] 인터랙티브 웹 앱을 만들 수 있다

8. **08_rmarkdown.R** - R Markdown
   - R Markdown 문서 작성
   - 코드 청크: ```{r}
   - 문서 렌더링: render()
   - HTML, PDF, Word 출력
   - [선수 지식] 07_shiny.R
   - [학습 목표] 재현 가능한 분석 문서를 만들 수 있다

9. **09_big_data.R** - 빅데이터 처리
   - sparklyr: Spark와 R 연동
   - 데이터베이스 연동: DBI 패키지
   - [선수 지식] 08_rmarkdown.R
   - [학습 목표] 대규모 데이터를 처리할 수 있다

10. **10_best_practices.R** - 베스트 프랙티스
    - R 코딩 스타일
    - 프로젝트 구조
    - 버전 관리: Git과 R
    - 재현 가능한 연구
    - [선수 지식] 09_big_data.R
    - [학습 목표] R다운 코드를 작성하고 프로젝트를 관리할 수 있다

#### R 고급 특성 가이드라인
- **tidyverse**: 현대적 R 생태계 활용
- **재현성**: R Markdown으로 재현 가능한 분석
- **성능**: data.table, 벡터화 활용
- **패키지**: 커뮤니티 패키지 적극 활용

## 🎯 학습 방법

1. **순차적 학습**: 각 레벨의 번호 순서대로 학습
2. **실습 중심**: 각 주제마다 실제 데이터로 실습
3. **RStudio 활용**: IDE 기능 적극 활용
4. **데이터 중심**: 실제 데이터셋으로 연습
5. **패키지 활용**: CRAN 패키지 적극 활용

## 📖 참고 자료

- [R 공식 문서](https://www.r-project.org/)
- [R for Data Science](https://r4ds.had.co.nz/)
- [CRAN](https://cran.r-project.org/)

## 🔧 개발 환경 설정

### 필수 도구
- R 설치 (최신 버전)
- RStudio (권장 IDE)

### 패키지 설치
```r
# 패키지 설치
install.packages("패키지명")

# 패키지 로드
library(패키지명)
```

### 권장 패키지
- tidyverse: 데이터 과학 패키지 모음
- ggplot2: 시각화
- dplyr: 데이터 조작
- caret: 머신러닝

