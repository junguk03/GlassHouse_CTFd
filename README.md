# GlassHouse CTF

2026 글래스하우스 크리스마스 CTF 대회 서버입니다. CTFd 코드에 우리 테마, 대회 설정, 문제를 얹었습니다.
문제와 설정은 CTFd 공식 도구 ctfcli 로 파일에서 올리고, 파일을 고치면 다시 반영합니다.

| 항목 | 내용 |
|---|---|
| 일시 | 2026년 12월 21일(월) 14:00 ~ 17:00 |
| 방식 | Jeopardy, 2인 1조 팀전 |
| 문제 | 웹 10문제 (Easy 100점 4개, Medium 300점 4개, Hard 500점 2개) |

## 구성

| 경로 | 내용 | 반영 |
|---|---|---|
| `CTFd/themes/glasshouse/` | 우리 테마. 눈 내리는 배경, 글꼴, 로고, 카운트다운 | 파일을 고치면 바로 |
| `.ctf/config` | 대회 설정 (이름, 시간, 팀 인원, 공개 범위, 테마) | `ctf instance config push` |
| `pages/index.html` | 메인 공지 | `ctf pages sync` |
| `ctf/<문제>.yml` | 문제 설명, 분류, 점수, 플래그, 첨부 | `ctf challenge sync` |
| `ctf/files/` | 참가자에게 주는 문제 zip | `ctf challenge sync` |
| `challenges/` | 문제 서버 10개. `.env`, 서명 키, `vault/` 까지 들어 있습니다 | `docker compose` |
| 나머지 | CTFd 원본 ([README.CTFd.md](README.CTFd.md)) | |

`ctf/` 와 `challenges/` 에는 플래그가 들어 있습니다.
CTFd 에 올리는 파일(`ctf/`)을 문제 서버 폴더 밖에 둔 이유가 있습니다. 문제 이미지에 플래그가 든 파일이 들어가면 경로 조작이나 명령 실행으로 읽힐 수 있기 때문입니다.

---

## 1. CTFd 처음 세팅

### 1) 켜기

```sh
docker compose up -d --build
```

`http://<서버>:8000` 에 들어가면 처음 설정 화면이 나옵니다. CTF 이름, 모드, 시간 같은 값은 아무렇게나 넣어도 됩니다. 3) 에서 파일 값으로 덮어씁니다.
관리자 계정만 기억해 둡니다.

### 2) 토큰 만들기

관리자로 로그인 → 오른쪽 위 Settings → Access Tokens → Generate. 나온 토큰을 복사합니다.

### 3) 설정, 공지, 문제 올리기

레포 맨 위 폴더에서 실행합니다. 처음 한 번 `pip install ctfcli` 가 필요합니다.

```sh
export CTFCLI_URL=http://<서버>:8000
export CTFCLI_ACCESS_TOKEN=<토큰>

ctf instance config push     # 대회 설정 (.ctf/config)
ctf pages sync               # 메인 공지 (pages/index.html)
ctf challenge install        # 문제 10개 (ctf/*.yml)
```

이제 테마, 공지, 시간, 문제, 플래그, 점수, 첨부가 모두 들어간 상태입니다.

- 공지는 `push` 가 아니라 `sync` 입니다. 처음 설정 화면이 `index` 페이지를 이미 만들어 두기 때문입니다.
- 토큰은 파일에 적지 않고 환경변수로만 넘깁니다. `.ctf/config` 의 `url` 은 환경변수가 없을 때 쓰는 기본값입니다.

---

## 2. 고치는 방법

파일을 고치고, 커밋하고, 해당 명령을 실행합니다.

| 고칠 것 | 파일 | 명령 |
|---|---|---|
| 대회 시간, 팀 인원 등 | `.ctf/config` 의 `[instance]` | `ctf instance config push` |
| 메인 공지 | `pages/index.html` | `ctf pages sync` |
| 문제 설명, 점수, 플래그 | `ctf/<문제>.yml` | `ctf challenge sync` (한 문제만: `ctf challenge sync ctf/ticket.yml`) |
| 문제 zip | `ctf/files/chal-<포트>.zip` 교체 | `ctf challenge sync` |
| 화면 디자인 | `CTFd/themes/glasshouse/templates/glasshouse/` | 없음 (CTFd 가 이 폴더를 직접 읽음) |

- 관리자 화면에서 고친 내용은 다음 `sync` 때 파일 값으로 돌아갑니다. 위 항목은 파일에서만 고칩니다.
- 대회 중에 `sync` 해도 가입한 팀, 제출, 점수는 그대로입니다. 문제는 이름으로 찾아 고칩니다.
- `start`, `end` 는 유닉스 시간입니다. 바꿀 때는 `date -j -f "%Y-%m-%d %H:%M" "2026-12-21 14:00" +%s` (macOS) 로 구합니다.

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
- 공용 6문제의 설명은 "이 사이트와 같은 주소에서 포트만 바꾸면 됩니다" 입니다. 문제 서버가 CTFd 와 다른 서버라면 `ctf/<문제>.yml` 의 `접속` 줄을 고치고 sync 합니다.

---

## 4. 처음 상태로 되돌리기

| 상황 | 방법 |
|---|---|
| 테스트 흔적만 지우기 (설정, 문제는 유지) | Admin → Config → Reset 에서 Submissions 만 체크. 테스트 계정과 팀은 Admin → Users, Teams 에서 지움 |
| CTFd 를 완전히 처음부터 | `docker compose down` → `rm -rf .data` → 1장을 다시 (설정, 공지, 문제는 명령 세 줄로 다시 올라감) |
| 문제 서버 | `docker compose restart` (데이터가 메모리에만 있어 처음 상태가 됨) |

Reset 에서 Accounts 를 체크하면 관리자까지 지워지고 처음 설정 화면으로 돌아갑니다.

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
- 플래그를 바꿀 때는 문제의 `.env`(ticket 은 `vault/`)와 `ctf/<문제>.yml` 을 함께 바꿉니다.

### 대회가 끝나면

Admin → Config → Backup → Export 로 결과를 받아 둡니다.
