# Shell Script (Bash) 학습 가이드

Shell Script (Bash)를 단계별로 학습하는 커리큘럼과 가이드입니다.

## 🐚 Shell Script 특성

### 언어 개요
- **타입**: 동적 타입, 스크립팅 언어
- **패러다임**: 절차적 프로그래밍
- **특징**: 시스템 자동화, 명령어 체이닝, 파이프라인
- **용도**: 시스템 관리, 자동화, DevOps, 배포 스크립트 등

### Shell Script 특유의 개념
- 파이프 (|): 명령어 연결
- 리다이렉션: >, >>, <
- 변수 확장: $변수명
- 명령어 치환: $(명령어)
- 함수와 스크립트
- 프로세스 관리

## 📚 학습 커리큘럼

### 초급 (Beginner)

#### 학습 목표
- Shell의 기본 개념을 이해한다
- 변수와 환경 변수를 사용할 수 있다
- 기본 명령어를 사용할 수 있다
- 조건문과 반복문을 사용할 수 있다

#### 커리큘럼

1. **01_hello_world.sh** - 첫 Shell 스크립트
   - 스크립트 기본 구조: #!/bin/bash
   - 실행 권한: chmod +x
   - echo 명령어: 출력
   - 주석: # 기호
   - [학습 목표] Shell 스크립트의 기본 구조를 이해하고 실행할 수 있다

2. **02_variables.sh** - 변수
   - 변수 할당: 변수명=값 (공백 없음)
   - 변수 사용: $변수명 또는 ${변수명}
   - 환경 변수: $HOME, $PATH, $USER
   - export: 환경 변수로 내보내기
   - 변수명 규칙: 대소문자 구분, 숫자로 시작 불가
   - [선수 지식] 01_hello_world.sh
   - [학습 목표] 변수를 선언하고 사용할 수 있다

3. **03_commands.sh** - 기본 명령어
   - ls: 파일 목록
   - cd: 디렉토리 이동
   - pwd: 현재 디렉토리
   - mkdir, rmdir: 디렉토리 생성/삭제
   - cp, mv, rm: 파일 복사/이동/삭제
   - cat, less, head, tail: 파일 내용 보기
   - [선수 지식] 02_variables.sh
   - [학습 목표] 기본 명령어를 사용할 수 있다

4. **04_redirection.sh** - 리다이렉션
   - 표준 출력 리다이렉션: > (덮어쓰기), >> (추가)
   - 표준 입력 리다이렉션: <
   - 표준 에러 리다이렉션: 2>
   - 파이프: | (명령어 연결)
   - [선수 지식] 03_commands.sh
   - [학습 목표] 리다이렉션과 파이프를 사용할 수 있다

5. **05_operators.sh** - 연산자
   - 산술 연산: $((표현식)) 또는 let
   - 비교 연산: [ 조건 ] 또는 [[ 조건 ]]
   - 파일 테스트: -f (파일), -d (디렉토리), -r (읽기 가능)
   - 논리 연산: &&, ||, !
   - [선수 지식] 04_redirection.sh
   - [학습 목표] 연산자를 사용할 수 있다

6. **06_conditionals.sh** - 조건문
   - if-then-fi: 기본 조건문
   - if-elif-else: 다중 조건
   - test 명령어: [ ] 또는 [[ ]]
   - case-esac: switch와 유사
   - [선수 지식] 05_operators.sh
   - [학습 목표] 조건에 따라 다른 코드를 실행할 수 있다

7. **07_loops.sh** - 반복문
   - for 루프: for 변수 in 목록
   - C 스타일 for: for ((i=1; i<=10; i++))
   - while 루프: while [ 조건 ]
   - until 루프: until [ 조건 ]
   - break와 continue
   - [선수 지식] 06_conditionals.sh
   - [학습 목표] 반복 작업을 자동화할 수 있다

8. **08_functions.sh** - 함수
   - 함수 정의: function_name() { }
   - 함수 호출: function_name
   - 매개변수: $1, $2, $@, $#
   - 반환값: return (0-255)
   - [선수 지식] 07_loops.sh
   - [학습 목표] 함수를 정의하고 사용할 수 있다

9. **09_arrays.sh** - 배열
   - 배열 선언: array=(값1 값2 값3)
   - 배열 접근: ${array[인덱스]}
   - 배열 길이: ${#array[@]}
   - 배열 순회: for item in "${array[@]}"
   - [선수 지식] 08_functions.sh
   - [학습 목표] 배열을 사용할 수 있다

10. **10_strings.sh** - 문자열 처리
    - 문자열 길이: ${#변수}
    - 문자열 자르기: ${변수:시작:길이}
    - 문자열 치환: ${변수/패턴/치환}
    - 문자열 검색: grep, sed
    - [선수 지식] 09_arrays.sh
    - [학습 목표] 문자열을 처리할 수 있다

11. **11_file_operations.sh** - 파일 작업
    - 파일 읽기: while read line
    - 파일 쓰기: >, >>
    - 파일 존재 확인: [ -f 파일명 ]
    - 파일 권한: chmod
    - [선수 지식] 10_strings.sh
    - [학습 목표] 파일을 읽고 쓸 수 있다

#### Shell Script 초급 특성 가이드라인
- **공백 주의**: 변수 할당 시 공백 없음 (변수=값)
- **따옴표**: 변수 확장 시 "$변수" 사용 (공백 처리)
- **실행 권한**: chmod +x로 실행 권한 부여
- **에러 처리**: set -e로 에러 시 중단

### 중급 (Intermediate)

#### 학습 목표
- 고급 문자열 처리를 할 수 있다
- 정규표현식을 사용할 수 있다
- 프로세스를 관리할 수 있다
- 신호를 처리할 수 있다
- 스크립트를 디버깅할 수 있다

#### 커리큘럼

1. **01_advanced_strings.sh** - 고급 문자열 처리
   - 패턴 매칭: ${변수#패턴}, ${변수##패턴}
   - 문자열 제거: ${변수%패턴}, ${변수%%패턴}
   - 기본값 설정: ${변수:-기본값}
   - 변수 존재 확인: ${변수:+값}
   - [선수 지식] 초급 과정 완료
   - [학습 목표] 고급 문자열 조작을 할 수 있다

2. **02_regex.sh** - 정규표현식
   - grep: 패턴 검색
   - sed: 스트림 편집
   - awk: 텍스트 처리
   - 정규표현식 기본: ., *, +, ?, []
   - [선수 지식] 01_advanced_strings.sh
   - [학습 목표] 정규표현식을 사용하여 텍스트를 처리할 수 있다

3. **03_sed.sh** - sed 고급
   - sed 기본: s/패턴/치환/
   - 여러 치환: -e 옵션
   - 파일 편집: -i 옵션
   - 삭제, 삽입, 변환
   - [선수 지식] 02_regex.sh
   - [학습 목표] sed로 텍스트를 편집할 수 있다

4. **04_awk.sh** - awk 고급
   - awk 기본: awk '{print $1}'
   - 필드 구분자: -F 옵션
   - 패턴과 액션
   - 내장 변수: NR, NF, FS, OFS
   - [선수 지식] 03_sed.sh
   - [학습 목표] awk로 데이터를 처리할 수 있다

5. **05_processes.sh** - 프로세스 관리
   - 백그라운드 실행: &
   - jobs: 작업 목록
   - fg, bg: 포그라운드/백그라운드 전환
   - 프로세스 종료: kill, killall
   - 프로세스 상태: ps, top
   - [선수 지식] 04_awk.sh
   - [학습 목표] 프로세스를 관리할 수 있다

6. **06_signals.sh** - 신호 처리
   - trap: 신호 캐치
   - 주요 신호: SIGINT (Ctrl+C), SIGTERM
   - 정리 작업: EXIT 트랩
   - [선수 지식] 05_processes.sh
   - [학습 목표] 신호를 처리하여 안전하게 종료할 수 있다

7. **07_command_substitution.sh** - 명령어 치환
   - $(명령어): 명령어 결과를 변수에
   - `명령어`: 백틱 (구식 방법)
   - 중첩 명령어 치환
   - [선수 지식] 06_signals.sh
   - [학습 목표] 명령어 결과를 활용할 수 있다

8. **08_input_output.sh** - 입출력 고급
   - read: 사용자 입력
   - read -p: 프롬프트와 함께 입력
   - here document: <<EOF
   - here string: <<< 문자열
   - [선수 지식] 07_command_substitution.sh
   - [학습 목표] 다양한 입출력 방법을 사용할 수 있다

9. **09_debugging.sh** - 디버깅
   - set -x: 명령어 추적
   - set -e: 에러 시 중단
   - set -u: 정의되지 않은 변수 사용 시 에러
   - bash -x: 스크립트 디버깅 모드
   - [선수 지식] 08_input_output.sh
   - [학습 목표] 스크립트를 디버깅할 수 있다

10. **10_error_handling.sh** - 에러 처리
    - 종료 코드: $?
    - 에러 체크: if [ $? -ne 0 ]
    - set -e: 자동 에러 처리
    - trap ERR: 에러 트랩
    - [선수 지식] 09_debugging.sh
    - [학습 목표] 에러를 적절히 처리할 수 있다

#### Shell Script 중급 특성 가이드라인
- **정규표현식**: grep, sed, awk 활용
- **에러 처리**: 종료 코드 확인, set -e 사용
- **디버깅**: set -x로 명령어 추적
- **안전성**: 따옴표 사용, 변수 검증

### 고급 (Advanced)

#### 학습 목표
- 고급 스크립팅 기법을 활용할 수 있다
- 시스템 관리 작업을 자동화할 수 있다
- 배포 스크립트를 작성할 수 있다
- 로깅과 모니터링을 구현할 수 있다

#### 커리큘럼

1. **01_advanced_scripting.sh** - 고급 스크립팅
   - 함수 라이브러리: source 또는 .
   - 스크립트 인자: getopts로 옵션 파싱
   - 환경 설정: .bashrc, .bash_profile
   - [선수 지식] 중급 과정 완료
   - [학습 목표] 고급 스크립팅 기법을 활용할 수 있다

2. **02_system_administration.sh** - 시스템 관리
   - 사용자 관리: useradd, usermod
   - 권한 관리: chmod, chown
   - 서비스 관리: systemctl
   - 로그 관리: logrotate
   - [선수 지식] 01_advanced_scripting.sh
   - [학습 목표] 시스템 관리 작업을 자동화할 수 있다

3. **03_backup_scripts.sh** - 백업 스크립트
   - 파일 백업: tar, rsync
   - 데이터베이스 백업: mysqldump, pg_dump
   - 백업 스케줄링: cron
   - 백업 검증
   - [선수 지식] 02_system_administration.sh
   - [학습 목표] 백업 스크립트를 작성할 수 있다

4. **04_deployment.sh** - 배포 스크립트
   - 코드 배포: git pull, scp
   - 서비스 재시작: systemctl restart
   - 롤백 전략
   - 배포 검증
   - [선수 지식] 03_backup_scripts.sh
   - [학습 목표] 배포 프로세스를 자동화할 수 있다

5. **05_monitoring.sh** - 모니터링
   - 시스템 리소스: df, free, top
   - 로그 모니터링: tail -f
   - 알림: mail, curl로 웹훅
   - [선수 지식] 04_deployment.sh
   - [학습 목표] 모니터링 스크립트를 작성할 수 있다

6. **06_networking.sh** - 네트워킹
   - 네트워크 테스트: ping, curl, wget
   - 포트 확인: netstat, ss
   - SSH 자동화: ssh-keygen, ssh-copy-id
   - [선수 지식] 05_monitoring.sh
   - [학습 목표] 네트워크 작업을 자동화할 수 있다

7. **07_parallel_processing.sh** - 병렬 처리
   - xargs -P: 병렬 실행
   - GNU parallel: 고급 병렬 처리
   - 백그라운드 작업 관리
   - [선수 지식] 06_networking.sh
   - [학습 목표] 병렬 처리를 활용하여 성능을 향상시킬 수 있다

8. **08_configuration_management.sh** - 설정 관리
   - 설정 파일 파싱
   - 환경별 설정: dev, staging, prod
   - 설정 검증
   - [선수 지식] 07_parallel_processing.sh
   - [학습 목표] 설정을 관리하는 스크립트를 작성할 수 있다

9. **09_testing.sh** - 테스트
   - 스크립트 테스트 전략
   - 모킹: 명령어 대체
   - 테스트 프레임워크: shunit2, bats
   - [선수 지식] 08_configuration_management.sh
   - [학습 목표] 스크립트를 테스트할 수 있다

10. **10_best_practices.sh** - 베스트 프랙티스
    - 스크립트 구조화
    - 문서화: 주석과 help 함수
    - 포팅 가능성: POSIX 호환
    - 보안: 입력 검증, 권한 확인
    - [선수 지식] 09_testing.sh
    - [학습 목표] 견고하고 유지보수 가능한 스크립트를 작성할 수 있다

#### Shell Script 고급 특성 가이드라인
- **자동화**: 반복 작업 자동화
- **에러 처리**: 견고한 에러 처리
- **보안**: 입력 검증, 권한 확인
- **문서화**: 명확한 주석과 help

## 🎯 학습 방법

1. **순차적 학습**: 각 레벨의 번호 순서대로 학습
2. **실습 중심**: 실제 시스템에서 스크립트 실행
3. **자동화**: 반복 작업을 스크립트로 변환
4. **에러 처리**: 다양한 상황 테스트
5. **실전 적용**: 실제 프로젝트에 적용

## 📖 참고 자료

- [Bash 매뉴얼](https://www.gnu.org/software/bash/manual/)
- [Advanced Bash-Scripting Guide](https://tldp.org/LDP/abs/html/)
- [ShellCheck](https://www.shellcheck.net/)

## 🔧 개발 환경 설정

### 필수 도구
- Bash (Linux/macOS 기본 포함)
- Windows: Git Bash, WSL, 또는 Cygwin

### 스크립트 실행
```bash
# 실행 권한 부여
chmod +x script.sh

# 실행
./script.sh

# 또는
bash script.sh
```

### 권장 도구
- 린터: ShellCheck
- 텍스트 에디터: VS Code, vim, nano

