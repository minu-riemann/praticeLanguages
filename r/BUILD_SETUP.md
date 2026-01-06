# R 언어 빌드 및 실행 환경 설정 가이드

## 개요

- **언어 버전**: R 4.3+ (최신 안정 버전 권장)
- **지원 플랫폼**: Windows, Linux, macOS
- **필수 요구사항**: R 인터프리터

## Windows 환경 설정

### 설치 방법

#### 방법 1: 공식 설치 프로그램 사용 (권장)
1. [CRAN 공식 웹사이트](https://cran.r-project.org/bin/windows/base/)에서 Windows용 설치 프로그램 다운로드
2. 설치 프로그램 실행
3. 기본 설정으로 설치 (32-bit 또는 64-bit 선택)
4. 설치 시 자동으로 PATH에 추가됨

#### 방법 2: Chocolatey 사용
```powershell
choco install r
```

### 환경 변수 설정

설치 프로그램 사용 시 자동으로 설정됩니다.

수동 설정이 필요한 경우:
- PATH에 `C:\Program Files\R\R-[버전]\bin` 추가

### 실행 방법

```powershell
# R 버전 확인
R --version

# R 실행
R

# R 스크립트 실행
Rscript script.R

# 또는
R CMD BATCH script.R
```

### 문제 해결

#### 문제: 'R'은(는) 내부 또는 외부 명령이 아닙니다
**해결 방법:**
- PATH 환경 변수 확인
- PowerShell 재시작
- R 재설치

## Linux 환경 설정

### 설치 방법

#### Ubuntu/Debian 계열:
```bash
# CRAN 저장소 추가
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E298A3A825C0D65DFD57CBB651716619E084DAB9
sudo add-apt-repository 'deb https://cloud.r-project.org/bin/linux/ubuntu jammy-cran40/'
sudo apt update
sudo apt install r-base r-base-dev
```

#### CentOS/RHEL/Fedora 계열:
```bash
# EPEL 저장소 추가
sudo dnf install epel-release

# R 설치
sudo dnf install R
```

#### Arch Linux 계열:
```bash
sudo pacman -S r
```

### 환경 변수 설정

일반적으로 추가 설정 불필요 (패키지 매니저가 자동 설정)

### 실행 방법

```bash
# R 실행
R

# R 스크립트 실행
Rscript script.R

# 또는
R CMD BATCH script.R
```

### 문제 해결

#### 문제: 명령을 찾을 수 없음
**해결 방법:**
- 설치 확인: `R --version`
- PATH 확인: `echo $PATH`

## macOS 환경 설정

### 설치 방법

#### 방법 1: Homebrew 사용 (권장)
```bash
# Homebrew 설치 (없는 경우)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# R 설치
brew install r
```

#### 방법 2: 공식 설치 프로그램 사용
1. [CRAN 공식 웹사이트](https://cran.r-project.org/bin/macosx/)에서 macOS용 설치 프로그램 다운로드
2. `.pkg` 파일 실행 및 설치

### 환경 변수 설정

Homebrew 사용 시 자동으로 설정됩니다.

### 실행 방법

```bash
# R 실행
R

# R 스크립트 실행
Rscript script.R
```

### Apple Silicon (M1/M2) 지원

R은 Apple Silicon을 네이티브 지원합니다.

```bash
# 네이티브 실행 (자동)
Rscript script.R
```

### 문제 해결

#### 문제: Command Line Tools 필요
**해결 방법:**
- `xcode-select --install` 실행

## 기본 사용법

### Hello World 예제

```r
# hello.R
print("Hello, World!")
```

```bash
# 실행
Rscript hello.R

# 또는 R 대화형 모드에서
R
> source("hello.R")
```

### 기본 명령어

```bash
# R 버전 확인
R --version

# R 실행 (대화형 모드)
R

# R 스크립트 실행
Rscript [파일명].R

# R CMD 도구
R CMD BATCH [파일명].R
R CMD INSTALL [패키지명]
R CMD check [패키지명]
```

## 의존성 관리

### 패키지 설치

```r
# R 대화형 모드에서
install.packages("패키지명")

# 또는 CRAN에서 설치
install.packages("패키지명", repos="https://cran.rstudio.com/")

# 패키지 로드
library(패키지명)

# 설치된 패키지 목록
installed.packages()

# 패키지 업데이트
update.packages()
```

### 패키지 관리 명령어

```bash
# R CMD로 패키지 설치
R CMD INSTALL [패키지명]

# 패키지 확인
R CMD check [패키지명]
```

## IDE 및 에디터 설정

### 추천 IDE/에디터

- **RStudio**: R 전용 IDE (권장)
- **VS Code**: R 확장 프로그램 설치
- **Jupyter Notebook**: R 커널 설치
- **Vim/Neovim**: Nvim-R 플러그인

### RStudio 설치

#### Windows/Linux/macOS:
1. [RStudio 공식 웹사이트](https://www.rstudio.com/products/rstudio/download/)에서 다운로드
2. 설치 프로그램 실행 및 설치

### VS Code 설정 예시

1. VS Code 설치
2. R 확장 프로그램 설치
3. R 경로 설정 (`.vscode/settings.json`):
```json
{
    "r.rterm.windows": "C:\\Program Files\\R\\R-4.3.0\\bin\\R.exe",
    "r.rterm.mac": "/usr/local/bin/R",
    "r.rterm.linux": "/usr/bin/R"
}
```

## 문제 해결

### 일반적인 오류

#### 오류 1: there is no package called
**원인**: 패키지 미설치
**해결**: `install.packages("패키지명")` 실행

#### 오류 2: cannot open file
**원인**: 파일 경로 문제
**해결**: 작업 디렉토리 확인 (`getwd()`, `setwd()`)

#### 오류 3: object not found
**원인**: 변수 또는 함수 미정의
**해결**: 변수/함수 정의 확인

### 플랫폼별 주의사항

- **Windows**: 경로 구분자 (`\` vs `/`), 권한 문제
- **Linux**: 권한 문제, 패키지 매니저 차이
- **macOS**: Apple Silicon 지원, Xcode 필요 (일부 경우)

## 참고 자료

- R 공식 문서: https://www.r-project.org/
- CRAN: https://cran.r-project.org/
- RStudio: https://www.rstudio.com/
- R 패키지: https://cran.r-project.org/web/packages/

## 업데이트 이력

- 2024-01-XX: 초기 버전 작성

