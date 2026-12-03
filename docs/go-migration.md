> **한국어 번역본** (원본 문서: [go-migration.zh.md](go-migration.zh.md))

# Go 런타임 마이그레이션 및 롤백

기준선 `main` `192cd8a`. Go 1.22+, 표준 라이브러리만 사용; `CGO_ENABLED=0` 정적 Linux ARM64.
대상 기기에 Go/Python/curl이 필요하지 않으며, 순정 펌웨어나 시스템 서비스를 수정하지 않습니다. 이번 라운드에서는 차량에 연결하지 않았습니다.

## CLI 및 배포

| 기존 Python 명령 | Go 명령 |
|---|---|
| `python-trigger/smartlight_trigger.py list/probe/trigger/cleanup` | `smartlight-agl list/probe/trigger/cleanup` |
| 제거된 Python CarPlay monitor | `smartlight-agl carplay` |

세 개의 shell 런처는 기본적으로 같은 디렉터리의 Go 바이너리를 호출합니다. `SMARTLIGHT_BIN`으로 다른 실행 파일을 지정할 수 있습니다.
플래그는 하위 명령 뒤에 위치합니다. 기본은 읽기 전용이며 `--apply`를 주어야 요청을 생성합니다. 개발 머신에서 실행:

```sh
go test -count=1 ./...
go vet ./...
go run ./cmd/build-release
```

`dist/smartlight-agl-go-linux-arm64.tar.gz`와 `sha256`을 출력합니다. 패키지에는 정적 바이너리, 런처, 문서 및 라이선스만 포함되며 권한/타임스탬프가 고정되고 자격 증명, 상태 파일, 펌웨어, Python/vendor, 로컬 보고서는 포함되지 않습니다.
`python-trigger/tools/build_release.py`는 독립 Python 수동 트리거 패키지만 빌드하며 Go 패키지가 아닙니다.

## 독립 수동 트리거 디렉터리

중복된 Python CarPlay 구현 및 관련 테스트를 삭제하고, 루트 디렉터리의 세 런처는 Go만 사용합니다.
Python은 수동 `list`/`probe`/`trigger`/`cleanup`만 남기고 파서, 라이선스, 테스트와 함께 `python-trigger/`로 이동했습니다. 이 디렉터리는 Go나 루트 디렉터리 파일 없이 단독 복사해 사용할 수 있습니다:

```sh
sh python-trigger/trigger_light.sh list --base "$BASE"
sh python-trigger/trigger_light.sh trigger --base "$BASE" --direction left --hold 2 --apply
sh python-trigger/rollback.sh --state /tmp/实际状态.json
python3 python-trigger/tests/test_trigger.py
python3 python-trigger/tools/build_release.py
```

더 이상 `SMARTLIGHT_RUNTIME=python`으로 루트 디렉터리 스크립트의 런타임을 선택하는 기능을 지원하지 않습니다.
독립 Python 패키지는 CarPlay를 포함하지 않으며 `python-trigger/dist/smartlight-python-trigger.tar.gz`를 출력합니다.
사용법은 [Python 트리거 도구](../python-trigger/README.md)를 참고하세요. 도구를 전환하기 전에는 먼저 모니터를 중지하고 상태를 정리하세요.

## 요청 및 상태 유지

- GET/POST/DELETE, VIWI envelope/배열/단일 항목, 동일 리소스 페이지네이션 및 URI origin 검증.
- POST는 실제 `purpose.name`과 상대 `purpose` 경로만 사용하며, 임의 요청 이름이나 movie id를 보내지 않습니다.
- Location을 먼저 검증·디스크 기록 후 JSON을 파싱합니다. status-only 201 사용 가능, HTTP 500/손상 JSON 이후에도 정확히 복구 가능합니다.
- v1/v2 상태 호환, 0600 배타적 생성, 갱신 시 sync+rename 적용; 기준선 중복/알 수 없는 식별자/불일치 메타데이터 시 정리 거부.
- `confirm-absent`로 v2 식별자를 우회하지 않으며, POST/DELETE는 자동 재시도 없고 GET 전송 실패만 최대 3회 재시도.
- 자격 증명은 조명/내비게이션/레지스트리 세 측으로 격리되며, 로그 상태에 기록되지 않고 registry가 반환한 서비스로 상속되지 않습니다.
- 환경 프록시/리다이렉트/TLS 검증 끄기 옵션 없음, HTTPS는 여전히 대상의 정상 루트 인증서 필요.
- Go가 curl을 대체한 후 헤더 순서나 User-Agent가 바이트 단위로 동일함을 보장하지 않지만, 업무 필드와 식별 시맨틱은 유지됩니다.

## 의도된 수정 및 신규 매개변수

1. `follow`의 150 임계값은 미터(m) 기준으로 정규화합니다. `m/km/mi/yd/ft`를 지원하며 bool/음수/비유한값/문자열/알 수 없는 단위를 거부합니다.
   `0.2km`는 `200m`이지 `0.2m`가 아닙니다. `execute`는 거리가 없어도 트리거할 수 있지만 거리가 제공된 경우 반드시 유효해야 합니다.
2. 연속 컨텍스트와 파생 방향이 회전 주기를 정의합니다. `follow` 거리 임계값을 처음 충족할 때와 `execute`에 처음 진입할 때 각각 15초의 발송 및 재발송 윈도우가 시작됩니다.
   요소 ID 갱신과 동일 주기 내 단계 후퇴 시에도 이미 시작된 타이머를 유지합니다.
3. 큐에 아직 남아 있는 정확한 요청은 유지하고, 서비스가 제거한 뒤 열린 윈도우 내에서만 재발송할 수 있습니다. `hold`는 완료 확인 및 재시도 간격입니다.
   `--one-shot`은 `execute`에서만 1회 안내하고 `hold`에 따라 취소합니다. `--follow-distance 0`은 `follow` 트리거를 끕니다.
4. `--nav-base`/`--nav-registry` 중 하나를 선택합니다. `--nav-registry-auth-file`을 추가했으며 내비게이션/조명 자격 증명과 독립적입니다.
5. 숫자 매개변수는 유한해야 하며, 소스 모호성/스키마/URI가 요구사항에 맞지 않으면 본 브리지 항목을 정리하고 종료합니다.

## 구현 구조

`cmd/smartlight-agl`은 시그널을 인식하는 CLI를 담당합니다. `internal/smartlight/client.go`는 표준 라이브러리 HTTP, origin/접두사/페이지네이션/registry를 담당합니다. `state.go`는 선택, 디스크 기록, Location 및 복구를 담당합니다. `navigation.go`는 소스 스냅샷, 의미론적 재검증, 단위, 타이밍 및 잠금을 담당합니다. `app.go`는 독립 자격 증명과 라이프사이클 context를 조합합니다.
`cmd/build-release`는 정적 크로스 컴파일과 결정론적 실행 패키지를 담당합니다.

단계 윈도우는 재발송에 필요한 큐 확인과 POST 전 검증을 제약합니다. 단계 만료 후에는 수락된 요청을 유지하고 내비게이션 폴링을 계속합니다.
독립 정리 확인은 다음 POST보다 먼저 수행됩니다. 유한 POST는 식별자 디스크 기록을 마친 후 Ctrl-C/SIGTERM에 응답하며, 정리에는 독립적인 유한 context를 사용합니다. 전원 차단, SIGKILL, 네트워크 두절 및 알 수 없는 POST 완료 결과는 여전히 독립 복구가 필요합니다. `hold`는 서버 측 TTL이 아니며 `player` 역시 물리적 점등을 증명하지 않습니다.

## 테스트 경계

Go tests는 로컬 `httptest`만 접근합니다: 기본 드라이런, POST 실제 name/상대 purpose, Location, 손상 JSON/HTTP 500 복구, 식별자 누락, 기존 요청 유지, 비활성 그룹, URI/IPv6/경로 순회, 페이지네이션 순환, GET 재시도/리다이렉트 없음, registry 독립 자격 증명, 거리 잘못된 값, id 갱신 윈도우, one-shot, 전체 CLI, 취소 후 복구 및 잠금. Linux CI에서는 추가로 race 테스트를 실행하고 `go-test-json`을 기록합니다. ARM64 크로스 컴파일은 대상 기기 실행을 대체하지 않습니다.

독립 Python 수동 트리거 테스트는 Go를 검증하지 않으며, Go CarPlay는 Go 테스트로만 커버됩니다.

## `main` `1e1941b` 병합 결정 사항

Go 전용 CarPlay와 독립 Python 트리거 디렉터리를 유지하며, 삭제된 Python 모니터/테스트를 부활시키지 않습니다.
`main`에 추가된 `boot-start.sh`를 유지하고 Go 패키지에 포함하며, 78 종료/재시작 중단 규약은 Go가 구현합니다.
Go 모니터는 단일 POST 실패 시 `hold` 리듬으로 계속 진행하며, Location이 없는 원래 의도는 조용히 삭제하지 않고 증거로 보관합니다.
유효한 Location이 있으나 정리에 실패한 경우 식별자를 보존하고 78로 종료하며, 이전 Python의 알려진 요청 망각 전략을 채택하지 않습니다.
수동 트리거 동작은 변하지 않으며, 업스트림 Python 실패 전략을 `python-trigger` 수동 도구로 옮기지 않습니다.
