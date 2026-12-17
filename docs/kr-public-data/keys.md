# API 인증키 신청과 관리

[안내](README.md) · [분야별 순위](ranking.md) · [기관별 목록](services.md) · [인증키 안내](keys.md)

기본 목록에는 발급처 두 곳이 있습니다. 포털 REST 195개는 공공데이터포털에서 서비스별로 신청합니다. 한국은행 16개 주제는 ECOS 인증키를 사용합니다. 기상청 API허브와 금융감독원 OpenDART는 추가 후보입니다.

관리 링크는 로그인이 필요합니다. 로그인 후 첫 화면으로 이동하면 아래의 메뉴 경로를 따르세요. 키는 본인 기기에서만 관리하고 채팅·이슈·로그에 붙여 넣지 마세요.

| 발급처 | 적용 범위 | 가입·신청 | 발급 키 관리 |
| --- | --- | --- | --- |
| 공공데이터포털 | 포털 REST 195개 | [회원가입](https://auth.data.go.kr/sso/common-signup) | [인증키 관리](https://www.data.go.kr/iim/api/selectApiKeyList.do) |
| 한국은행 ECOS | 통계 주제 16개 | [Open API 홈](https://ecos.bok.or.kr/api/#/) | [MyPage](https://ecos.bok.or.kr/api/#/MyPage) |
| 기상청 API허브 | 별도 AWS 매분 관측 | [회원가입](https://apihub.kma.go.kr/join.do) | [로그인 후 마이페이지](https://apihub.kma.go.kr/) |
| 금융감독원 OpenDART | 별도 기업 공시·재무제표 | [인증키 신청](https://opendart.fss.or.kr/uss/umt/EgovMberInsertView.do) | [오픈API 이용현황](https://opendart.fss.or.kr/mng/apiUsageStatusView.do) |

## 공공데이터포털

1. [가입 및 로그인](https://auth.data.go.kr/sso/common-signup) 후 [기관별 목록](services.md)에서 서비스명을 선택합니다. 금융위원회 116개와 기상청 10개도 이 절차를 따릅니다.
2. 상세 페이지에서 **활용신청**을 누르고 개발계정과 활용 목적 등 필수 항목을 입력합니다. 같은 기관의 다른 서비스도 각각 신청합니다.
3. 승인 후 [인증키 관리](https://www.data.go.kr/iim/api/selectApiKeyList.do)에서 키를 확인합니다. 개인회원은 승인받은 서비스에 기존 공통 키를 사용합니다. 재발급하면 이전 키가 폐기됩니다.

2026년 12월 18일 정리 기준으로 개발계정은 195개 모두 자동승인입니다. 운영계정은 164개가 자동승인, 31개가 심의승인입니다. [활용 가이드](https://www.data.go.kr/ugs/selectPublicDataUseGuideMetView.do) · [인증키 안내](https://www.data.go.kr/bbs/faq/selectFaqView.do?bbsId=FAQ_0000000000000171)

## 한국은행 ECOS

1. [ECOS Open API 홈](https://ecos.bok.or.kr/api/#/)에서 **인증키 신청**을 선택합니다. 본인인증과 약관 확인 후 이메일, 비밀번호와 이용 목적을 입력합니다.
2. 실제 사용 목적에 맞게 영리 또는 비영리를 선택합니다. 비영리는 자동 발급, 영리는 담당자 확인 후 발급합니다. 발급 후 구분을 변경할 수 없습니다.
3. 로그인 후 [MyPage](https://ecos.bok.or.kr/api/#/MyPage) → 인증키 현황에서 키를 확인합니다. 유효기간은 발급일부터 2년이며 만료 전에 연장할 수 있습니다.

[이용 방법](https://ecos.bok.or.kr/api/#/ServiceUse/ServiceUseHow) · [인증키 안내](https://ecos.bok.or.kr/api/#/ParticipatoryCommunication/QNA/0000031011) · [자주 묻는 질문](https://ecos.bok.or.kr/api/#/ParticipatoryCommunication/FAQ)

## 기상청 API허브

1. [회원가입](https://apihub.kma.go.kr/join.do)에서 이메일 인증 후 회원 유형, 소속과 활용 목적을 입력합니다. 일반회원은 가입 시 키가 발급됩니다. 기관회원은 공문과 승인이 필요합니다.
2. [API허브](https://apihub.kma.go.kr/) 로그인 후 마이페이지에서 키를 확인합니다.
3. [방재기상관측](https://apihub.kma.go.kr/apiList.do?seqApi=2&seqApiSub=239)에서 AWS 매분자료를 신청합니다. [API허브 이용 안내](https://apihub.kma.go.kr/apiInfo.do)를 확인하세요. 포털의 초단기실황조회에는 공공데이터포털 키를 사용합니다.

## 금융감독원 OpenDART

1. [인증키 신청](https://opendart.fss.or.kr/uss/umt/EgovMberInsertView.do)에서 약관을 확인하고 개인 또는 기업을 선택해 이메일, 사용 환경과 용도를 입력합니다. 기업은 담당자 승인이 필요합니다.
2. 로그인 후 [인증키 관리](https://opendart.fss.or.kr/mng/userApiKeyListView.do)에서 신청 내역과 승인 상태를 확인합니다.
3. [오픈API 이용현황](https://opendart.fss.or.kr/mng/apiUsageStatusView.do)에서 발급된 키를 확인합니다. [자주 묻는 질문](https://opendart.fss.or.kr/cop/bbs/selectArticleList.do?bbsId=B0000000000000000002)에서 발급 조건을 확인할 수 있습니다.

## 추가 후보

아래 7개는 211개 목록과 순위 집계에서 제외했습니다. 서비스명을 누르면 원문이 열립니다.

| 제공기관 | 서비스 | 대표 지표 | 발급처 |
| --- | --- | --- | --- |
| 조달청 | [나라장터 입찰공고정보서비스](https://www.data.go.kr/data/15129394/openapi.do) | 입찰 추정가격 | 공공데이터포털 |
| 한국예탁결제원 | [채권정보서비스](https://www.data.go.kr/data/15157416/openapi.do) | 채권 조기상환 적용이자율 | 공공데이터포털 |
| 관세청 | [시군구별 품목별 수출입실적](https://www.data.go.kr/data/15134343/openapi.do) | 시군구별 수출입액 | 공공데이터포털 |
| 관세청 | [수출 주요품목별 10일 단위 잠정치 통계](https://www.data.go.kr/data/15157908/openapi.do) | 10일 단위 품목별 수출액 | 공공데이터포털 |
| 기상청 | [AWS 매분 관측](https://apihub.kma.go.kr/apiList.do?seqApi=2&seqApiSub=239) | 기온·풍속·습도·강수량 | 기상청 API허브 |
| 금융감독원 | [OpenDART 단일회사 주요계정](https://opendart.fss.or.kr/guide/detail.do?apiGrpCd=DS003&apiId=2019016) | 당기·전기 금액 | 금융감독원 OpenDART |
| 금융감독원 | [OpenDART 전체 재무제표](https://opendart.fss.or.kr/guide/detail.do?apiGrpCd=DS003&apiId=2019020) | 재무제표 계정별 금액 | 금융감독원 OpenDART |
