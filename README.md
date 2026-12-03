> **한국어 번역본** (원본 문서: [README.zh.md](README.zh.md))

# SmartLight — 계기판 내비게이션 연동 ID.Light

[English](README.en.md)

본 프로젝트는 원래 CarPlay 내비게이션 연동을 위해 제작되었으나, 용도가 CarPlay에만 국한되지 않으며 CarLife 등 계기판에 내비게이션 화살표를 제공할 수 있는 환경에서도 현재 회전 안내를 ID.Light 라이트 스트립에 동기화하는 데 사용할 수 있습니다.

**사용 전제 조건: 계기판에 현재 내비게이션의 회전 화살표가 표시될 수 있어야 하며, 헤드유닛의 기존 `simplenavigation` 서비스가 프로그램이 인식할 수 있는 내비게이션 데이터를 제공해야 합니다.** 프로그램은 이 데이터를 읽어 SmartLight를 통해 조명 효과를 요청하며, 화면을 캡처하거나 원본 iAP2를 파싱하지 않고 펌웨어나 스마트폰 앱도 수정하지 않습니다. 센터 디스플레이에만 내비게이션이 표시되고 계기판에 내비게이션 화살표가 제공되지 않는 경우에는 본 프로그램으로 연동할 수 없습니다.

**경우에 따라 CarLife는 계기판 내비게이션 화살표와 연동되지 않을 수 있습니다. 조명이 켜지지 않으면 먼저 계기판 내비게이션 화살표가 정상적으로 표시되고 현재 경로 안내에 따라 갱신되는지 확인하세요.**

현재 구현은 `technology=appleCarPlay` 기준으로 내비게이션 컨텍스트를 선택합니다. CarLife 등의 소스는 헤드유닛이 호환 컨텍스트를 제공해야 하며, 다른 `technology` 값을 사용하는 경우에는 별도 적응 작업이 필요합니다. 명령어, 스크립트 및 로그의 `carplay` 명칭은 초기 적응 당시의 이름을 그대로 유지하고 있습니다.

**프로그램은 실차 연동 테스트를 통과했습니다.** 헤드유닛마다 서비스 주소와 내비게이션 데이터 호환성이 다를 수 있으므로, 최초 배포 시에는 정차 상태에서 먼저 읽기 전용 드라이런(사전 점검)을 수행하세요.

## 빠른 시작

1. [GitHub Releases](https://github.com/vw-id-headunit-lab/smartlight-agl/releases)에서 `smartlight-agl-go-linux-arm64.tar.gz`와 같은 이름의 `.sha256` 체크섬 파일을 다운로드합니다. 개발 머신에서 Go 1.22+로 `go run ./cmd/build-release`를 실행해 직접 빌드할 수도 있으며, 결과물은 `dist/`에 생성됩니다. 헤드유닛에는 별도의 런타임이나 컴파일러를 설치할 필요가 없습니다.
2. 무결성 검증 후 실행 패키지를 AGL 헤드유닛으로 복사하고 압축을 해제합니다. 아래 명령은 압축을 푼 디렉터리 안에서 실행합니다:

   ```sh
   sha256sum -c smartlight-agl-go-linux-arm64.tar.gz.sha256
   tar -xzf smartlight-agl-go-linux-arm64.tar.gz
   cd smartlight-agl
   ```

3. 헤드유닛 HMI에서 ID.Light 내비게이션 안내를 켜고, CarPlay 또는 위 호환 조건을 충족하는 CarLife를 연결해 내비게이션을 시작한 뒤 계기판에 내비게이션 화살표가 표시되는지 확인합니다. 아래 주소(`BASE`는 대상 헤드유닛에서 확인된 주소로 수정)를 설정하고 읽기 전용으로 10회 점검합니다:

   ```sh
   BASE='http://[fd53:7cb8:383:3::73]:49520/smartlight/'
   REGISTRY='http://[::1]:80'
   sh carplay_light.sh --base "$BASE" --nav-registry "$REGISTRY" --iterations 10
   ```

   `REGISTRY`는 헤드유닛 AGL 로컬의 서비스 레지스트리이며, 내비게이션 서비스 자체가 아닙니다. `carplay_started`에서 `apply=false`인지, 그리고 `carplay_snapshot`에서 내비게이션이 활성화(`active`)되어 있고 방향이 현재 경로와 일치하는지 확인하세요.

4. 드라이런에서 이상이 없으면 `--apply`를 추가해 연동을 활성화합니다:

   ```sh
   sh carplay_light.sh --base "$BASE" --nav-registry "$REGISTRY" \
     --apply --interval 2 --hold 3 --state-dir /tmp/smartlight-carplay
   ```

   **속도를 높이기 위해 `--interval 2`나 `--hold 3`보다 작은 값을 지정하지 마세요. 그렇지 않으면 화면이 깜빡일 수 있습니다.**

## 트리거 규칙

- 헤드유닛이 `stage`를 생략하거나 `null` 또는 빈 문자열을 반환할 경우, 유효한 남은 거리를 기준으로 단계를 추론합니다. 50m 이하는 `execute`, 50m 초과는 `follow`로 간주합니다. 사용 가능한 거리가 없거나 인식할 수 없는 단계를 수신하면 프로그램은 현재 샘플을 건너뛰고 폴링을 계속합니다. `appleCarPlay`로 보고되는 CarLife 세션에도 이 규칙이 적용됩니다.
- 현재 내비게이션 회전 안내만 추종합니다. `execute` 단계에서는 즉시 안내하고, `follow` 단계에서는 거리 임계값에 도달했을 때 사전 예고합니다. 10 km/h 단위로 구간을 나누어 90 km/h 이하는 기본 20초, 90 km/h 초과는 30초 기준으로 계산하며, 거리는 50–2000m 범위로 제한됩니다. 차속을 사용할 수 없을 때는 150m로 폴백합니다.
- 첫 조명 효과 요청이 성공한 뒤에는 SmartLight의 기존 재생 리듬을 사용하며, 이번 회전의 거리 임계값을 고정하고 내비게이션이 회전 주기 종료를 확인할 때까지 차속 읽기를 일시 중지합니다.
- `follow` 거리 임계값을 처음 충족할 때와 `execute`에 처음 진입할 때 각각 기본 15초의 점등 및 재발송 윈도우를 엽니다. 기본 최소 3초 간격으로 큐를 확인하여 서비스가 이번 요청을 제거했음이 확인된 경우에만 재발송합니다. 윈도우가 만료되거나 단계가 전환될 때 큐에 아직 남아 있는 조명 효과는 그대로 유지합니다.
- `--one-shot`은 유일한 1회 안내를 `execute` 단계에만 남기며, 기본 3초 유지 후 취소합니다. `--follow-distance 0` 역시 `execute` 단계에서만 안내합니다.
- 기본 차속 진입점을 사용할 수 없는 경우 헤드유닛 레지스트리에서 `DisplaySpeed`(대소문자 구분)를 조회하고, 확인된 컬렉션 URI를 `--speed-uri`로 드라이런 및 연동 명령에 전달하세요. 알려진 내비게이션 URI, 독립 인증 및 기타 매개변수는 [CarPlay 설정](docs/carplay.md)을 참고하세요.

### 기본 차속 적응형 제어

| 평균 차속 예시 | 기본 `follow` 트리거 거리 |
|---|---|
| 0 이상 10 km/h 미만 | 50m (하한) |
| 30 이상 40 km/h 미만 | 약 166.7m |
| 90 km/h | 500m |
| 90 초과 100 km/h 미만 | 750m |
| 120 이상 130 km/h 미만 | 1000m |
| ≥240 km/h | 2000m (상한) |

프로그램은 최근 3회 연속 유효 측정값의 산술 평균을 계산합니다. 먼저 평균 차속에 따라 선행 초(lead time)를 결정하며, 90 km/h 이하는 20초, 90 km/h 초과는 30초입니다. 그런 다음 평균 차속을 10 km/h의 정수 배수로 내림하고, `구간 차속(km/h) / 3.6 × 선행 초`로 거리를 계산하여 50–2000m 이내로 제한합니다.
`--follow-lead-time`은 90 km/h 이하의 선행 초를 설정하며, 고속 구간에서는 이 값의 1.5배를 사용합니다. `--follow-min-distance`와 `--follow-max-distance`로 거리 범위를 좁힐 수 있습니다.

이는 조정 가능한 프로젝트 정책이며 순정 규칙이 아니고 도로 유형도 판별하지 않습니다. 도로 종류와 무관하게 같은 차속이면 동일한 임계값을 사용합니다.
기본 읽기 전용 탐색 진입점은 `http://[fd53:7cb8:383:3::99]:8080/`입니다. 프로그램은 `Displayspeed` 아래 반환된 URI를 따라가 `type=velocityPrimary`의 `currentValue`를 읽으며, 리소스 이름이나 UUID를 추측하지 않습니다.
`--speed-unit auto`는 응답에 `unit=km/h|mph|m/s`가 명시적으로 포함되어야 하며, VIWI 열거형 `kmPerHour`(km/h) 및 `milesPerHour`(mph)도 허용합니다. 단위가 누락되었거나 알 수 없는 경우 고정 거리로 폴백합니다.
설정 단위와 응답 단위는 별칭 정규화 후 비교하며, km/h와 mph 간 단위 충돌은 여전히 거부합니다.

2026-11-17 실차 읽기 전용 점검에서 기본 진입점은 연결 시간 초과가 발생했습니다. 로컬 레지스트리 조회 `GET http://[::1]/?name=DisplaySpeed`는 `::73:29721/DisplaySpeed/`를 반환했고, 해당 서비스가 반환한 차속 컬렉션은 `/DisplaySpeed/speeds/`, 단위는 `kmPerHour`였습니다.
레지스트리 이름은 대소문자를 구분하므로 `name=Displayspeed`는 일치하는 결과가 없습니다. `boot-start.sh`는 이 차량에서 확인된 컬렉션을 이미 사용하고 있으며, 다른 차량에서는 레지스트리를 다시 조회해 실제로 반환된 서비스 URI를 따라가야 합니다.

차속 URI와 단위를 확인한 뒤에는 탐색을 건너뛰고 먼저 읽기 전용 드라이런을 수행할 수 있습니다:

```sh
SPEED_URI='http://[fd53:7cb8:383:3::73]:29721/DisplaySpeed/speeds/'
sh carplay_light.sh --base "$BASE" --nav-registry "$REGISTRY" \
  --speed-uri "$SPEED_URI" --iterations 10
```

이 차량에서는 기본 `auto`를 사용할 수 있으며, `--speed-unit km/h`를 명시적으로 지정해도 `kmPerHour`와 일치합니다. 프로그램은 `mph`와 `m/s`도 지원하지만 확인된 단위와 반드시 일치해야 합니다.
독립 차속 자격 증명은 `--speed-auth-file`로 전달하며, 조명이나 내비게이션 자격 증명을 상속받지 않습니다. `adaptive_follow` 및 `carplay_snapshot` 로그의 `speed_available`, `speed_kph`, `follow_distance_m`는 각각 평균 차속 사용 가능 여부, 구간 반올림 전 평균 차속, 현재 거리 임계값을 나타냅니다.
이번 회전에서 이미 성공한 요청이 있는 경우 `speed_sampling_paused`가 유지 중인 차속과 임계값을 표시합니다.

| 매개변수 | 기본값 | 의미 |
|---|---|---|
| `--speed-base` | 위 `::99:8080` 진입점 | `--speed-uri` 미지정 시 사용하는 서비스 트리 |
| `--speed-unit` | `auto` | 응답 단위를 읽거나 확인된 단위를 지정 |
| `--follow-lead-time` | 20초 | 90 km/h 이하 선행 초(범위 1–30초), 90 km/h 초과는 이 값의 1.5배 |
| `--follow-min-distance` / `--follow-max-distance` | 50 / 2000m | 적응형 거리 하한/상한(범위 50–2000m) |
| `--speed-interval` | 2초 | 차속 읽기 1회 완료 후 최소 대기 시간(최소 1초) |
| `--speed-timeout` | 1초 | GET 재시도를 포함한 차속 읽기 또는 탐색 총 예산 |
| `--speed-max-age` | 5초 | 로컬 수신 시각 기준 유효 기간(최소 interval + timeout) |

시작 시에는 먼저 고정 거리를 사용합니다. 읽기 실패, 최신 측정값 만료 또는 일시 중지에서 복귀한 경우에는 유효한 측정값 3회를 다시 수집하며, 그 동안은 고정 거리를 사용합니다. 신선도는 최신 측정값의 로컬 수신 시각 기준으로 계산하며, **상위 센서가 계속 갱신되고 있음을 증명하지는 않습니다**.
첫 요청이 성공하기 전까지는 차속이 `follow` 트리거 거리 충족 여부를 결정하며, 완료 확인은 각 단계의 요청 윈도우 내에서 정해진 간격대로 수행됩니다.

적응형 제어를 끄고 고정 150m 임계값 사용 (차속 요청 안 함):

```sh
sh carplay_light.sh --base "$BASE" --nav-registry "$REGISTRY" \
  --adaptive-follow=false --follow-distance 150 --iterations 10
```

`execute` 단계에서만 1회 안내:

```sh
sh carplay_light.sh --base "$BASE" --nav-registry "$REGISTRY" \
  --apply --follow-distance 0 --one-shot --state-dir /tmp/smartlight-carplay
```

## 중지 및 복구

포그라운드 실행 중에는 **Ctrl-C**를 누릅니다. 프로그램은 자신이 생성한 조명 효과 항목만 취소하려고 시도하며, 다른 앱의 큐는 비우지 않습니다. 로그에 `cleanup_pending`이 표시되거나 프로그램이 종료 코드 `78`로 종료된 경우, 상태 파일을 보존하고 로그에 출력된 실제 경로로 먼저 롤백한 뒤 다시 시작하세요:

```sh
sh rollback.sh --state '/tmp/smartlight-carplay/实际状态文件.json'
```

여러 인스턴스를 동시에 실행하지 마시고, 남아 있는 잠금을 우회하려고 상태 디렉터리를 바꾸지 마세요.

부팅 시 자동 연동이 필요한 경우 `boot-start.sh`의 주소와 자격 증명을 확인한 뒤 `sh boot-start.sh`를 실행하세요. 이 스크립트는 `--apply`가 포함된 systemd 서비스를 시작하지만, 영구 boot hook을 자동으로 구성하지는 않습니다. 로그는 `/tmp/carplay-light.log`에 저장되며, 중지 명령은 `systemctl stop smartlight-carplay.service`입니다.

## 추가 자료

- [CarPlay 설정 및 복구](docs/carplay.md) · [자주 묻는 질문](docs/troubleshooting.md) · [수동 트리거 및 디버깅](docs/debugging.md)
- [개발 및 테스트](docs/testing.md) · [MIT 라이선스](LICENSE) · [서드파티 고지](THIRD_PARTY_NOTICES.md)

## 후원

헤드유닛을 만지는 건 꽤 재미있지만, 시간과 노력, 모바일 데이터, 그리고 꽤 많은 AI 토큰이 듭니다.

이 프로젝트가 도움이 되었다면 계속 탐구할 수 있도록 후원해 주시면 감사하겠습니다 :)

[Afdian에서 후원하기](https://ifdian.net/a/NULLYing)
