# Shell 스크립트 빌드 및 실행 환경 설정 가이드

## 개요

- **셸 종류**: Bash, Zsh, PowerShell 등
- **지원 플랫폼**: Windows, Linux, macOS
- **필수 요구사항**: 셸 인터프리터 (시스템 기본 포함)

## Windows 환경 설정

### 설치 방법

#### 방법 1: Git Bash 사용 (권장)
1. [Git for Windows](https://git-scm.com/download/win) 다운로드 및 설치
2. Git Bash 포함됨 (Bash 셸 제공)

#### 방법 2: WSL 사용 (Linux 셸)
```powershell
# WSL 설치
wsl --install

# Ubuntu 설치
wsl --install -d Ubuntu
```

#### 방법 3: PowerShell 사용 (기본 제공)
- Windows 10/11에 기본 포함
- PowerShell 7+ 설치 권장: https://github.com/PowerShell/PowerShell/releases

#### 방법 4: MSYS2 사용
1. [MSYS2 공식 웹사이트](https://www.msys2.org/)에서 설치 프로그램 다운로드
2. 설치 후 Bash 사용 가능

### 실행 방법

#### Git Bash:
```bash
# Git Bash 실행
# 스크립트 실행
bash script.sh

# 실행 권한 부여 후 실행
chmod +x script.sh
./script.sh
```

#### PowerShell:
```powershell
# PowerShell 스크립트 실행
.\script.ps1

# 실행 정책 설정 (필요 시)
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

#### WSL:
```bash
# WSL에서 실행
bash script.sh
```

### 문제 해결

#### 문제: 스크립트 실행 권한 없음
**해결 방법:**
- Git Bash: `chmod +x script.sh`
- PowerShell: 실행 정책 설정

## Linux 환경 설정

### 설치 방법

#### Bash (대부분의 배포판에 기본 포함):
```bash
# Bash 버전 확인
bash --version

# 일반적으로 추가 설치 불필요
```

#### Zsh 설치:
```bash
# Ubuntu/Debian
sudo apt install zsh

# Fedora
sudo dnf install zsh

# Arch Linux
sudo pacman -S zsh

# 기본 셸로 설정
chsh -s $(which zsh)
```

### 실행 방법

```bash
# Bash 스크립트 실행
bash script.sh

# 실행 권한 부여 후 실행
chmod +x script.sh
./script.sh

# Zsh 스크립트 실행
zsh script.sh
```

### 문제 해결

#### 문제: 명령을 찾을 수 없음
**해결 방법:**
- 셸 경로 확인: `which bash`
- 패키지 재설치

## macOS 환경 설정

### 설치 방법

#### Bash (기본 포함):
- macOS에 기본 포함 (일반적으로 Bash 3.x)
- 최신 Bash 설치 (선택사항):
```bash
brew install bash
```

#### Zsh (기본 셸, macOS Catalina+):
- macOS Catalina 이상에서 기본 셸
- 추가 설치 불필요

### 실행 방법

```bash
# Bash 스크립트 실행
bash script.sh

# 실행 권한 부여 후 실행
chmod +x script.sh
./script.sh

# Zsh 스크립트 실행
zsh script.sh
```

### Apple Silicon (M1/M2) 지원

셸 스크립트는 Apple Silicon을 완벽 지원합니다.

```bash
# 네이티브 실행 (자동)
bash script.sh
```

### 문제 해결

#### 문제: Command Line Tools 필요
**해결 방법:**
- `xcode-select --install` 실행

## 기본 사용법

### Hello World 예제

#### Bash:
```bash
#!/bin/bash
# hello.sh
echo "Hello, World!"
```

```bash
# 실행 권한 부여
chmod +x hello.sh

# 실행
./hello.sh

# 또는
bash hello.sh
```

#### PowerShell:
```powershell
# hello.ps1
Write-Host "Hello, World!"
```

```powershell
# 실행
.\hello.ps1
```

### 기본 명령어

```bash
# 셸 버전 확인
bash --version
zsh --version

# 스크립트 실행
bash script.sh
zsh script.sh

# 실행 권한 부여
chmod +x script.sh

# 스크립트 디버깅
bash -x script.sh  # 명령어 추적
bash -n script.sh  # 구문 검사만
```

## 셸 스크립트 작성 가이드

### Shebang 라인

```bash
#!/bin/bash  # Bash 사용
#!/bin/zsh   # Zsh 사용
#!/usr/bin/env bash  # 환경 변수에서 Bash 찾기
```

### 실행 권한 설정

```bash
# 실행 권한 부여
chmod +x script.sh

# 권한 확인
ls -l script.sh
```

## IDE 및 에디터 설정

### 추천 IDE/에디터

- **VS Code**: ShellCheck 확장 프로그램 설치
- **Vim/Neovim**: vim-bash, bash-support 플러그인
- **Sublime Text**: ShellScript 패키지
- **IntelliJ IDEA**: BashSupport 플러그인

### VS Code 설정 예시

1. VS Code 설치
2. ShellCheck 확장 프로그램 설치
3. 자동 포매팅 설정 (`.vscode/settings.json`):
```json
{
    "[shellscript]": {
        "editor.defaultFormatter": "mkhl.shfmt",
        "editor.formatOnSave": true
    }
}
```

## 문제 해결

### 일반적인 오류

#### 오류 1: Permission denied
**원인**: 실행 권한 없음
**해결**: `chmod +x script.sh` 실행

#### 오류 2: command not found
**원인**: 명령어 경로 문제 또는 미설치
**해결**: PATH 확인, 명령어 설치 확인

#### 오류 3: syntax error
**원인**: 구문 오류
**해결**: `bash -n script.sh`로 구문 검사

### 플랫폼별 주의사항

- **Windows**: 줄바꿈 문자 (`\r\n` vs `\n`), 경로 구분자
- **Linux**: 권한 문제, 셸 차이
- **macOS**: 기본 셸 차이 (Bash vs Zsh)

## 참고 자료

- Bash 매뉴얼: https://www.gnu.org/software/bash/manual/
- ShellCheck: https://www.shellcheck.net/
- Bash 가이드: https://www.gnu.org/software/bash/manual/

## 업데이트 이력

- 2024-01-XX: 초기 버전 작성

