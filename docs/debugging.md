> **한국어 번역본** (원본 문서: [debugging.zh.md](debugging.zh.md))

# 디버깅 도구: 수동 트리거 및 경로 점검

여기의 명령은 SmartLight 서비스, 용도 매칭 및 요청 정리를 점검하기 위한 것이며, **일상적인 CarPlay 연동 절차가 아닙니다**.
정상 사용은 [메인 README](../README.md)의 드라이런과 자동 연동부터 시작하세요.
수동 트리거 전에는 두 세트의 요청이 서로 간섭하지 않도록 자동 모니터를 중지하세요. 먼저 읽기 전용 결과를 확인한 뒤 필요에 따라 단시간 테스트하세요.

## 1. 조명 효과 주소 설정

압축을 푼 Go 실행 디렉터리에서:

```sh
HOST='http://[fd53:7cb8:383:3::73]:49520'
BASE="$HOST/smartlight/"
```

이 명령들은 조명 효과 측만 확인하므로 내비게이션 레지스트리가 필요하지 않습니다.
인증이 필요한 경우 `--auth-file /path/to/light-header.txt`를 추가하세요.

## 2. 읽기 전용 목록 조회 및 진단

```sh
./smartlight-agl list --base "$BASE"
./smartlight-agl probe --base "$BASE"
./smartlight-agl --help
./smartlight-agl trigger --help
```

`list`는 실제 용도 목록과 페이지네이션을 읽어옵니다. `probe`는 설정, 컴포넌트 버전, 기능 그룹, 용도, 큐 및 플레이어만 읽기 전용으로 조회합니다.
서비스가 `ready`인지, HMI 해당 기능 그룹이 활성화되어 있는지, 좌/우 용도가 유일하게 매칭되는지, 더 높은 우선순위의 요청이 있는지 확인하세요.
이 명령들은 스위치나 밝기를 변경하지 않습니다.

## 3. 수동 단시간 요청

```sh
# 기본 드라이런, 점등하지 않음
./smartlight-agl trigger --base "$BASE" --direction left

# 실제 요청, 클라이언트 목표 유지 시간 2초 후 이번 큐 항목 취소
./smartlight-agl trigger --base "$BASE" --direction right --hold 2 --apply

# shell 형식 및 중국어 방향 인자
sh trigger_light.sh trigger --base "$BASE" --direction 左转 --hold 2 --apply
```

방향 매개변수는 실시간 `purposes`의 `navigation / direction / left|right`와 정확히 일치시킵니다.
14/15, movie ID 또는 플랫폼 기동 열거값을 리소스 UUID로 직접 사용하지 마세요.
다른 기존 용도를 확인해야 할 때는 아래 선택자 중 `--direction`과 택일하여 사용합니다:

```sh
./smartlight-agl trigger --base "$BASE" --purpose '实时用途名称或资源ID'
./smartlight-agl trigger --base "$BASE" --purpose-uri '/smartlight/purposes/实际资源ID'
```

`--apply`를 생략하면 모두 드라이런입니다. `hold`는 0.1–5초가 허용되며 클라이언트 측 취소 타이밍이지 서버 측 TTL이 아닙니다.
HTTP 성공, 플레이어 선택, 실제 라이트 스트립 점등은 서로 다른 관측 결과이며, 도구 자체만으로는 실제 라이트 스트립 상태를 증명하지 못합니다.

## 4. 자신의 요청만 정리

`state_saved` / `cleanup_pending` 로그에 기록된 실제 상태 경로를 사용합니다:

```sh
./smartlight-agl cleanup --state /tmp/实际状态.json
sh rollback.sh --state /tmp/实际状态.json
```

복구는 저장된 정확한 큐 URI만 사용합니다. 알 수 없는 POST 결과와 Location 누락 시에는 공용 이름으로 추측해 삭제해서는 안 되며,
디버깅을 위해 다른 업무 큐를 비우지도 마세요. 자세한 내용은 [복구 설명](carplay.md)을 참고하세요.

## 5. 독립 Python 수동 도구 (소스 디렉터리 전용)

Go 바이너리를 사용하지 않고 수동 트리거만 점검해야 할 때는 `python-trigger/` 디렉터리 전체를 복사할 수 있습니다.
Python 2.7/3과 `curl`이 필요하며 CarPlay 기능은 포함되지 않고, Go-only 실행 패키지에도 포함되지 않습니다.

```sh
# 소스 저장소 루트 디렉터리에서 실행; Go 실행 패키지에는 이 하위 디렉터리가 없음
sh python-trigger/trigger_light.sh list --base "$BASE"
sh python-trigger/trigger_light.sh trigger --base "$BASE" --direction left
sh python-trigger/trigger_light.sh trigger --base "$BASE" --direction right --hold 2 --apply
sh python-trigger/rollback.sh --state /tmp/实际状态.json
```

소스 코드 내 [python-trigger/README.md](https://github.com/vw-id-headunit-lab/smartlight-agl/tree/refactor/golang/python-trigger)에서 독립 배포, 테스트 및 패키징을 설명합니다. 루트 디렉터리 런처는 환경 변수로 Python으로 전환되지 않습니다.
