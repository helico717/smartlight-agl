> **한국어 번역본** (원본 문서: [troubleshooting.en.md](troubleshooting.en.md))

# Go 문제 해결

- 바이너리 누락/오류: 개발 호스트에서 Linux ARM64 정적 패키지를 빌드하고 바이너리와 래퍼 스크립트를 함께 두세요. 크로스 빌드는 대상 기기 실행을 대체하지 않습니다.
- HTTP 307: 레지스트리 != 서비스입니다. `--nav-registry`(`GET /?name=simplenavigation`) 또는 정확한 `--nav-base` 중 하나만 반드시 선택하세요(둘 다 지정 불가).
- 인증: `--auth-file`/`--nav-auth-file`/`--nav-registry-auth-file`을 분리해 지정하세요. 반환된 서비스로 상속되지 않으며 상태 파일/로그에 자격 증명을 남기지 않습니다. 기존 서비스 접근 권한을 사용하세요.
- 소스: 활성 상태의 현재 `appleCarPlay` 컨텍스트가 필요합니다. Android 로컬 내비게이션은 CarPlay가 아닙니다. 다수의 활성 컨텍스트는 모호한 상태로 처리됩니다. 원본 iAP2 디코더는 관여하지 않습니다.
- Follow: 유효한 단위와 미터 임계값 내의 유한 음이 아닌 숫자여야 합니다(`0.2km=200m`). `--follow-distance 0`은 의도적으로 `follow` 트리거를 비활성화합니다.
- 차속 사용 불가: 내비게이션 GET 200이 차속 읽기 성공을 증명하지는 않습니다.
  2026-11-17 읽기 전용 실차 점검에서 기본 `::99:8080` 진입점은 연결 시간 초과가 발생했습니다. 로컬 레지스트리를 정확한 이름 `DisplaySpeed`(대소문자 구분)로 조회한 뒤 반환된 컬렉션 URI를 따라가 `--speed-uri`로 전달하세요.
  이 차량은 `::73:29721/DisplaySpeed/speeds/`와 단위 `kmPerHour`를 반환합니다.
  최신 빌드는 `kmPerHour`/`milesPerHour`를 `km/h`/`mph`로 정규화하지만, 구 빌드는 `--speed-unit km/h`를 주어도 이 응답 단위를 거부합니다. 부팅 스크립트는 확인된 컬렉션을 사용합니다. 다른 차량은 각자 URI 확인이 필요합니다.
- 윈도우: `follow`와 `execute`는 기본적으로 각각 15초 요청 윈도우를 가집니다. 기존 큐 항목은 두 마감 시간 이후에도 계속 재생될 수 있습니다.
- 반복적인 `execute` 중단: 반복 모드는 `follow`/`execute` 전환을 포함해 소유한 정확한 큐 항목이 남아 있는 동안 이를 유지합니다. 매 `hold` 간격마다 강제로 취소하지 않으며, `hold`는 완료 확인과 실패/건너뛴 재시도 주기를 스케줄링합니다.
  One-shot은 `execute` 중에 트리거하고 `hold` 후 취소합니다. 소유한 큐 항목이 남아 있는데도 실제 조명이 멈춘다면 플레이어 선택 상태와 다른 서비스 요청을 점검하세요.
- `cleanup_pending`: 상태 파일을 보존하고 원래 서비스/접두사/인증으로 `cleanup`을 실행하세요.
  불확실한 POST 후 Location이 없으면 이름 기반 삭제나 POST 재시도를 하지 않습니다.
- `carplay_post_ignored`: 모니터가 실패한 펄스 1회를 건너뛰고 정확한 정리 또는 Location 없는 증거 보관 후 정상 `hold` 주기로 계속 진행합니다.
  `ignored-post-*.json`은 불확실한 영수증을 보존하며, 부재 증명이 아닙니다.
- 종료 코드 78: 알려진 정리 소유권이 대기 중입니다. 선택적 부팅 서비스는 상태가 복구될 때까지 의도적으로 재시작 루프를 중지합니다.
- 오래된 잠금(Stale lock): 프로세스가 중지되었는지 확인하고 미완료 상태를 정리한 뒤 빈 `carplay-monitor.lock`을 수동으로 제거하세요. 두 번째 디렉터리 우회를 사용하지 마세요.
- `hold`는 클라이언트 타이밍이지 서버 TTL이 아닙니다. 전원 상실/SIGKILL/네트워크 실패 시 독립 복구가 필요합니다. 로컬 플레이어 상태는 가시적 점등의 증명이 아닙니다.

독립 수동 Python 도구는 `python-trigger/trigger_light.sh`와 `python-trigger/rollback.sh`를 사용하세요. 루트 런처는 Go 전용입니다. 상태 복구는 도구 간 호환성을 유지합니다. `go-migration.md`와 `../python-trigger/README.md`를 참고하세요.

`boot-start.sh`는 `--apply`가 포함된 런타임 systemd 유닛을 작성·시작하는 선택 기능이며 점검용 프로브가 아닙니다. 단순 설치 확인 용도로 실행하지 마세요. 정확한 서비스 이름, 로그 경로, 중지 명령 및 복구 경계는 `carplay.md`를 참고하세요.
