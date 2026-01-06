# Scala 빌드 및 실행 환경 설정 가이드

## 개요

- **언어 버전**: Scala 3.3+ 또는 Scala 2.13+ (권장)
- **지원 플랫폼**: Windows, Linux, macOS
- **필수 요구사항**: JDK 8+ (Scala는 JVM에서 실행)

## Windows 환경 설정

### 설치 방법

#### 방법 1: Coursier 사용 (권장)
```powershell
# Coursier 설치
# https://get-coursier.io/docs/cli-installation-windows

# Scala 설치
cs install scala
cs install scalac
```

#### 방법 2: Chocolatey 사용
```powershell
choco install scala
```

#### 방법 3: 수동 설치
1. [Scala 공식 웹사이트](https://www.scala-lang.org/download/)에서 설치 프로그램 다운로드
2. 설치 및 PATH에 `bin` 디렉토리 추가

### 환경 변수 설정

설치 프로그램 사용 시 자동으로 설정됩니다.

수동 설정:
- `SCALA_HOME`: Scala 설치 경로
- PATH에 `%SCALA_HOME%\bin` 추가

### 컴파일/빌드 방법

```powershell
# Scala 버전 확인
scala -version
scalac -version

# 컴파일
scalac HelloWorld.scala

# 실행
scala HelloWorld

# 또는 sbt 사용
sbt compile
sbt run
```

### 실행 방법

```powershell
# .class 파일 실행
scala HelloWorld

# sbt 사용
sbt run
```

### 문제 해결

#### 문제: 'scala'은(는) 내부 또는 외부 명령이 아닙니다
**해결 방법:**
- PATH 환경 변수 확인
- PowerShell 재시작
- Scala 재설치

## Linux 환경 설정

### 설치 방법

#### 방법 1: Coursier 사용 (권장)
```bash
# Coursier 설치
curl -fL https://github.com/coursier/coursier/releases/latest/download/cs-x86_64-pc-linux.gz | gzip -d > cs
chmod +x cs
sudo mv cs /usr/local/bin/

# Scala 설치
cs install scala
cs install scalac
```

#### 방법 2: 패키지 매니저 사용

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install scala
```

**Fedora:**
```bash
sudo dnf install scala
```

**Arch Linux:**
```bash
sudo pacman -S scala
```

#### 방법 3: SDKMAN 사용
```bash
# SDKMAN 설치
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"

# Scala 설치
sdk install scala
```

### 환경 변수 설정

Coursier 또는 SDKMAN 사용 시 자동으로 설정됩니다.

### 컴파일/빌드 방법

```bash
# 컴파일
scalac HelloWorld.scala

# 실행
scala HelloWorld

# sbt 사용
sbt compile
sbt run
```

### 실행 방법

```bash
scala HelloWorld
sbt run
```

### 문제 해결

#### 문제: 명령을 찾을 수 없음
**해결 방법:**
- 설치 확인: `scala -version`
- PATH 확인: `echo $PATH`

## macOS 환경 설정

### 설치 방법

#### 방법 1: Homebrew 사용 (권장)
```bash
# Homebrew 설치 (없는 경우)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Scala 설치
brew install scala
```

#### 방법 2: Coursier 사용 (권장)
```bash
# Coursier 설치
brew install coursier/formulas/coursier

# Scala 설치
cs install scala
cs install scalac
```

#### 방법 3: SDKMAN 사용
```bash
# SDKMAN 설치
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"

# Scala 설치
sdk install scala
```

### 환경 변수 설정

Homebrew, Coursier 또는 SDKMAN 사용 시 자동으로 설정됩니다.

### 컴파일/빌드 방법

```bash
# 컴파일
scalac HelloWorld.scala

# 실행
scala HelloWorld

# sbt 사용
sbt compile
sbt run
```

### Apple Silicon (M1/M2) 지원

Scala는 Apple Silicon을 네이티브 지원합니다.

```bash
# 네이티브 실행 (자동)
scalac HelloWorld.scala
scala HelloWorld
```

### 실행 방법

```bash
scala HelloWorld
sbt run
```

### 문제 해결

#### 문제: Command Line Tools 필요
**해결 방법:**
- `xcode-select --install` 실행

## 기본 사용법

### Hello World 예제

```scala
// HelloWorld.scala
object HelloWorld {
  def main(args: Array[String]): Unit = {
    println("Hello, World!")
  }
}
```

```bash
# 컴파일
scalac HelloWorld.scala

# 실행
scala HelloWorld
```

### 기본 명령어

```bash
# Scala 버전 확인
scala -version
scalac -version

# 컴파일
scalac [파일명].scala

# 실행
scala [클래스명]

# REPL 실행
scala

# sbt 사용
sbt compile
sbt run
sbt test
```

## 의존성 관리

### sbt 사용 (권장)

```bash
# sbt 설치
# Windows: choco install sbt
# Linux: 
echo "deb https://repo.scala-sbt.org/scalasbt/debian all main" | sudo tee /etc/apt/sources.list.d/sbt.list
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 2EE0EA64E40A89B84B2DF73499E82A75642A823D
sudo apt update
sudo apt install sbt

# macOS: brew install sbt

# 프로젝트 생성
sbt new scala/hello-world.g8

# 빌드
sbt compile

# 실행
sbt run

# 패키징
sbt package
```

### build.sbt

```scala
name := "HelloWorld"
version := "1.0"
scalaVersion := "3.3.0"

libraryDependencies += "org.scalatest" %% "scalatest" % "3.2.15" % "test"
```

### Maven 사용

```xml
<project>
    <properties>
        <scala.version>3.3.0</scala.version>
    </properties>
    <dependencies>
        <dependency>
            <groupId>org.scala-lang</groupId>
            <artifactId>scala-library</artifactId>
            <version>${scala.version}</version>
        </dependency>
    </dependencies>
    <build>
        <plugins>
            <plugin>
                <groupId>net.alchim31.maven</groupId>
                <artifactId>scala-maven-plugin</artifactId>
                <version>4.8.1</version>
            </plugin>
        </plugins>
    </build>
</project>
```

## IDE 및 에디터 설정

### 추천 IDE/에디터

- **IntelliJ IDEA**: Scala 플러그인 설치 (최고 지원)
- **Metals**: VS Code, Vim, Sublime Text용 Language Server
- **VS Code**: Metals 확장 프로그램 설치
- **Eclipse**: Scala IDE

### VS Code 설정 예시

1. VS Code 설치
2. Metals 확장 프로그램 설치
3. 자동 포매팅 설정 (`.vscode/settings.json`):
```json
{
    "[scala]": {
        "editor.formatOnSave": true
    }
}
```

## 문제 해결

### 일반적인 오류

#### 오류 1: not found: value
**원인**: import 누락 또는 스코프 문제
**해결**: 필요한 import 추가, 변수 스코프 확인

#### 오류 2: ClassNotFoundException
**원인**: 클래스패스 문제
**해결**: sbt 사용 권장, 클래스패스 확인

#### 오류 3: Scala version mismatch
**원인**: Scala 버전 불일치
**해결**: 프로젝트와 컴파일러 버전 일치 확인

### 플랫폼별 주의사항

- **Windows**: JDK 필요, 경로 구분자
- **Linux**: JDK 설치 필요, 권한 문제
- **macOS**: JDK 설치 필요, Apple Silicon 지원

## 참고 자료

- Scala 공식 문서: https://docs.scala-lang.org/
- sbt 문서: https://www.scala-sbt.org/
- Scala School: https://twitter.github.io/scala_school/

## 업데이트 이력

- 2024-01-XX: 초기 버전 작성

