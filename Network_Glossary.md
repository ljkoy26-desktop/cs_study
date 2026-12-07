# 네트워크 용어 정리 — AI 및 DB Client 개발

## 1. 네트워크 기본

| 용어                                | 설명                                              |
|-------------------------------------|---------------------------------------------------|
| Network / Host / Node               | 연결 체계 / 연결 장치 / 구성 노드                 |
| Client / Server / Peer              | 요청 주체 / 제공 주체 / 대등 통신 주체            |
| Packet / Frame / Segment / Datagram | IP 패킷 / 링크 프레임 / TCP 세그먼트 / 데이터그램 |
| NIC / MAC Address                   | 네트워크 인터페이스 / 링크 계층 주소              |
| Bandwidth / Throughput              | 최대 전송 용량 / 실제 전송량                      |
| Latency / RTT / Jitter              | 지연 / 왕복 시간 / 지연 변동                      |
| Packet Loss / MTU                   | 패킷 유실 / 최대 전송 단위                        |

## 2. OSI 7계층

| 용어            | 설명                        |
|-----------------|-----------------------------|
| L7 Application  | HTTP, DNS, SSH, FTP         |
| L6 Presentation | 인코딩, 암호화, 데이터 표현 |
| L5 Session      | 세션 관리                   |
| L4 Transport    | TCP, UDP, Port              |
| L3 Network      | IP, ICMP, Router            |
| L2 Data Link    | Ethernet, MAC, Switch       |
| L1 Physical     | 케이블, 전기 및 무선 신호   |

## 3. IP 주소

| 용어                                      | 설명                                             |
|-------------------------------------------|--------------------------------------------------|
| IPv4 / IPv6                               | 32비트 / 128비트 주소                            |
| Public / Private IP                       | 공인 / 사설 IP                                   |
| Static / Dynamic IP                       | 고정 / 동적 IP                                   |
| Loopback / Localhost                      | 자기 자신과 통신하는 인터페이스 / 호스트명       |
| Subnet / Subnet Mask / CIDR               | 논리적 분할 / 네트워크 구분 마스크 / 접두사 표기 |
| Gateway / Default Gateway                 | 네트워크 통로 / 기본 경로                        |
| Broadcast / Unicast / Multicast / Anycast | 전체 / 단일 / 그룹 / 여러 후보 중 하나에 전달    |
| 127.0.0.1 / ::1                           | IPv4 / IPv6 루프백                               |
| 0.0.0.0                                   | 미지정 주소, 서버 bind 시 모든 IPv4 인터페이스   |
| 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 | 사설 주소 범위                                   |
| 169.254.0.0/16                            | 링크 로컬                                        |
| 255.255.255.255                           | 제한 브로드캐스트                                |

## 4. 네트워크 종류 및 장비

| 용어                                 | 설명                                                            |
|--------------------------------------|-----------------------------------------------------------------|
| LAN / WAN / WLAN / VLAN              | 근거리 / 광역 / 무선 / 논리적 LAN                               |
| VPN / Intranet / Internet / Extranet | 가상 사설망 / 내부망 / 인터넷 / 제한 개방망                     |
| DMZ / Air Gap                        | 분리 네트워크 영역 / 물리적 격리                                |
| Hub / Switch / Router / AP / Bridge  | 신호 전달 / 링크 전달 / 패킷 라우팅 / 무선 접속 / 세그먼트 연결 |
| Firewall / Load Balancer / IDS / IPS | 접근 제어 / 부하 분산 / 침입 탐지 / 침입 방지                   |

## 5. TCP 및 소켓

| 용어                              | 설명                                          |
|-----------------------------------|-----------------------------------------------|
| TCP / UDP                         | 신뢰성 있는 바이트 스트림 / 비연결 데이터그램 |
| Socket / Port                     | 통신 인터페이스 / 전송 계층 식별 번호         |
| Bind / Listen / Accept / Connect  | 주소 연결 / 대기 / 수락 / 접속                |
| Send / Recv / Backlog             | 송신 / 수신 / 연결 대기 큐 설정               |
| Blocking / Non-blocking           | 완료 대기 / 즉시 반환                         |
| Synchronous / Asynchronous        | 동기 / 비동기 처리                            |
| Keepalive / Retransmission        | 유휴 연결 확인 / 재전송                       |
| Flow Control / Congestion Control | 수신 능력 / 네트워크 혼잡에 따른 전송 제어    |
| Nagle Algorithm / TCP_NODELAY     | 작은 전송 결합 / Nagle 비활성화               |
| Ephemeral Port                    | 임시 포트                                     |
| SYN / SYN-ACK / ACK               | TCP 3-way handshake 순서                      |
| LISTEN / SYN_SENT / SYN_RECEIVED  | 대기 / 연결 요청 / 요청 수신                  |
| ESTABLISHED                       | 연결 수립                                     |
| FIN_WAIT_1 / FIN_WAIT_2           | 종료 요청 후 확인 대기 / 상대 종료 대기       |
| CLOSE_WAIT / LAST_ACK             | 로컬 종료 대기 / 마지막 ACK 대기              |
| TIME_WAIT / CLOSING / CLOSED      | 지연 패킷 처리 대기 / 동시 종료 과정 / 종료   |

## 6. 주요 프로토콜 및 일반 포트

| 용어                | 설명                              |
|---------------------|-----------------------------------|
| HTTP / HTTPS        | 80 / 443                          |
| SSH / SFTP          | 22                                |
| FTP / FTPS          | 20, 21 / 21 또는 990              |
| Telnet / DNS / DHCP | 23 / 53 / 67, 68                  |
| SMTP / POP3 / IMAP  | 25, 587 / 110 / 143               |
| SNMP / NTP          | 161, 162 / 123                    |
| SMB / RDP           | 445 / 3389                        |
| LDAP / LDAPS        | 389 / 636                         |
| ICMP / ARP          | 포트 없음                         |
| MQTT / AMQP         | 1883, 8883 / 5672, 5671           |
| QUIC                | UDP 기반 보안 전송, 서비스별 포트 |

## 7. DNS

| 용어                     | 설명                                   |
|--------------------------|----------------------------------------|
| Domain / Hostname / FQDN | 도메인 / 호스트명 / 완전한 도메인 이름 |
| Resolver / Name Server   | 이름 해석 / DNS 정보 제공              |
| DNS Cache / TTL          | 조회 캐시 / 유지 시간                  |
| A / AAAA / CNAME         | IPv4 / IPv6 / 별칭 레코드              |
| MX / PTR / TXT / SRV     | 메일 / 역방향 / 텍스트 / 서비스 레코드 |
| Hosts File               | 로컬 이름 매핑                         |
| DNS Lookup / Reverse DNS | 정방향 / 역방향 조회                   |
| DoH / DoT                | HTTPS / TLS 기반 DNS                   |

## 8. NAT 및 가상 네트워크

| 용어                                | 설명                                                |
|-------------------------------------|-----------------------------------------------------|
| Routing / Routing Table / Hop / TTL | 경로 결정 / 경로 정보 / 전달 단계 / 전달 제한       |
| NAT / SNAT / DNAT / PAT             | 주소 변환 / 출발지 / 목적지 / 포트 기반 변환        |
| Port Forwarding                     | 포트 요청 전달                                      |
| Bridged / NAT / Host-only Network   | LAN 직접 연결 / 호스트 주소 변환 / 호스트 중심 격리 |
| Virtual NIC / Virtual Switch        | 가상 인터페이스 / 스위치                            |
| Overlay Network / Tunneling         | 논리적 상위 네트워크 / 캡슐화 전달                  |

## 9. 프록시 및 서버 구성

| 용어                                    | 설명                                         |
|-----------------------------------------|----------------------------------------------|
| Forward / Reverse Proxy                 | 클라이언트 대신 중계 / 서버 앞 중계          |
| Transparent / SOCKS / HTTP Proxy        | 명시 설정 없는 / 범용 / HTTP 중계            |
| API Gateway                             | 인증, 라우팅, 사용량 제어                    |
| Load Balancing / Round Robin            | 부하 분산 / 순차 분배                        |
| Health Check / Failover / HA / Cluster  | 상태 확인 / 장애 전환 / 고가용성 / 서버 집합 |
| Upstream / Downstream                   | 상위 백엔드 / 하위 통신 측                   |
| Bastion Host / Jump Server / SSH Tunnel | 접근 중계 호스트 / 경유 서버 / SSH 터널      |
| Nginx / HAProxy                         | 웹 서버 및 프록시 / 부하 분산 소프트웨어     |

## 10. HTTP 및 REST API

| 용어                                         | 설명                                                             |
|----------------------------------------------|------------------------------------------------------------------|
| Request / Response / Header / Body / Payload | 요청 / 응답 / 부가 정보 / 본문 / 전달 데이터                     |
| URL / URI / Endpoint                         | 위치 / 식별자 / 접근 지점                                        |
| Query / Path Parameter                       | 쿼리 / 경로 매개변수                                             |
| REST / RESTful API                           | 리소스 중심 아키텍처 / 이를 따르는 API                           |
| JSON / XML                                   | 데이터 표현 형식                                                 |
| Serialization / Deserialization              | 직렬화 / 역직렬화                                                |
| Content-Type / Cookie / Session              | 미디어 타입 / HTTP 상태 데이터 / 논리적 상태                     |
| Stateless / CORS / Idempotency               | 무상태 / 교차 출처 정책 / 멱등성                                 |
| Webhook / RPC / gRPC                         | 이벤트 요청 / 원격 호출 / RPC 프레임워크                         |
| GET / POST / PUT / PATCH / DELETE            | 조회 / 제출 / 전체 교체 / 일부 수정 / 삭제                       |
| HEAD / OPTIONS                               | 헤더 조회 / 통신 옵션 확인                                       |
| 200 / 201 / 204                              | 성공 / 생성 / 본문 없음                                          |
| 301 / 302 / 304                              | 영구 이동 / 임시 이동 / 수정 없음                                |
| 400 / 401 / 403 / 404 / 405                  | 잘못된 요청 / 인증 필요 / 접근 거부 / 없음 / 메서드 불허         |
| 408 / 409 / 413 / 415 / 429                  | 시간 초과 / 충돌 / 크기 초과 / 미지원 형식 / 요청 제한           |
| 500 / 502 / 503 / 504                        | 서버 오류 / 게이트웨이 오류 / 서비스 불가 / 게이트웨이 시간 초과 |

## 11. 실시간 통신

| 용어                                 | 설명                                       |
|--------------------------------------|--------------------------------------------|
| Polling / Long Polling               | 반복 조회 / 응답 지연 조회                 |
| WebSocket / SSE / Streaming          | 양방향 / 서버 이벤트 / 순차 전달           |
| Chunked Transfer                     | HTTP/1.1 청크 전송                         |
| Full Duplex / Half Duplex / Simplex  | 동시 양방향 / 교대 양방향 / 단방향         |
| Heartbeat / Reconnect / Backpressure | 상태 확인 / 재접속 / 수신 속도에 맞춘 제어 |
| HTTP/2 / HTTP/3                      | 스트림 다중화 / QUIC 기반 HTTP             |

## 12. 보안 및 암호화

| 용어                                           | 설명                                                         |
|------------------------------------------------|--------------------------------------------------------------|
| SSL / TLS                                      | 이전 / 현대 보안 통신 프로토콜                               |
| Encryption / Decryption                        | 암호화 / 복호화                                              |
| Symmetric / Asymmetric Key                     | 대칭 / 비대칭 암호화                                         |
| Public / Private Key                           | 공개키 / 개인키                                              |
| Certificate / CA / Root CA / Certificate Chain | 인증서 / 인증 기관 / 최상위 기관 / 신뢰 체인                 |
| Self-signed Certificate                        | 자체 서명 인증서                                             |
| Trust Store / Key Store                        | 신뢰 인증서 / 개인키 및 인증서 저장소                        |
| PEM / DER / PKCS#12 / JKS                      | 인증서 및 키 표현·저장 형식                                  |
| mTLS / Cipher Suite / SNI                      | 상호 TLS 인증 / 알고리즘 조합 / 서버 이름 확장               |
| MITM / Packet Sniffing / IP Spoofing           | 중간자 공격 / 패킷 수집 / 주소 위조                          |
| DoS / DDoS / Zero Trust                        | 서비스 거부 / 분산 서비스 거부 / 지속 검증 및 최소 권한 모델 |

## 13. 인증 및 접근 제어

| 용어                            | 설명                                        |
|---------------------------------|---------------------------------------------|
| Authentication / Authorization  | 인증 / 인가                                 |
| Credential / API Key            | 자격 증명 / API 인증 키                     |
| Access / Refresh / Bearer Token | 접근 / 갱신 / 소유 기반 토큰                |
| JWT / OAuth 2.0 / OIDC          | 토큰 형식 / 인가 프레임워크 / 인증 프로토콜 |
| SSO / Basic Auth / MFA          | 통합 로그인 / 기본 인증 / 다중 인증         |
| RBAC / ABAC / Scope             | 역할 / 속성 기반 제어 / 권한 범위           |
| Rate Limit / Throttling / Quota | 요청량 제한 / 처리량 제어 / 사용 한도       |

## 14. DB Client

| 용어                                             | 설명                                                                                          |
|--------------------------------------------------|-----------------------------------------------------------------------------------------------|
| Connection / Connection String / Connection Pool | 연결 / 접속 문자열 / 연결 재사용                                                              |
| Listener / DB Session                            | 접속 수신 / 논리적 세션                                                                       |
| Connect / Read / Write / Socket Timeout          | 연결 / 수신 / 송신 / 소켓 시간 제한                                                           |
| Login / Query / Idle Timeout                     | 로그인 / SQL 실행 / 유휴 시간 제한                                                            |
| Fetch Size / Round Trip / Prefetch               | 가져올 행 수 / 왕복 / 미리 가져오기                                                           |
| Array Fetch / Batch Execution                    | 묶음 행 조회 / 묶음 실행                                                                      |
| Failover / TAF                                   | 장애 전환 / Oracle 연결 복구 기능                                                             |
| TNS / SDU / TDS / DRDA / Wire Protocol           | Oracle Net 기술 / 세션 전송 단위 / SQL Server·Sybase 프로토콜 / 분산 DB 통신 / 실제 전송 규약 |

## 15. Docker 및 AI 네트워크

| 용어                                | 설명                                       |
|-------------------------------------|--------------------------------------------|
| Bridge / Host / None Network        | 가상 브리지 / 호스트 공유 / 외부 연결 없음 |
| Container IP / Port Mapping         | 컨테이너 주소 / 포트 연결                  |
| Expose / Publish                    | 사용 포트 명시 / 호스트에 공개             |
| Docker DNS / Service Discovery      | 이름 해석 / 서비스 위치 탐색               |
| Sidecar / Ingress / Egress          | 보조 컨테이너 / 유입 / 유출                |
| Bind Address                        | 연결 수신 주소                             |
| HTTP_PROXY / HTTPS_PROXY / NO_PROXY | 프록시 설정 / 제외 대상                    |

## 16. 네트워크 프로그래밍

| 용어                                  | 설명                                                                       |
|---------------------------------------|----------------------------------------------------------------------------|
| C / C++                               | POSIX Socket, Winsock2, Boost.Asio, libcurl                                |
| C# / Java                             | HttpClient, System.Net.Sockets / Netty, OkHttp                             |
| Python / JavaScript / TypeScript      | socket, requests, httpx, asyncio / Fetch, Axios, Node.js / Express, NestJS |
| Go / Rust                             | net/http / Tokio, Hyper, Reqwest                                           |
| CSocket / CAsyncSocket                | MFC 소켓 / 이벤트 기반 소켓                                                |
| WinINet / WinHTTP                     | 대화형 클라이언트 / HTTP 서비스 통신                                       |
| OpenSSL / Schannel                    | TLS 라이브러리 / Windows 보안 공급자                                       |
| IOCP / select / poll / epoll / kqueue | 비동기 완료 처리 및 I/O 이벤트 감시                                        |

## 17. 장애 관련 용어

| 용어                                                  | 설명                                       |
|-------------------------------------------------------|--------------------------------------------|
| Connection Refused / Reset / Timeout                  | 연결 거부 / 초기화 / 시간 초과             |
| Read Timeout / Network Unreachable / No Route to Host | 수신 지연 / 네트워크 접근 불가 / 경로 없음 |
| Host Unreachable / Address Already in Use             | 호스트 접근 불가 / 주소 사용 중            |
| Broken Pipe / Socket Closed / EOF                     | 종료 연결 송신 / 소켓 종료 / 스트림 끝     |
| DNS Resolution Failed                                 | 이름 해석 실패                             |
| SSL Handshake Failed / Certificate Verify Failed      | TLS 협상 / 인증서 검증 실패                |
| Proxy Authentication Required                         | 프록시 인증 필요                           |
| Port Exhaustion / Half-open Connection                | 포트 고갈 / 연결 상태 불일치               |

## 18. 분석 도구

| 용어                | 설명                 |
|---------------------|----------------------|
| Wireshark / tcpdump | 패킷 분석            |
| Postman / curl      | API 요청 테스트      |
| Fiddler             | HTTP 트래픽 분석     |
| Nmap                | 허가된 네트워크 탐색 |
| OpenSSL             | TLS 및 인증서 테스트 |

## 19. Windows / Linux 네트워크 명령어

| 목적            | Windows                         | Linux                    |
|-----------------|---------------------------------|--------------------------|
| IP              | ipconfig /all                   | ip addr                  |
| 연결 / 경로     | ping / tracert                  | ping / traceroute        |
| DNS             | nslookup                        | dig                      |
| 포트            | netstat -ano                    | ss -tulpn                |
| 라우팅 / ARP    | route print / arp -a            | ip route / ip neigh      |
| HTTP / 다운로드 | curl.exe                        | curl / wget              |
| 원격 접속       | ssh                             | ssh                      |
| 패킷            | Wireshark                       | tcpdump                  |
| DNS 캐시        | ipconfig /flushdns              | resolvectl flush-caches  |
| 방화벽          | netsh advfirewall               | ufw / firewall-cmd / nft |
| 포트 테스트     | Test-NetConnection (PowerShell) | nc -vz                   |
| 인터페이스      | Get-NetAdapter (PowerShell)     | ip link                  |
| TLS             | openssl s_client                | openssl s_client         |

## 20. DB 기본 또는 일반 포트

| DBMS            | 포트              |
|-----------------|-------------------|
| Oracle          | 1521              |
| Tibero          | 8629              |
| Altibase        | 20300             |
| SQL Server      | 1433              |
| MySQL / MariaDB | 3306              |
| PostgreSQL      | 5432              |
| DB2             | 50000             |
| Sybase ASE / IQ | 5000 / 2638       |
| CUBRID          | 33000             |
| Teradata        | 1025              |
| Vertica         | 5433              |
| Cassandra       | 9042              |
| MongoDB         | 27017             |
| Redis           | 6379              |
| HiveServer2     | 10000             |
| SAP HANA        | 3NN15 (일반 패턴) |
| Snowflake       | 443               |

실제 포트는 서버 설정에 따라 달라진다.

## 21. 실습 및 학습 순서

- TCP 연결: SYN → SYN-ACK → ACK.
- DNS: 이름 조회 → IP 확인 → TCP/TLS 연결 → HTTP 요청.
- CIDR 예: 192.168.1.105/24, 마스크 255.255.255.0, 네트워크 192.168.1.0,
  브로드캐스트 192.168.1.255, 일반 호스트 254개.
- Fetch Size 예: 100,000행, RTT 20ms, Fetch Size 100이면 1,000회 왕복 및
  20초의 단순 지연 비용. 실제 드라이버 버퍼링과 실행 시간은 제외.
- Ollama: 127.0.0.1:11434는 로컬 수신, 0.0.0.0:11434는 모든 IPv4
  인터페이스 수신. 외부 접근은 방화벽 및 인증 정책 확인 필요.
- 학습 순서: IP/DNS → TCP 소켓 → NAT → HTTP/REST → TLS → Proxy → SSE/MCP
  → 장애 분석.
