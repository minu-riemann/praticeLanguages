# Ruby 빌드 및 실행 환경 설정 가이드

## 개요

- **언어 버전**: Ruby 3.2+ (최신 안정 버전 권장)
- **지원 플랫폼**: Windows, Linux, macOS
- **필수 요구사항**: Ruby 인터프리터, gem (패키지 관리자)

## Windows 환경 설정

### 설치 방법

#### 방법 1: RubyInstaller 사용 (권장)
1. [RubyInstaller 공식 웹사이트](https://rubyinstaller.org/)에서 Ruby+Devkit 다운로드
2. 설치 프로그램 실행
3. "Add Ruby executables to your PATH" 옵션 체크
4. 설치 완료 후 MSYS2 개발 도구 설치 (자동 실행)

#### 방법 2: Chocolatey 사용
```powershell
choco install ruby
```

#### 방법 3: Scoop 사용
```powershell
scoop install ruby
```

### 환경 변수 설정

RubyInstaller 사용 시 자동으로 PATH에 추가됩니다.

수동 설정이 필요한 경우:
- PATH에 `C:\Ruby32-x64\bin` 추가

### 실행 방법

```powershell
# Ruby 버전 확인
ruby --version

# gem 버전 확인
gem --version

# Ruby 파일 실행
ruby script.rb

# 대화형 모드 (IRB)
irb
```

### 문제 해결

#### 문제: 'ruby'은(는) 내부 또는 외부 명령이 아닙니다
**해결 방법:**
- PowerShell 재시작
- PATH 확인: `$env:PATH`
- RubyInstaller로 재설치

#### 문제: native extension 빌드 실패
**해결 방법:**
- Ruby+Devkit 버전 설치
- MSYS2 개발 도구 설치 확인

## Linux 환경 설정

### 설치 방법

#### 방법 1: rbenv 사용 (버전 관리, 권장)
```bash
# rbenv 설치
curl -fsSL https://github.com/rbenv/rbenv-installer/raw/HEAD/bin/rbenv-installer | bash

# 쉘 설정에 추가 (~/.bashrc)
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
echo 'eval "$(rbenv init -)"' >> ~/.bashrc
source ~/.bashrc

# Ruby 3.2.0 설치
rbenv install 3.2.0
rbenv global 3.2.0
```

#### 방법 2: 패키지 매니저 사용

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install ruby-full
```

**Fedora:**
```bash
sudo dnf install ruby
```

**Arch Linux:**
```bash
sudo pacman -S ruby
```

### 환경 변수 설정

rbenv 사용 시 자동으로 설정됩니다.

### 실행 방법

```bash
# Ruby 버전 확인
ruby --version

# Ruby 파일 실행
ruby script.rb

# 대화형 모드
irb
```

### 문제 해결

#### 문제: 명령을 찾을 수 없음
**해결 방법:**
- 설치 확인: `ruby --version`
- rbenv 사용 시: `source ~/.bashrc`

## macOS 환경 설정

### 설치 방법

#### 방법 1: Homebrew 사용 (권장)
```bash
# Homebrew 설치 (없는 경우)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Ruby 설치
brew install ruby

# 또는 rbenv 사용
brew install rbenv ruby-build
rbenv install 3.2.0
rbenv global 3.2.0
```

#### 방법 2: rbenv 사용 (버전 관리, 권장)
```bash
# rbenv 설치
brew install rbenv ruby-build

# 쉘 설정에 추가 (~/.zshrc)
echo 'eval "$(rbenv init - zsh)"' >> ~/.zshrc
source ~/.zshrc

# Ruby 3.2.0 설치
rbenv install 3.2.0
rbenv global 3.2.0
```

### 환경 변수 설정

Homebrew 또는 rbenv 사용 시 자동으로 설정됩니다.

### 실행 방법

```bash
# Ruby 실행
ruby script.rb

# 대화형 모드
irb
```

### Apple Silicon (M1/M2) 지원

Ruby는 Apple Silicon을 네이티브 지원합니다.

```bash
# 아키텍처 확인
ruby -e "puts RUBY_PLATFORM"

# 네이티브 실행 (자동)
ruby script.rb
```

### 문제 해결

#### 문제: 시스템 Ruby 사용 경고
**해결 방법:**
- Homebrew로 설치한 Ruby 사용
- 또는 rbenv 사용 권장

## 기본 사용법

### Hello World 예제

```ruby
# hello.rb
puts "Hello, World!"
```

```bash
# 실행
ruby hello.rb
```

### 기본 명령어

```bash
# Ruby 버전 확인
ruby --version
ruby -v

# gem 버전 확인
gem --version

# 패키지 설치
gem install [패키지명]

# 패키지 목록 확인
gem list

# 패키지 제거
gem uninstall [패키지명]

# 패키지 업데이트
gem update [패키지명]

# 모든 패키지 업데이트
gem update
```

## 의존성 관리

### Gemfile 사용 (Bundler)

```ruby
# Gemfile 예시
source 'https://rubygems.org'

gem 'rails', '~> 7.0'
gem 'sqlite3', '~> 1.4'
gem 'puma', '~> 5.0'
```

```bash
# Bundler 설치
gem install bundler

# 의존성 설치
bundle install

# Gemfile.lock 생성
bundle lock

# 패키지 업데이트
bundle update
```

### Gemfile.lock

Bundler가 자동으로 생성하는 의존성 잠금 파일입니다.

## IDE 및 에디터 설정

### 추천 IDE/에디터

- **VS Code**: Ruby 확장 프로그램 설치
- **RubyMine**: JetBrains의 Ruby 전용 IDE
- **Sublime Text**: Ruby 패키지
- **Vim/Neovim**: vim-ruby, solargraph

### VS Code 설정 예시

1. VS Code 설치
2. Ruby 확장 프로그램 설치
3. 자동 포매팅 설정 (`.vscode/settings.json`):
```json
{
    "[ruby]": {
        "editor.defaultFormatter": "misogi.ruby-rubocop",
        "editor.formatOnSave": true
    }
}
```

## 문제 해결

### 일반적인 오류

#### 오류 1: cannot load such file
**원인**: gem 미설치
**해결**: `gem install [gem명]` 또는 `bundle install`

#### 오류 2: native extension 빌드 실패
**원인**: 개발 도구 미설치
**해결**: 
- Windows: Ruby+Devkit 버전 사용
- Linux: `build-essential` 설치
- macOS: Xcode Command Line Tools 설치

#### 오류 3: permission denied
**원인**: 시스템 gem 디렉토리 권한 문제
**해결**: `--user-install` 옵션 사용 또는 rbenv 사용

### 플랫폼별 주의사항

- **Windows**: Devkit 필요, 경로 문제
- **Linux**: 권한 문제, 패키지 매니저 차이
- **macOS**: 시스템 Ruby 사용 지양, rbenv 권장

## 참고 자료

- Ruby 공식 문서: https://www.ruby-lang.org/ko/documentation/
- RubyGems: https://rubygems.org/
- Bundler 문서: https://bundler.io/
- Ruby 스타일 가이드: https://rubystyle.guide/

## 업데이트 이력

- 2024-01-XX: 초기 버전 작성

