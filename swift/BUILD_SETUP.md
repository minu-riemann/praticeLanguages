# Swift 빌드 및 실행 환경 설정 가이드

## 개요

- **언어 버전**: Swift 5.9+ (최신 안정 버전 권장)
- **지원 플랫폼**: macOS (주요), Linux, Windows (제한적)
- **필수 요구사항**: Swift 컴파일러 (Xcode 또는 Swift 툴체인)

## macOS 환경 설정

### 설치 방법

#### 방법 1: Xcode 사용 (권장)
1. [Mac App Store](https://apps.apple.com/app/xcode/id497799835)에서 Xcode 설치
2. Xcode 실행 후 Command Line Tools 설치:
```bash
xcode-select --install
```

#### 방법 2: Swift 툴체인만 설치
1. [Swift 공식 웹사이트](https://www.swift.org/download/)에서 Swift 툴체인 다운로드
2. `.pkg` 파일 실행 및 설치

#### 방법 3: Homebrew 사용
```bash
# Homebrew 설치 (없는 경우)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Swift 설치
brew install swift
```

### 환경 변수 설정

Xcode 또는 Swift 툴체인 설치 시 자동으로 설정됩니다.

수동 설정이 필요한 경우:
```bash
# ~/.zshrc에 추가
export PATH=/usr/bin:$PATH
```

### 컴파일/빌드 방법

```bash
# Swift 버전 확인
swift --version

# Swift 파일 컴파일
swiftc hello.swift -o hello

# 실행
./hello

# Swift Package Manager 사용
swift build
swift run
```

### 실행 방법

```bash
# 실행 파일 실행
./hello

# Swift Package Manager 사용
swift run

# 대화형 모드 (REPL)
swift
```

### Apple Silicon (M1/M2) 지원

Swift는 Apple Silicon을 네이티브 지원합니다.

```bash
# 네이티브 컴파일 (자동)
swiftc hello.swift -o hello
```

### 문제 해결

#### 문제: Command Line Tools 필요
**해결 방법:**
- `xcode-select --install` 실행

#### 문제: 'swift' 명령을 찾을 수 없음
**해결 방법:**
- Xcode 설치 확인
- PATH 확인: `echo $PATH`

## Linux 환경 설정

### 설치 방법

#### Ubuntu/Debian 계열:
```bash
# Swift 저장소 추가
wget -q -O - https://swift.org/keys/all-keys.asc | gpg --import -
wget -q -O - https://swift.org/keys/automatic-signing-key-1.asc | gpg --import -

# Swift 설치
# Ubuntu 22.04 예시
wget https://download.swift.org/swift-5.9-release/ubuntu2204/swift-5.9-RELEASE/swift-5.9-RELEASE-ubuntu22.04.tar.gz
tar xzf swift-5.9-RELEASE-ubuntu22.04.tar.gz
sudo mv swift-5.9-RELEASE-ubuntu22.04 /usr/local/swift
export PATH=/usr/local/swift/usr/bin:$PATH
```

#### Fedora:
```bash
# Swift 설치 (공식 바이너리 사용)
# 위 Ubuntu 방법과 유사
```

### 환경 변수 설정

```bash
# ~/.bashrc에 추가
export PATH=/usr/local/swift/usr/bin:$PATH
```

### 컴파일/빌드 방법

```bash
# Swift 컴파일
swiftc hello.swift -o hello

# 실행
./hello

# Swift Package Manager 사용
swift build
swift run
```

### 실행 방법

```bash
./hello
swift run
```

### 문제 해결

#### 문제: 명령을 찾을 수 없음
**해결 방법:**
- 설치 확인: `swift --version`
- PATH 확인: `echo $PATH`

## Windows 환경 설정

### 설치 방법

#### 방법 1: Swift for Windows 사용
1. [Swift for Windows](https://swiftforwindows.github.io/) 다운로드
2. 설치 및 PATH 설정

#### 방법 2: WSL 사용 (권장)
```powershell
# WSL 설치
wsl --install

# Ubuntu 설치
wsl --install -d Ubuntu

# WSL에서 Swift 설치 (Linux 방법 참고)
```

### 실행 방법

#### WSL 사용:
```bash
# WSL에서 실행
swift hello.swift
swift run
```

### 문제 해결

#### 문제: 네이티브 Windows 지원 제한적
**해결 방법:**
- WSL 사용 권장
- 또는 Swift for Windows 사용

## 기본 사용법

### Hello World 예제

```swift
// hello.swift
print("Hello, World!")
```

```bash
# 컴파일 및 실행
swiftc hello.swift -o hello
./hello

# 또는 직접 실행
swift hello.swift

# Swift Package Manager 사용
swift package init --type executable
swift run
```

### 기본 명령어

```bash
# Swift 버전 확인
swift --version

# 컴파일
swiftc [파일명].swift -o [출력파일]

# 실행
./[출력파일]

# Swift Package Manager
swift package init --type executable
swift build
swift run
swift test

# REPL 실행
swift
```

## 의존성 관리

### Swift Package Manager 사용

#### Package.swift

```swift
// swift-tools-version:5.9
import PackageDescription

let package = Package(
    name: "HelloWorld",
    dependencies: [
        .package(url: "https://github.com/apple/swift-argument-parser", from: "1.2.0"),
    ],
    targets: [
        .executableTarget(
            name: "HelloWorld",
            dependencies: ["ArgumentParser"]
        ),
    ]
)
```

### 패키지 관리

```bash
# 패키지 초기화
swift package init --type executable

# 의존성 해결
swift package resolve

# 빌드
swift build

# 실행
swift run
```

## IDE 및 에디터 설정

### 추천 IDE/에디터

- **Xcode**: Apple의 공식 IDE (macOS 전용, 최고 지원)
- **VS Code**: Swift 확장 프로그램 설치
- **AppCode**: JetBrains의 Swift IDE (단종됨)
- **Vim/Neovim**: swift.vim 플러그인

### VS Code 설정 예시

1. VS Code 설치
2. Swift 확장 프로그램 설치
3. 자동 포매팅 설정 (`.vscode/settings.json`):
```json
{
    "[swift]": {
        "editor.defaultFormatter": "sswg.swift-lang",
        "editor.formatOnSave": true
    }
}
```

## 문제 해결

### 일반적인 오류

#### 오류 1: cannot find type
**원인**: import 누락 또는 타입 미정의
**해결**: 필요한 import 추가, Foundation 프레임워크 확인

#### 오류 2: linker command failed
**원인**: 라이브러리 링크 문제
**해결**: Swift Package Manager 사용 권장

#### 오류 3: Swift version mismatch
**원인**: Swift 버전 불일치
**해결**: Swift 버전 확인 및 업데이트

### 플랫폼별 주의사항

- **macOS**: Xcode 필수 (완전한 기능), Apple Silicon 지원
- **Linux**: 제한적 지원, 공식 바이너리 사용
- **Windows**: WSL 사용 권장, 네이티브 지원 제한적

## 참고 자료

- Swift 공식 문서: https://www.swift.org/documentation/
- Swift 가이드: https://docs.swift.org/swift-book/
- Swift Package Manager: https://www.swift.org/package-manager/

## 업데이트 이력

- 2024-01-XX: 초기 버전 작성

