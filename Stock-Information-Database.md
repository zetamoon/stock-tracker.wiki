# 조사
## 1. 웹 API
### 제공처
 - [한국거래소](https://data.krx.co.kr/contents/MDC/DATA/datasale/index.cmd?viewNm=MDCDATA001)
 - [세이브로 증권정보포털](https://openplatform.seibro.or.kr/websquare/startup_control.jsp?w2xPath=/startup/intro/BIP_SUIW1014.xml)
 - [코스콤 오픈플랫폼](https://koscom.gitbook.io/open-api/how-to-use/procedure)
### 장점
 - 안정적인 데이터
### 단점
 - 유료 서비스이거나 사업자등록번호 요구

## 2. 증권사 API
### 제공처
 - 각 증권사 (참조: https://aidalab.tistory.com/100)
 - 키움증권, 대신증권, 이베스트 투자증권, 유안타 확인함
### 장점
 - 거래 가능
### 단점
 - 해당 증권사의 계좌 및 서비스 요청 필요
 - Windows API만 제공하여 웹 환경에서 사용하기 어려움

## 3. 웹 scraping
### 제공처
 - 네이버
 - KRX
### 장점
 - 무료, 추가적인 조건 없음
### 단점
 - 프로그램이 웹사이트에 의존: 웹사이트가 변경되면 프로그램이 동작하지 않을 수 있음
 - 지연시간이 있을 수 있음 (네이버는 실시간, 추후 확인 필요)
 - 반복된 요청에 대한 제한이 있을 수 있음 (네이버)

# 결론
웹 API는 사용할 여건이 되지 않고 증권사 API는 웹 환경에서 사용하기 어려움

최종: 웹 scraping (Naver, KRX)