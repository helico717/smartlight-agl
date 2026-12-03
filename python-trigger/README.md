> **한국어 번역본** (원본 문서: [README.zh.md](README.zh.md))

# 독립 Python 수동 조명 효과 트리거 도구

본 디렉터리는 `list / probe / trigger / cleanup`만 유지하며 CarPlay 모니터링은 포함하지 않습니다.
디렉터리 전체를 독립적으로 복사해 Python 2.7/3 + `curl`로 사용할 수 있으며, Go가 필요 없고 루트 디렉터리 파일도 읽지 않습니다.
CarPlay 연동은 저장소 루트 디렉터리의 Go 런타임을 사용합니다. [메인 프로젝트](https://github.com/vw-id-headunit-lab/smartlight-agl)를 참고하세요.

## 디렉터리 및 의존성

```text
python-trigger/
├── smartlight_trigger.py
├── agl_runtime.py
├── trigger_light.sh
├── rollback.sh
├── vendor/                   # 경량 Python 2.7용 JSON / URL 파싱 모듈 및 라이선스
├── tests/                    # 루프백 회귀 테스트 및 선택적 원격 인터프리터 mock
└── tools/build_release.py    # 독립 Python 패키지
```

실행에는 POSIX `/bin/sh`, Python 2.7 또는 3, IPv6 지원 `curl`이 필요하며 대상 기기에 pip/jq는 필요 없습니다.
개발 머신 회귀 테스트와 패키징에는 Python 3.10+을 사용합니다. `vendor/` 원본과 해시 목록은 그대로 유지합니다.

## 사용법

저장소 루트 디렉터리에서 실행:

```sh
HOST='http://[fd53:7cb8:383:3::73]:49520'
BASE="$HOST/smartlight/"

sh python-trigger/trigger_light.sh list --base "$BASE"
sh python-trigger/trigger_light.sh probe --base "$BASE"

# 기본 드라이런
sh python-trigger/trigger_light.sh trigger --base "$BASE" --direction left

# 실제 단시간 요청: 2초 후 이번 큐 항목 취소
sh python-trigger/trigger_light.sh trigger --base "$BASE" --direction right --hold 2 --apply

# 실시간 용도 이름 / UUID / URI로 선택 (--direction과 택일)
sh python-trigger/trigger_light.sh trigger --base "$BASE" --purpose '实时用途名称'
sh python-trigger/trigger_light.sh --help
```

본 디렉터리를 따로 복사한 경우 먼저 `cd python-trigger` 후 `sh trigger_light.sh ...`를 사용하세요.
작은따옴표 안에 `http://`를 그대로 쓰고 `http\://`로 쓰지 마세요. AGL과 QNX 루프백은 호환되지 않으며 도구는 포워딩을 생성하지 않습니다.

`--direction left/right`(또는 중국어 `左转`/`右转`)는 실시간 `purposes`의 `functionCategory=navigation`, `functionName=direction`, `functionValue`와 정확히 매칭합니다.
매칭은 유일해야 하며, 영화 번호나 용도 URI를 하드코딩하지 않습니다.

## 자격 증명 및 정리

인증이 필요하면 `--auth-file /path/to/header.txt`를 사용하세요. 파일에는 완전한 Authorization 값이 들어가야 하며 권한은 600으로 설정합니다.
응답에 다른 URI 접두사가 포함된 경우 `--advertised-base`를 명시적으로 전달할 수 있으며, 기존 서비스 접근 방식에 따라서만 사용합니다.

POST는 실제 용도 이름과 상대 용도 경로를 사용하며, 요청을 보내기 전에 먼저 디스크에 기록하고 반환된 Location을 즉시 저장합니다.
상태 파일 경로는 `state_saved` 로그에 표시되며, 기록된 URI만 취소하고 다른 요청은 보존합니다.

```sh
# 이상 발생 후 로그의 실제 상태 파일을 입력하고, 인증이 필요하면 --auth-file 추가
sh python-trigger/rollback.sh --state /tmp/实际状态文件.json
```

Ctrl-C/SIGTERM 시 식별자 기록과 정리를 최선을 다해 완료합니다. 알 수 없는 POST 결과나 Location 누락 시 상태를 보존하며, 공용 이름으로 추측해 삭제하거나 POST를 재시도하지 않습니다. `--hold`는 클라이언트 측 지속 시간이지 서버 측 TTL이 아닙니다.
이번 디렉터리 정리는 로컬 회귀 테스트만 수행했으며 실차 라이트 스트립 재검증을 의미하지 않습니다.

## 테스트 및 독립 실행 패키지

```sh
# 저장소 루트 디렉터리에서 실행
python3 python-trigger/tests/test_trigger.py
python3 python-trigger/tools/build_release.py
```

`python-trigger/artifacts/mock-verification.json`과 `python-trigger/dist/smartlight-python-trigger.tar.gz`(및 SHA256)를 출력합니다.
실행 패키지는 `python-trigger/` 접두사를 가지며 수동 실행 파일, 본 문서 및 라이선스만 포함하고 Go/CarPlay/테스트/자격 증명은 포함하지 않습니다.
압축 해제 후 그 안의 `trigger_light.sh` / `rollback.sh`를 바로 사용할 수 있습니다.

`tests/test_agl_runtime.py`는 선택적 원격 인터프리터 mock으로 반드시 `--target`을 명시해야 하며, 실제 조명 효과 서비스를 사용하지 않습니다.
이번 라운드에서는 해당 원격 harness를 실행하지 않았습니다.

## 라이선스

본 도구는 [MIT](LICENSE)를 따릅니다. 함께 포함된 CPython 원본의 출처 및 라이선스는 [서드파티 고지](THIRD_PARTY_NOTICES.md), [vendor/LICENSE](vendor/LICENSE)를 참고하세요.
