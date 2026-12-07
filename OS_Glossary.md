# 운영체제 용어 정리 — AI 개발 환경

Windows, Linux, CLI, Docker, 로컬 LLM 활용을 위한 참고 자료.

## 1. 운영체제 기본

| 용어         | 설명                              |
|--------------|-----------------------------------|
| OS           | 하드웨어 및 소프트웨어 자원 관리  |
| Kernel       | CPU, 메모리, 장치를 관리하는 핵심 |
| User Mode    | 일반 응용 프로그램 실행 영역      |
| Kernel Mode  | 높은 권한의 커널 실행 영역        |
| System Call  | 운영체제 기능 요청 인터페이스     |
| Shell        | 명령 해석 및 실행 프로그램        |
| Terminal     | 문자 기반 상호작용 인터페이스     |
| CLI          | 명령어 기반 인터페이스            |
| GUI          | 그래픽 인터페이스                 |
| TUI          | 텍스트 기반 화면 인터페이스       |
| Architecture | x86, x64, ARM64 등 CPU 구조       |
| Distribution | Ubuntu, Debian 등 리눅스 배포판   |
| ABI          | 바이너리 수준 호환 규약           |

## 2. 터미널 및 Shell

| 용어                    | 설명                                             |
|-------------------------|--------------------------------------------------|
| CMD                     | Windows 명령 해석기                              |
| PowerShell              | 객체 기반 셸 및 스크립트 환경                    |
| Bash                    | 리눅스에서 널리 사용하는 셸                      |
| Zsh                     | macOS 등에서 사용하는 셸                         |
| WSL / WSL2              | Windows의 Linux 실행 환경 / Linux 커널 기반 환경 |
| SSH                     | 암호화 원격 접속                                 |
| Prompt                  | 명령 입력 대기 표시                              |
| Alias                   | 명령 별칭                                        |
| Pipe                    | 앞 명령의 출력을 다음 명령 입력으로 전달         |
| Redirection             | 입출력 대상 변경                                 |
| stdin / stdout / stderr | 표준 입력 / 출력 / 오류                          |
| Exit Code               | 프로그램 종료 상태                               |
| Script                  | 명령을 모아 작성한 파일                          |
| PTY / TTY               | 가상 터미널 / 터미널 장치 인터페이스             |

## 3. 파일 시스템 및 경로

| 용어                     | 설명                              |
|--------------------------|-----------------------------------|
| File System              | 파일과 디렉터리 관리 체계         |
| Directory                | 폴더                              |
| Root Directory           | 최상위 디렉터리                   |
| Home Directory           | 사용자 개인 디렉터리              |
| CWD                      | 현재 작업 경로                    |
| Absolute / Relative Path | 절대 / 상대 경로                  |
| PATH                     | 실행 프로그램 검색 경로 목록      |
| Environment Variable     | 환경 변수                         |
| Symbolic Link            | 다른 경로를 가리키는 링크         |
| Hard Link                | 동일 파일 데이터에 대한 다른 이름 |
| Mount                    | 파일 시스템을 경로에 연결         |
| Volume                   | 논리적 저장 공간                  |
| Inode                    | 리눅스 파일 메타데이터 구조       |
| Hidden File              | 숨김 파일                         |

## 4. 프로세스 및 스레드

| 용어                     | 설명                                      |
|--------------------------|-------------------------------------------|
| Process / Thread         | 실행 중인 프로그램 / 내부 실행 단위       |
| PID / PPID               | 프로세스 / 부모 프로세스 식별자           |
| Child Process            | 부모가 생성한 프로세스                    |
| Foreground / Background  | 전면 / 백그라운드 실행                    |
| Daemon / Windows Service | 백그라운드 서비스 프로그램                |
| systemd                  | 리눅스 시스템 및 서비스 관리자            |
| Signal                   | 프로세스 제어 신호                        |
| SIGTERM / SIGKILL        | 종료 요청 / 강제 종료                     |
| Zombie Process           | 종료 상태가 아직 회수되지 않은 프로세스   |
| IPC                      | 프로세스 간 통신                          |
| Context Switch           | CPU 실행 대상 전환                        |
| Deadlock                 | 서로 자원을 기다리며 진행하지 못하는 상태 |

## 5. 권한 및 보안

| 용어                 | 설명                              |
|----------------------|-----------------------------------|
| Root / Administrator | 리눅스 최고 권한 / Windows 관리자 |
| sudo                 | 다른 사용자 권한으로 명령 실행    |
| UAC                  | Windows 사용자 계정 컨트롤        |
| ACL                  | 접근 제어 목록                    |
| chmod / chown        | 파일 권한 / 소유자 변경           |
| UID / GID            | 사용자 / 그룹 식별 번호           |
| rwx                  | 읽기, 쓰기, 실행 권한             |
| Sandbox              | 접근 및 실행 범위 제한            |
| Privilege Escalation | 권한 상승                         |
| Least Privilege      | 최소 권한 원칙                    |
| Execution Policy     | PowerShell 스크립트 실행 정책     |
| Credential / Secret  | 자격 증명 / 민감 정보             |
| SSH Key              | SSH 인증 키                       |
| Certificate          | 인증서                            |
| Allowlist / Denylist | 허용 / 차단 목록                  |

## 6. 네트워크 및 통신

| 용어                             | 설명                                       |
|----------------------------------|--------------------------------------------|
| IP Address / Port                | 네트워크 주소 / 서비스 식별 번호           |
| Localhost / Loopback             | 자기 자신을 가리키는 호스트명 / 인터페이스 |
| Bind / Listen                    | 주소와 포트 연결 / 연결 대기               |
| Socket                           | 통신 엔드포인트                            |
| TCP / UDP                        | 연결 기반 / 비연결 기반 전송               |
| HTTP / HTTPS / TLS               | 웹 통신 / 암호화 웹 통신 / 보안 통신       |
| DNS                              | 이름 해석                                  |
| Gateway / Subnet                 | 네트워크 통로 / 논리적 네트워크 분할       |
| NAT / Bridge                     | 주소 변환 / 네트워크 연결                  |
| Port Forwarding                  | 포트 요청 전달                             |
| Firewall / Proxy / Reverse Proxy | 접근 제어 / 요청 중계 / 서버 앞 중계       |
| VPN                              | 가상 사설 네트워크                         |
| Endpoint / Timeout               | 접근 지점 / 대기 시간 제한                 |
| WebSocket / SSE                  | 양방향 통신 / 서버 이벤트 전송             |

## 7. 가상화 및 Docker

| 용어                        | 설명                                     |
|-----------------------------|------------------------------------------|
| Virtualization / VM         | 자원 가상화 / 가상 머신                  |
| Host OS / Guest OS          | 호스트 / 가상 머신 운영체제              |
| Hypervisor                  | 가상 머신 관리 소프트웨어                |
| Snapshot                    | 특정 시점 상태 저장                      |
| Container / Image           | 격리 실행 환경 / 실행 파일 및 설정 묶음  |
| Dockerfile / Docker Compose | 이미지 빌드 명세 / 다중 컨테이너 관리    |
| Registry                    | 이미지 저장소                            |
| Volume / Bind Mount         | 영속 저장 공간 / 호스트 경로 연결        |
| Namespace / cgroups         | 자원 접근 격리 / 자원 제한 및 관리       |
| OverlayFS / Layer           | 계층 파일 시스템 / 이미지 계층           |
| OCI                         | Open Container Initiative, 컨테이너 표준 |

## 8. 패키지 관리자 및 실행 환경

| 용어                           | 설명                                         |
|--------------------------------|----------------------------------------------|
| Package / Package Manager      | 배포 묶음 / 설치 및 의존성 관리              |
| Dependency / Repository        | 의존 구성 요소 / 저장소                      |
| Runtime / SDK                  | 실행 환경 / 개발 도구 모음                   |
| npm / npx                      | Node.js 패키지 관리 / 패키지 명령 실행       |
| pip / uv / uvx                 | Python 설치 / 프로젝트 관리 / 격리 도구 실행 |
| venv / Conda                   | Python 가상 환경 / 패키지 및 환경 관리       |
| apt / dnf / yum                | Linux 패키지 관리자                          |
| winget / Chocolatey / Homebrew | Windows 또는 macOS/Linux 패키지 관리자       |
| Lock File                      | 의존성 버전 고정                             |
| Global / Local Install         | 전역 / 프로젝트 설치                         |
| DLL / SO                       | Windows / Linux 동적 라이브러리              |

## 9. 하드웨어 및 메모리

| 용어                        | 설명                            |
|-----------------------------|---------------------------------|
| CPU / GPU / NPU             | 범용 / 병렬 / 신경망 연산 장치  |
| RAM / VRAM                  | 시스템 / GPU 메모리             |
| CUDA / ROCm / DirectML      | GPU 연산 플랫폼 및 API          |
| Virtual Memory              | 가상 주소 공간 기반 메모리 관리 |
| Swap / Page File            | 디스크 기반 메모리 보조 공간    |
| OOM                         | 메모리 부족                     |
| Cache                       | 빠른 접근을 위한 임시 저장      |
| Memory Leak / Shared Memory | 메모리 누수 / 공유 메모리       |
| SIMD / AVX / AVX2           | 병렬 데이터 명령 및 확장        |
| GPU Offloading              | GPU에 연산 위임                 |
| Bottleneck                  | 성능 제한 요소                  |

## 10. AI 실행 환경

| 용어                              | 설명                                           |
|-----------------------------------|------------------------------------------------|
| LLM / Local LLM                   | 대규모 언어 모델 / 로컬 실행 모델              |
| Inference / Inference Engine      | 추론 / 추론 엔진                               |
| Ollama / llama.cpp                | 로컬 모델 관리 / C/C++ 추론 엔진               |
| GGUF / Quantization               | 모델 파일 형식 / 정밀도 축소                   |
| Context Window / Token / KV Cache | 문맥 범위 / 처리 단위 / 추론 캐시              |
| API Key / Rate Limit              | API 인증 키 / 요청량 제한                      |
| Agent / MCP / MCP Server          | 도구 활용 AI / 외부 도구 연결 표준 / 제공 서버 |
| Tool Calling / Hook / Skill       | 도구 호출 / 이벤트 실행 / 작업 지침 및 리소스  |
| Headless / Streaming / RAG        | GUI 없는 실행 / 순차 전달 / 검색 증강 생성     |

## 11. Windows / Linux 명령어 비교

| 목적               | CMD                     | Bash                |
|--------------------|-------------------------|---------------------|
| 경로               | cd                      | pwd                 |
| 목록               | dir                     | ls -al              |
| 복사 / 이동 / 삭제 | copy / move / del       | cp / mv / rm        |
| 내용 / 검색        | type / findstr          | cat / grep          |
| 실행 파일          | where                   | which               |
| 프로세스           | tasklist / taskkill     | ps aux / kill       |
| 환경 변수          | set                     | printenv            |
| 네트워크           | ipconfig / netstat -ano | ip addr / ss -tulpn |
| 자원               | systeminfo              | free -h / df -h     |
| 사용자 / 도움말    | whoami / 명령어 /?      | whoami / man        |

## 12. 추천 학습 순서

터미널 → 패키지 관리 → 프로세스 및 권한 → 네트워크 → 가상화 → AI 실행
환경 → 로컬 LLM 최적화.
