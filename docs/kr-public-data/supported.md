# 공공 API 시작하기

Public MCP 1.3.0에서 공공데이터포털과 한국은행 ECOS의 조회 기능을 사용할 수 있습니다. 공공 API는 휴대폰에서 제공기관으로 직접 요청합니다. 기기에 저장한 키는 AI와 게이트웨이에 전달하지 않습니다.

1. **API 등록**에서 공공데이터포털 또는 한국은행 ECOS를 선택합니다. 목록에 없으면 GitHub에서 공공 API 목록을 불러옵니다.
2. [인증키 신청·관리 안내](keys.md)에 따라 발급한 키를 기기에 저장합니다. 발급처별로 한 번 등록하면 됩니다. 공공데이터포털은 사용하려는 서비스마다 별도 활용신청과 승인이 필요합니다.
3. 서비스명으로 검색하고 **직접 조회**에서 필요한 값을 입력합니다. 한 번에 최대 20행이 표시됩니다.
4. AI로 조회하려면 해당 서버와 휴대폰을 연결하고 선택한 도구의 공유를 승인합니다. 키를 저장하는 것만으로 AI에 권한이 생기지 않습니다.

## 조회 예시

| 조회 대상 | 기능 | 입력 예시 |
| --- | --- | --- |
| 아파트 매매 | `kr_data_15126469` | `LAWD_CD`에 `11680`, `DEAL_YMD`에 `202501` |
| 주식 종가 | `kr_data_15094808` | `itmsNm`에 삼성전자, `basDt`에 `20250102` |
| 한국은행 기준금리 | `kr_ecos_statisticsearch` | `START_ROW` 1, `END_ROW` 10, `STAT_CODE` 722Y001, `CYCLE` M, `START_TIME` 202501, `END_TIME` 202503, `ITEM_CODE1` 0101000 |

기관별 업데이트 시각과 결과의 기준일을 확인하세요. 입력 예시는 실제 응답을 보장하지 않습니다. 키는 앱의 인증키 입력란에서만 입력하고, AI 대화나 이슈에 붙여 넣지 마세요.

## 지원 범위

- [서명 목록 v3](../../kr-catalog.json)은 기존 124개 도구와 공공 API 364개를 포함합니다. 앱은 서명, 버전과 내장 명세를 확인합니다.
- 포털에서 175개 서비스의 358개 조회 기능을 지원합니다. 금융위원회 기능은 283개입니다. 아래 서비스명을 누르면 해당 신청 페이지가 열립니다.
- 한국은행은 [ECOS 기능 6개](ecos/functions.json)를 지원합니다. [통계표 코드 635개](ecos/tables.json)에서 필요한 표를 선택하세요.
- [전체 조사 목록](services.md)에서 보조·합성자료 14개, [메서드 미확인 서비스 4개](operations/pending.json), 이용조건 표시가 다른 의료기관별상세정보서비스와 국제거래종목정보는 제외했습니다. 기상청 초단기실황은 메서드 미확인 대상입니다.
- 지원 수는 등록된 규격 기준입니다. 제공기관별 승인 상태, 이용 한도와 응답 변경에 따라 일부 조회가 제한될 수 있습니다.

## 공공데이터포털 서비스별 신청

| 제공기관 | 서비스 | 목록키 | 지원 기능 수 |
| --- | --- | --- | --- |
| 건강보험심사평가원 | [병원정보서비스](https://www.data.go.kr/data/15001698/openapi.do) | 15001698 | 1 |
| 건강보험심사평가원 | [의약품사용정보조회서비스](https://www.data.go.kr/data/15047819/openapi.do) | 15047819 | 1 |
| 건강보험심사평가원 | [질병정보서비스](https://www.data.go.kr/data/15119055/openapi.do) | 15119055 | 1 |
| 경기도 | [버스노선 조회](https://www.data.go.kr/data/15080662/openapi.do) | 15080662 | 1 |
| 경기도 | [버스도착정보 조회](https://www.data.go.kr/data/15080346/openapi.do) | 15080346 | 1 |
| 공정거래위원회 | [가맹정보_브랜드별 가맹점 현황 제공 서비스](https://www.data.go.kr/data/15110241/openapi.do) | 15110241 | 1 |
| 관세청 | [관세환율정보(GW)](https://www.data.go.kr/data/15101230/openapi.do) | 15101230 | 1 |
| 관세청 | [국가별 수출입실적(GW)](https://www.data.go.kr/data/15101612/openapi.do) | 15101612 | 1 |
| 관세청 | [수출입총괄(GW)](https://www.data.go.kr/data/15102108/openapi.do) | 15102108 | 1 |
| 관세청 | [품목별 국가별 수출입실적(GW)](https://www.data.go.kr/data/15100475/openapi.do) | 15100475 | 1 |
| 관세청 | [품목별 수출입실적(GW)](https://www.data.go.kr/data/15101609/openapi.do) | 15101609 | 1 |
| 국립중앙의료원 | [전국 응급의료기관 정보 조회 서비스](https://www.data.go.kr/data/15000563/openapi.do) | 15000563 | 1 |
| 국민권익위원회 | [민원빅데이터_분석정보_API_2022](https://www.data.go.kr/data/15101903/openapi.do) | 15101903 | 1 |
| 국민연금공단 | [국민연금 가입 사업장 내역](https://www.data.go.kr/data/3046071/openapi.do) | 3046071 | 1 |
| 국토교통부 | [(TAGO)_버스도착정보](https://www.data.go.kr/data/15098530/openapi.do) | 15098530 | 1 |
| 국토교통부 | [건축HUB_건축물대장정보 서비스](https://www.data.go.kr/data/15134735/openapi.do) | 15134735 | 1 |
| 국토교통부 | [건축HUB_건축인허가정보 서비스](https://www.data.go.kr/data/15136267/openapi.do) | 15136267 | 1 |
| 국토교통부 | [공동주택 기본 정보제공 서비스](https://www.data.go.kr/data/15058453/openapi.do) | 15058453 | 1 |
| 국토교통부 | [단독/다가구 매매 실거래가 자료](https://www.data.go.kr/data/15126465/openapi.do) | 15126465 | 1 |
| 국토교통부 | [단독/다가구 전월세 실거래가 자료](https://www.data.go.kr/data/15126472/openapi.do) | 15126472 | 1 |
| 국토교통부 | [상업업무용 부동산 매매 실거래가 자료](https://www.data.go.kr/data/15126463/openapi.do) | 15126463 | 1 |
| 국토교통부 | [아파트 매매 실거래가 상세 자료](https://www.data.go.kr/data/15126468/openapi.do) | 15126468 | 1 |
| 국토교통부 | [아파트 매매 실거래가 자료](https://www.data.go.kr/data/15126469/openapi.do) | 15126469 | 1 |
| 국토교통부 | [아파트 전월세 실거래가 자료](https://www.data.go.kr/data/15126474/openapi.do) | 15126474 | 1 |
| 국토교통부 | [연립다세대 매매 실거래가 자료](https://www.data.go.kr/data/15126467/openapi.do) | 15126467 | 1 |
| 국토교통부 | [연립다세대 전월세 실거래가 자료](https://www.data.go.kr/data/15126473/openapi.do) | 15126473 | 1 |
| 국토교통부 | [오피스텔 매매 실거래가 자료](https://www.data.go.kr/data/15126464/openapi.do) | 15126464 | 1 |
| 국토교통부 | [오피스텔 전월세 실거래가 자료](https://www.data.go.kr/data/15126475/openapi.do) | 15126475 | 1 |
| 국토교통부 | [토지 매매 실거래가 자료](https://www.data.go.kr/data/15126466/openapi.do) | 15126466 | 1 |
| 금융위원회 | [ESG증권상품 정보](https://www.data.go.kr/data/15151192/openapi.do) | 15151192 | 1 |
| 금융위원회 | [ESG지수정보](https://www.data.go.kr/data/15151180/openapi.do) | 15151180 | 1 |
| 금융위원회 | [ISA다모아정보](https://www.data.go.kr/data/15094788/openapi.do) | 15094788 | 2 |
| 금융위원회 | [REPO거래정보](https://www.data.go.kr/data/15059598/openapi.do) | 15059598 | 3 |
| 금융위원회 | [REPO종목정보](https://www.data.go.kr/data/15059610/openapi.do) | 15059610 | 1 |
| 금융위원회 | [개인사업자금융정보](https://www.data.go.kr/data/15108175/openapi.do) | 15108175 | 1 |
| 금융위원회 | [개인사업자재무정보](https://www.data.go.kr/data/15108171/openapi.do) | 15108171 | 3 |
| 금융위원회 | [공매자산정보](https://www.data.go.kr/data/15043362/openapi.do) | 15043362 | 1 |
| 금융위원회 | [공시정보](https://www.data.go.kr/data/15059649/openapi.do) | 15059649 | 29 |
| 금융위원회 | [국가자산정보](https://www.data.go.kr/data/15059614/openapi.do) | 15059614 | 1 |
| 금융위원회 | [국제거래외화증권예탁결제정보](https://www.data.go.kr/data/15043445/openapi.do) | 15043445 | 1 |
| 금융위원회 | [금융통계공통(신탁)정보](https://www.data.go.kr/data/15061195/openapi.do) | 15061195 | 5 |
| 금융위원회 | [금융통계공통(파생상품)정보](https://www.data.go.kr/data/15061288/openapi.do) | 15061288 | 2 |
| 금융위원회 | [금융통계국내은행정보](https://www.data.go.kr/data/15061304/openapi.do) | 15061304 | 3 |
| 금융위원회 | [금융통계금융지주회사정보](https://www.data.go.kr/data/15061333/openapi.do) | 15061333 | 2 |
| 금융위원회 | [금융통계리스사정보](https://www.data.go.kr/data/15061331/openapi.do) | 15061331 | 4 |
| 금융위원회 | [금융통계부동산신탁정보](https://www.data.go.kr/data/15061335/openapi.do) | 15061335 | 2 |
| 금융위원회 | [금융통계산림조합정보](https://www.data.go.kr/data/15061349/openapi.do) | 15061349 | 2 |
| 금융위원회 | [금융통계생명보험정보](https://www.data.go.kr/data/15061306/openapi.do) | 15061306 | 4 |
| 금융위원회 | [금융통계선물사정보](https://www.data.go.kr/data/15061357/openapi.do) | 15061357 | 3 |
| 금융위원회 | [금융통계손해보험정보](https://www.data.go.kr/data/15061307/openapi.do) | 15061307 | 3 |
| 금융위원회 | [금융통계수산업협동조합정보](https://www.data.go.kr/data/15061340/openapi.do) | 15061340 | 3 |
| 금융위원회 | [금융통계신기술금융사정보](https://www.data.go.kr/data/15061336/openapi.do) | 15061336 | 3 |
| 금융위원회 | [금융통계신용카드사정보](https://www.data.go.kr/data/15061308/openapi.do) | 15061308 | 3 |
| 금융위원회 | [금융통계신용협동조합정보](https://www.data.go.kr/data/15061337/openapi.do) | 15061337 | 2 |
| 금융위원회 | [금융통계외은지점정보](https://www.data.go.kr/data/15061329/openapi.do) | 15061329 | 2 |
| 금융위원회 | [금융통계자산운용사정보](https://www.data.go.kr/data/15061325/openapi.do) | 15061325 | 2 |
| 금융위원회 | [금융통계저축은행정보](https://www.data.go.kr/data/15061316/openapi.do) | 15061316 | 2 |
| 금융위원회 | [금융통계종합금융회사정보](https://www.data.go.kr/data/15061312/openapi.do) | 15061312 | 2 |
| 금융위원회 | [금융통계증권사정보](https://www.data.go.kr/data/15061320/openapi.do) | 15061320 | 3 |
| 금융위원회 | [금융통계투자자문사정보](https://www.data.go.kr/data/15061358/openapi.do) | 15061358 | 2 |
| 금융위원회 | [금융통계할부금융사정보](https://www.data.go.kr/data/15061356/openapi.do) | 15061356 | 2 |
| 금융위원회 | [금융투자협회기타공시정보](https://www.data.go.kr/data/15094799/openapi.do) | 15094799 | 1 |
| 금융위원회 | [금융투자협회종합통계정보](https://www.data.go.kr/data/15094809/openapi.do) | 15094809 | 5 |
| 금융위원회 | [금융투자회사공시정보](https://www.data.go.kr/data/15094795/openapi.do) | 15094795 | 2 |
| 금융위원회 | [금융회사 자금지원및회수정보](https://www.data.go.kr/data/15059608/openapi.do) | 15059608 | 1 |
| 금융위원회 | [금융회사공시정보](https://www.data.go.kr/data/15059651/openapi.do) | 15059651 | 27 |
| 금융위원회 | [금융회사기본정보](https://www.data.go.kr/data/15043232/openapi.do) | 15043232 | 1 |
| 금융위원회 | [금융회사부보정보](https://www.data.go.kr/data/15059606/openapi.do) | 15059606 | 1 |
| 금융위원회 | [금융회사재무신용정보](https://www.data.go.kr/data/15059594/openapi.do) | 15059594 | 3 |
| 금융위원회 | [금융회사지배구조정보](https://www.data.go.kr/data/15059593/openapi.do) | 15059593 | 1 |
| 금융위원회 | [기업 재무정보](https://www.data.go.kr/data/15043459/openapi.do) | 15043459 | 3 |
| 금융위원회 | [기업기본정보](https://www.data.go.kr/data/15043184/openapi.do) | 15043184 | 2 |
| 금융위원회 | [기업지배구조 공시정보](https://www.data.go.kr/data/15151165/openapi.do) | 15151165 | 2 |
| 금융위원회 | [단기금융증권거래정보](https://www.data.go.kr/data/15043446/openapi.do) | 15043446 | 3 |
| 금융위원회 | [단기금융증권발행정보](https://www.data.go.kr/data/15059591/openapi.do) | 15059591 | 9 |
| 금융위원회 | [모기지론기초자산정보](https://www.data.go.kr/data/15059604/openapi.do) | 15059604 | 5 |
| 금융위원회 | [모기지론발행상세정보](https://www.data.go.kr/data/15059599/openapi.do) | 15059599 | 2 |
| 금융위원회 | [모기지론발행통계정보](https://www.data.go.kr/data/15059587/openapi.do) | 15059587 | 2 |
| 금융위원회 | [모기지론상환내역통계정보](https://www.data.go.kr/data/15059586/openapi.do) | 15059586 | 2 |
| 금융위원회 | [모기지론시장거래현황정보](https://www.data.go.kr/data/15059603/openapi.do) | 15059603 | 1 |
| 금융위원회 | [모기지론원본및이자지급정보](https://www.data.go.kr/data/15059589/openapi.do) | 15059589 | 1 |
| 금융위원회 | [모기지론종목기본정보](https://www.data.go.kr/data/15059600/openapi.do) | 15059600 | 2 |
| 금융위원회 | [모기지론증권원본및이자상환추이정보](https://www.data.go.kr/data/15059588/openapi.do) | 15059588 | 2 |
| 금융위원회 | [모기지론증권잔액현황정보](https://www.data.go.kr/data/15059605/openapi.do) | 15059605 | 4 |
| 금융위원회 | [모기지론콜옵션행사내역정보](https://www.data.go.kr/data/15059590/openapi.do) | 15059590 | 1 |
| 금융위원회 | [변액보험기본정보](https://www.data.go.kr/data/15094793/openapi.do) | 15094793 | 1 |
| 금융위원회 | [사회적채권정보](https://www.data.go.kr/data/15124847/openapi.do) | 15124847 | 1 |
| 금융위원회 | [생명보험 사고원인정보](https://www.data.go.kr/data/15151237/openapi.do) | 15151237 | 3 |
| 금융위원회 | [생명보험가입정보](https://www.data.go.kr/data/15124892/openapi.do) | 15124892 | 2 |
| 금융위원회 | [서민금융상품기본정보](https://www.data.go.kr/data/15094787/openapi.do) | 15094787 | 1 |
| 금융위원회 | [서민금융지원실적정보](https://www.data.go.kr/data/15094801/openapi.do) | 15094801 | 2 |
| 금융위원회 | [소매채권수익률정보](https://www.data.go.kr/data/15094783/openapi.do) | 15094783 | 1 |
| 금융위원회 | [신주인수권증권발행정보](https://www.data.go.kr/data/15043461/openapi.do) | 15043461 | 4 |
| 금융위원회 | [실손보험정보](https://www.data.go.kr/data/15094797/openapi.do) | 15094797 | 1 |
| 금융위원회 | [일반상품시세정보](https://www.data.go.kr/data/15094805/openapi.do) | 15094805 | 3 |
| 금융위원회 | [일반손해보험가입정보](https://www.data.go.kr/data/15124894/openapi.do) | 15124894 | 1 |
| 금융위원회 | [자금조달 공시정보](https://www.data.go.kr/data/15139255/openapi.do) | 15139255 | 6 |
| 금융위원회 | [자동차보험 피해자 통계정보](https://www.data.go.kr/data/15151234/openapi.do) | 15151234 | 1 |
| 금융위원회 | [자동차보험가입정보](https://www.data.go.kr/data/15124891/openapi.do) | 15124891 | 2 |
| 금융위원회 | [자산운용사 영업활동통계정보](https://www.data.go.kr/data/15139266/openapi.do) | 15139266 | 6 |
| 금융위원회 | [정보공개재산정보](https://www.data.go.kr/data/15059581/openapi.do) | 15059581 | 1 |
| 금융위원회 | [주식권리일정정보](https://www.data.go.kr/data/15059609/openapi.do) | 15059609 | 1 |
| 금융위원회 | [주식대차거래정보](https://www.data.go.kr/data/15124865/openapi.do) | 15124865 | 3 |
| 금융위원회 | [주식대차정보](https://www.data.go.kr/data/15059612/openapi.do) | 15059612 | 6 |
| 금융위원회 | [주식발행 공시정보](https://www.data.go.kr/data/15150946/openapi.do) | 15150946 | 1 |
| 금융위원회 | [주식발행정보](https://www.data.go.kr/data/15043423/openapi.do) | 15043423 | 4 |
| 금융위원회 | [주식배당정보](https://www.data.go.kr/data/15043284/openapi.do) | 15043284 | 1 |
| 금융위원회 | [주식분포및사고주권정보](https://www.data.go.kr/data/15043364/openapi.do) | 15043364 | 1 |
| 금융위원회 | [주식시세정보](https://www.data.go.kr/data/15094808/openapi.do) | 15094808 | 4 |
| 금융위원회 | [주택연금 가입정보](https://www.data.go.kr/data/15151172/openapi.do) | 15151172 | 1 |
| 금융위원회 | [증권상품시세정보](https://www.data.go.kr/data/15094806/openapi.do) | 15094806 | 3 |
| 금융위원회 | [지배구조정보](https://www.data.go.kr/data/15059597/openapi.do) | 15059597 | 1 |
| 금융위원회 | [지수시세정보](https://www.data.go.kr/data/15094807/openapi.do) | 15094807 | 2 |
| 금융위원회 | [차입투자정보](https://www.data.go.kr/data/15059585/openapi.do) | 15059585 | 2 |
| 금융위원회 | [채권권리일정정보](https://www.data.go.kr/data/15059611/openapi.do) | 15059611 | 1 |
| 금융위원회 | [채권권리행사정보](https://www.data.go.kr/data/15059595/openapi.do) | 15059595 | 4 |
| 금융위원회 | [채권기본정보](https://www.data.go.kr/data/15059592/openapi.do) | 15059592 | 1 |
| 금융위원회 | [채권대차거래정보](https://www.data.go.kr/data/15124889/openapi.do) | 15124889 | 3 |
| 금융위원회 | [채권대차정보](https://www.data.go.kr/data/15043462/openapi.do) | 15043462 | 3 |
| 금융위원회 | [채권발행정보](https://www.data.go.kr/data/15043421/openapi.do) | 15043421 | 3 |
| 금융위원회 | [채권시세정보](https://www.data.go.kr/data/15094784/openapi.do) | 15094784 | 1 |
| 금융위원회 | [크라우드펀딩정보](https://www.data.go.kr/data/15059613/openapi.do) | 15059613 | 1 |
| 금융위원회 | [크라우드펀딩중개업자정보](https://www.data.go.kr/data/15043360/openapi.do) | 15043360 | 1 |
| 금융위원회 | [퇴직연금기본정보](https://www.data.go.kr/data/15094798/openapi.do) | 15094798 | 1 |
| 금융위원회 | [투자자문사 영업 및 경영지표통계정보](https://www.data.go.kr/data/15139267/openapi.do) | 15139267 | 8 |
| 금융위원회 | [파산금융회사손익계산서정보](https://www.data.go.kr/data/15059602/openapi.do) | 15059602 | 1 |
| 금융위원회 | [파산금융회사재무상태표정보](https://www.data.go.kr/data/15059601/openapi.do) | 15059601 | 1 |
| 금융위원회 | [파생상품시세정보](https://www.data.go.kr/data/15094802/openapi.do) | 15094802 | 2 |
| 금융위원회 | [펀드상품 판매현황정보](https://www.data.go.kr/data/15151230/openapi.do) | 15151230 | 3 |
| 기상청 | [낙뢰관측자료 조회서비스](https://www.data.go.kr/data/15058079/openapi.do) | 15058079 | 1 |
| 기상청 | [레이더자료(경량화) 조회서비스](https://www.data.go.kr/data/15059060/openapi.do) | 15059060 | 1 |
| 기상청 | [생활기상지수 조회서비스(4.0)](https://www.data.go.kr/data/15085288/openapi.do) | 15085288 | 1 |
| 기상청 | [세계기상전문(GTS)_조회서비스](https://www.data.go.kr/data/15095158/openapi.do) | 15095158 | 1 |
| 기상청 | [작물별 농업주산지 상세날씨 조회서비스](https://www.data.go.kr/data/15059518/openapi.do) | 15059518 | 1 |
| 기상청 | [전국 해수욕장 날씨 조회서비스](https://www.data.go.kr/data/15102239/openapi.do) | 15102239 | 1 |
| 기상청 | [지상(종관, ASOS) 일자료 조회서비스](https://www.data.go.kr/data/15059093/openapi.do) | 15059093 | 1 |
| 기상청 | [태풍정보 조회서비스](https://www.data.go.kr/data/15043565/openapi.do) | 15043565 | 1 |
| 기상청 | [항공기상전문(IWXXMVer.2.0) 조회서비스](https://www.data.go.kr/data/15059455/openapi.do) | 15059455 | 1 |
| 산림청 | [산불발생통계(대국민포털)](https://www.data.go.kr/data/3070842/openapi.do) | 3070842 | 1 |
| 서민금융진흥원 | [대출상품한눈에 정보 서비스](https://www.data.go.kr/data/15106208/openapi.do) | 15106208 | 1 |
| 식품의약품안전처 | [식품영양성분DB정보](https://www.data.go.kr/data/15127578/openapi.do) | 15127578 | 1 |
| 식품의약품안전처 | [의약품 낱알식별 정보](https://www.data.go.kr/data/15057639/openapi.do) | 15057639 | 1 |
| 예금보험공사 | [저축은행 주요 재무현황](https://www.data.go.kr/data/15026726/openapi.do) | 15026726 | 1 |
| 재정경제부 | [공공기관 채용정보 조회서비스](https://www.data.go.kr/data/15125273/openapi.do) | 15125273 | 1 |
| 조달청 | [나라장터 가격정보현황서비스](https://www.data.go.kr/data/15129415/openapi.do) | 15129415 | 1 |
| 조달청 | [나라장터 계약정보서비스](https://www.data.go.kr/data/15129427/openapi.do) | 15129427 | 1 |
| 조달청 | [나라장터 공공데이터개방표준서비스](https://www.data.go.kr/data/15058815/openapi.do) | 15058815 | 1 |
| 조달청 | [나라장터 낙찰정보서비스](https://www.data.go.kr/data/15129397/openapi.do) | 15129397 | 1 |
| 조달청 | [나라장터 사용자정보 서비스](https://www.data.go.kr/data/15129466/openapi.do) | 15129466 | 1 |
| 조달청 | [나라장터쇼핑몰 품목정보 서비스](https://www.data.go.kr/data/15129471/openapi.do) | 15129471 | 1 |
| 한국관광공사 | [고캠핑 정보 조회서비스](https://www.data.go.kr/data/15101933/openapi.do) | 15101933 | 1 |
| 한국관광공사 | [관광지 집중률 방문자 추이 예측 정보](https://www.data.go.kr/data/15128555/openapi.do) | 15128555 | 1 |
| 한국관광공사 | [국문 관광정보 서비스](https://www.data.go.kr/data/15101578/openapi.do) | 15101578 | 1 |
| 한국관광공사 | [빅데이터_지역별 방문자수](https://www.data.go.kr/data/15101972/openapi.do) | 15101972 | 1 |
| 한국관광공사 | [지역별 관광 수요 강도](https://www.data.go.kr/data/15151868/openapi.do) | 15151868 | 1 |
| 한국관광공사 | [지역별 관광 자원 수요](https://www.data.go.kr/data/15152138/openapi.do) | 15152138 | 1 |
| 한국교통안전공단 | [자동차종합정보 신규등록정보 서비스](https://www.data.go.kr/data/15059401/openapi.do) | 15059401 | 1 |
| 한국농수산식품유통공사 | [일별 도,소매 가격정보 조회](https://www.data.go.kr/data/15156057/openapi.do) | 15156057 | 1 |
| 한국농수산식품유통공사 | [전국 공영도매시장 실시간 경매정보](https://www.data.go.kr/data/15141808/openapi.do) | 15141808 | 1 |
| 한국부동산원 | [청약홈 분양정보 조회 서비스](https://www.data.go.kr/data/15098547/openapi.do) | 15098547 | 1 |
| 한국산업단지공단 | [공장등록생산정보조회서비스](https://www.data.go.kr/data/15087611/openapi.do) | 15087611 | 1 |
| 한국산업은행 | [예금상품 정보](https://www.data.go.kr/data/15060634/openapi.do) | 15060634 | 1 |
| 한국전력거래소 | [계통한계가격 및 수요예측(하루전 발전계획용)](https://www.data.go.kr/data/15131225/openapi.do) | 15131225 | 1 |
| 한국주택금융공사 | [u-보금자리론대출정보](https://www.data.go.kr/data/15082039/openapi.do) | 15082039 | 1 |
| 한국주택금융공사 | [디딤돌대출금리정보](https://www.data.go.kr/data/15082028/openapi.do) | 15082028 | 1 |
| 한국주택금융공사 | [전세자금대출 고객 특성별 금리 정보](https://www.data.go.kr/data/15082044/openapi.do) | 15082044 | 1 |
| 한국주택금융공사 | [전세자금대출 금리 정보](https://www.data.go.kr/data/15082033/openapi.do) | 15082033 | 1 |
| 한국환경공단 | [에어코리아_대기오염정보](https://www.data.go.kr/data/15073861/openapi.do) | 15073861 | 1 |
| 한국환경공단 | [에어코리아_대기오염통계 현황](https://www.data.go.kr/data/15073855/openapi.do) | 15073855 | 1 |
| 한국환경공단 | [에어코리아_미세먼지 경보 발령 현황](https://www.data.go.kr/data/15073885/openapi.do) | 15073885 | 1 |
| 한국환경공단 | [에어코리아_측정소정보](https://www.data.go.kr/data/15073877/openapi.do) | 15073877 | 1 |
| 행정안전부 | [법정동별(행정동 통반단위) 주민등록 인구 및 세대현황](https://www.data.go.kr/data/15108071/openapi.do) | 15108071 | 1 |
| 행정안전부 | [지역별 인구이동 현황](https://www.data.go.kr/data/15108093/openapi.do) | 15108093 | 1 |
| 행정안전부 | [행정동별(통반단위) 성/연령별 주민등록 인구수](https://www.data.go.kr/data/15108072/openapi.do) | 15108072 | 1 |
| 행정안전부 | [행정동별(통반단위) 주민등록 인구 및 세대현황](https://www.data.go.kr/data/15108065/openapi.do) | 15108065 | 1 |
