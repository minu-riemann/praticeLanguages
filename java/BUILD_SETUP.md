# Java 빌드 및 실행 환경 설정 가이드

## 개요

- **언어 버전**: Java 17 LTS 또는 Java 21 LTS (권장)
- **지원 플랫폼**: Windows, Linux, macOS
- **필수 요구사항**: JDK (Java Development Kit), JRE (Java Runtime Environment)

## Windows 환경 설정

### 설치 방법

#### 방법 1: 공식 JDK 설치 (권장)
1. [Oracle JDK](https://www.oracle.com/java/technologies/downloads/) 또는 [OpenJDK](https://adoptium.net/) 다운로드
2. 설치 프로그램 실행 및 기본 설정으로 설치
3. PATH에 자동 추가됨

#### 방법 2: Chocolatey 사용
```powershell
choco install openjdk17
# 또는
choco install openjdk21
```

#### 방법 3: Scoop 사용
```powershell
scoop install openjdk17
# 또는
scoop install openjdk21
```

### 환경 변수 설정

설치 프로그램 사용 시 자동으로 설정됩니다.

수동 설정이 필요한 경우:
- `JAVA_HOME`: JDK 설치 경로 (예: `C:\Program Files\Java\jdk-17`)
- `PATH`: `%JAVA_HOME%\bin` 추가

### 컴파일/빌드 방법

```powershell
# Java 버전 확인
java -version
javac -version

# 컴파일
javac HelloWorld.java

# 실행
java HelloWorld

# 클래스패스 지정
java -cp . HelloWorld
```

### 실행 방법

```powershell
# .class 파일 실행
java HelloWorld

# JAR 파일 실행
java -jar app.jar

# 클래스패스 지정
java -cp "lib/*:." MainClass
```

### 문제 해결

#### 문제: 'java'은(는) 내부 또는 외부 명령이 아닙니다
**해결 방법:**
- PATH 환경 변수 확인
- PowerShell 재시작
- JAVA_HOME 설정 확인

## Linux 환경 설정

### 설치 방법

#### 방법 1: 패키지 매니저 사용

**Ubuntu/Debian:**
```bash
# OpenJDK 17 설치
sudo apt update
sudo apt install openjdk-17-jdk

# 또는 OpenJDK 21
sudo apt install openjdk-21-jdk

# 기본 Java 버전 설정
sudo update-alternatives --config java
```

**Fedora:**
```bash
sudo dnf install java-17-openjdk-devel
# 또는
sudo dnf install java-21-openjdk-devel
```

**Arch Linux:**
```bash
sudo pacman -S jdk-openjdk
```

#### 방법 2: SDKMAN 사용 (버전 관리, 권장)
```bash
# SDKMAN 설치
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"

# Java 17 설치
sdk install java 17.0.2-open

# Java 21 설치
sdk install java 21.0.1-open

# 기본 버전 설정
sdk default java 17.0.2-open
```

### 환경 변수 설정

패키지 매니저 사용 시:
```bash
# JAVA_HOME 설정 (~/.bashrc)
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
export PATH=$PATH:$JAVA_HOME/bin
```

SDKMAN 사용 시 자동으로 설정됩니다.

### 컴파일/빌드 방법

```bash
# 컴파일
javac HelloWorld.java

# 실행
java HelloWorld

# 클래스패스 지정
java -cp ".:lib/*" MainClass
```

### 실행 방법

```bash
# .class 파일 실행
java HelloWorld

# JAR 파일 실행
java -jar app.jar
```

### 문제 해결

#### 문제: 명령을 찾을 수 없음
**해결 방법:**
- 설치 확인: `java -version`
- JAVA_HOME 확인: `echo $JAVA_HOME`
- PATH 확인: `echo $PATH`

## macOS 환경 설정

### 설치 방법

#### 방법 1: Homebrew 사용 (권장)
```bash
# Homebrew 설치 (없는 경우)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# OpenJDK 설치
brew install openjdk@17
# 또는
brew install openjdk@21

# 심볼릭 링크 생성
sudo ln -sfn /opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-17.jdk
```

#### 방법 2: SDKMAN 사용 (버전 관리, 권장)
```bash
# SDKMAN 설치
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"

# Java 설치
sdk install java 17.0.2-open
sdk default java 17.0.2-open
```

#### 방법 3: 공식 설치 프로그램 사용
1. [Oracle JDK](https://www.oracle.com/java/technologies/downloads/) 또는 [OpenJDK](https://adoptium.net/) 다운로드
2. `.dmg` 파일 실행 및 설치

### 환경 변수 설정

Homebrew 사용 시:
```bash
# ~/.zshrc에 추가
export JAVA_HOME=$(/usr/libexec/java_home -v 17)
export PATH=$JAVA_HOME/bin:$PATH
```

SDKMAN 사용 시 자동으로 설정됩니다.

### 컴파일/빌드 방법

```bash
# 컴파일
javac HelloWorld.java

# 실행
java HelloWorld
```

### Apple Silicon (M1/M2) 지원

Java는 Apple Silicon을 네이티브 지원합니다.

```bash
# 아키텍처 확인
java -version

# 네이티브 실행 (자동)
java HelloWorld
```

### 실행 방법

```bash
java HelloWorld
java -jar app.jar
```

### 문제 해결

#### 문제: Command Line Tools 필요
**해결 방법:**
- `xcode-select --install` 실행

## 기본 사용법

### Hello World 예제

```java
// HelloWorld.java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

```bash
# 컴파일
javac HelloWorld.java

# 실행
java HelloWorld
```

### 기본 명령어

```bash
# Java 버전 확인
java -version
javac -version

# 컴파일
javac [파일명].java

# 실행
java [클래스명]

# JAR 파일 생성
jar cvf app.jar *.class

# JAR 파일 실행
java -jar app.jar

# 클래스패스 지정
java -cp ".:lib/*" MainClass
```

## 의존성 관리

### Maven 사용

```bash
# Maven 설치
# Windows: choco install maven
# Linux: sudo apt install maven
# macOS: brew install maven

# 프로젝트 생성
mvn archetype:generate -DgroupId=com.example -DartifactId=myapp -DarchetypeArtifactId=maven-archetype-quickstart

# 빌드
mvn compile

# 실행
mvn exec:java -Dexec.mainClass="com.example.App"

# 패키징
mvn package
```

### Gradle 사용

```bash
# Gradle 설치
# Windows: choco install gradle
# Linux: sudo apt install gradle
# macOS: brew install gradle

# 프로젝트 초기화
gradle init

# 빌드
gradle build

# 실행
gradle run
```

### pom.xml (Maven)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project>
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>myapp</artifactId>
    <version>1.0-SNAPSHOT</version>
    <dependencies>
        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <version>4.13.2</version>
        </dependency>
    </dependencies>
</project>
```

## IDE 및 에디터 설정

### 추천 IDE/에디터

- **IntelliJ IDEA**: JetBrains의 Java 전용 IDE
- **Eclipse**: 오픈소스 Java IDE
- **VS Code**: Java 확장 프로그램 설치
- **NetBeans**: 오픈소스 IDE

### VS Code 설정 예시

1. VS Code 설치
2. Extension Pack for Java 설치
3. 자동 포매팅 설정 (`.vscode/settings.json`):
```json
{
    "[java]": {
        "editor.defaultFormatter": "redhat.java",
        "editor.formatOnSave": true
    }
}
```

## 문제 해결

### 일반적인 오류

#### 오류 1: class file not found
**원인**: 클래스패스 문제
**해결**: `-cp` 옵션으로 클래스패스 지정

#### 오류 2: cannot find symbol
**원인**: 컴파일 순서 문제 또는 클래스 누락
**해결**: 모든 의존 클래스 컴파일, 클래스패스 확인

#### 오류 3: UnsupportedClassVersionError
**원인**: Java 버전 불일치
**해결**: JDK 버전 확인, 재컴파일

### 플랫폼별 주의사항

- **Windows**: 경로 구분자 (`;`), JAVA_HOME 설정
- **Linux**: 권한 문제, 여러 버전 관리
- **macOS**: 시스템 Java 사용 지양, Homebrew 권장

## 참고 자료

- Java 공식 문서: https://docs.oracle.com/javase/
- OpenJDK: https://openjdk.org/
- Maven 문서: https://maven.apache.org/
- Gradle 문서: https://gradle.org/

## 업데이트 이력

- 2024-01-XX: 초기 버전 작성

