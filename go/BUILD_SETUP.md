# Go 언어 빌드 및 실행 환경 설정 가이드

## 개요

- **언어 버전**: Go 1.21+ (최신 안정 버전 권장)
- **지원 플랫폼**: Windows, Linux, macOS
- **필수 요구사항**: Go 컴파일러

## Windows 환경 설정

### 설치 방법

#### 방법 1: 공식 설치 프로그램 사용 (권장)
1. [Go 공식 웹사이트](https://go.dev/dl/)에서 Windows용 설치 프로그램 다운로드
2. `.msi` 파일 실행 및 기본 설정으로 설치
3. 설치 시 자동으로 PATH에 추가됨

#### 방법 2: Chocolatey 사용
```powershell
choco install golang
```

#### 방법 3: Scoop 사용
```powershell
scoop install go
```

### 환경 변수 설정

설치 프로그램 사용 시 자동으로 설정됩니다.

수동 설정이 필요한 경우:
- `GOROOT`: Go 설치 경로 (예: `C:\Program Files\Go`)
- `GOPATH`: 작업 공간 경로 (예: `C:\Users\사용자명\go`)
- `PATH`: `%GOROOT%\bin` 추가

### 컴파일/빌드 방법

```powershell
# 빌드
go build hello.go

# 실행 파일 생성 (이름 지정)
go build -o hello.exe hello.go

# 실행 (빌드 + 실행)
go run hello.go

# 모듈 초기화
go mod init [모듈명]

# 의존성 다운로드
go mod download

# 빌드 및 테스트
go build ./...
go test ./...
```

### 실행 방법

```powershell
# Go run 사용
go run hello.go

# 또는 실행 파일 실행
.\hello.exe
```

### 문제 해결

#### 문제: 'go'은(는) 내부 또는 외부 명령이 아닙니다
**해결 방법:**
- PowerShell 또는 CMD 재시작
- PATH 확인: `$env:PATH`
- GOROOT 확인: `$env:GOROOT`

## Linux 환경 설정

### 설치 방법

#### 방법 1: 공식 바이너리 사용 (권장)
```bash
# 최신 버전 다운로드
wget https://go.dev/dl/go1.21.5.linux-amd64.tar.gz

# 기존 설치 제거 (있는 경우)
sudo rm -rf /usr/local/go

# 압축 해제
sudo tar -C /usr/local -xzf go1.21.5.linux-amd64.tar.gz

# PATH에 추가
echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.bashrc
source ~/.bashrc
```

#### 방법 2: 패키지 매니저 사용

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install golang-go
```

**Fedora:**
```bash
sudo dnf install golang
```

**Arch Linux:**
```bash
sudo pacman -S go
```

### 환경 변수 설정

```bash
# ~/.bashrc 또는 ~/.zshrc에 추가
export PATH=$PATH:/usr/local/go/bin
export GOPATH=$HOME/go
export PATH=$PATH:$GOPATH/bin

# 설정 적용
source ~/.bashrc  # 또는 source ~/.zshrc
```

### 컴파일/빌드 방법

```bash
# 빌드
go build hello.go

# 실행 파일 생성
go build -o hello hello.go

# 실행
go run hello.go

# 모듈 초기화
go mod init [모듈명]
```

### 실행 방법

```bash
# Go run 사용
go run hello.go

# 또는 실행 파일 실행
./hello
```

### 문제 해결

#### 문제: 명령을 찾을 수 없음
**해결 방법:**
- 설치 확인: `go version`
- PATH 확인: `echo $PATH`
- 환경 변수 재설정

## macOS 환경 설정

### 설치 방법

#### 방법 1: 공식 설치 프로그램 사용 (권장)
1. [Go 공식 웹사이트](https://go.dev/dl/)에서 macOS용 설치 프로그램 다운로드
2. `.pkg` 파일 실행 및 기본 설정으로 설치

#### 방법 2: Homebrew 사용
```bash
brew install go
```

### 환경 변수 설정

설치 프로그램 사용 시 자동으로 설정됩니다.

수동 설정이 필요한 경우:
```bash
# ~/.zshrc 또는 ~/.bash_profile에 추가
export PATH=$PATH:/usr/local/go/bin
export GOPATH=$HOME/go
export PATH=$PATH:$GOPATH/bin

# 설정 적용
source ~/.zshrc  # 또는 source ~/.bash_profile
```

### 컴파일/빌드 방법

```bash
# 빌드
go build hello.go

# 실행 파일 생성
go build -o hello hello.go

# 실행
go run hello.go
```

### Apple Silicon (M1/M2) 지원

Go는 Apple Silicon을 네이티브 지원합니다.

```bash
# 아키텍처 확인
go version

# 네이티브 컴파일 (자동)
go build hello.go
```

### 실행 방법

```bash
go run hello.go
./hello
```

### 문제 해결

#### 문제: Command Line Tools 필요
**해결 방법:**
- `xcode-select --install` 실행

## 기본 사용법

### Hello World 예제

```go
// hello.go
package main

import "fmt"

func main() {
    fmt.Println("Hello, World!")
}
```

```bash
# 실행
go run hello.go

# 빌드
go build hello.go

# 실행 파일 실행
./hello  # Linux/macOS
hello.exe  # Windows
```

### 기본 명령어

```bash
# Go 버전 확인
go version

# 환경 정보 확인
go env

# 모듈 초기화
go mod init [모듈명]

# 빌드
go build

# 실행
go run

# 테스트
go test

# 포매터 실행
go fmt

# 린터 실행
go vet

# 의존성 다운로드
go mod download

# 의존성 업데이트
go get -u ./...

# 문서 보기
go doc [패키지명]
```

## 의존성 관리

### go.mod 파일

```go
module hello

go 1.21

require (
    // 의존성 패키지
)
```

### 패키지 추가

```bash
# 패키지 추가
go get [패키지 경로]

# 예시
go get github.com/gin-gonic/gin
go get golang.org/x/tools/cmd/goimports

# 특정 버전
go get github.com/example/package@v1.2.3
```

### 패키지 업데이트

```bash
# 모든 의존성 업데이트
go get -u ./...

# 특정 패키지 업데이트
go get -u [패키지 경로]
```

## IDE 및 에디터 설정

### 추천 IDE/에디터

- **VS Code**: Go 확장 프로그램 설치
- **GoLand**: JetBrains의 Go 전용 IDE
- **Vim/Neovim**: vim-go 플러그인
- **Sublime Text**: GoSublime 패키지

### VS Code 설정 예시

1. VS Code 설치
2. Go 확장 프로그램 설치
3. 자동 포매팅 설정 (`.vscode/settings.json`):
```json
{
    "[go]": {
        "editor.formatOnSave": true,
        "editor.codeActionsOnSave": {
            "source.organizeImports": true
        }
    }
}
```

## 문제 해결

### 일반적인 오류

#### 오류 1: cannot find package
**원인**: 의존성 누락 또는 GOPATH 설정 문제
**해결**: `go mod init` 실행, `go mod download`

#### 오류 2: undefined: [함수명]
**원인**: import 누락
**해결**: 필요한 패키지 import 추가

#### 오류 3: go: cannot find main module
**원인**: go.mod 파일 없음
**해결**: `go mod init [모듈명]` 실행

### 플랫폼별 주의사항

- **Windows**: 경로 구분자, 줄바꿈 문자
- **Linux**: 권한 문제, GOPATH 설정
- **macOS**: Apple Silicon 지원 (자동)

## 참고 자료

- Go 공식 문서: https://go.dev/doc/
- Go Tour: https://go.dev/tour/
- Go 패키지: https://pkg.go.dev/
- Go 블로그: https://go.dev/blog/

## 업데이트 이력

- 2024-01-XX: 초기 버전 작성

