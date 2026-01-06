# C++ 언어 빌드 및 실행 환경 설정 가이드

## 개요

- **언어 버전**: C++11/C++14/C++17/C++20 표준
- **지원 플랫폼**: Windows, Linux, macOS
- **필수 요구사항**: C++ 컴파일러 (GCC, Clang, MSVC)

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

#### 방법 3: Visual Studio 사용
1. [Visual Studio Community](https://visualstudio.microsoft.com/) 다운로드
2. "C++를 사용한 데스크톱 개발" 워크로드 선택하여 설치
3. MSVC 컴파일러 및 IDE 사용 가능

### 환경 변수 설정

MinGW-w64 사용 시:
- PATH에 `C:\msys64\mingw64\bin` 추가

Visual Studio 사용 시:
- Visual Studio Developer Command Prompt 사용 권장

### 컴파일/빌드 방법

#### GCC 사용:
```powershell
# 기본 컴파일
g++ hello.cpp -o hello.exe

# C++17 표준 사용
g++ -std=c++17 hello.cpp -o hello.exe

# 디버그 빌드
g++ -g hello.cpp -o hello.exe

# 릴리스 빌드 (최적화)
g++ -O2 hello.cpp -o hello.exe

# 경고 및 표준 준수
g++ -Wall -Wextra -std=c++17 hello.cpp -o hello.exe
```

#### MSVC 사용:
```powershell
# Developer Command Prompt에서
cl /EHsc hello.cpp

# C++17 표준
cl /EHsc /std:c++17 hello.cpp

# 디버그 빌드
cl /Zi /EHsc hello.cpp

# 릴리스 빌드
cl /O2 /EHsc hello.cpp
```

### 실행 방법

```powershell
.\hello.exe
```

### 문제 해결

#### 문제: 'g++'은(는) 내부 또는 외부 명령이 아닙니다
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
sudo apt install g++
```

#### CentOS/RHEL/Fedora 계열:
```bash
# Fedora
sudo dnf install gcc-c++ make

# CentOS/RHEL
sudo yum install gcc-c++ make
```

#### Arch Linux 계열:
```bash
sudo pacman -S base-devel
sudo pacman -S gcc
```

### 환경 변수 설정

일반적으로 추가 설정 불필요

### 컴파일/빌드 방법

```bash
# 기본 컴파일
g++ hello.cpp -o hello

# C++17 표준 사용
g++ -std=c++17 hello.cpp -o hello

# 디버그 빌드
g++ -g hello.cpp -o hello

# 릴리스 빌드
g++ -O2 hello.cpp -o hello

# Make 사용
make
```

### 실행 방법

```bash
./hello
```

### 문제 해결

#### 문제: 명령을 찾을 수 없음
**해결 방법:**
- 설치 확인: `g++ --version`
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
g++ hello.cpp -o hello

# 또는 clang++ 사용
clang++ hello.cpp -o hello

# C++17 표준
clang++ -std=c++17 hello.cpp -o hello

# 디버그 빌드
g++ -g hello.cpp -o hello

# 릴리스 빌드
g++ -O2 hello.cpp -o hello
```

### Apple Silicon (M1/M2) 지원

```bash
# 네이티브 컴파일
g++ hello.cpp -o hello

# x86_64 호환성 (Rosetta 2)
arch -x86_64 g++ hello.cpp -o hello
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

```cpp
// hello.cpp
#include <iostream>

int main() {
    std::cout << "Hello, World!" << std::endl;
    return 0;
}
```

```bash
# 컴파일
g++ hello.cpp -o hello

# 실행
./hello  # Linux/macOS
hello.exe  # Windows
```

### 기본 명령어

```bash
# 버전 확인
g++ --version

# 컴파일 옵션 확인
g++ --help

# 표준 라이브러리 링크
g++ hello.cpp -o hello -pthread  # 스레드 라이브러리
```

## 의존성 관리

### CMake 사용 (권장)

```bash
# CMake 설치
# Windows: choco install cmake
# Linux: sudo apt install cmake
# macOS: brew install cmake

# CMakeLists.txt 생성 후
cmake .
make
```

### Makefile 사용

```makefile
CXX = g++
CXXFLAGS = -std=c++17 -Wall -Wextra
TARGET = hello
SOURCE = hello.cpp

$(TARGET): $(SOURCE)
	$(CXX) $(CXXFLAGS) -o $(TARGET) $(SOURCE)

clean:
	rm -f $(TARGET)
```

## IDE 및 에디터 설정

### 추천 IDE/에디터

- **VS Code**: C/C++ 확장 프로그램 설치
- **CLion**: JetBrains의 C++ IDE
- **Code::Blocks**: 무료 C++ IDE
- **Qt Creator**: 크로스 플랫폼 C++ IDE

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
            "command": "g++",
            "args": [
                "${file}",
                "-o",
                "${fileDirname}/${fileBasenameNoExtension}",
                "-Wall",
                "-Wextra",
                "-std=c++17"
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

#### 오류 1: undefined reference to std::cout
**원인**: 표준 라이브러리 링크 문제
**해결**: `g++` 사용 (gcc 아님)

#### 오류 2: C++11 features not available
**원인**: 표준 버전 미지정
**해결**: `-std=c++11` 또는 `-std=c++17` 옵션 추가

#### 오류 3: multiple definition
**원인**: 헤더 파일 중복 정의
**해결**: 헤더 가드 사용 (`#ifndef`, `#pragma once`)

### 플랫폼별 주의사항

- **Windows**: DLL 링크, 경로 구분자
- **Linux**: 라이브러리 경로 (`LD_LIBRARY_PATH`)
- **macOS**: 프레임워크 링크

## 참고 자료

- C++ 표준 문서: ISO/IEC 14882
- cppreference: https://en.cppreference.com/
- GCC 문서: https://gcc.gnu.org/onlinedocs/

## 업데이트 이력

- 2024-01-XX: 초기 버전 작성

