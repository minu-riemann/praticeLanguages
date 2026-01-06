# Dart 빌드 및 실행 환경 설정 가이드

## 개요

- **언어 버전**: Dart 3.2+ (최신 안정 버전 권장)
- **지원 플랫폼**: Windows, Linux, macOS
- **필수 요구사항**: Dart SDK

## Windows 환경 설정

### 설치 방법

#### 방법 1: 공식 설치 프로그램 사용 (권장)
1. [Dart 공식 웹사이트](https://dart.dev/get-dart)에서 Windows용 설치 프로그램 다운로드
2. 설치 프로그램 실행 및 기본 설정으로 설치
3. 설치 시 자동으로 PATH에 추가됨

#### 방법 2: Chocolatey 사용
```powershell
choco install dart-sdk
```

#### 방법 3: Scoop 사용
```powershell
scoop install dart
```

### 환경 변수 설정

설치 프로그램 사용 시 자동으로 설정됩니다.

### 실행 방법

```powershell
# Dart 버전 확인
dart --version

# Dart 파일 실행
dart run hello.dart

# 또는
dart hello.dart

# 대화형 모드
dart
```

### 문제 해결

#### 문제: 'dart'은(는) 내부 또는 외부 명령이 아닙니다
**해결 방법:**
- PATH 환경 변수 확인
- PowerShell 재시작
- Dart SDK 재설치

## Linux 환경 설정

### 설치 방법

#### 방법 1: 공식 저장소 사용 (권장)
```bash
# APT 저장소 추가 (Ubuntu/Debian)
sudo apt-get update
sudo apt-get install apt-transport-https
sudo sh -c 'wget -qO- https://dl-ssl.google.com/linux/linux_signing_key.pub | apt-key add -'
sudo sh -c 'wget -qO- https://storage.googleapis.com/download.dartlang.org/linux/debian/dart_stable.list > /etc/apt/sources.list.d/dart_stable.list'
sudo apt-get update
sudo apt-get install dart
```

#### 방법 2: Snap 사용
```bash
sudo snap install dart --classic
```

#### 방법 3: 수동 설치
```bash
# 최신 버전 다운로드
wget https://storage.googleapis.com/dart-archive/channels/stable/release/latest/sdk/dartsdk-linux-x64-release.zip
unzip dartsdk-linux-x64-release.zip
sudo mv dart-sdk /usr/local/
export PATH=$PATH:/usr/local/dart-sdk/bin
```

### 환경 변수 설정

패키지 매니저 사용 시 자동으로 설정됩니다.

수동 설정:
```bash
# ~/.bashrc에 추가
export PATH=$PATH:/usr/local/dart-sdk/bin
```

### 실행 방법

```bash
# Dart 실행
dart run hello.dart

# 또는
dart hello.dart
```

### 문제 해결

#### 문제: 명령을 찾을 수 없음
**해결 방법:**
- 설치 확인: `dart --version`
- PATH 확인: `echo $PATH`

## macOS 환경 설정

### 설치 방법

#### 방법 1: Homebrew 사용 (권장)
```bash
# Homebrew 설치 (없는 경우)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Dart 설치
brew install dart
```

#### 방법 2: 공식 설치 프로그램 사용
1. [Dart 공식 웹사이트](https://dart.dev/get-dart)에서 macOS용 설치 프로그램 다운로드
2. 설치 및 PATH 설정

### 환경 변수 설정

Homebrew 사용 시 자동으로 설정됩니다.

### 실행 방법

```bash
dart run hello.dart
dart hello.dart
```

### Apple Silicon (M1/M2) 지원

Dart는 Apple Silicon을 네이티브 지원합니다.

```bash
# 네이티브 실행 (자동)
dart hello.dart
```

### 문제 해결

#### 문제: Command Line Tools 필요
**해결 방법:**
- `xcode-select --install` 실행

## 기본 사용법

### Hello World 예제

```dart
// hello.dart
void main() {
  print('Hello, World!');
}
```

```bash
# 실행
dart run hello.dart

# 또는
dart hello.dart
```

### 기본 명령어

```bash
# Dart 버전 확인
dart --version

# 파일 실행
dart run [파일명].dart

# 컴파일 (AOT)
dart compile exe hello.dart

# 분석
dart analyze

# 포매터 실행
dart format .

# 테스트 실행
dart test
```

## 의존성 관리

### pubspec.yaml

```yaml
name: hello
description: A simple Dart application
version: 1.0.0

dependencies:
  http: ^1.1.0

dev_dependencies:
  test: ^1.24.0
```

### 패키지 관리

```bash
# 패키지 설치
dart pub get

# 패키지 업데이트
dart pub upgrade

# 패키지 추가
dart pub add [패키지명]

# 패키지 제거
dart pub remove [패키지명]
```

## IDE 및 에디터 설정

### 추천 IDE/에디터

- **VS Code**: Dart 확장 프로그램 설치
- **IntelliJ IDEA**: Dart 플러그인 설치
- **Android Studio**: Flutter 개발 시 사용

### VS Code 설정 예시

1. VS Code 설치
2. Dart 확장 프로그램 설치
3. 자동 포매팅 설정 (`.vscode/settings.json`):
```json
{
    "[dart]": {
        "editor.defaultFormatter": "Dart-Code.dart-code",
        "editor.formatOnSave": true
    }
}
```

## 문제 해결

### 일반적인 오류

#### 오류 1: Error: Could not find a file named "pubspec.yaml"
**원인**: 프로젝트 루트에서 실행하지 않음
**해결**: 프로젝트 디렉토리로 이동

#### 오류 2: Package not found
**원인**: 패키지 미설치
**해결**: `dart pub get` 실행

#### 오류 3: Analysis errors found
**원인**: 코드 오류
**해결**: `dart analyze` 실행하여 오류 확인

### 플랫폼별 주의사항

- **Windows**: 경로 구분자, 권한 문제
- **Linux**: 권한 문제, 패키지 매니저 차이
- **macOS**: Apple Silicon 지원, Xcode 필요 (일부 경우)

## 참고 자료

- Dart 공식 문서: https://dart.dev/guides
- Dart 패키지: https://pub.dev/
- Dart API 참조: https://api.dart.dev/

## 업데이트 이력

- 2024-01-XX: 초기 버전 작성

