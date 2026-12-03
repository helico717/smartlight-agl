> **한국어 번역본** (원본 문서: [carplay.zh.md](carplay.zh.md))

# Go CarPlay 내비게이션 연동

기존 `simplenavigation` 구조화 데이터를 읽으며, 화면을 캡처하거나 iAP2를 파싱하지 않고 스마트폰 앱도 수정하지 않습니다.

```sh
HOST='http://[fd53:7cb8:383:3::73]:49520'
BASE="$HOST/smartlight/"
REGISTRY='http://[::1]:80'
./smartlight-agl carplay --base "$BASE" --nav-registry "$REGISTRY" --iterations 10
./smartlight-agl carplay --base "$BASE" --nav-registry "$REGISTRY" --apply \
  --interval 2 --hold 3 --max-duration 15 --state-dir /tmp/smartlight-carplay
# 또는 확인된 service URI를 직접 사용 (registry와 둘 중 하나만 필수 선택)
NAV_BASE='http://HEADUNIT_HOST:NAV_PORT/simplenavigation/'
sh carplay_light.sh --base "$BASE" --nav-base "$NAV_BASE" --iterations 10
```

> **`--interval 2 --hold 3` 사용을 권장하며, 이는 CarPlay 명령 및 부팅 스크립트의 기본 설정이기도 합니다.**
> `--interval`이 2초 미만이거나 `--hold`가 3초 미만이면 화면이 깜빡일 수 있습니다.
> 더 작은 값은 로컬 시뮬레이션 디버깅에만 사용할 수 있으며, 실차 연동에는 권장하지 않습니다.

데이터 출처: 활성 `appleCarPlay` context → `nextManeuver` 실제 uri → 현재 요소 → context 재조회로 참조 확인.
POST 전 현재 기동(maneuver)을 다시 읽어 동일 컨텍스트 활성 상태, 파생 방향 일치, 적격(eligible) 여부를 확인하며, 동일 회전 ID 갱신은 허용합니다.
기동 정보를 읽은 뒤 context와 참조를 다시 확인하고, 그사이 정지·빈 참조·참조 변경이 발생하면 이번 POST를 건너뜁니다.
복구 가능한 스냅샷 변경 시에도 `--interval` 주기로 대기하여 내비게이션 초기화나 경로 재탐색 중 고빈도 폴링을 방지합니다.

S2995 방향 매핑: `mainType` 13의 32/64/96=`left`, 160/192/224=`right`; 25/35의 64/192=`left`/`right`; 16/27=`left`, 15/26=`right`; 그 외 조합은 트리거하지 않습니다. 용도(purpose)는 실시간으로 조회하며 14/15를 URI로 직접 사용하지 않습니다.

실측 결과 HCN1.1.134에서는 회전 지점 0m 거리에서도 `stage`가 빈 문자열로 반환될 수 있습니다. 단계가 생략되었거나 `null` 또는 빈 문자열이면 유효한 남은 거리를 기준으로 추론하여 ≤50m는 `execute`, >50m는 `follow`로 처리합니다. 헤드유닛이 인식 가능한 단계를 제공하면 원래 의미대로 처리합니다.
추론에 필요한 거리가 유효하지 않거나 헤드유닛이 보고한 단계를 인식할 수 없으면 프로그램은 해당 스냅샷을 건너뜁니다. 요청 전 재검증에서 동일한 상황이 발생하면 이후 폴링이 현재 요청 윈도우 내에서 재시도할 수 있으며 이는 `--one-shot`에도 적용됩니다.
동일한 규칙이 헤드유닛에 의해 `technology: "appleCarPlay"`로 보고되는 CarLife 세션에도 적용됩니다.

기본적으로 `execute` 단계에서 직접 안내하거나, `follow` 단계에서 거리 임계값에 도달하면 사전 예고합니다. 차속은 최근 3회 연속 유효 측정값의 산술 평균을 사용합니다. 평균 차속이 90 km/h 이하이면 기본 선행 20초, 90 km/h 초과이면 기본 선행 30초입니다.
평균 차속을 10 km/h의 정수 배수로 내림하고 `구간 차속(km/h) / 3.6 × 선행 초`로 거리를 계산하며 50–2000m 범위로 제한합니다.
`--follow-lead-time`은 90 km/h 이하의 선행 초를 설정하고, 고속 구간에서는 이 값의 1.5배를 사용합니다. 거리 하한/상한은 50–2000m 내에서 설정할 수 있습니다.
차속을 알 수 없으면 150m로 폴백합니다. `--adaptive-follow=false`는 적응형 제어를 끄고 속도를 읽지 않습니다.
첫 조명 효과 요청이 성공한 뒤에는 트리거 시점의 거리 임계값을 동결하고 차속 읽기를 일시 중지하며, SmartLight가 자체 리듬으로 재생합니다.
주기 내 재발송 시에도 동결된 임계값을 그대로 사용합니다. 윈도우가 만료되거나 one-shot 정리가 완료된 뒤에도 내비게이션이 주기 종료를 확인할 때까지 계속 대기합니다.
`--follow-distance 0`은 `execute` 전용 모드를 유지하고 차속 읽기를 건너뜁니다. 단위 `m/km/mi/yd/ft`는 정규화되며, bool/음수/비유한값/문자열/알 수 없는 단위는 거부합니다.

`follow` 거리 임계값을 처음 충족할 때와 `execute`에 처음 진입할 때 각각 15초를 카운트합니다. `--max-duration`은 두 구간 길이를 동시에 조정합니다.
열린 윈도우 내에서는 최소 `hold` 간격으로 정확한 큐 항목을 확인하며, 서비스에서 제거된 경우에만 재발송합니다. 윈도우가 만료되면 신규 발송과 재발송을 중지하며,
이미 큐에 있는 조명 효과는 SmartLight가 계속 재생합니다. 단계가 앞뒤로 전환되거나 요소 ID가 갱신되어도 이미 시작된 타이머를 유지합니다.

트리거 범위에서 멀어지거나, 내비게이션이 비활성화되거나, 다음 기동이 없음이 확인되거나, `prepare` 또는 `instruction`에 진입하거나, 소스 또는 방향이 전환되면 주기를 종료하고 샘플링을 재개합니다.
내비게이션이 좌회전에서 우회전으로(또는 우회전에서 좌회전으로) 바로 전환되면, 먼저 이전 방향의 조명 요청을 정리한 뒤 새 방향을 처리합니다. 새 방향이 트리거 조건을 충족하면 이전 요청의 `hold`가 만료되지 않았더라도 같은 라운드에서 요청을 제출할 수 있습니다. 읽는 도중에 전환이 발생해 이전 요소가 404, 410을 반환하거나 이미 교체된 경우 현재 스냅샷을 건너뛰고 정상 간격으로 계속 읽습니다.
경계가 관측되지 않은 같은 방향의 연속 회전은 주기를 공유합니다. `--one-shot`은 `execute`에서만 1회 안내하고 `hold`에 따라 취소합니다.
전송 중인 POST는 HTTP 타임아웃에 따라 완료됩니다. 성공 시 Location을 저장하며, 내비게이션 종료 또는 모니터 종료 시 해당 요청을 정리합니다.

| 매개변수 | 기본값 | 의미 |
|---|---|---|
| --base | 필수 | SmartLight 서비스 URI |
| --nav-base / --nav-registry | 둘 중 하나 필수 | 실제 내비게이션 서비스 / 레지스트리 |
| --apply | false | 요청 생성 여부, 기본값은 읽기 전용 |
| --interval | 2 | 폴링 지연 0.1–5초(HTTP 소요 시간 별도); 2초 미만이면 화면 깜빡임 가능 |
| --hold | 3 | 반복 모드 완료 확인/재시도 최소 간격; one-shot 유지 시간, 0.1–5초, 서버 TTL 아님 |
| --max-duration | 15 | 각 단계의 점등 및 재발송 윈도우, 1–300초 |
| --follow-distance | 150 | 고정/차속 실패 시 폴백 미터 임계값 0–1000; 0이면 follow 정책 비활성화 |
| --adaptive-follow | true | 차속 적응형 제어; 명시적 false로 비활성화 |
| --one-shot | false | 회전마다 execute에서 1회만 안내 |
| --timeout | 2 | 요청당 타임아웃 0.1–15초; GET 전송 실패 시 최대 3회 시도 |
| --iterations | 0 | 0은 지속 실행, 양수는 유한 횟수 |
| --state-dir | TMPDIR/smartlight-carplay | 상태 파일 및 원자적 디렉터리 잠금 |

레지스트리 `GET /?name=simplenavigation`에서 유일하게 반환된 `uri`만 실제 서비스입니다. 포트를 추측하거나 루프백을 혼용하지 마세요.

```sh
./smartlight-agl carplay --base "$BASE" --nav-registry "$REGISTRY" \
  --auth-file /path/to/light-header.txt \
  --nav-auth-file /path/to/navigation-header.txt \
  --nav-registry-auth-file /path/to/registry-header.txt --apply
```

세 측의 자격 증명은 서로 상속되지 않으며 로그나 상태 파일에도 기록되지 않습니다. 프록시 경로 접두사 매핑에는 `--advertised-base` / `--nav-advertised-base`를 사용합니다.
차속은 독립적인 GET 데이터 소스이며, 기본값은 `http://[fd53:7cb8:383:3::99]:8080/`에서 `Displayspeed`를 탐색합니다.
`--speed-uri`로 확인된 컬렉션/요소를 직접 지정할 수 있습니다. 2026-11-17 실차 읽기 전용 확인에서 기본 진입점은 연결 시간 초과가 발생했고,
로컬 레지스트리의 `?name=DisplaySpeed`는 `http://[fd53:7cb8:383:3::73]:29721/DisplaySpeed/`를 반환했으며,
반환된 차속 컬렉션은 `/DisplaySpeed/speeds/`였습니다. `boot-start.sh`에는 이 컬렉션이 명시적으로 설정되어 있습니다.
레지스트리 이름은 대소문자를 구분하므로 `Displayspeed`로는 이 서비스를 찾을 수 없습니다. 다른 차량에서는 실제 URI를 다시 조회해야 합니다.
`--speed-unit auto`는 응답에 `unit`이 있어야 하며 `km/h`, `mph`, `m/s` 및 VIWI의 `kmPerHour`, `milesPerHour`를 지원합니다.
확인된 동의어 단위를 명시적으로 전달할 수도 있으나 `km/h`와 `mph` 충돌은 여전히 거부됩니다. 독립 자격 증명은 `--speed-auth-file`을 사용합니다.
샘플링 시작 또는 재개 후 유효한 측정값 3회가 모일 때까지는 고정 거리를 사용합니다. 읽기 실패 또는 최신 측정값 만료 시 샘플을 비우고 고정 거리로 폴백합니다. 샘플링 일시 중지 중에는 `carplay_snapshot`이 `speed_sampling_paused`로 동결된 임계값과 평균 차속을 표시합니다. 전체 매개변수는 README 이중 언어 가이드를 참고하세요.
프록시 접근 접두사는 HTTP 요청 주소에만 사용됩니다. POST의 `purpose` 참조는 서버 측 경로를 사용하며, 상태 및 정리에서는 접근 경로를 유지합니다.
Ctrl-C/SIGTERM은 소스 읽기를 중지합니다. 유한 POST는 먼저 Location을 저장하고, 독립 cleanup context가 본 브리지의 항목만 취소합니다.
느린 GET은 펄스 deadline의 제한을 받습니다. 전원 차단, SIGKILL, 연결 두절 시에는 여전히 독립 복구가 필요합니다:

```sh
./smartlight-agl cleanup --state /tmp/日志给出的实际状态.json
sh rollback.sh --state /tmp/日志给出的实际状态.json
```

### 요청 실패 및 지속 실행

CarPlay의 단일 POST 실패가 더 이상 전체 모니터링을 즉시 종료하지 않습니다. 유효한 Location이 반환되면 먼저 정확한 URI로 정리하고, 정리 성공 시 `carplay_post_ignored`를 기록한 뒤 정상 `--hold` 리듬을 기다립니다.
Location이 없는 경우에는 삭제 대상을 추측하지 않고 원래 의도를 같은 디렉터리의 `ignored-post-随机值.json`으로 보관하여 알 수 없는 결과 증거를 남긴 뒤 모니터링을 계속합니다. 이는 서버가 요청을 거부했거나 큐가 비워졌음을 의미하지 않습니다.
이전 버전에서 Location이 없던 대기 상태 역시 시작 시 동일하게 보관되며, 로그/증거는 후속 대조용으로 남습니다.

Location이 있으나 정리에 실패한 요청은 여전히 원래 상태를 보존하고 종료 코드 **78**로 종료하며, 새 요청을 계속 만들지 않습니다.
이는 기존 Python `main`의 "정리 실패 시에도 식별 정보를 잊는" 전략보다 보수적이며, 복구 가능한 식별 정보를 보존하여 잔여 조명 항목이 남는 것을 방지합니다.
수동 Go/Python 트리거와 독립 `rollback`은 기존 복구 규칙을 그대로 유지하며, 알 수 없는 식별 정보는 여전히 이름으로 삭제하지 않습니다.
HTTP 계층의 POST/DELETE에는 재시도가 없으며, 연속 모니터링의 후속 펄스가 소스와 기존 큐를 다시 검사합니다.

이미 명백히 완료되지 않은 요청이나 잠금이 있으면 `--apply`가 거부됩니다. 이전 프로세스가 종료되었음을 확인하고 상태를 복구한 뒤 빈 `carplay-monitor.lock`을 수동으로 제거하세요. 다른 디렉터리에서 중복 실행하지 마세요.

### 선택 사항: 부팅 시 자동 시작

`main`에 병합된 `boot-start.sh`는 기존 `/lge/app_rw/ssh/boot-hook.sh`에서 백그라운드로 호출하기 위한 스크립트입니다.
SSH 세션에 의존하지 않고 systemd를 통해 독립 Go 모니터링 서비스를 실행하며, **단순 압축 해제나 help 실행만으로는 서비스가 설치되지 않습니다**.
Go 바이너리와 스크립트가 모두 준비되었고 정차 상태 드라이런을 마친 뒤에만 수동으로 실행하세요:

```sh
sh boot-start.sh
```

스크립트는 현재 문서의 `HOST`와 로컬 레지스트리를 사용하며 자동으로 `--apply`를 추가해 `/run/systemd/system/smartlight-carplay.service`를 작성하고 `systemctl`로 시작합니다. 일반 실패는 5초 후 재시작하며, 복구 오류 78은 재시작을 중단하고 `TimeoutStopSec=45s`가 적용됩니다. 시작 로그는 `/tmp/carplay-light.log`이며, 시작 시 256 KiB에 도달하면 `/tmp/carplay-light.log.1`로 순환됩니다. 이전 배포 디렉터리의 로그는 자동으로 이동하지 않으며, 재부팅 시 `/tmp`가 비워질 수 있습니다.
차속 HTTP 로그에는 `source=speed`가 붙고, 전송 실패는 `error_kind`로 타임아웃/연결 거부/경로 없음 등을 구분합니다.
부팅 시 자동 연동이 필요 없으면 이 스크립트를 호출하지 마세요. 중지는 `systemctl stop smartlight-carplay.service` 후 상태 파일에 따라 정리하면 됩니다. 이 라운드에서는 shell 문법 및 패키징 검사만 수행했으며, 실기 systemd나 boot hook은 조작하지 않았습니다.

이번 Go 버전 검증은 로컬 시뮬레이션만 수행되었으며 실차 점등은 테스트되지 않았습니다. [마이그레이션 및 롤백](go-migration.md).
