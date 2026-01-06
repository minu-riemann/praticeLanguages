# C 언어 빌드 및 실행 환경 설정 가이드

## 개요

- **언어 버전**: C11/C17 표준
- **지원 플랫폼**: Windows, Linux, macOS
- **필수 요구사항**: C 컴파일러 (GCC, Clang, MSVC)

## Windows 환경 설정

### 설치 방법

#### 방법 1: MinGW-w64 사용 (권장)
1. [MSYS2 공식 웹사이트](https://www.msys2.org/)에서 설치 프로그램 다운로드
2. 설치 프로그램 실행 및 기본 설정으로 설치
3. MSYS2 터미널에서 다음 명령 실행:
```bash
pacman -Syu
pacman -S mingw-w64-x86_64-gcc
pacman -S mingw-w64-x86_64-make
```

#### 방법 2: Chocolatey 사용
```powershell
choco install mingw
```

#### 방법 3: Visual Studio Build Tools 사용
1. [Visual Studio Build Tools](https://visualstudio.microsoft.com/downloads/) 다운로드
2. "C++ 빌드 도구" 워크로드 선택하여 설치
3. MSVC 컴파일러 사용 가능

### 환경 변수 설정

MinGW-w64 사용 시:
- PATH에 `C:\msys64\mingw64\bin` 추가

Visual Studio 사용 시:
- Visual Studio Developer Command Prompt 사용 권장

### 컴파일/빌드 방법

#### GCC 사용:
```powershell
# 기본 컴파일
gcc hello.c -o hello.exe

# 디버그 빌드
gcc -g hello.c -o hello.exe

# 릴리스 빌드 (최적화)
gcc -O2 hello.c -o hello.exe

# 경고 및 표준 준수
gcc -Wall -Wextra -std=c11 hello.c -o hello.exe
```

#### MSVC 사용:
```powershell
# Developer Command Prompt에서
cl hello.c

# 디버그 빌드
cl /Zi hello.c

# 릴리스 빌드
cl /O2 hello.c
```

### 실행 방법

```powershell
# 실행 파일 실행
.\hello.exe
```

### 문제 해결

#### 문제: 'gcc'은(는) 내부 또는 외부 명령이 아닙니다
**해결 방법:**
- MinGW-w64 설치 확인
- PATH 환경 변수에 `C:\msys64\mingw64\bin` 추가
- PowerShell 재시작

## Linux 환경 설정

### 설치 방법

#### Ubuntu/Debian 계열:
```bash
sudo apt update
sudo apt install build-essential
sudo apt install gcc
```

#### CentOS/RHEL/Fedora 계열:
```bash
# Fedora
sudo dnf install gcc make

# CentOS/RHEL
sudo yum install gcc make
```

#### Arch Linux 계열:
```bash
sudo pacman -S base-devel
sudo pacman -S gcc
```

### 환경 변수 설정

일반적으로 추가 설정 불필요 (패키지 매니저가 자동 설정)

### 컴파일/빌드 방법

```bash
# 기본 컴파일
gcc hello.c -o hello

# 디버그 빌드
gcc -g hello.c -o hello

# 릴리스 빌드
gcc -O2 hello.c -o hello

# 경고 및 표준 준수
gcc -Wall -Wextra -std=c11 hello.c -o hello

# Make 사용
make
```

### 실행 방법

```bash
# 실행 파일 실행
./hello
```

### 문제 해결

#### 문제: 명령을 찾을 수 없음
**해결 방법:**
- 설치 확인: `gcc --version`
- 패키지 재설치

## macOS 환경 설정

### 설치 방법

#### 방법 1: Xcode Command Line Tools 사용 (권장)
```bash
xcode-select --install
```

#### 방법 2: Homebrew 사용
```bash
brew install gcc
```

### 환경 변수 설정

일반적으로 추가 설정 불필요

### 컴파일/빌드 방법

```bash
# 기본 컴파일
gcc hello.c -o hello

# 또는 clang 사용
clang hello.c -o hello

# 디버그 빌드
gcc -g hello.c -o hello

# 릴리스 빌드
gcc -O2 hello.c -o hello
```

### Apple Silicon (M1/M2) 지원

```bash
# 네이티브 컴파일
gcc hello.c -o hello

# x86_64 호환성 (Rosetta 2)
arch -x86_64 gcc hello.c -o hello
```

### 실행 방법

```bash
./hello
```

### 문제 해결

#### 문제: Command Line Tools 설치 필요
**해결 방법:**
- `xcode-select --install` 실행
- 또는 Xcode 전체 설치

## 기본 사용법

### Hello World 예제

```c
// hello.c
#include <stdio.h>

int main() {
    printf("Hello, World!\n");
    return 0;
}
```

```bash
# 컴파일
gcc hello.c -o hello

# 실행
./hello  # Linux/macOS
hello.exe  # Windows
```

### 기본 명령어

```bash
# 버전 확인
gcc --version

# 컴파일 옵션 확인
gcc --help

# 표준 라이브러리 링크
gcc hello.c -o hello -lm  # 수학 라이브러리
```

## 의존성 관리

C 언어는 표준 라이브러리 외에 외부 라이브러리 사용 시:

```bash
# 라이브러리 설치 (예: Ubuntu)
sudo apt install lib[라이브러리명]-dev

# 컴파일 시 링크
gcc hello.c -o hello -l[라이브러리명]
```

## IDE 및 에디터 설정

### 추천 IDE/에디터

- **VS Code**: C/C++ 확장 프로그램 설치
- **Code::Blocks**: 무료 C/C++ IDE
- **CLion**: JetBrains의 C/C++ IDE
- **Vim/Neovim**: ctags, YouCompleteMe 플러그인

### VS Code 설정 예시

1. VS Code 설치
2. C/C++ 확장 프로그램 설치
3. `.vscode/tasks.json` 생성:
```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "build",
            "type": "shell",
            "command": "gcc",
            "args": [
                "${file}",
                "-o",
                "${fileDirname}/${fileBasenameNoExtension}",
                "-Wall",
                "-Wextra",
                "-std=c11"
            ],
            "group": {
                "kind": "build",
                "isDefault": true
            }
        }
    ]
}
```

## 문제 해결

### 일반적인 오류

#### 오류 1: undefined reference
**원인**: 라이브러리 링크 누락
**해결**: `-l[라이브러리명]` 옵션 추가

#### 오류 2: segmentation fault
**원인**: 메모리 접근 오류
**해결**: 디버거 사용 (`gdb`), 포인터 검사

#### 오류 3: warning: implicit declaration
**원인**: 헤더 파일 누락
**해결**: 필요한 `#include` 추가

### 플랫폼별 주의사항

- **Windows**: 경로 구분자 (`\` vs `/`), 줄바꿈 문자
- **Linux**: 권한 문제, 라이브러리 경로
- **macOS**: 코드 서명 (일부 경우)

## 참고 자료

- C 표준 문서: ISO/IEC 9899
- GCC 문서: https://gcc.gnu.org/onlinedocs/
- C 언어 튜토리얼: https://en.cppreference.com/w/c

## 업데이트 이력

- 2024-01-XX: 초기 버전 작성

