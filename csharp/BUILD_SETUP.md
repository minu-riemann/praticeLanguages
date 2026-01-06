# C# 빌드 및 실행 환경 설정 가이드

## 개요

- **언어 버전**: C# 12 (.NET 8.0)
- **지원 플랫폼**: Windows, Linux, macOS
- **필수 요구사항**: .NET SDK 8.0+ (권장)

## Windows 환경 설정

### 설치 방법

#### 방법 1: 공식 설치 프로그램 사용 (권장)
1. [.NET 공식 웹사이트](https://dotnet.microsoft.com/download)에서 .NET SDK 다운로드
2. 설치 프로그램 실행 및 기본 설정으로 설치
3. 설치 시 자동으로 PATH에 추가됨

#### 방법 2: Chocolatey 사용
```powershell
choco install dotnet-sdk
```

#### 방법 3: Winget 사용
```powershell
winget install Microsoft.DotNet.SDK.8
```

### 환경 변수 설정

설치 프로그램 사용 시 자동으로 설정됩니다.

### 컴파일/빌드 방법

```powershell
# .NET 버전 확인
dotnet --version

# 새 프로젝트 생성
dotnet new console -n HelloWorld
cd HelloWorld

# 빌드
dotnet build

# 실행
dotnet run

# 릴리스 빌드
dotnet build -c Release

# 실행 파일 생성
dotnet publish -c Release
```

### 실행 방법

```powershell
# dotnet run 사용
dotnet run

# 또는 실행 파일 실행
.\bin\Debug\net8.0\HelloWorld.exe
.\bin\Release\net8.0\publish\HelloWorld.exe
```

### 문제 해결

#### 문제: 'dotnet'은(는) 내부 또는 외부 명령이 아닙니다
**해결 방법:**
- PowerShell 재시작
- PATH 확인: `$env:PATH`
- .NET SDK 재설치

## Linux 환경 설정

### 설치 방법

#### Ubuntu/Debian 계열:
```bash
# Microsoft 패키지 저장소 추가
wget https://packages.microsoft.com/config/ubuntu/22.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
rm packages-microsoft-prod.deb

# .NET SDK 설치
sudo apt update
sudo apt install -y dotnet-sdk-8.0
```

#### CentOS/RHEL/Fedora 계열:
```bash
# Fedora
sudo dnf install dotnet-sdk-8.0

# CentOS/RHEL
sudo dnf install dotnet-sdk-8.0
```

#### Arch Linux 계열:
```bash
sudo pacman -S dotnet-sdk
```

### 환경 변수 설정

일반적으로 추가 설정 불필요 (패키지 매니저가 자동 설정)

### 컴파일/빌드 방법

```bash
# 새 프로젝트 생성
dotnet new console -n HelloWorld
cd HelloWorld

# 빌드
dotnet build

# 실행
dotnet run

# 릴리스 빌드
dotnet build -c Release
```

### 실행 방법

```bash
dotnet run
./bin/Debug/net8.0/HelloWorld
```

### 문제 해결

#### 문제: 명령을 찾을 수 없음
**해결 방법:**
- 설치 확인: `dotnet --version`
- PATH 확인: `echo $PATH`

## macOS 환경 설정

### 설치 방법

#### 방법 1: Homebrew 사용 (권장)
```bash
# Homebrew 설치 (없는 경우)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# .NET SDK 설치
brew install --cask dotnet-sdk
```

#### 방법 2: 공식 설치 프로그램 사용
1. [.NET 공식 웹사이트](https://dotnet.microsoft.com/download)에서 macOS용 설치 프로그램 다운로드
2. `.pkg` 파일 실행 및 설치

### 환경 변수 설정

Homebrew 또는 설치 프로그램 사용 시 자동으로 설정됩니다.

### 컴파일/빌드 방법

```bash
# 새 프로젝트 생성
dotnet new console -n HelloWorld
cd HelloWorld

# 빌드
dotnet build

# 실행
dotnet run
```

### Apple Silicon (M1/M2) 지원

.NET은 Apple Silicon을 네이티브 지원합니다.

```bash
# 아키텍처 확인
dotnet --info

# 네이티브 실행 (자동)
dotnet run
```

### 실행 방법

```bash
dotnet run
./bin/Debug/net8.0/HelloWorld
```

### 문제 해결

#### 문제: Command Line Tools 필요
**해결 방법:**
- `xcode-select --install` 실행

## 기본 사용법

### Hello World 예제

```csharp
// Program.cs
using System;

class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("Hello, World!");
    }
}
```

```bash
# 프로젝트 생성
dotnet new console -n HelloWorld
cd HelloWorld

# 실행
dotnet run
```

### 기본 명령어

```bash
# .NET 버전 확인
dotnet --version
dotnet --info

# 새 프로젝트 생성
dotnet new [템플릿] -n [프로젝트명]

# 사용 가능한 템플릿 확인
dotnet new list

# 빌드
dotnet build

# 실행
dotnet run

# 테스트
dotnet test

# 패키지 추가
dotnet add package [패키지명]

# 패키지 제거
dotnet remove package [패키지명]

# NuGet 패키지 복원
dotnet restore

# 실행 파일 게시
dotnet publish -c Release
```

## 의존성 관리

### NuGet 패키지 사용

```bash
# 패키지 추가
dotnet add package Newtonsoft.Json

# 패키지 제거
dotnet remove package Newtonsoft.Json

# 패키지 복원
dotnet restore
```

### .csproj 파일

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net8.0</TargetFramework>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Newtonsoft.Json" Version="13.0.3" />
  </ItemGroup>
</Project>
```

## IDE 및 에디터 설정

### 추천 IDE/에디터

- **Visual Studio**: Microsoft의 공식 IDE (Windows/Mac)
- **Visual Studio Code**: C# 확장 프로그램 설치
- **Rider**: JetBrains의 .NET IDE
- **Visual Studio for Mac**: Mac 전용 IDE

### VS Code 설정 예시

1. VS Code 설치
2. C# 확장 프로그램 설치
3. 자동 포매팅 설정 (`.vscode/settings.json`):
```json
{
    "[csharp]": {
        "editor.defaultFormatter": "ms-dotnettools.csharp",
        "editor.formatOnSave": true
    }
}
```

## 문제 해결

### 일반적인 오류

#### 오류 1: The type or namespace name could not be found
**원인**: using 문 누락 또는 NuGet 패키지 미설치
**해결**: 필요한 using 추가, `dotnet add package` 실행

#### 오류 2: CS0246: The type or namespace name could not be found
**원인**: 프로젝트 참조 누락
**해결**: `dotnet add reference` 실행

#### 오류 3: NuGet package restore failed
**원인**: 네트워크 문제 또는 패키지 소스 문제
**해결**: `dotnet restore` 실행, NuGet 소스 확인

### 플랫폼별 주의사항

- **Windows**: Visual Studio 통합, 경로 구분자
- **Linux**: 권한 문제, 패키지 매니저 차이
- **macOS**: Apple Silicon 지원, Xcode 필요 (일부 경우)

## 참고 자료

- .NET 공식 문서: https://learn.microsoft.com/dotnet/
- C# 가이드: https://learn.microsoft.com/dotnet/csharp/
- NuGet: https://www.nuget.org/
- .NET API 참조: https://learn.microsoft.com/dotnet/api/

## 업데이트 이력

- 2024-01-XX: 초기 버전 작성

