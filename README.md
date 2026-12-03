
# 오픈소스SW 개론 3차 과제

## 1. 과제 개요

Linux의 기본 명령어를 활용하여 Shell Script를 작성하고,
Git과 GitHub를 이용하여 소스코드의 변경 이력을 관리하는 과제이다.

각 문제의 기본 기능을 먼저 구현한 후 추가 기능을 구현하였으며,
각 구현 단계별로 Commit과 Push를 진행하였다.

## 2. 개발 환경

- OS : Windows / WSL2 (Ubuntu 24.04)
- Shell : Bash
- Editor : Vim
- Version Control : Git
- Remote Repository : GitHub

## 3. 문제별 구현 내용

| 문제 | 파일명 | 기본 기능 | 추가 기능 |
| --- | --- | --- | --- |
| Problem 1 | problem1.sh | 디렉터리 및 파일 생성, 트리 구조 출력 | .tar 파일 생성 |
| Problem 2 | problem2.sh | 파일 생성, 복사, 이름 변경 및 마지막 두 줄 출력 | 단어 수 출력 |
| Problem 3 | problem3.sh | 파일 생성 및 접근 권한 설정 | 권한 변경 이력 기록 |
| Problem 4 | problem4.sh | 로그 파일 생성 및 경로 검색 | 검색된 로그 파일의 총 개수 출력 |
| Problem 5 | problem5.sh | ssh 프로세스 검색 및 grep 제외 | PID만 따로 출력 |

## 4. 문제별 사용 명령어

### Problem 1. 디렉터리 및 파일 생성

- mkdir : 디렉터리 생성
- touch : 파일 생성
- cd : 디렉터리 이동
- tree : 디렉터리 구조 출력
- tar : 아카이브 파일 생성

### Problem 2. 파일 복사 및 이동

- touch : 파일 생성
- echo : 문자열 출력 및 파일 내용 작성
- cp : 파일 복사
- mv : 파일 이동 및 이름 변경
- tail : 파일의 마지막 부분 출력
- wc -w : 파일의 단어 수 출력

### Problem 3. 파일 권한 설정

- echo : 파일 내용 작성
- chmod : 파일 접근 권한 변경
- ls -l : 파일 상세 정보 출력
- date : 현재 날짜 및 시간 출력
- >> : 기존 파일에 내용 추가

### Problem 4. 파일 검색

- mkdir : 디렉터리 생성
- touch : 로그 파일 생성
- find : 조건에 맞는 파일 검색
- wc -l : 검색 결과의 줄 수 계산
- | : 명령어의 출력 결과를 다음 명령어에 전달

### Problem 5. 프로세스 탐색

- ps -ef : 실행 중인 모든 프로세스의 상세 정보 출력
- grep : 특정 문자열이 포함된 데이터 검색
- grep -v : 특정 문자열이 포함된 데이터 제외
- awk : 원하는 항목 추출 및 출력

## 5. 실행 방법

각 스크립트는 다음 명령어를 이용하여 실행할 수 있다.

```bash
bash problem1.sh
bash problem2.sh
bash problem3.sh
bash problem4.sh
bash problem5.sh
```

### 실행 시 참고사항

- 생성되는 실습 파일 및 디렉터리는 홈 디렉터리에 저장된다.
- 기존에 동일한 이름의 파일이 존재할 경우 실행 전에 내용을 확인하고 백업한다.
- Problem 1의 실행을 위해 tree 명령어가 설치되어 있어야 한다.
- Problem 3은 private.sh의 권한을 500으로 설정한다.
- Problem 3을 다시 실행할 경우 아래 명령어로 쓰기 권한을 먼저 부여한다.

```bash
chmod u+w ~/private.sh
```

- Problem 4의 검색 결과는 홈 디렉터리에 존재하는 로그 파일에 따라 달라질 수 있다.
- Problem 5는 실행 중인 ssh 관련 프로세스가 없으면 출력 결과가 나타나지 않을 수 있다.

## 6. Git 및 GitHub 활용

- Git을 이용하여 각 스크립트의 변경 이력을 관리하였다.
- 기본 기능과 추가 기능의 구현 과정을 각각 Commit하였다.
- Push를 통해 로컬 저장소의 변경 내용을 GitHub에 반영하였다.
- .gitignore를 이용하여 불필요한 파일 및 민감한 정보가 포함될 수 있는 파일을 추적 대상에서 제외하도록 설정하였다.

