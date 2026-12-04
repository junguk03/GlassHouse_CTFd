# GlassHouse CTF

2026 글래스하우스 크리스마스 CTF 대회 서버입니다. CTFd 에 우리 테마, 대회 설정, 문제 10개를 넣어 두었습니다.

## 켜기

```sh
docker compose up -d --build
```

`http://<서버>:8000` 에 들어가면 바로 대회 화면입니다. 대회 시간, 팀 인원(2명), 공지, 문제, 플래그, 점수가 모두 설정되어 있습니다.

처음 상태로 돌리려면 `docker compose down` → `rm -rf .data` → `docker compose up -d` 입니다.

## 문제 서버 켜기

| 문제 | 폴더 | 포트 | 방식 |
|---|---|---|---|
| records | `challenges/02-records` | 8001 | 공용 |
| portal | `challenges/02-portal` | 8002 | 공용 |
| review | `challenges/03-review` | 8004 | 공용 |
| deadline | `challenges/05-deadline` | 8005 | 공용 |
| staff | `challenges/05-staff` | 8007 | 공용 |
| gift | `challenges/05-gift` | 8008 | 공용 |
| party-desk | `challenges/03-party-desk` | 팀마다 정함 (기본 8003) | 팀별 |
| mirror | `challenges/04-mirror` | 팀마다 정함 (기본 8006) | 팀별 |
| ticket | `challenges/06-ticket` | 팀마다 정함 (기본 8009) | 팀별 |
| santa | `challenges/06-santa` | 팀마다 정함 (기본 8010) | 팀별 |

표의 포트는 예시입니다. 공용은 하나만 띄워 모든 팀이 같이 쓰고, 팀별은 한 팀이 망가뜨리면 다른 팀이 못 푸는 문제라 팀 수만큼 띄웁니다.

```sh
# 공용: 표의 포트로 켜기
cd challenges/02-records && docker compose up -d --build

# 공용: 다른 포트로 켜기 (PORT 에 원하는 포트)
PORT=9001 docker compose up -d --build

# 팀별: TEAM_PORT 에 포트, -p 에 팀 이름 (이름이 다르면 데이터도 따로)
cd challenges/06-ticket
TEAM_PORT=8401 docker compose -p ticket-team1 up -d --build
TEAM_PORT=8402 docker compose -p ticket-team2 up -d
```

문제가 이상하면 그 문제만 재시작합니다. 공용은 `docker compose restart`, 팀별은 `docker compose -p ticket-team1 restart` 입니다.

## 보안 설정

| 설정 | 이유 |
|---|---|
| 요청 크기 10MB 제한 | 큰 요청 하나로 서버가 죽지 않게 |
| 컨테이너마다 메모리 256MB, CPU 0.5개, 프로세스 64개 | 한 문제가 서버 자원을 다 쓰지 않게 |
| 명령 실행 문제(mirror, ticket, santa)는 읽기 전용, 일반 사용자, 리눅스 권한 제거 | 셸을 얻어도 서버를 건드리지 못하게 |
| 4문제는 팀마다 따로 | 한 팀이 망가뜨려도 다른 팀은 영향 없게 |

- 서버 방화벽에서 문제 컨테이너의 바깥 통신을 막을 수 있으면 막아 주세요.
- 메모리는 7팀 기준 약 1GB 씁니다. RAM 4GB 면 충분합니다.
- `challenges/<문제>/.env` (ticket 은 `keys/`, `vault/` 까지)는 문제 서버가 플래그를 읽는 파일입니다. 이 레포에 들어 있으니 지우거나 옮기지 마세요. 없으면 플래그가 더미 값으로 바뀝니다. 참가자에게 주는 zip 에는 빠져 있습니다.

CTFd 원본 설명은 [README.CTFd.md](README.CTFd.md) 에 있습니다.
