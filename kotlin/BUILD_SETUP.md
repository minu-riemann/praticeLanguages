# Kotlin 빌드 및 실행 환경 설정 가이드

## 개요

- **언어 버전**: Kotlin 1.9+ (최신 안정 버전 권장)
- **지원 플랫폼**: Windows, Linux, macOS
- **필수 요구사항**: JDK 8+ (Kotlin은 JVM에서 실행)

## Windows 환경 설정

### 설치 방법

#### 방법 1: SDKMAN 사용 (권장)
```powershell
# SDKMAN 설치 (WSL 또는 Git Bash 필요)
# 또는 직접 다운로드

# Kotlin 컴파일러 다운로드
# https://github.com/JetBrains/kotlin/releases
```

#### 방법 2: Chocolatey 사용
```powershell
choco install kotlin
```

#### 방법 3: Scoop 사용
```powershell
scoop install kotlin
```

#### 방법 4: 수동 설치
1. [Kotlin 공식 웹사이트](https://kotlinlang.org/docs/command-line.html)에서 컴파일러 다운로드
2. 압축 해제 후 PATH에 `bin` 디렉토리 추가

### 환경 변수 설정

설치 프로그램 사용 시 자동으로 설정됩니다.

수동 설정:
- PATH에 Kotlin `bin` 디렉토리 추가 (예: `C:\kotlinc\bin`)

### 컴파일/빌드 방법

```powershell
# Kotlin 버전 확인
kotlinc -version

# 컴파일
kotlinc hello.kt -include-runtime -d hello.jar

# 실행
java -jar hello.jar

# 또는 Kotlin 스크립트 실행
kotlinc -script hello.kts
```

### 실행 방법

```powershell
# JAR 파일 실행
java -jar hello.jar

# Kotlin 스크립트 실행
kotlinc -script hello.kts
```

### 문제 해결

#### 문제: 'kotlinc'은(는) 내부 또는 외부 명령이 아닙니다
**해결 방법:**
- PATH 환경 변수 확인
- PowerShell 재시작
- Kotlin 재설치

## Linux 환경 설정

### 설치 방법

#### 방법 1: SDKMAN 사용 (권장)
```bash
# SDKMAN 설치
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"

# Kotlin 설치
sdk install kotlin
```

#### 방법 2: 패키지 매니저 사용

**Ubuntu/Debian:**
```bash
# Snap 사용
sudo snap install --classic kotlin
```

**Arch Linux:**
```bash
sudo pacman -S kotlin
```

#### 방법 3: 수동 설치
```bash
# 최신 버전 다운로드
curl -s https://api.github.com/repos/JetBrains/kotlin/releases/latest | grep browser_download_url | grep \.zip | cut -d '"' -f 4 | wget -qi -
unzip kotlin-compiler-*.zip
sudo mv kotlinc /usr/local/
export PATH=$PATH:/usr/local/kotlinc/bin
```

### 환경 변수 설정

SDKMAN 사용 시 자동으로 설정됩니다.

수동 설정:
```bash
# ~/.bashrc에 추가
export PATH=$PATH:/usr/local/kotlinc/bin
```

### 컴파일/빌드 방법

```bash
# 컴파일
kotlinc hello.kt -include-runtime -d hello.jar

# 실행
java -jar hello.jar

# Kotlin 스크립트 실행
kotlinc -script hello.kts
```

### 실행 방법

```bash
java -jar hello.jar
kotlinc -script hello.kts
```

### 문제 해결

#### 문제: 명령을 찾을 수 없음
**해결 방법:**
- 설치 확인: `kotlinc -version`
- PATH 확인: `echo $PATH`

## macOS 환경 설정

### 설치 방법

#### 방법 1: Homebrew 사용 (권장)
```bash
# Homebrew 설치 (없는 경우)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Kotlin 설치
brew install kotlin
```

#### 방법 2: SDKMAN 사용 (권장)
```bash
# SDKMAN 설치
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"

# Kotlin 설치
sdk install kotlin
```

### 환경 변수 설정

Homebrew 또는 SDKMAN 사용 시 자동으로 설정됩니다.

### 컴파일/빌드 방법

```bash
# 컴파일
kotlinc hello.kt -include-runtime -d hello.jar

# 실행
java -jar hello.jar
```

### Apple Silicon (M1/M2) 지원

Kotlin은 Apple Silicon을 네이티브 지원합니다.

```bash
# 네이티브 실행 (자동)
kotlinc hello.kt -include-runtime -d hello.jar
java -jar hello.jar
```

### 실행 방법

```bash
java -jar hello.jar
kotlinc -script hello.kts
```

### 문제 해결

#### 문제: Command Line Tools 필요
**해결 방법:**
- `xcode-select --install` 실행

## 기본 사용법

### Hello World 예제

```kotlin
// hello.kt
fun main() {
    println("Hello, World!")
}
```

```bash
# 컴파일
kotlinc hello.kt -include-runtime -d hello.jar

# 실행
java -jar hello.jar

# 또는 Kotlin 스크립트로 실행
kotlinc -script hello.kts
```

### 기본 명령어

```bash
# Kotlin 버전 확인
kotlinc -version

# 컴파일
kotlinc [파일명].kt -include-runtime -d [출력파일].jar

# 실행
java -jar [파일명].jar

# Kotlin 스크립트 실행
kotlinc -script [파일명].kts

# REPL 실행
kotlinc
```

## 의존성 관리

### Gradle 사용 (권장)

```bash
# Gradle 설치
# Windows: choco install gradle
# Linux: sudo apt install gradle
# macOS: brew install gradle

# 프로젝트 초기화
gradle init --type kotlin-application

# 빌드
gradle build

# 실행
gradle run
```

### build.gradle.kts

```kotlin
plugins {
    kotlin("jvm") version "1.9.0"
    application
}

application {
    mainClass.set("com.example.HelloKt")
}

dependencies {
    implementation(kotlin("stdlib"))
    testImplementation(kotlin("test"))
}
```

### Maven 사용

```xml
<project>
    <properties>
        <kotlin.version>1.9.0</kotlin.version>
    </properties>
    <dependencies>
        <dependency>
            <groupId>org.jetbrains.kotlin</groupId>
            <artifactId>kotlin-stdlib</artifactId>
            <version>${kotlin.version}</version>
        </dependency>
    </dependencies>
    <build>
        <plugins>
            <plugin>
                <groupId>org.jetbrains.kotlin</groupId>
                <artifactId>kotlin-maven-plugin</artifactId>
                <version>${kotlin.version}</version>
            </plugin>
        </plugins>
    </build>
</project>
```

## IDE 및 에디터 설정

### 추천 IDE/에디터

- **IntelliJ IDEA**: JetBrains의 Kotlin 전용 IDE (최고 지원)
- **Android Studio**: Kotlin 완벽 지원
- **VS Code**: Kotlin 확장 프로그램 설치
- **Eclipse**: Kotlin 플러그인 설치

### VS Code 설정 예시

1. VS Code 설치
2. Kotlin Language 확장 프로그램 설치
3. 자동 포매팅 설정 (`.vscode/settings.json`):
```json
{
    "[kotlin]": {
        "editor.defaultFormatter": "fwcd.kotlin",
        "editor.formatOnSave": true
    }
}
```

## 문제 해결

### 일반적인 오류

#### 오류 1: Unresolved reference
**원인**: import 누락 또는 의존성 문제
**해결**: 필요한 import 추가, Gradle/Maven 의존성 확인

#### 오류 2: ClassNotFoundException
**원인**: 클래스패스 문제
**해결**: `-cp` 옵션으로 클래스패스 지정

#### 오류 3: Kotlin version mismatch
**원인**: Kotlin 버전 불일치
**해결**: 프로젝트와 컴파일러 버전 일치 확인

### 플랫폼별 주의사항

- **Windows**: 경로 구분자, JDK 필요
- **Linux**: JDK 설치 필요, 권한 문제
- **macOS**: JDK 설치 필요, Apple Silicon 지원

## 참고 자료

- Kotlin 공식 문서: https://kotlinlang.org/docs/home.html
- Kotlin GitHub: https://github.com/JetBrains/kotlin
- Kotlin Playground: https://play.kotlinlang.org/

## 업데이트 이력

- 2024-01-XX: 초기 버전 작성

