# Python 빌드 및 실행 환경 설정 가이드

## 개요

- **언어 버전**: Python 3.11+ (Python 3.12 권장)
- **지원 플랫폼**: Windows, Linux, macOS
- **필수 요구사항**: Python 인터프리터, pip (패키지 관리자)

## Windows 환경 설정

### 설치 방법

#### 방법 1: 공식 설치 프로그램 사용 (권장)
1. [Python 공식 웹사이트](https://www.python.org/downloads/)에서 Windows용 설치 프로그램 다운로드
2. 설치 프로그램 실행
3. **중요**: "Add Python to PATH" 옵션 체크
4. "Install Now" 클릭하여 설치

#### 방법 2: Microsoft Store 사용
1. Microsoft Store에서 "Python 3.12" 검색
2. 설치 클릭

#### 방법 3: Chocolatey 사용
```powershell
choco install python
```

#### 방법 4: Scoop 사용
```powershell
scoop install python
```

### 환경 변수 설정

설치 프로그램 사용 시 "Add Python to PATH" 옵션을 체크하면 자동으로 설정됩니다.

수동 설정이 필요한 경우:
- PATH에 `C:\Python312` 및 `C:\Python312\Scripts` 추가

### 실행 방법

```powershell
# Python 버전 확인
python --version

# Python 실행
python script.py

# 대화형 모드
python

# pip 사용
pip --version
pip install [패키지명]
```

### 문제 해결

#### 문제: 'python'은(는) 내부 또는 외부 명령이 아닙니다
**해결 방법:**
- PATH 환경 변수 확인
- PowerShell 재시작
- "Add Python to PATH" 옵션으로 재설치

#### 문제: 여러 Python 버전 충돌
**해결 방법:**
- `py` 런처 사용: `py -3.12 script.py`
- 가상 환경 사용 권장

## Linux 환경 설정

### 설치 방법

#### Ubuntu/Debian 계열:
```bash
# Python 3 설치
sudo apt update
sudo apt install python3 python3-pip

# Python 3.12 설치 (PPA 사용)
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt update
sudo apt install python3.12 python3.12-venv python3.12-pip
```

#### CentOS/RHEL/Fedora 계열:
```bash
# Fedora
sudo dnf install python3 python3-pip

# CentOS/RHEL 8+
sudo dnf install python3 python3-pip
```

#### Arch Linux 계열:
```bash
sudo pacman -S python python-pip
```

### 환경 변수 설정

일반적으로 추가 설정 불필요 (패키지 매니저가 자동 설정)

### 실행 방법

```bash
# Python 3 실행
python3 script.py

# 또는 python 명령어 (일부 배포판)
python script.py

# 대화형 모드
python3

# pip 사용
pip3 install [패키지명]
```

### 문제 해결

#### 문제: python 명령어 없음
**해결 방법:**
- `python3` 사용
- 또는 심볼릭 링크 생성: `sudo ln -s /usr/bin/python3 /usr/bin/python`

## macOS 환경 설정

### 설치 방법

#### 방법 1: Homebrew 사용 (권장)
```bash
# Homebrew 설치 (없는 경우)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Python 설치
brew install python3

# Python 3.12 설치
brew install python@3.12
```

#### 방법 2: 공식 설치 프로그램 사용
1. [Python 공식 웹사이트](https://www.python.org/downloads/)에서 macOS용 설치 프로그램 다운로드
2. `.pkg` 파일 실행 및 설치

#### 방법 3: pyenv 사용 (버전 관리)
```bash
# pyenv 설치
brew install pyenv

# Python 3.12 설치
pyenv install 3.12.0
pyenv global 3.12.0

# 쉘 설정에 추가 (~/.zshrc)
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.zshrc
echo 'command -v pyenv >/dev/null || export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.zshrc
echo 'eval "$(pyenv init -)"' >> ~/.zshrc
source ~/.zshrc
```

### 환경 변수 설정

Homebrew 사용 시 자동으로 설정됩니다.

### 실행 방법

```bash
# Python 실행
python3 script.py

# 또는 python 명령어 (Homebrew 설치 시)
python script.py

# 대화형 모드
python3
```

### Apple Silicon (M1/M2) 지원

Python은 Apple Silicon을 네이티브 지원합니다.

```bash
# 아키텍처 확인
python3 -c "import platform; print(platform.machine())"

# 네이티브 실행 (자동)
python3 script.py
```

### 문제 해결

#### 문제: 시스템 Python 사용 경고
**해결 방법:**
- Homebrew로 설치한 Python 사용
- 또는 pyenv 사용 권장

## 기본 사용법

### Hello World 예제

```python
# hello.py
print("Hello, World!")
```

```bash
# 실행
python hello.py  # Windows
python3 hello.py  # Linux/macOS
```

### 기본 명령어

```bash
# Python 버전 확인
python --version  # Windows
python3 --version  # Linux/macOS

# pip 버전 확인
pip --version

# 패키지 설치
pip install [패키지명]

# 패키지 목록 확인
pip list

# 패키지 제거
pip uninstall [패키지명]

# requirements.txt에서 설치
pip install -r requirements.txt

# requirements.txt 생성
pip freeze > requirements.txt
```

## 의존성 관리

### 가상 환경 사용 (권장)

#### Windows:
```powershell
# 가상 환경 생성
python -m venv venv

# 가상 환경 활성화
.\venv\Scripts\Activate.ps1

# 비활성화
deactivate
```

#### Linux/macOS:
```bash
# 가상 환경 생성
python3 -m venv venv

# 가상 환경 활성화
source venv/bin/activate

# 비활성화
deactivate
```

### requirements.txt

```txt
# requirements.txt 예시
requests==2.31.0
numpy>=1.24.0
pandas~=2.0.0
```

```bash
# 설치
pip install -r requirements.txt
```

### pipenv 사용 (선택사항)

```bash
# pipenv 설치
pip install pipenv

# 프로젝트 초기화
pipenv install

# 패키지 설치
pipenv install [패키지명]

# 가상 환경 활성화
pipenv shell
```

## IDE 및 에디터 설정

### 추천 IDE/에디터

- **VS Code**: Python 확장 프로그램 설치
- **PyCharm**: JetBrains의 Python 전용 IDE
- **Sublime Text**: Anaconda 패키지
- **Vim/Neovim**: python-mode, jedi-vim

### VS Code 설정 예시

1. VS Code 설치
2. Python 확장 프로그램 설치
3. 자동 포매팅 설정 (`.vscode/settings.json`):
```json
{
    "[python]": {
        "editor.defaultFormatter": "ms-python.black-formatter",
        "editor.formatOnSave": true,
        "editor.codeActionsOnSave": {
            "source.organizeImports": true
        }
    }
}
```

## 문제 해결

### 일반적인 오류

#### 오류 1: ModuleNotFoundError
**원인**: 패키지 미설치
**해결**: `pip install [패키지명]`

#### 오류 2: pip command not found
**원인**: pip 미설치
**해결**: 
- Windows: 설치 프로그램에서 pip 옵션 선택
- Linux: `sudo apt install python3-pip`
- macOS: `brew install python3`

#### 오류 3: Permission denied
**원인**: 시스템 Python에 직접 설치 시도
**해결**: 가상 환경 사용 또는 `--user` 옵션 사용

### 플랫폼별 주의사항

- **Windows**: PATH 설정 중요, 여러 버전 관리
- **Linux**: python vs python3 구분
- **macOS**: 시스템 Python 사용 지양, Homebrew 권장

## 참고 자료

- Python 공식 문서: https://docs.python.org/
- Python 패키지 인덱스: https://pypi.org/
- Python 튜토리얼: https://docs.python.org/3/tutorial/

## 업데이트 이력

- 2024-01-XX: 초기 버전 작성

