# JavaScript 빌드 및 실행 환경 설정 가이드

## 개요

- **언어 버전**: ES6+ (ECMAScript 2015+)
- **런타임**: Node.js 18+ LTS (권장)
- **지원 플랫폼**: Windows, Linux, macOS
- **필수 요구사항**: Node.js, npm (Node Package Manager)

## Windows 환경 설정

### 설치 방법

#### 방법 1: 공식 설치 프로그램 사용 (권장)
1. [Node.js 공식 웹사이트](https://nodejs.org/)에서 LTS 버전 다운로드
2. `.msi` 파일 실행 및 기본 설정으로 설치
3. 설치 시 자동으로 PATH에 추가됨

#### 방법 2: Chocolatey 사용
```powershell
choco install nodejs
```

#### 방법 3: Scoop 사용
```powershell
scoop install nodejs
```

#### 방법 4: nvm-windows 사용 (버전 관리)
1. [nvm-windows GitHub](https://github.com/coreybutler/nvm-windows/releases)에서 설치 프로그램 다운로드
2. 설치 후 PowerShell에서:
```powershell
nvm install lts
nvm use lts
```

### 환경 변수 설정

설치 프로그램 사용 시 자동으로 설정됩니다.

### 실행 방법

```powershell
# Node.js 버전 확인
node --version

# npm 버전 확인
npm --version

# JavaScript 파일 실행
node script.js

# 대화형 모드 (REPL)
node
```

### 문제 해결

#### 문제: 'node'은(는) 내부 또는 외부 명령이 아닙니다
**해결 방법:**
- PowerShell 재시작
- PATH 확인: `$env:PATH`
- Node.js 재설치

## Linux 환경 설정

### 설치 방법

#### 방법 1: NodeSource 저장소 사용 (권장)
```bash
# Node.js 20.x LTS 설치
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs

# 또는 Node.js 18.x LTS
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs
```

#### 방법 2: 패키지 매니저 사용

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install nodejs npm
```

**Fedora:**
```bash
sudo dnf install nodejs npm
```

**Arch Linux:**
```bash
sudo pacman -S nodejs npm
```

#### 방법 3: nvm 사용 (버전 관리, 권장)
```bash
# nvm 설치
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash

# 쉘 재시작 또는
source ~/.bashrc  # 또는 source ~/.zshrc

# Node.js LTS 설치
nvm install --lts
nvm use --lts
nvm alias default node
```

### 환경 변수 설정

nvm 사용 시 자동으로 설정됩니다.

패키지 매니저 사용 시:
- 일반적으로 추가 설정 불필요

### 실행 방법

```bash
# Node.js 버전 확인
node --version

# npm 버전 확인
npm --version

# JavaScript 파일 실행
node script.js

# 대화형 모드
node
```

### 문제 해결

#### 문제: 명령을 찾을 수 없음
**해결 방법:**
- 설치 확인: `node --version`
- PATH 확인: `echo $PATH`
- nvm 사용 시: `source ~/.bashrc`

## macOS 환경 설정

### 설치 방법

#### 방법 1: Homebrew 사용 (권장)
```bash
# Homebrew 설치 (없는 경우)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Node.js 설치
brew install node
```

#### 방법 2: 공식 설치 프로그램 사용
1. [Node.js 공식 웹사이트](https://nodejs.org/)에서 macOS용 설치 프로그램 다운로드
2. `.pkg` 파일 실행 및 설치

#### 방법 3: nvm 사용 (버전 관리, 권장)
```bash
# nvm 설치
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash

# 쉘 설정에 추가 (~/.zshrc)
echo 'export NVM_DIR="$HOME/.nvm"' >> ~/.zshrc
echo '[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"' >> ~/.zshrc
source ~/.zshrc

# Node.js LTS 설치
nvm install --lts
nvm use --lts
nvm alias default node
```

### 환경 변수 설정

Homebrew 또는 nvm 사용 시 자동으로 설정됩니다.

### 실행 방법

```bash
# Node.js 실행
node script.js

# 대화형 모드
node
```

### Apple Silicon (M1/M2) 지원

Node.js는 Apple Silicon을 네이티브 지원합니다.

```bash
# 아키텍처 확인
node -p "process.arch"

# 네이티브 실행 (자동)
node script.js
```

### 문제 해결

#### 문제: Command Line Tools 필요
**해결 방법:**
- `xcode-select --install` 실행

## 기본 사용법

### Hello World 예제

```javascript
// hello.js
console.log("Hello, World!");
```

```bash
# 실행
node hello.js
```

### 기본 명령어

```bash
# Node.js 버전 확인
node --version
node -v

# npm 버전 확인
npm --version
npm -v

# 패키지 초기화
npm init

# 패키지 설치
npm install [패키지명]
npm install [패키지명] --save-dev  # 개발 의존성

# 전역 설치
npm install -g [패키지명]

# 패키지 제거
npm uninstall [패키지명]

# package.json에서 설치
npm install

# 스크립트 실행
npm run [스크립트명]

# 패키지 업데이트
npm update
```

## 의존성 관리

### package.json

```json
{
  "name": "hello",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "start": "node index.js",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "dependencies": {
    "express": "^4.18.0"
  },
  "devDependencies": {
    "nodemon": "^2.0.20"
  }
}
```

### 패키지 설치

```bash
# 프로젝트 초기화
npm init

# 의존성 패키지 설치
npm install express

# 개발 의존성 설치
npm install --save-dev nodemon

# package.json에서 설치
npm install
```

### yarn 사용 (선택사항)

```bash
# yarn 설치
npm install -g yarn

# 패키지 설치
yarn add [패키지명]

# 개발 의존성
yarn add -D [패키지명]

# 설치
yarn install
```

## IDE 및 에디터 설정

### 추천 IDE/에디터

- **VS Code**: JavaScript/TypeScript 확장 프로그램 (기본 포함)
- **WebStorm**: JetBrains의 JavaScript/TypeScript IDE
- **Sublime Text**: JavaScript 패키지
- **Vim/Neovim**: coc.nvim, vim-javascript

### VS Code 설정 예시

1. VS Code 설치 (JavaScript 지원 기본 포함)
2. 자동 포매팅 설정 (`.vscode/settings.json`):
```json
{
    "[javascript]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode",
        "editor.formatOnSave": true
    }
}
```

## 문제 해결

### 일반적인 오류

#### 오류 1: Cannot find module
**원인**: 패키지 미설치
**해결**: `npm install`

#### 오류 2: npm command not found
**원인**: npm 미설치
**해결**: Node.js 재설치 (npm 포함)

#### 오류 3: EACCES permission denied
**원인**: 전역 패키지 설치 권한 문제
**해결**: 
- `sudo` 사용 (권장하지 않음)
- npm 전역 디렉토리 권한 변경
- 또는 nvm 사용 권장

### 플랫폼별 주의사항

- **Windows**: 경로 길이 제한, 권한 문제
- **Linux**: 권한 문제, 패키지 매니저 차이
- **macOS**: 시스템 보안 설정

## 참고 자료

- Node.js 공식 문서: https://nodejs.org/docs/
- npm 문서: https://docs.npmjs.com/
- MDN JavaScript: https://developer.mozilla.org/ko/docs/Web/JavaScript
- Node.js 패키지: https://www.npmjs.com/

## 업데이트 이력

- 2024-01-XX: 초기 버전 작성

