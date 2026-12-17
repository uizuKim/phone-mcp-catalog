# Public MCP 도구 카탈로그

Public MCP의 Android·iOS 앱과 게이트웨이가 사용하는 서명된 도구 목록입니다. 이 저장소에는 실행 코드나 인증정보가 없습니다.

## 검증

앱은 내장된 공개키로 public-catalog.json의 payload를 검증합니다. 서명 방식은 ECDSA P-256과 SHA-256이며 signature는 DER 형식입니다. 두 값은 Base64로 인코딩되어 있습니다. 앱과 서버가 지원하고 사용자가 명시적으로 등록한 도구만 실행합니다.

## 이용 안내

- 인증정보는 본인 휴대폰에서만 관리하세요. 이슈나 채팅에 적지 마세요.
- 서비스별 API 이용약관과 데이터 제공 정책을 확인하세요.
- 공개 지진 현황은 [미국 지질조사국](https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php) 자료를 사용합니다.
- 이 프로젝트는 제휴사 공식 앱이 아닙니다.

## 대한민국 공공 API 참고 자료

[공공 API 목록과 조회 규격](docs/kr-public-data/README.md)에서 제공기관별 서비스와 [인증키 신청·관리 방법](docs/kr-public-data/keys.md)을 확인할 수 있습니다. 이 자료는 연동 검토용입니다. 앱에서 사용할 수 있는 도구는 기존 서명 카탈로그를 따릅니다.

## 공공 API 사용

Public MCP 1.3.0의 [서명된 공공 API 목록](kr-catalog.json)은 공공데이터포털 175개 서비스의 조회 기능 358개와 한국은행 ECOS 6개를 지원합니다. 앱에서 [발급처별 키를 등록](docs/kr-public-data/keys.md)하고 [직접 조회 방법과 지원 범위](docs/kr-public-data/supported.md)를 확인하세요. 기존 버전의 `public-catalog.json`은 유지합니다.

## 국립중앙의료원 약국 조회

[서명 목록 v4](kr-catalog-v4.json)에 주변 약국, 지역·요일별 약국, 약국별 운영시간 조회를 추가했습니다. Public MCP 1.4.1에서 “내 주변 약국”의 기본 기준점은 휴대폰의 현재 위치입니다. AI 요청에서 위치를 사용하려면 앱에서 별도로 허용하세요. [설정 방법과 GPT 질문 예시](docs/kr-public-data/pharmacy.md)를 확인하세요. 실제 영업 여부는 방문 전에 전화로 확인하세요.
