# [언어명] 빌드 및 실행 환경 설정 가이드

> 이 파일은 각 언어별로 `BUILD_SETUP.md` 파일을 작성할 때 참고하는 템플릿입니다.
> 실제 언어 폴더에 `BUILD_SETUP.md` 파일을 생성할 때 이 템플릿을 참고하여 작성하세요.

## 개요

- **언어 버전**: [예: Python 3.11+, Java 17 LTS 등]
- **지원 플랫폼**: Windows, Linux, macOS
- **필수 요구사항**: [예: 최소 메모리, 디스크 공간 등]

## Windows 환경 설정

### 설치 방법

#### 방법 1: 공식 설치 프로그램 사용
1. [언어 공식 웹사이트](https://example.com)에서 Windows용 설치 프로그램 다운로드
2. 설치 프로그램 실행
3. 설치 옵션 선택 (필요 시 "Add to PATH" 옵션 체크)
4. 설치 완료 후 재시작 (필요 시)

#### 방법 2: 패키지 매니저 사용

**Chocolatey 사용:**
```powershell
# Chocolatey 설치 (없는 경우)
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))

# 언어 설치
choco install [언어명]
```

**Scoop 사용:**
```powershell
# Scoop 설치 (없는 경우)
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
irm get.scoop.sh | iex

# 언어 설치
scoop install [언어명]
```

### 환경 변수 설정

1. **시스템 환경 변수 설정:**
   - `Win + R` → `sysdm.cpl` 입력 → Enter
   - "고급" 탭 → "환경 변수" 클릭
   - "시스템 변수"에서 `Path` 선택 → "편집" 클릭
   - "새로 만들기" 클릭 → `C:\Program Files\[언어명]\bin` 추가
   - 모든 창에서 "확인" 클릭

2. **PowerShell에서 확인:**
```powershell
# 버전 확인
[언어명] --version

# 또는
[언어명] -v
```

### 컴파일/빌드 방법

#### 인터프리터 언어인 경우:
```powershell
# 스크립트 실행
[언어명] script.[확장자]

# 대화형 모드
[언어명]
```

#### 컴파일 언어인 경우:
```powershell
# 기본 컴파일
[컴파일러명] source.[확장자] -o output.exe

# 디버그 빌드
[컴파일러명] -g source.[확장자] -o output.exe

# 릴리스 빌드
[컴파일러명] -O2 source.[확장자] -o output.exe
```

### 실행 방법

```powershell
# 실행 파일 실행
.\output.exe

# 또는 직접 실행 (인터프리터 언어)
[언어명] script.[확장자]
```

### 문제 해결

#### 문제: 'xxx'은(는) 내부 또는 외부 명령, 실행할 수 있는 프로그램, 또는 배치 파일이 아닙니다.
**해결 방법:**
- 환경 변수 PATH에 언어 설치 경로가 추가되었는지 확인
- PowerShell 또는 CMD를 재시작
- 설치가 완료되었는지 확인

#### 문제: 권한 오류
**해결 방법:**
- 관리자 권한으로 PowerShell 실행
- 실행 정책 확인: `Get-ExecutionPolicy`
- 필요 시: `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`

## Linux 환경 설정

### 설치 방법

#### Ubuntu/Debian 계열:
```bash
# 패키지 목록 업데이트
sudo apt update

# 언어 설치
sudo apt install [언어명]

# 또는 특정 버전 설치
sudo apt install [언어명]=[버전]
```

#### CentOS/RHEL/Fedora 계열:
```bash
# Fedora
sudo dnf install [언어명]

# CentOS/RHEL
sudo yum install [언어명]
```

#### Arch Linux 계열:
```bash
# 패키지 목록 업데이트
sudo pacman -Sy

# 언어 설치
sudo pacman -S [언어명]
```

#### 소스 코드 컴파일 설치 (고급):
```bash
# 의존성 설치
sudo apt install build-essential

# 소스 코드 다운로드 및 컴파일
wget https://example.com/[언어명]-[버전].tar.gz
tar -xzf [언어명]-[버전].tar.gz
cd [언어명]-[버전]
./configure
make
sudo make install
```

### 환경 변수 설정

```bash
# ~/.bashrc 또는 ~/.zshrc에 추가
export PATH="$PATH:/usr/local/[언어명]/bin"

# 또는 특정 버전 사용 시
export PATH="$PATH:$HOME/.local/[언어명]/bin"

# 설정 적용
source ~/.bashrc  # 또는 source ~/.zshrc
```

### 컴파일/빌드 방법

#### 인터프리터 언어인 경우:
```bash
# 스크립트 실행
[언어명] script.[확장자]

# 실행 권한 부여 후 실행
chmod +x script.[확장자]
./script.[확장자]
```

#### 컴파일 언어인 경우:
```bash
# 기본 컴파일
[컴파일러명] source.[확장자] -o output

# 디버그 빌드
[컴파일러명] -g source.[확장자] -o output

# 릴리스 빌드
[컴파일러명] -O2 source.[확장자] -o output

# Make 사용 시
make
make install
```

### 실행 방법

```bash
# 실행 파일 실행
./output

# 또는 직접 실행 (인터프리터 언어)
[언어명] script.[확장자]
```

### 문제 해결

#### 문제: 명령을 찾을 수 없음 (command not found)
**해결 방법:**
- 설치 확인: `which [언어명]` 또는 `[언어명] --version`
- PATH 확인: `echo $PATH`
- 환경 변수 재설정 후 터미널 재시작

#### 문제: 권한 거부 (Permission denied)
**해결 방법:**
- 실행 권한 부여: `chmod +x script.[확장자]`
- sudo 사용 (필요 시): `sudo [명령어]`

## macOS 환경 설정

### 설치 방법

#### 방법 1: Homebrew 사용 (권장)
```bash
# Homebrew 설치 (없는 경우)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 언어 설치
brew install [언어명]

# 특정 버전 설치
brew install [언어명]@[버전]
```

#### 방법 2: 공식 설치 프로그램 사용
1. [언어 공식 웹사이트](https://example.com)에서 macOS용 설치 프로그램 다운로드
2. `.dmg` 또는 `.pkg` 파일 실행
3. 설치 마법사 따라하기
4. 설치 완료

#### 방법 3: MacPorts 사용
```bash
# MacPorts 설치 (없는 경우)
# https://www.macports.org/install.php 참고

# 언어 설치
sudo port install [언어명]
```

### 환경 변수 설정

```bash
# ~/.zshrc 또는 ~/.bash_profile에 추가
export PATH="$PATH:/usr/local/[언어명]/bin"

# 또는 Homebrew 사용 시
export PATH="$PATH:/opt/homebrew/bin"

# 설정 적용
source ~/.zshrc  # 또는 source ~/.bash_profile
```

### 컴파일/빌드 방법

#### 인터프리터 언어인 경우:
```bash
# 스크립트 실행
[언어명] script.[확장자]

# 실행 권한 부여 후 실행
chmod +x script.[확장자]
./script.[확장자]
```

#### 컴파일 언어인 경우:
```bash
# 기본 컴파일
[컴파일러명] source.[확장자] -o output

# 디버그 빌드
[컴파일러명] -g source.[확장자] -o output

# 릴리스 빌드
[컴파일러명] -O2 source.[확장자] -o output
```

### Apple Silicon (M1/M2) 지원

```bash
# Apple Silicon에서 실행 확인
arch -arm64 [언어명] --version

# Rosetta 2를 통한 x86_64 실행 (필요 시)
arch -x86_64 [언어명] --version
```

### 실행 방법

```bash
# 실행 파일 실행
./output

# 또는 직접 실행 (인터프리터 언어)
[언어명] script.[확장자]
```

### 문제 해결

#### 문제: 명령을 찾을 수 없음
**해결 방법:**
- Homebrew 설치 확인: `brew --version`
- PATH 확인: `echo $PATH`
- 터미널 재시작

#### 문제: Apple Silicon 관련 오류
**해결 방법:**
- Apple Silicon 네이티브 버전 설치 확인
- Rosetta 2 설치 확인: `softwareupdate --install-rosetta`
- 아키텍처 확인: `uname -m`

## 기본 사용법

### Hello World 예제

#### 인터프리터 언어인 경우:
```bash
# hello.[확장자] 파일 생성
echo 'print("Hello, World!")' > hello.[확장자]

# 실행
[언어명] hello.[확장자]
```

#### 컴파일 언어인 경우:
```bash
# hello.[확장자] 파일 생성
cat > hello.[확장자] << 'EOF'
#include <stdio.h>
int main() {
    printf("Hello, World!\n");
    return 0;
}
EOF

# 컴파일
[컴파일러명] hello.[확장자] -o hello

# 실행
./hello
```

### 기본 명령어

```bash
# 버전 확인
[언어명] --version

# 도움말
[언어명] --help

# 컴파일 (컴파일 언어)
[컴파일러명] [옵션] source.[확장자] -o output

# 실행
./output  # 또는 [언어명] script.[확장자]
```

## 의존성 관리

### 패키지 매니저 사용법

```bash
# 패키지 설치
[패키지매니저] install [패키지명]

# 패키지 목록 확인
[패키지매니저] list

# 패키지 업데이트
[패키지매니저] update [패키지명]

# 패키지 제거
[패키지매니저] uninstall [패키지명]
```

### 프로젝트 의존성 관리

```bash
# 의존성 파일 생성
[패키지매니저] init

# 의존성 설치
[패키지매니저] install

# 의존성 업데이트
[패키지매니저] update
```

## IDE 및 에디터 설정

### 추천 IDE/에디터

- **VS Code**: [언어명] 확장 프로그램 설치
- **IntelliJ IDEA**: [언어명] 플러그인 설치
- **Sublime Text**: [언어명] 패키지 설치
- **Vim/Neovim**: [언어명] 플러그인 설정

### VS Code 설정 예시

1. VS Code 설치
2. [언어명] 확장 프로그램 설치
3. 설정 파일 (`.vscode/settings.json`) 생성:
```json
{
    "[언어명]": {
        "editor.defaultFormatter": "[포매터명]",
        "editor.formatOnSave": true
    }
}
```

## 문제 해결

### 일반적인 오류

#### 오류 1: 컴파일 오류
**원인**: 문법 오류, 타입 오류 등
**해결**: 오류 메시지 확인, 코드 수정

#### 오류 2: 링크 오류
**원인**: 라이브러리 경로 문제
**해결**: 라이브러리 경로 확인, 링커 옵션 수정

#### 오류 3: 런타임 오류
**원인**: 실행 시 발생하는 오류
**해결**: 디버거 사용, 로그 확인

### 플랫폼별 주의사항

- **Windows**: 경로 구분자 (`\` vs `/`), 줄바꿈 문자 (`\r\n`)
- **Linux**: 권한 문제, 패키지 매니저 차이
- **macOS**: Apple Silicon 지원, 코드 서명 (일부 경우)

### 자주 묻는 질문 (FAQ)

**Q: 여러 버전을 동시에 설치할 수 있나요?**
A: [언어별 버전 관리 도구]를 사용하여 여러 버전을 관리할 수 있습니다.

**Q: 설치 후에도 명령을 찾을 수 없어요.**
A: 환경 변수 PATH를 확인하고 터미널을 재시작하세요.

**Q: Apple Silicon Mac에서 실행이 안 돼요.**
A: Apple Silicon 네이티브 버전을 설치하거나 Rosetta 2를 사용하세요.

## 참고 자료

- [언어명] 공식 문서: https://example.com/docs
- [언어명] GitHub: https://github.com/[언어명]
- 커뮤니티 포럼: https://example.com/forum

## 업데이트 이력

- 2024-01-XX: 초기 버전 작성

