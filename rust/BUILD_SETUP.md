# Rust 언어 빌드 및 실행 환경 설정 가이드

## 개요

- **언어 버전**: Rust 1.70+ (최신 안정 버전 권장)
- **지원 플랫폼**: Windows, Linux, macOS
- **필수 요구사항**: rustup (Rust 설치 도구)

## Windows 환경 설정

### 설치 방법

#### 방법 1: rustup 사용 (권장)
1. [Rust 공식 웹사이트](https://www.rust-lang.org/tools/install) 방문
2. "RUSTUP-INIT.EXE" 다운로드 및 실행
3. 설치 마법사 따라하기 (기본 설정 권장)
4. PowerShell 또는 CMD 재시작

#### 방법 2: Chocolatey 사용
```powershell
choco install rust
```

#### 방법 3: Scoop 사용
```powershell
scoop install rust
```

### 환경 변수 설정

rustup 설치 시 자동으로 PATH에 추가됩니다.

### 컴파일/빌드 방법

```powershell
# 새 프로젝트 생성
cargo new hello
cd hello

# 빌드
cargo build

# 릴리스 빌드
cargo build --release

# 실행 (빌드 + 실행)
cargo run

# 단일 파일 컴파일 (rustc 직접 사용)
rustc hello.rs -o hello.exe
```

### 실행 방법

```powershell
# Cargo 사용
cargo run

# 또는 실행 파일 직접 실행
.\target\debug\hello.exe
.\target\release\hello.exe  # 릴리스 빌드
```

### 문제 해결

#### 문제: 'cargo'은(는) 내부 또는 외부 명령이 아닙니다
**해결 방법:**
- PowerShell 또는 CMD 재시작
- PATH 확인: `$env:PATH`
- rustup 재설치

#### 문제: Microsoft C++ Build Tools 필요
**해결 방법:**
- [Visual Studio Build Tools](https://visualstudio.microsoft.com/downloads/) 설치
- "C++ 빌드 도구" 워크로드 선택

## Linux 환경 설정

### 설치 방법

#### 방법 1: rustup 사용 (권장)
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
```

#### 방법 2: 패키지 매니저 사용

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install rustc cargo
```

**Fedora:**
```bash
sudo dnf install rust cargo
```

**Arch Linux:**
```bash
sudo pacman -S rust
```

### 환경 변수 설정

rustup 설치 시 `~/.cargo/env`에 자동 추가됩니다.

```bash
# ~/.bashrc 또는 ~/.zshrc에 추가
source $HOME/.cargo/env
```

### 컴파일/빌드 방법

```bash
# 새 프로젝트 생성
cargo new hello
cd hello

# 빌드
cargo build

# 릴리스 빌드
cargo build --release

# 실행
cargo run

# 단일 파일 컴파일
rustc hello.rs -o hello
```

### 실행 방법

```bash
# Cargo 사용
cargo run

# 또는 실행 파일 직접 실행
./target/debug/hello
./target/release/hello  # 릴리스 빌드
```

### 문제 해결

#### 문제: 명령을 찾을 수 없음
**해결 방법:**
- 설치 확인: `rustc --version`
- 환경 변수 확인: `echo $PATH`
- `source $HOME/.cargo/env` 실행

## macOS 환경 설정

### 설치 방법

#### 방법 1: rustup 사용 (권장)
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
```

#### 방법 2: Homebrew 사용
```bash
brew install rust
```

### 환경 변수 설정

rustup 설치 시 자동 설정됩니다.

```bash
# ~/.zshrc 또는 ~/.bash_profile에 추가
source $HOME/.cargo/env
```

### 컴파일/빌드 방법

```bash
# 새 프로젝트 생성
cargo new hello
cd hello

# 빌드
cargo build

# 릴리스 빌드
cargo build --release

# 실행
cargo run
```

### Apple Silicon (M1/M2) 지원

Rust는 Apple Silicon을 네이티브 지원합니다.

```bash
# 아키텍처 확인
rustc --version --verbose

# 네이티브 컴파일 (자동)
cargo build
```

### 실행 방법

```bash
cargo run
./target/debug/hello
```

### 문제 해결

#### 문제: Command Line Tools 필요
**해결 방법:**
- `xcode-select --install` 실행

## 기본 사용법

### Hello World 예제

#### Cargo 프로젝트 사용 (권장):
```bash
# 프로젝트 생성
cargo new hello
cd hello

# src/main.rs 파일 수정
cat > src/main.rs << 'EOF'
fn main() {
    println!("Hello, World!");
}
EOF

# 실행
cargo run
```

#### 단일 파일 컴파일:
```rust
// hello.rs
fn main() {
    println!("Hello, World!");
}
```

```bash
# 컴파일 및 실행
rustc hello.rs -o hello
./hello
```

### 기본 명령어

```bash
# Rust 버전 확인
rustc --version
cargo --version

# Rust 업데이트
rustup update

# Rust 도구 체인 관리
rustup toolchain list
rustup toolchain install stable
rustup toolchain install nightly

# 프로젝트 생성
cargo new [프로젝트명]

# 빌드
cargo build

# 실행
cargo run

# 테스트
cargo test

# 문서 생성
cargo doc --open

# 린터 실행
cargo clippy

# 포매터 실행
cargo fmt
```

## 의존성 관리

### Cargo.toml 파일

```toml
[package]
name = "hello"
version = "0.1.0"
edition = "2021"

[dependencies]
# 예: serde = "1.0"
# 예: tokio = { version = "1.0", features = ["full"] }
```

### 패키지 추가

```bash
# 패키지 추가
cargo add [패키지명]

# 예시
cargo add serde
cargo add tokio --features full
```

### 패키지 업데이트

```bash
# 의존성 업데이트
cargo update

# 특정 패키지 업데이트
cargo update -p [패키지명]
```

## IDE 및 에디터 설정

### 추천 IDE/에디터

- **VS Code**: rust-analyzer 확장 프로그램 설치
- **IntelliJ IDEA**: Rust 플러그인 설치
- **Sublime Text**: Rust Enhanced 패키지
- **Vim/Neovim**: rust.vim, coc-rust-analyzer

### VS Code 설정 예시

1. VS Code 설치
2. rust-analyzer 확장 프로그램 설치
3. 자동 포매팅 설정 (`.vscode/settings.json`):
```json
{
    "[rust]": {
        "editor.defaultFormatter": "rust-lang.rust-analyzer",
        "editor.formatOnSave": true
    }
}
```

## 문제 해결

### 일반적인 오류

#### 오류 1: cannot find crate
**원인**: 의존성 누락
**해결**: `Cargo.toml`에 의존성 추가 후 `cargo build`

#### 오류 2: borrow checker errors
**원인**: Rust의 소유권 규칙 위반
**해결**: 컴파일러 메시지 참고하여 수정

#### 오류 3: linker not found
**원인**: 링커 미설치
**해결**: 
- Windows: Visual Studio Build Tools 설치
- Linux: `build-essential` 설치
- macOS: Xcode Command Line Tools 설치

### 플랫폼별 주의사항

- **Windows**: Microsoft C++ Build Tools 필요
- **Linux**: build-essential 패키지 필요
- **macOS**: Xcode Command Line Tools 필요

## 참고 자료

- Rust 공식 문서: https://doc.rust-lang.org/
- Rust Book: https://doc.rust-lang.org/book/
- Cargo 문서: https://doc.rust-lang.org/cargo/
- crates.io: https://crates.io/

## 업데이트 이력

- 2024-01-XX: 초기 버전 작성

