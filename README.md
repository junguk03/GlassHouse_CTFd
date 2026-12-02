# GlassHouse CTF

2026 글래스하우스 크리스마스 CTF 대회 서버입니다. CTFd 코드에 우리 테마, 대회 설정, 문제를 얹었습니다.
`docker compose up` 한 번이면 테마, 공지, 대회 시간, 문제, 플래그, 점수, 첨부가 모두 들어간 상태로 켜집니다.

| 항목 | 내용 |
|---|---|
| 일시 | 2026년 12월 21일(월) 14:00 ~ 17:00 |
| 방식 | Jeopardy, 2인 1조 팀전 |
| 문제 | 웹 10문제 (Easy 100점 4개, Medium 300점 4개, Hard 500점 2개) |

## 구성

| 경로 | 내용 |
|---|---|
| `glasshouse/glasshouse-ctfd.zip` | 대회 설정 전체. CTFd 관리자 화면의 Export 파일입니다 (대회 이름, 시간, 팀 인원, 공개 범위, 메인 공지, 문제 10개, 플래그, 점수, 첨부 zip, 관리자 계정) |
| `docker-entrypoint.sh` | CTFd 를 처음 켤 때 위 zip 을 불러오는 부분만 더했습니다 |
| `CTFd/themes/glasshouse/` | 우리 테마. 눈 내리는 배경, 글꼴, 로고, 카운트다운 |
| `challenges/` | 문제 서버 10개. `.env`, 서명 키, `vault/` 까지 들어 있습니다 |
| 나머지 | CTFd 원본 ([README.CTFd.md](README.CTFd.md)) |

`glasshouse-ctfd.zip` 과 `challenges/` 에는 플래그가 들어 있습니다.

---

## 1. CTFd 켜기

```sh
docker compose up -d --build
```

`http://<서버>:8000` 에 들어가면 바로 대회 화면이 나옵니다. 처음 설정 화면은 나오지 않습니다.

- 처음 켤 때 `.data` 가 비어 있으면 `glasshouse-ctfd.zip` 을 불러온 뒤 CTFd 가 뜹니다. 로그에 `GlassHouse 대회 설정을 불러옵니다` 가 찍힙니다.
- 이미 설정된 상태(`.data` 가 있음)에서는 불러오지 않습니다. 재시작해도 관리자 화면에서 고친 내용, 가입한 팀, 제출, 점수가 그대로입니다.
- 관리자 계정(`admin`)의 비밀번호는 레포에 적지 않고 따로 전달합니다. 처음 로그인하면 Settings 에서 비밀번호를 바꿉니다. 레포가 공개라 zip 안의 비밀번호 해시도 공개되어 있기 때문입니다.

---

## 2. 고치는 방법

### 대회 전, 운영 중 모두: 관리자 화면에서 고칩니다

| 고칠 것 | 위치 |
|---|---|
| 대회 시간 | Admin → Config → Start and End Time |
| 팀 인원, 공개 범위 | Admin → Config → Accounts, Visibility |
| 메인 공지 | Admin → Pages → index |
| 문제 설명, 점수, 플래그, 첨부 | Admin → Challenges → 문제 선택 |
| 화면 디자인 | `CTFd/themes/glasshouse/templates/glasshouse/` 파일 (CTFd 가 이 폴더를 직접 읽어 바로 반영) |

관리자 화면에서 고친 내용은 `.data` 에 저장되어 재시작해도 남습니다.

### 고친 설정을 레포에도 남기려면

1. 테스트로 만든 계정, 팀, 제출을 지웁니다 (4장 참고).
2. Admin → Config → Backup → Export 로 zip 을 받습니다.
3. `glasshouse/glasshouse-ctfd.zip` 을 그 파일로 바꾸고 커밋합니다.

새 zip 은 `.data` 를 지우고 켤 때(4장) 들어갑니다. 이미 켜져 있는 서버에는 영향이 없습니다.

---

## 3. 문제 서버 켜기

모든 문제는 `challenges/<폴더>` 에서 `docker compose` 로 켭니다.

### 모든 팀이 함께 쓰는 6문제

```sh
cd challenges/02-records && docker compose up -d --build
```

| 문제 | 폴더 | 포트 |
|---|---|---|
| records | `02-records` | 8001 |
| portal | `02-portal` | 8002 |
| review | `03-review` | 8004 |
| deadline | `05-deadline` | 8005 |
| staff | `05-staff` | 8007 |
| gift | `05-gift` | 8008 |

### 팀마다 따로 띄우는 4문제

남의 비밀번호를 바꾸거나 서버에서 명령을 실행하는 문제라, 한 팀이 망가뜨리면 다른 팀이 못 풉니다. 팀마다 하나씩 띄웁니다.

| 문제 | 폴더 | 컨테이너 안 포트 |
|---|---|---|
| party-desk | `03-party-desk` | 8003 |
| mirror | `04-mirror` | 8006 |
| ticket | `06-ticket` | 8009 |
| santa | `06-santa` | 8010 |

`TEAM_PORT` 에 서버 바깥 포트를, `-p` 에 팀별 이름을 줍니다. 이름이 다르면 데이터도 따로입니다.

```sh
cd challenges/06-ticket
TEAM_PORT=8401 docker compose -p ticket-team1 up -d --build
TEAM_PORT=8402 docker compose -p ticket-team2 up -d
```

- 팀별 포트는 서버 사정에 맞게 정합니다. 각 팀에는 자기 팀 포트만 알려 줍니다.
- 이 4문제의 설명에는 "우리 팀 주소는 당일 운영진이 알려 드립니다" 라고만 적어 두었습니다.
- 공용 6문제의 설명은 "이 사이트와 같은 주소에서 포트만 바꾸면 됩니다" 입니다. 문제 서버가 CTFd 와 다른 서버라면 Admin → Challenges 에서 문제 설명의 `접속` 줄을 고칩니다.

---

## 4. 처음 상태로 되돌리기

| 상황 | 방법 |
|---|---|
| 테스트 흔적만 지우기 (설정, 문제는 유지) | Admin → Config → Reset 에서 Submissions 만 체크. 테스트 계정과 팀은 Admin → Users, Teams 에서 지움 |
| CTFd 를 레포의 zip 상태로 | `docker compose down` → `rm -rf .data` → `docker compose up -d`. 관리자 화면에서 고친 내용도 모두 사라지고 zip 상태로 돌아갑니다 |
| 문제 서버 | `docker compose restart` (데이터가 메모리에만 있어 처음 상태가 됨) |

Reset 에서 Accounts 를 체크하면 관리자까지 지워지고 처음 설정 화면으로 돌아갑니다. 그때는 위의 `.data` 지우기로 되돌립니다.

---

## 5. 자원

직접 띄워서 잰 값입니다.

| 항목 | 메모리 |
|---|---|
| 문제 컨테이너 1개 (대기 중) | 약 24MB |
| CTFd + DB + Redis | 약 230MB |
| 7팀 기준: 공용 6개 + 팀별 4문제 × 7팀 = 34개 | 약 1GB |

- 문제 컨테이너마다 메모리 256MB, CPU 0.5개, 프로세스 64개로 막아 두었습니다. 한 컨테이너가 자원을 다 써도 그 컨테이너만 멈추고 자동으로 다시 켜집니다.
- 요청 크기는 10MB 로 막아 두었습니다. 큰 요청 하나로 메모리가 넘치지 않습니다.
- 상한을 모두 더하면 8GB 를 넘지만 한꺼번에 다 쓰는 일은 없습니다. vCPU 3개, RAM 4GB 면 충분합니다.

---

## 6. 운영

### 시간과 팀

- 시작 전에는 문제 목록 대신 남은 시간이 보이고, 시작 시각이 되면 화면이 저절로 바뀝니다.
- 팀은 참가자가 당일 회원가입 후 직접 만듭니다. 팀 인원은 최대 2명입니다.

### 재시작하면 처음 상태로

- 문제 서버는 데이터를 메모리에만 둡니다. 재시작하면 그 문제의 가입 계정과 신청서가 모두 처음 상태로 돌아갑니다.
- 문제가 이상하다는 제보가 오면 그 문제만 재시작합니다. 공용은 `docker compose restart`, 팀별은 `docker compose -p ticket-team3 restart` 입니다.

### 서버에서 명령이 실행되는 문제 (mirror, ticket, santa)

- 컨테이너는 읽기 전용이고, 일반 사용자로 돌며, 리눅스 권한을 모두 뺐습니다.
- 컨테이너 안에서 바깥으로 나가는 통신까지는 막지 않았습니다. 서버 방화벽에서 막을 수 있으면 막는 것이 좋습니다.

### 지우거나 바꾸면 안 되는 것

- 각 문제의 `.env`: 없이 켜면 플래그가 `GlassHouse{dummy_flag_not_set}` 로 바뀌어 아무도 못 맞힙니다.
- ticket 의 `keys/ticket_key.json` 과 `vault/`: 파일 권한이 644 여야 합니다. 컨테이너가 읽을 수 있어야 풀립니다.
- 플래그를 바꿀 때는 문제의 `.env`(ticket 은 `vault/`)와 Admin → Challenges 의 Flags 를 함께 바꿉니다.

### 대회가 끝나면

Admin → Config → Backup → Export 로 결과를 받아 둡니다.
