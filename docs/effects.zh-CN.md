> **한국어 번역본** (원본 문서: [effects.zh.md](effects.zh.md))

# SmartLight / ID.Light 조명 효과 목록

본 표는 **2026-11-15 실차 SmartLight 서비스가 반환한 전체 58개 용도(purposes)**를 기준으로 정리한 것이며, 이번 실시간 조회 결과가 아닙니다. 펌웨어, 차종, 영화 리소스 패키지에 따라 다른 목록이 제공될 수 있으므로 대상 차량의 `list` 결과를 기준으로 확인하세요.

"번호"는 인터페이스의 실제 `name`으로 `--purpose`에 바로 사용할 수 있으며, 본 펌웨어에서는 `purposeId`와 같지만 리소스 UUID는 아닙니다. 한국어 설명은 인터페이스 필드를 번역한 것이며, 명시되지 않은 색상, 애니메이션 형태 및 배터리 구간은 추측하지 않습니다.

## 전체 목록

| 번호 (name) | 인터페이스 카테고리 | 기능 / 매개변수 | 한국어 설명 |
| ---: | --- | --- | --- |
| 0 | `standby` | — | 대기 |
| 2 | `engine_on` | — | 시동 안내 |
| 3 | `prepare_fault` | — | 준비 단계 고장 안내 |
| 4 | `engine_off` | — | 종료 안내 |
| 8 | `navigation` | `lane_change / left` | 좌측 차선 변경 |
| 9 | `navigation` | `lane_change / right` | 우측 차선 변경 |
| 14 | `navigation` | `direction / right` | **우회전** |
| 15 | `navigation` | `direction / left` | **좌회전** |
| 16 | `brake_warning` | `level / advance` | 제동 사전 경고 |
| 19 | `assistant` | `driver / left / activation` | 음성 비서: 운전석 / 좌측 활성화 |
| 20 | `assistant` | `driver / left / listen` | 음성 비서: 운전석 / 좌측 청취 |
| 21 | `assistant` | `driver / left / speak` | 음성 비서: 운전석 / 좌측 발화 |
| 22 | `assistant` | `driver / left / think` | 음성 비서: 운전석 / 좌측 처리 중 |
| 23 | `assistant` | `driver / left / pause` | 음성 비서: 운전석 / 좌측 일시정지 |
| 24 | `assistant` | `driver / left / deactivate` | 음성 비서: 운전석 / 좌측 비활성화 |
| 25 | `assistant` | `codriver / right / activation` | 음성 비서: 조수석 / 우측 활성화 |
| 26 | `assistant` | `codriver / right / listen` | 음성 비서: 조수석 / 우측 청취 |
| 27 | `assistant` | `codriver / right / speak` | 음성 비서: 조수석 / 우측 발화 |
| 28 | `assistant` | `codriver / right / think` | 음성 비서: 조수석 / 우측 처리 중 |
| 29 | `assistant` | `codriver / right / pause` | 음성 비서: 조수석 / 우측 일시정지 |
| 30 | `assistant` | `codriver / right / deactivate` | 음성 비서: 조수석 / 우측 비활성화 |
| 31 | `incoming_call` | — | 수신 전화 알림 |
| 32 | `turtlemode` | `turtlemode / yellow` | 거북이 모드: 황색 |
| 33 | `SOC` | `SOC / 1` | 배터리 잔량 표시 매개변수 1 |
| 34 | `SOC` | `SOC / 2` | 배터리 잔량 표시 매개변수 2 |
| 35 | `SOC` | `SOC / 3` | 배터리 잔량 표시 매개변수 3 |
| 36 | `SOC` | `SOC / 4` | 배터리 잔량 표시 매개변수 4 |
| 37 | `SOC` | `SOC / 5` | 배터리 잔량 표시 매개변수 5 |
| 38 | `SOC` | `SOC / 6` | 배터리 잔량 표시 매개변수 6 |
| 39 | `SOC+Status` | `SOC+Charging / 1` | 배터리 잔량 및 충전 상태 매개변수 1 |
| 40 | `SOC+Status` | `SOC+Charging / 2` | 배터리 잔량 및 충전 상태 매개변수 2 |
| 41 | `SOC+Status` | `SOC+Charging / 3` | 배터리 잔량 및 충전 상태 매개변수 3 |
| 42 | `SOC+Status` | `SOC+Charging / 4` | 배터리 잔량 및 충전 상태 매개변수 4 |
| 43 | `SOC+Status` | `SOC+Charging / 5` | 배터리 잔량 및 충전 상태 매개변수 5 |
| 44 | `SOC+Status` | `SOC+Charging / 6` | 배터리 잔량 및 충전 상태 매개변수 6 |
| 45 | `configuration` | `brightness / smartlight` | 밝기 설정 관련 용도 |
| 47 | `SOC` | `SOC / 0` | 배터리 잔량 표시 매개변수 0 |
| 48 | `assistant` | `all / activation` | 음성 비서: 전체 영역 활성화 |
| 49 | `assistant` | `all / listen` | 음성 비서: 전체 영역 청취 |
| 50 | `assistant` | `all / speak` | 음성 비서: 전체 영역 발화 |
| 51 | `assistant` | `all / think` | 음성 비서: 전체 영역 처리 중 |
| 52 | `assistant` | `all / pause` | 음성 비서: 전체 영역 일시정지 |
| 53 | `assistant` | `all / deactivate` | 음성 비서: 전체 영역 비활성화 |
| 54 | `turtlemode` | `turtlemode / red` | 거북이 모드: 적색 |
| 55 | `ACC` | — | ACC 관련 용도, 인터페이스상 세부 상태 미구분 |
| 56 | `Hands_on_Detection` | `HoD / info` | 스티어링 휠 파지 감지: 정보 안내 |
| 57 | `Hands_on_Detection` | `HoD / urgent` | 스티어링 휠 파지 감지: 긴급 안내 |
| 58 | `Hands_on_Detection` | `HoD / critical` | 스티어링 휠 파지 감지: 심각 경고 |
| 59 | `PEA` | — | PEA 관련 용도, 인터페이스상 세부 상태 미구분 |
| 60 | `LGW` | `direction / left / red` | 좌측 적색 |
| 61 | `LGW` | `direction / left / yellow` | 좌측 황색 |
| 62 | `LGW` | `direction / right / red` | 우측 적색 |
| 63 | `LGW` | `direction / right / yellow` | 우측 황색 |
| 64 | `LGW` | `direction / middle / red` | 중앙 적색 |
| 65 | `LGW` | `direction / middle / yellow` | 중앙 황색 |
| 66 | `DFB` | `dfb / Prewarn CIL` | 인터페이스 원본 매개변수 유지, 구체적 의미 미확인 |
| 67 | `DFB` | `dfb / PreWarn SPSM` | 인터페이스 원본 매개변수 유지, 구체적 의미 미확인 |
| 68 | `DFB` | `dfb / Block` | 인터페이스 원본 매개변수 유지, 구체적 의미 미확인 |

설명:

- 번호가 연속되지 않은 것은 이번 서비스가 중간 번호들을 나열하지 않았기 때문이며, 이를 근거로 추가 용도를 추측해서는 안 됩니다.
- SOC의 숫자는 인터페이스 매개변수이며, 대응하는 배터리 백분율이나 구간은 아직 확인되지 않았습니다.
- `LGW`, `DFB`, `PEA`는 원래 약어를 그대로 유지하며 약어를 근거로 기능을 추론하지 않습니다.
- `—`는 인터페이스의 `functionName` 및 `functionValue`가 구체적 내용을 제공하지 않음을 뜻합니다.
- 목록에 나타난 것은 서비스가 해당 용도를 제공한다는 의미이며, 모든 항목이 실제 라이트 스트립 재생으로 검증되었음을 뜻하지는 않습니다.

## 현재 차량 목록 조회

스크립트 디렉터리에서 실행하며, 예시 호스트를 실제 접근 가능한 서비스 주소로 바꿉니다:

```sh
BASE='http://HEADUNIT_HOST:49520/smartlight/'
sh trigger_light.sh list --base "$BASE"
```

`list`는 페이지네이션을 자동으로 읽어옵니다. IPv6 호스트는 반드시 대괄호 안에 넣어야 하며, 서비스가 선언한 `/smartlight/` 접두사를 유지하세요. 프로토콜은 실제 서비스를 따릅니다.

## 번호로 조명 효과 요청

예를 들어 수신 전화 알림을 먼저 드라이런합니다:

```sh
sh trigger_light.sh trigger --base "$BASE" --purpose 31 --hold 2
```

`--apply`를 추가해 재생을 요청하고 2초 대기 후 이번 큐 항목을 취소합니다:

```sh
sh trigger_light.sh trigger --base "$BASE" --purpose 31 --hold 2 --apply
```

주차 상태에서 테스트하세요. `--hold`는 클라이언트가 취소를 기다리는 시간이지 서버 측 재생 제한 시간이 아니며, 네트워크와 서비스 스케줄링이 실제 지속 시간에 영향을 미칩니다. 기본적으로 독립 상태 파일이 자동 생성되며 로그의 `state_saved`에 경로가 표시됩니다.

## 좌회전 및 우회전 단축 매개변수

```sh
# 좌회전
sh trigger_light.sh trigger --base "$BASE" --direction left --hold 2 --apply

# 우회전
sh trigger_light.sh trigger --base "$BASE" --direction right --hold 2 --apply
```

`--direction 左转`, `--direction 右转`도 지원합니다. 단축 매개변수는 실시간 메타데이터를 기준으로 `navigation / direction / left` 또는 `right`를 매칭하며, 번호를 하드코딩하지 않고 차선 변경 용도와도 혼동하지 않습니다.

## 이상 발생 후 독립 정리

이번 로그에 기록된 실제 상태 경로를 사용합니다:

```sh
sh rollback.sh --state /tmp/本次状态文件.json
```

정리는 서비스가 반환한 `Location` 큐 URI를 근거로 이번 요청만 취소합니다. 신뢰할 수 있는 식별 정보가 없으면 상태를 보존하고 `cleanup_pending`을 보고하며, 조명 효과 이름으로 삭제 대상을 추측하지 않습니다. 자세한 설명은 [문제 해결 및 복구](troubleshooting.md)를 참고하세요.

## 검증 범위

| 항목 | 결과 |
| --- | --- |
| 전체 목록 | 58개 항목, 페이지네이션 읽기 통과 |
| 좌회전 | POST 201; 플레이어가 본 항목 선택; 현장 사용자가 실제 점등 확인 |
| 좌회전 자동 취소 | 2초 대기 후 DELETE 200 및 본 큐 항목 소멸 확인 |
| 우회전 | 실차 읽기 전용 드라이런 매칭 통과, 실제 재생 미확인 |
| 기타 용도 | 열거 완료, 개별 항목별 실제 재생은 미확인 |

HTTP 성공, 큐 내 요청 표시, 플레이어 선택, 실제 라이트 스트립 재생은 서로 다른 관측 결과입니다. 로그의 `physical_light_verified=false`는 스크립트 자체가 실제 라이트 스트립을 관측할 수 없음을 뜻할 뿐 현장 사용자의 관측을 부정하지 않습니다.
