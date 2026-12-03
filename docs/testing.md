> **한국어 번역본** (원본 문서: [testing.en.md](testing.en.md))

# Go 런타임 테스트

```sh
go test -count=1 -v ./...
go test -race ./...       # Linux CI; 지원되는 로컬 race 툴체인 필요
go vet ./...
go run ./cmd/build-release
```

로컬 `httptest` 서비스만 사용하며 차량이나 SSH를 사용하지 않습니다. 테스트는 기본 드라이런, 정확한 POST/name/경로/Location, status-only 201, 오류/손상 본문 롤백, 알 수 없는 식별자, 기존 큐 및 비활성 그룹, URI/접두사/IPv6/경로 순회, 페이지네이션 순환, GET 전용 전송 재시도, 리다이렉트, 자격 증명 격리, 단위 및 잘못된 값, ID 변동에 걸친 의미론적 최대 윈도우, one-shot/세션 초기화, 전체 CLI 폴링/정리, 취소 및 잠금을 검증합니다.

리뷰 회귀 테스트는 또한 스냅샷 변경 폴링 주기와 취소, `hold`/`interval`보다 짧은 단계 윈도우, 단계 마감 시점의 느린 사전 점검, 경로 재작성 프록시를 통한 서버 측 POST 참조, 그리고 최종 POST 전 재확인 도중 정지하거나 기동 참조가 바뀌는 경로를 검증합니다.
반복 회귀 테스트는 두 단계 마감 시간, 교통 정체 지연, ID 갱신 중에도 정확한 소유 요청을 유지합니다. 여기에는 `follow` 만료 후 새 `execute` 윈도우, 확인된 제거 이후 교체, `hold` 페이싱, 윈도우 밖 큐 확인, 수락된 전송 중 POST, 내비게이션 경계에서의 정리가 포함됩니다.

차속 테스트는 기본 활성화/명시적 비활성화 옵션, 3회 측정값 이동 평균, 10 km/h 차속 구간, 90 km/h 초과 시 선행 시간 변화, 50–2000m 범위 제한, 튜닝, 단위 변환 및 잘못된 샘플, 제한된 읽기 전용 탐색 및 캐시된 URI, 속도 제한/폴백/유효 기간,
그리고 정확한 정리를 포함한 고/저속 CarPlay 모의 요청 전체를 다룹니다. 모니터 회귀 테스트는 수락된 요청이 교체, 샘플 만료, 단계 만료 동안 샘플링을 일시 중지했다가 회전 경계에서 재개하는지 확인합니다.
모든 테스트는 로컬 차속 엔드포인트를 사용하거나 적응형 제어를 명시적으로 비활성화합니다.

CI는 `go-test-json`을 기록하고 정적 ARM64를 크로스 빌드합니다. 로컬 출력물과 해시는 무시되는 `artifacts`/`dist` 아래에 남습니다. 크로스 빌드는 대상 기기 실행이나 점등 증명이 아닙니다.

독립 수동 Python 테스트 스위트는 Go 검증과 분리되어 있습니다:

```sh
python3 python-trigger/tests/test_trigger.py
python3 python-trigger/tools/build_release.py
sh -n python-trigger/trigger_light.sh
sh -n python-trigger/rollback.sh
```

해당 보고서와 패키지는 `python-trigger/artifacts` 및 `python-trigger/dist` 아래에 남습니다.
전체 디렉터리는 루트 런타임 파일 없이 실행할 수 있습니다. 중복된 Python CarPlay 코드 및 테스트는 제거되었으며, Go CarPlay는 Go 테스트 스위트가 담당합니다.
