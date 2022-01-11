# 조사

## Scraping Methods

### NodeJS를 이용한 스크래핑
서버 사이드에서 이용하는 프로그램으로 익스텐션에서는 사용하기 어려움

### XMLHttpRequest
deprecated

### fetch
성공

## Naver API

예시: 삼성

### 실시간 쿼리
https://polling.finance.naver.com/api/realtime?query=SERVICE_ITEM:005930

### 과거 데이터 조회
https://api.finance.naver.com/siseJson.naver?symbol=005930&requestType=1&startTime=20140817&endTime=20220111&timeframe=week

timeframe: day/week/month