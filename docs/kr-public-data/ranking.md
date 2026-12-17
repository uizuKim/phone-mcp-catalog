# 분야별 수치 REST 상위 15개

[안내](README.md) · [분야별 순위](ranking.md) · [기관별 목록](services.md) · [인증키 안내](keys.md)

2026년 12월 17일 기준 수치 REST 181개를 7개 분야로 나눴습니다. 공공데이터포털의 서비스별 활용신청 수가 많은 순서이며, 동률은 목록키 오름차순입니다. 각 분야 15개씩, 기상청 분야는 확인한 8개를 모두 표시해 총 98개입니다. 신청 수로는 실제 호출 건수나 실시간 제공 여부를 알 수 없습니다.

금융위원회 합성자료 3개, 보조 서비스 11개와 한국은행 ECOS 연결 주제 16개는 순위에서 제외했습니다. 전체 후보와 순위는 [서비스 색인](services.json)에 있습니다. [직접 연동 후보](keys.md#추가-후보)인 기상청 AWS 매분 관측과 금융감독원 OpenDART도 별도입니다.

| 분야 | 수치 REST | 표시 수 | 신청 수 1위 |
| --- | --- | --- | --- |
| [경제](#경제) | 32 | 15 | [주식시세정보](https://www.data.go.kr/data/15094808/openapi.do) |
| [생활](#생활) | 19 | 15 | [에어코리아_대기오염정보](https://www.data.go.kr/data/15073861/openapi.do) |
| [통계](#통계) | 46 | 15 | [지상(종관, ASOS) 일자료 조회서비스](https://www.data.go.kr/data/15059093/openapi.do) |
| [부동산](#부동산) | 20 | 15 | [공동주택 기본 정보제공 서비스](https://www.data.go.kr/data/15058453/openapi.do) |
| [금리](#금리) | 21 | 15 | [채권시세정보](https://www.data.go.kr/data/15094784/openapi.do) |
| [기업활동](#기업활동) | 35 | 15 | [국민연금 가입 사업장 내역](https://www.data.go.kr/data/3046071/openapi.do) |
| [기상청](#기상청) | 8 | 8 | [단기예보 조회서비스](https://www.data.go.kr/data/15084084/openapi.do) |

## 경제

| 분야 순위 | 제공기관 | 서비스 | 대표 지표 | 신청 수 | 문서 범위 |
| --- | --- | --- | --- | --- | --- |
| 1 | [금융위원회](services.md#금융위원회) | [주식시세정보](https://www.data.go.kr/data/15094808/openapi.do) | 주식 종가·거래량 | 26,383 | GET 4 |
| 2 | [금융위원회](services.md#금융위원회) | [지수시세정보](https://www.data.go.kr/data/15094807/openapi.do) | 주가지수 종가·거래대금 | 8,026 | GET 3 |
| 3 | [관세청](services.md#관세청) | [품목별 국가별 수출입실적(GW)](https://www.data.go.kr/data/15100475/openapi.do) | 품목·국가별 수출입액 | 7,336 | GET 1 |
| 4 | [금융위원회](services.md#금융위원회) | [증권상품시세정보](https://www.data.go.kr/data/15094806/openapi.do) | ETF 종가·순자산가치 | 5,066 | GET 3 |
| 5 | [관세청](services.md#관세청) | [품목별 수출입실적(GW)](https://www.data.go.kr/data/15101609/openapi.do) | 품목별 수출입액 | 4,901 | GET 1 |
| 6 | [금융위원회](services.md#금융위원회) | [일반상품시세정보](https://www.data.go.kr/data/15094805/openapi.do) | 석유 가중평균가격·거래량 | 3,390 | GET 3 |
| 7 | [조달청](services.md#조달청) | [나라장터쇼핑몰 품목정보 서비스](https://www.data.go.kr/data/15129471/openapi.do) | 조달상품 계약가격·할인액 | 3,340 | GET 1 |
| 8 | [한국농수산식품유통공사](services.md#한국농수산식품유통공사) | [일별 도,소매 가격정보 조회](https://www.data.go.kr/data/15156057/openapi.do) | 농수산물 일별 도소매가격 | 2,974 | GET 1 |
| 9 | [조달청](services.md#조달청) | [나라장터 가격정보현황서비스](https://www.data.go.kr/data/15129415/openapi.do) | 조달 시설자재 가격 | 2,238 | GET 1 |
| 10 | [관세청](services.md#관세청) | [국가별 수출입실적(GW)](https://www.data.go.kr/data/15101612/openapi.do) | 국가별 수출입액 | 2,175 | GET 1 |
| 11 | [금융위원회](services.md#금융위원회) | [금융투자협회종합통계정보](https://www.data.go.kr/data/15094809/openapi.do) | 신용거래융자 잔고 | 2,138 | GET 8 |
| 12 | [한국농수산식품유통공사](services.md#한국농수산식품유통공사) | [전국 공영도매시장 실시간 경매정보](https://www.data.go.kr/data/15141808/openapi.do) | 도매시장 단량당 낙찰가 | 1,693 | GET 1 |
| 13 | [관세청](services.md#관세청) | [관세환율정보(GW)](https://www.data.go.kr/data/15101230/openapi.do) | 수출입 관세환율 | 1,394 | GET 1 |
| 14 | [한국전력거래소](services.md#한국전력거래소) | [계통한계가격 및 수요예측(하루전 발전계획용)](https://www.data.go.kr/data/15131225/openapi.do) | 전력시장 가격·총예측수요 | 1,358 | GET 1 |
| 15 | [관세청](services.md#관세청) | [수출입총괄(GW)](https://www.data.go.kr/data/15102108/openapi.do) | 수출입 총액 | 1,293 | GET 1 |

## 생활

| 분야 순위 | 제공기관 | 서비스 | 대표 지표 | 신청 수 | 문서 범위 |
| --- | --- | --- | --- | --- | --- |
| 1 | [한국환경공단](services.md#한국환경공단) | [에어코리아_대기오염정보](https://www.data.go.kr/data/15073861/openapi.do) | PM10·PM2.5 농도 | 63,241 | GET 1 |
| 2 | [한국관광공사](services.md#한국관광공사) | [국문 관광정보 서비스](https://www.data.go.kr/data/15101578/openapi.do) | 숙박시설 객실 수 | 36,855 | GET 1 |
| 3 | [건강보험심사평가원](services.md#건강보험심사평가원) | [병원정보서비스](https://www.data.go.kr/data/15001698/openapi.do) | 병원별 의사 수 | 11,986 | GET 1 |
| 4 | [식품의약품안전처](services.md#식품의약품안전처) | [식품영양성분DB정보](https://www.data.go.kr/data/15127578/openapi.do) | 에너지(kcal)·단백질(g) | 9,169 | GET 1 |
| 5 | [한국환경공단](services.md#한국환경공단) | [에어코리아_측정소정보](https://www.data.go.kr/data/15073877/openapi.do) | 인근 대기측정소 거리(km) | 8,882 | GET 1 |
| 6 | [건강보험심사평가원](services.md#건강보험심사평가원) | [의료기관별상세정보서비스](https://www.data.go.kr/data/15001699/openapi.do) | 허가 병상·소아중환자 병상 | 8,432 | GET 1 |
| 7 | [한국환경공단](services.md#한국환경공단) | [전기자동차 충전소 정보](https://www.data.go.kr/data/15076352/openapi.do) | 전기차 충전기 용량 | 8,426 | 메서드 미확인 |
| 8 | [한국환경공단](services.md#한국환경공단) | [에어코리아_미세먼지 경보 발령 현황](https://www.data.go.kr/data/15073885/openapi.do) | 미세먼지 경보 발령·해제 농도 | 8,351 | GET 1 |
| 9 | [경기도](services.md#경기도) | [버스도착정보 조회](https://www.data.go.kr/data/15080346/openapi.do) | 경기 버스 도착 예상(분)·빈자리 | 7,318 | GET 1 |
| 10 | [국립중앙의료원](services.md#국립중앙의료원) | [전국 응급의료기관 정보 조회 서비스](https://www.data.go.kr/data/15000563/openapi.do) | 응급실·수술실 가용 수 | 6,857 | GET 1 |
| 11 | [기상청](services.md#기상청) | [생활기상지수 조회서비스(4.0)](https://www.data.go.kr/data/15085288/openapi.do) | 자외선지수 예측값 | 6,329 | GET 1 |
| 12 | [국토교통부](services.md#국토교통부) | [(TAGO)_버스도착정보](https://www.data.go.kr/data/15098530/openapi.do) | 버스 도착 예상시간·남은 정류장 | 6,092 | GET 1 |
| 13 | [경기도](services.md#경기도) | [버스노선 조회](https://www.data.go.kr/data/15080662/openapi.do) | 경기 버스 최소 배차간격 | 6,002 | GET 1 |
| 14 | [식품의약품안전처](services.md#식품의약품안전처) | [의약품 낱알식별 정보](https://www.data.go.kr/data/15057639/openapi.do) | 의약품 장축·단축 크기 | 5,336 | GET 1 |
| 15 | [한국관광공사](services.md#한국관광공사) | [고캠핑 정보 조회서비스](https://www.data.go.kr/data/15101933/openapi.do) | 야영장 화장실·샤워실 수 | 4,528 | GET 1 |

## 통계

| 분야 순위 | 제공기관 | 서비스 | 대표 지표 | 신청 수 | 문서 범위 |
| --- | --- | --- | --- | --- | --- |
| 1 | [기상청](services.md#기상청) | [지상(종관, ASOS) 일자료 조회서비스](https://www.data.go.kr/data/15059093/openapi.do) | 일평균기온·일강수량 | 16,164 | GET 1 |
| 2 | [한국환경공단](services.md#한국환경공단) | [에어코리아_대기오염통계 현황](https://www.data.go.kr/data/15073855/openapi.do) | 측정소별 일평균 미세먼지 | 10,833 | GET 1 |
| 3 | [한국관광공사](services.md#한국관광공사) | [빅데이터_지역별 방문자수](https://www.data.go.kr/data/15101972/openapi.do) | 지역별 방문자 수 | 4,984 | GET 1 |
| 4 | [건강보험심사평가원](services.md#건강보험심사평가원) | [의약품사용정보조회서비스](https://www.data.go.kr/data/15047819/openapi.do) | 지역별 의약품 사용량·금액 | 2,765 | GET 1 |
| 5 | [산림청](services.md#산림청) | [산불발생통계(대국민포털)](https://www.data.go.kr/data/3070842/openapi.do) | 산불 피해면적 | 2,670 | GET 1 |
| 6 | [건강보험심사평가원](services.md#건강보험심사평가원) | [질병정보서비스](https://www.data.go.kr/data/15119055/openapi.do) | 질병별 환자 수·청구 건수 | 2,394 | GET 1 |
| 7 | [한국관광공사](services.md#한국관광공사) | [관광지 집중률 방문자 추이 예측 정보](https://www.data.go.kr/data/15128555/openapi.do) | 관광지 방문 집중률 | 2,332 | GET 1 |
| 8 | [한국교통안전공단](services.md#한국교통안전공단) | [자동차종합정보 신규등록정보 서비스](https://www.data.go.kr/data/15059401/openapi.do) | 자동차 신규등록 대수 | 2,023 | GET 1 |
| 9 | [행정안전부](services.md#행정안전부) | [행정동별(통반단위) 주민등록 인구 및 세대현황](https://www.data.go.kr/data/15108065/openapi.do) | 행정동 인구·세대당 인구 | 2,012 | GET 1 |
| 10 | [행정안전부](services.md#행정안전부) | [지역별 인구이동 현황](https://www.data.go.kr/data/15108093/openapi.do) | 지역 간 이동 인구 | 1,874 | GET 1 |
| 11 | [행정안전부](services.md#행정안전부) | [행정동별(통반단위) 성/연령별 주민등록 인구수](https://www.data.go.kr/data/15108072/openapi.do) | 행정동 성·연령별 인구 | 1,543 | GET 1 |
| 12 | [행정안전부](services.md#행정안전부) | [법정동별(행정동 통반단위) 주민등록 인구 및 세대현황](https://www.data.go.kr/data/15108071/openapi.do) | 법정동 인구·세대당 인구 | 1,374 | GET 1 |
| 13 | [국민권익위원회](services.md#국민권익위원회) | [민원빅데이터_분석정보_API_2022](https://www.data.go.kr/data/15101903/openapi.do) | 급등 키워드별 민원 건수 | 1,331 | GET 1 |
| 14 | [한국관광공사](services.md#한국관광공사) | [지역별 관광 수요 강도](https://www.data.go.kr/data/15151868/openapi.do) | 지역별 관광 체류 강도 지표 | 1,289 | GET 1 |
| 15 | [한국관광공사](services.md#한국관광공사) | [지역별 관광 자원 수요](https://www.data.go.kr/data/15152138/openapi.do) | 지역별 관광 서비스 수요 지표 | 1,232 | GET 1 |

## 부동산

| 분야 순위 | 제공기관 | 서비스 | 대표 지표 | 신청 수 | 문서 범위 |
| --- | --- | --- | --- | --- | --- |
| 1 | [국토교통부](services.md#국토교통부) | [공동주택 기본 정보제공 서비스](https://www.data.go.kr/data/15058453/openapi.do) | 공동주택 세대수·연면적 | 35,207 | GET 1 |
| 2 | [국토교통부](services.md#국토교통부) | [아파트 매매 실거래가 자료](https://www.data.go.kr/data/15126469/openapi.do) | 아파트 매매가(만원)·전용면적 | 28,013 | GET 1 |
| 3 | [국토교통부](services.md#국토교통부) | [아파트 매매 실거래가 상세 자료](https://www.data.go.kr/data/15126468/openapi.do) | 아파트 매매가·전용면적 상세 | 22,693 | GET 1 |
| 4 | [국토교통부](services.md#국토교통부) | [건축HUB_건축물대장정보 서비스](https://www.data.go.kr/data/15134735/openapi.do) | 건축물 세대수·총동연면적 | 22,297 | GET 1 |
| 5 | [국토교통부](services.md#국토교통부) | [아파트 전월세 실거래가 자료](https://www.data.go.kr/data/15126474/openapi.do) | 아파트 보증금·월세 | 17,693 | GET 1 |
| 6 | [국토교통부](services.md#국토교통부) | [연립다세대 매매 실거래가 자료](https://www.data.go.kr/data/15126467/openapi.do) | 연립·다세대 매매가·전용면적 | 14,966 | GET 1 |
| 7 | [한국부동산원](services.md#한국부동산원) | [청약홈 분양정보 조회 서비스](https://www.data.go.kr/data/15098547/openapi.do) | 청약 공고 공급 세대수 | 9,722 | GET 1 |
| 8 | [국토교통부](services.md#국토교통부) | [오피스텔 매매 실거래가 자료](https://www.data.go.kr/data/15126464/openapi.do) | 오피스텔 매매가·전용면적 | 8,236 | GET 1 |
| 9 | [국토교통부](services.md#국토교통부) | [상업업무용 부동산 매매 실거래가 자료](https://www.data.go.kr/data/15126463/openapi.do) | 상업업무용 매매가·건물면적 | 7,778 | GET 1 |
| 10 | [국토교통부](services.md#국토교통부) | [오피스텔 전월세 실거래가 자료](https://www.data.go.kr/data/15126475/openapi.do) | 오피스텔 보증금·월세 | 7,485 | GET 1 |
| 11 | [국토교통부](services.md#국토교통부) | [연립다세대 전월세 실거래가 자료](https://www.data.go.kr/data/15126473/openapi.do) | 연립·다세대 보증금·월세 | 7,424 | GET 1 |
| 12 | [국토교통부](services.md#국토교통부) | [단독/다가구 매매 실거래가 자료](https://www.data.go.kr/data/15126465/openapi.do) | 단독·다가구 매매가·연면적 | 7,032 | GET 1 |
| 13 | [국토교통부](services.md#국토교통부) | [토지 매매 실거래가 자료](https://www.data.go.kr/data/15126466/openapi.do) | 토지 매매가·거래면적 | 6,680 | GET 1 |
| 14 | [국토교통부](services.md#국토교통부) | [단독/다가구 전월세 실거래가 자료](https://www.data.go.kr/data/15126472/openapi.do) | 단독·다가구 보증금·월세 | 5,735 | GET 1 |
| 15 | [국토교통부](services.md#국토교통부) | [건축HUB_건축인허가정보 서비스](https://www.data.go.kr/data/15136267/openapi.do) | 인허가 대지면적·건축면적 | 5,325 | GET 1 |

## 금리

| 분야 순위 | 제공기관 | 서비스 | 대표 지표 | 신청 수 | 문서 범위 |
| --- | --- | --- | --- | --- | --- |
| 1 | [금융위원회](services.md#금융위원회) | [채권시세정보](https://www.data.go.kr/data/15094784/openapi.do) | 채권 종가·시가 수익률 | 1,575 | GET 1 |
| 2 | [금융위원회](services.md#금융위원회) | [채권발행정보](https://www.data.go.kr/data/15043421/openapi.do) | 발행 채권 표면금리 | 1,099 | GET 3 |
| 3 | [금융위원회](services.md#금융위원회) | [채권기본정보](https://www.data.go.kr/data/15059592/openapi.do) | 채권 기본 표면금리 | 1,044 | GET 1 |
| 4 | [한국주택금융공사](services.md#한국주택금융공사) | [전세자금대출 금리 정보](https://www.data.go.kr/data/15082033/openapi.do) | 전세대출 기준·가산·적용금리 | 779 | GET 1 |
| 5 | [금융위원회](services.md#금융위원회) | [단기금융증권발행정보](https://www.data.go.kr/data/15059591/openapi.do) | 단기금융증권 발행금리 | 703 | GET 9 |
| 6 | [금융위원회](services.md#금융위원회) | [서민금융상품기본정보](https://www.data.go.kr/data/15094787/openapi.do) | 서민금융상품 연금리 | 549 | GET 1 |
| 7 | [서민금융진흥원](services.md#서민금융진흥원) | [대출상품한눈에 정보 서비스](https://www.data.go.kr/data/15106208/openapi.do) | 대출상품 연금리 | 525 | GET 1 |
| 8 | [금융위원회](services.md#금융위원회) | [단기금융증권거래정보](https://www.data.go.kr/data/15043446/openapi.do) | 단기금융증권 거래금리 | 400 | GET 3 |
| 9 | [금융위원회](services.md#금융위원회) | [REPO거래정보](https://www.data.go.kr/data/15059598/openapi.do) | 환매조건부채권 매입이율 | 337 | GET 3 |
| 10 | [한국주택금융공사](services.md#한국주택금융공사) | [디딤돌대출금리정보](https://www.data.go.kr/data/15082028/openapi.do) | 디딤돌대출 소득구간별 금리 | 323 | GET 1 |
| 11 | [금융위원회](services.md#금융위원회) | [신주인수권증권발행정보](https://www.data.go.kr/data/15043461/openapi.do) | 신주인수권 연관 채권 표면금리 | 302 | GET 4 |
| 12 | [한국주택금융공사](services.md#한국주택금융공사) | [전세자금대출 고객 특성별 금리 정보](https://www.data.go.kr/data/15082044/openapi.do) | 전세대출 산술·가중평균금리 | 300 | GET 1 |
| 13 | [금융위원회](services.md#금융위원회) | [REPO종목정보](https://www.data.go.kr/data/15059610/openapi.do) | 환매조건부채권 매입금리 | 254 | GET 1 |
| 14 | [한국주택금융공사](services.md#한국주택금융공사) | [u-보금자리론대출정보](https://www.data.go.kr/data/15082039/openapi.do) | 보금자리론 만기별 금리 | 252 | GET 1 |
| 15 | [예금보험공사](services.md#예금보험공사) | [저축은행 주요 재무현황](https://www.data.go.kr/data/15026726/openapi.do) | 저축은행 수신·여신 평균금리 | 241 | GET 1 |

## 기업활동

| 분야 순위 | 제공기관 | 서비스 | 대표 지표 | 신청 수 | 문서 범위 |
| --- | --- | --- | --- | --- | --- |
| 1 | [국민연금공단](services.md#국민연금공단) | [국민연금 가입 사업장 내역](https://www.data.go.kr/data/3046071/openapi.do) | 사업장 연금 가입자 수·고지금액 | 17,854 | GET 1 |
| 2 | [조달청](services.md#조달청) | [나라장터 낙찰정보서비스](https://www.data.go.kr/data/15129397/openapi.do) | 공공조달 낙찰금액·낙찰률 | 13,673 | GET 1 |
| 3 | [조달청](services.md#조달청) | [나라장터 공공데이터개방표준서비스](https://www.data.go.kr/data/15058815/openapi.do) | 표준 조달 낙찰금액·비율 | 8,600 | GET 1 |
| 4 | [금융위원회](services.md#금융위원회) | [기업 재무정보](https://www.data.go.kr/data/15043459/openapi.do) | 기업 매출액·영업이익 | 8,232 | GET 3 |
| 5 | [조달청](services.md#조달청) | [나라장터 계약정보서비스](https://www.data.go.kr/data/15129427/openapi.do) | 조달 총계약액·금차계약액 | 7,906 | GET 1 |
| 6 | [금융위원회](services.md#금융위원회) | [기업기본정보](https://www.data.go.kr/data/15043184/openapi.do) | 기업 종업원 수·평균급여 | 7,264 | GET 3 |
| 7 | [조달청](services.md#조달청) | [나라장터 사용자정보 서비스](https://www.data.go.kr/data/15129466/openapi.do) | 조달업체 종업원 수 | 5,146 | GET 1 |
| 8 | [금융위원회](services.md#금융위원회) | [주식배당정보](https://www.data.go.kr/data/15043284/openapi.do) | 주당 현금배당액 | 3,311 | GET 1 |
| 9 | [금융위원회](services.md#금융위원회) | [주식발행정보](https://www.data.go.kr/data/15043423/openapi.do) | 발행 주식 수 | 3,090 | GET 4 |
| 10 | [한국산업단지공단](services.md#한국산업단지공단) | [공장등록생산정보조회서비스](https://www.data.go.kr/data/15087611/openapi.do) | 공장별 고용인원 | 2,193 | GET 1 |
| 11 | [재정경제부](services.md#재정경제부) | [공공기관 채용정보 조회서비스](https://www.data.go.kr/data/15125273/openapi.do) | 공공기관 채용 예정인원 | 1,978 | GET 1 |
| 12 | [국토교통부](services.md#국토교통부) | [키스콘 건설업체정보 서비스](https://www.data.go.kr/data/15061362/openapi.do) | 건설업체 과징금·과태료 | 1,977 | 메서드 미확인 |
| 13 | [공정거래위원회](services.md#공정거래위원회) | [가맹정보_브랜드별 가맹점 현황 제공 서비스](https://www.data.go.kr/data/15110241/openapi.do) | 브랜드별 가맹점 수·평균매출 | 1,703 | GET 1 |
| 14 | [금융위원회](services.md#금융위원회) | [공시정보](https://www.data.go.kr/data/15059649/openapi.do) | 배당공시 보통주·우선주 주당 배당액 | 1,626 | GET 33 |
| 15 | [금융위원회](services.md#금융위원회) | [금융회사기본정보](https://www.data.go.kr/data/15043232/openapi.do) | 금융회사 직원 수·평균급여 | 1,497 | GET 1 |

## 기상청

기상청 10개 중 8개를 이 분야에 포함했습니다. ASOS 일자료는 통계, 생활기상지수는 생활 분야에 분류했습니다. 단기예보 조회서비스의 대표 기능인 초단기실황조회는 포털 메서드 확인을 보류했습니다. 기상청 API허브가 제공하는 [AWS 매분 관측](https://apihub.kma.go.kr/apiList.do?seqApi=2&seqApiSub=239)은 별도 신청이 필요합니다.

| 분야 순위 | 제공기관 | 서비스 | 대표 지표 | 신청 수 | 문서 범위 |
| --- | --- | --- | --- | --- | --- |
| 1 | [기상청](services.md#기상청) | [단기예보 조회서비스](https://www.data.go.kr/data/15084084/openapi.do) | 정시 실황 기온·습도·풍속 | 83,344 | 메서드 미확인 |
| 2 | [기상청](services.md#기상청) | [태풍정보 조회서비스](https://www.data.go.kr/data/15043565/openapi.do) | 태풍 중심기압·최대풍속 | 2,316 | GET 1 |
| 3 | [기상청](services.md#기상청) | [전국 해수욕장 날씨 조회서비스](https://www.data.go.kr/data/15102239/openapi.do) | 해수욕장 관측 파고 | 1,572 | GET 1 |
| 4 | [기상청](services.md#기상청) | [작물별 농업주산지 상세날씨 조회서비스](https://www.data.go.kr/data/15059518/openapi.do) | 주산지 기온·습도·풍속 | 956 | GET 1 |
| 5 | [기상청](services.md#기상청) | [낙뢰관측자료 조회서비스](https://www.data.go.kr/data/15058079/openapi.do) | 낙뢰 강도 | 413 | GET 1 |
| 6 | [기상청](services.md#기상청) | [세계기상전문(GTS)_조회서비스](https://www.data.go.kr/data/15095158/openapi.do) | 세계 부이 기온·풍속·파고 | 345 | GET 1 |
| 7 | [기상청](services.md#기상청) | [레이더자료(경량화) 조회서비스](https://www.data.go.kr/data/15059060/openapi.do) | 레이더 합성장 관측값 | 325 | GET 1 |
| 8 | [기상청](services.md#기상청) | [항공기상전문(IWXXMVer.2.0) 조회서비스](https://www.data.go.kr/data/15059455/openapi.do) | 공항 관측 기온·기압 | 306 | GET 1 |
