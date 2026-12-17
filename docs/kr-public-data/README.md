# 대한민국 공공 API 참고 자료

27개 기관의 포털 등록 항목 211개를 정리했습니다. [분야별 순위](ranking.md)에서 지표를 찾고, [기관별 목록](services.md)에서 포털 상세 페이지를 열 수 있습니다. 발급받은 키는 [발급처별 관리 안내](keys.md)를 따르세요.

[앱에서 직접 조회할 수 있는 API와 설정 방법](supported.md)을 먼저 확인하세요.

**이 디렉터리의 JSON은 연동 검토용 자료입니다.** 이 디렉터리는 앱과 게이트웨이의 실행 목록에 포함되지 않습니다. 실제 키로 호출하거나 운영 승인을 확인한 결과는 포함하지 않습니다.

## 수록 범위

| 제공처 | 포털 등록 항목 | 기능별 문서 검토 |
| --- | --- | --- |
| 금융위원회 | REST 116개 | 11개 주제의 전체 355개 기능 중 [GET 352개](operations/fsc.json), 보류 3개 |
| 그 외 포털 REST 제공기관 25곳 | REST 79개 | 서비스별 대표 기능 중 [GET 76개](operations/portal.json), 보류 3개 |
| 한국은행 | ECOS 연결 주제 16개 | [ECOS GET 6개](ecos/functions.json)와 [통계표 코드 635개](ecos/tables.json) |

포털 REST 서비스 195개 중 191개에서 GET 기능 428개를 확인했습니다. 나머지 4개 서비스의 [보류 기능 6개](operations/pending.json)는 HTTP 메서드를 확정할 수 없어 호출 주소를 싣지 않았습니다. ECOS의 주제, 기능, 통계표는 각각 다른 단위입니다.

| 보류 서비스 | 기능 | 확인할 사항 |
| --- | --- | --- |
| [금융위원회 금융통계농업협동조합정보](https://www.data.go.kr/data/15061344/openapi.do) | 일반현황·재무현황·주요경영지표 | 세 기능 각각의 HTTP 메서드 |
| [국토교통부 키스콘 건설업체정보](https://www.data.go.kr/data/15061362/openapi.do) | 행정처분 조회 | 문서에 병기된 메서드 중 해당 기능에 쓰이는 방식 |
| [전기자동차 충전소 정보](https://www.data.go.kr/data/15076352/openapi.do) | 충전소 정보 조회 | 문서에 병기된 메서드 중 해당 기능에 쓰이는 방식 |
| [기상청 단기예보](https://www.data.go.kr/data/15084084/openapi.do) | 초단기실황조회 | API허브와 주소가 다른 포털 경로의 HTTP 메서드 |

## 자료 찾기

1. [분야별 상위 목록](ranking.md)에서 수치 지표와 제공기관을 확인합니다. 순위는 2026년 12월 17일 포털에 표시된 활용신청 수 기준입니다. 실제 호출량은 집계하지 않았습니다.
2. [기관별 전체 목록](services.md) 또는 [서비스 색인](services.json)에서 포털 목록키 `service_id`와 `reference_file`을 찾습니다. 파일 경로는 이 디렉터리가 기준입니다.
3. REST는 해당 파일에서 같은 `service_id`를 찾습니다. `representative`가 참인 기능의 응답 필드 중 대표 지표에 쓰이는 이름이 `metric_fields`입니다. ECOS는 아래 순서로 통계표와 항목을 선택합니다.
4. [발급처 색인](issuers.json)의 `issuer`로 신청 방법과 키 관리 경로를 확인합니다. 포털 REST 신청 주소는 서비스별 `application_url`에 있습니다.

## JSON 읽는 법

모든 JSON은 `format_version` 1입니다. `count`는 `records` 길이이고 `as_of`는 정리 기준일입니다. `reference_only`는 참, `executable`은 거짓입니다. 이 파일은 OpenAPI 명세나 MCP 도구 등록 파일로 자동 실행할 수 없습니다.

| 파일 | 주요 필드 및 범위 |
| --- | --- |
| [services.json](services.json) | `portal_type`은 REST 또는 LINK입니다. `category`는 공통 7개 분야, `subject`는 세부 주제입니다. `kind`는 수치·합성·보조·통계 주제를 구분합니다. 순위 대상 밖의 값은 `null`입니다. |
| [issuers.json](issuers.json) | `manage_url`과 `manage_path`에 발급처별 관리 경로가 있습니다. 서비스별로 신청하는 포털은 공통 `apply_url`이 `null`입니다. |
| [fsc.json](operations/fsc.json) · [portal.json](operations/portal.json) | `endpoint`로 기능을 구분합니다. `auth_one_of`에서 인증 위치와 이름 한 쌍을 선택합니다. `required_query`와 `optional_query`는 인증 항목을 제외한 매개변수 이름입니다. |
| [pending.json](operations/pending.json) | 메서드가 미확인인 기능명, 서비스 ID, 사유와 원문 링크입니다. |
| [functions.json](ecos/functions.json) | `base_url` 뒤에 인증키, `required_path_parameters`, 해당 `optional_path_parameters`를 배열 순서로 배치합니다. |
| [tables.json](ecos/tables.json) | 통계표는 `code`로 식별합니다. `cycles`의 주기 코드는 `cycle_names`에서 확인합니다. `verified_items`는 확인한 항목 예시입니다. |

`response_field_names`에는 식별 가능한 필드 이름만 담았습니다. 응답 계층·자료형·단위·조건부 필수값은 `source_url`의 최신 명세와 대조하세요. `guide_url`은 일부 기능의 근거가 된 포털 첨부 문서로, 열면 파일이 다운로드될 수 있습니다.

금융위원회 서비스 `15059651`과 `15043461`은 기능별로 `serviceKey`와 `ServiceKey`가 다릅니다. [청약홈 15098547](https://www.data.go.kr/data/15098547/openapi.do)의 Swagger 명세에 따르면 APT 분양정보 상세조회는 `Authorization` 헤더와 `serviceKey` 쿼리 중 한 가지를 사용합니다. 실제 키와 인증키가 포함된 요청 주소는 이슈·로그·저장소에 남기지 마세요.

## 한국은행 기준금리 찾기

[통계표 코드](ecos/tables.json)에서 `722Y001`을 찾습니다. `StatisticItemList`로 기준금리 항목 `0101000`을 확인하고, `StatisticSearch`에서 주기와 기간을 지정합니다. `TIME`은 기준 시점, `DATA_VALUE`는 관측값이며 단위는 연 %입니다. 코드 앞의 0을 유지하세요.

## 연동 전 확인 사항

- `rights_note`는 포털의 이용조건 표시를 요약한 값입니다. `rights_display_conflict`가 참인 [의료기관별상세정보서비스](https://www.data.go.kr/data/15001699/openapi.do)와 [국제거래종목정보](https://www.data.go.kr/data/15059582/openapi.do)는 텍스트와 아이콘이 다릅니다. 재배포 전에 제공기관에 조건을 확인하세요.
- 차량번호, 개인별 보수, 임원명, 담당자 연락처가 포함될 수 있는 기능은 입출력 범위를 먼저 검토하세요. 공개 응답에는 허용한 지표와 필수 기준 정보만 사용하세요.
- 제공기관의 이용조건, 운영 승인, 요청 한도와 응답 의미를 확인한 뒤 연동하세요. 합성자료는 실제 관측치와 구분하세요.

## 출처

- [공공데이터포털 REST 목록](https://www.data.go.kr/tcs/dss/selectDataSetList.do?dType=API&svcType=REST&sort=use&perPage=20) 및 [서비스별 원문](services.md)
- [금융위원회 금융공공데이터 개방 현황](https://www.fsc.go.kr/in060301)
- 한국은행 ECOS [개발 명세](https://ecos.bok.or.kr/api/#/DevGuide/DevSpeciflcation) · [통계 코드 검색](https://ecos.bok.or.kr/api/#/DevGuide/StatisticalCodeSearch) · [언어별 개발 가이드](https://ecos.bok.or.kr/api/#/DevGuide/LanguageDevGuide)

목록·순위 기준일 2026년 12월 17일 · 인증키 안내 및 기능 명세 검토일 2026년 12월 18일
