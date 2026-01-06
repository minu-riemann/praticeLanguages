# SQL 빌드 및 실행 환경 설정 가이드

## 개요

- **데이터베이스**: MySQL, PostgreSQL, SQLite 등
- **지원 플랫폼**: Windows, Linux, macOS
- **필수 요구사항**: 데이터베이스 서버 또는 SQLite (파일 기반)

## Windows 환경 설정

### 설치 방법

#### MySQL:
```powershell
# Chocolatey 사용
choco install mysql

# 또는 공식 설치 프로그램 다운로드
# https://dev.mysql.com/downloads/mysql/
```

#### PostgreSQL:
```powershell
# Chocolatey 사용
choco install postgresql

# 또는 공식 설치 프로그램 다운로드
# https://www.postgresql.org/download/windows/
```

#### SQLite:
```powershell
# Chocolatey 사용
choco install sqlite

# 또는 공식 웹사이트에서 다운로드
# https://www.sqlite.org/download.html
```

### 실행 방법

#### MySQL:
```powershell
# MySQL 서버 시작
net start MySQL80

# MySQL 클라이언트 실행
mysql -u root -p

# SQL 파일 실행
mysql -u root -p database_name < script.sql
```

#### PostgreSQL:
```powershell
# PostgreSQL 서버 시작
net start postgresql-x64-[버전]

# psql 클라이언트 실행
psql -U postgres

# SQL 파일 실행
psql -U postgres -d database_name -f script.sql
```

#### SQLite:
```powershell
# SQLite 실행
sqlite3 database.db

# SQL 파일 실행
sqlite3 database.db < script.sql
```

### 문제 해결

#### 문제: 서버 연결 실패
**해결 방법:**
- 서버 실행 상태 확인
- 포트 확인 (MySQL: 3306, PostgreSQL: 5432)
- 방화벽 설정 확인

## Linux 환경 설정

### 설치 방법

#### MySQL:
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install mysql-server

# Fedora
sudo dnf install mysql-server

# Arch Linux
sudo pacman -S mysql

# 서버 시작
sudo systemctl start mysql
sudo systemctl enable mysql
```

#### PostgreSQL:
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install postgresql postgresql-contrib

# Fedora
sudo dnf install postgresql-server

# Arch Linux
sudo pacman -S postgresql

# 서버 시작
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

#### SQLite:
```bash
# Ubuntu/Debian
sudo apt install sqlite3

# Fedora
sudo dnf install sqlite

# Arch Linux
sudo pacman -S sqlite
```

### 실행 방법

#### MySQL:
```bash
# MySQL 클라이언트 실행
mysql -u root -p

# SQL 파일 실행
mysql -u root -p database_name < script.sql
```

#### PostgreSQL:
```bash
# psql 클라이언트 실행
sudo -u postgres psql

# SQL 파일 실행
psql -U postgres -d database_name -f script.sql
```

#### SQLite:
```bash
# SQLite 실행
sqlite3 database.db

# SQL 파일 실행
sqlite3 database.db < script.sql
```

### 문제 해결

#### 문제: 권한 거부
**해결 방법:**
- sudo 사용
- 사용자 권한 확인

## macOS 환경 설정

### 설치 방법

#### MySQL:
```bash
# Homebrew 사용
brew install mysql

# 서버 시작
brew services start mysql
```

#### PostgreSQL:
```bash
# Homebrew 사용
brew install postgresql@15

# 서버 시작
brew services start postgresql@15
```

#### SQLite:
```bash
# Homebrew 사용 (일반적으로 기본 포함)
brew install sqlite
```

### 실행 방법

#### MySQL:
```bash
mysql -u root -p
mysql -u root -p database_name < script.sql
```

#### PostgreSQL:
```bash
psql -U postgres
psql -U postgres -d database_name -f script.sql
```

#### SQLite:
```bash
sqlite3 database.db
sqlite3 database.db < script.sql
```

### Apple Silicon (M1/M2) 지원

모든 주요 데이터베이스가 Apple Silicon을 지원합니다.

```bash
# 네이티브 실행 (자동)
mysql -u root -p
```

### 문제 해결

#### 문제: Command Line Tools 필요
**해결 방법:**
- `xcode-select --install` 실행

## 기본 사용법

### Hello World 예제 (SQLite)

```sql
-- hello.sql
CREATE TABLE IF NOT EXISTS greetings (
    id INTEGER PRIMARY KEY,
    message TEXT
);

INSERT INTO greetings (message) VALUES ('Hello, World!');
SELECT * FROM greetings;
```

```bash
# SQLite에서 실행
sqlite3 hello.db < hello.sql

# 또는 대화형 모드
sqlite3 hello.db
sqlite> .read hello.sql
```

### 기본 명령어

#### MySQL:
```bash
# 데이터베이스 생성
mysql -u root -p -e "CREATE DATABASE mydb;"

# 테이블 생성 및 데이터 삽입
mysql -u root -p mydb < schema.sql

# 쿼리 실행
mysql -u root -p -e "SELECT * FROM mydb.mytable;"
```

#### PostgreSQL:
```bash
# 데이터베이스 생성
createdb -U postgres mydb

# SQL 파일 실행
psql -U postgres -d mydb -f schema.sql

# 쿼리 실행
psql -U postgres -d mydb -c "SELECT * FROM mytable;"
```

#### SQLite:
```bash
# 데이터베이스 생성 및 실행
sqlite3 mydb.db

# SQL 파일 실행
sqlite3 mydb.db < schema.sql

# 쿼리 실행
sqlite3 mydb.db "SELECT * FROM mytable;"
```

## 데이터베이스 관리 도구

### 추천 도구

- **MySQL Workbench**: MySQL 전용 GUI 도구
- **pgAdmin**: PostgreSQL 전용 GUI 도구
- **DBeaver**: 범용 데이터베이스 관리 도구
- **TablePlus**: 현대적인 데이터베이스 관리 도구
- **VS Code**: SQL 확장 프로그램 (SQLite, MySQL 등)

### VS Code 설정 예시

1. VS Code 설치
2. SQL 확장 프로그램 설치 (예: SQLTools)
3. 데이터베이스 연결 설정

## 문제 해결

### 일반적인 오류

#### 오류 1: Access denied
**원인**: 인증 실패
**해결**: 사용자명/비밀번호 확인, 권한 확인

#### 오류 2: Table doesn't exist
**원인**: 테이블 미생성 또는 데이터베이스 선택 안 됨
**해결**: 테이블 생성, USE 문 실행

#### 오류 3: Connection refused
**원인**: 서버 미실행 또는 포트 문제
**해결**: 서버 실행 상태 확인, 포트 확인

### 플랫폼별 주의사항

- **Windows**: 서비스 관리, 방화벽 설정
- **Linux**: systemd 서비스 관리, 권한 문제
- **macOS**: Homebrew 서비스 관리, Apple Silicon 지원

## 참고 자료

- MySQL 문서: https://dev.mysql.com/doc/
- PostgreSQL 문서: https://www.postgresql.org/docs/
- SQLite 문서: https://www.sqlite.org/docs.html
- SQL 튜토리얼: https://www.w3schools.com/sql/

## 업데이트 이력

- 2024-01-XX: 초기 버전 작성

