# KOSIS통합검색 API

국가통계포털(www.kosis.kr)의 통합검색결과 제공을 위한 OpenAPI입니다.

## 특징

- 자료 제공형태: JSON

## 서비스 활용

### URL생성

검색어, 정렬, 페이지번호 등을 입력한 후 URL복사 또는 결과값보기를 통해 활용할 수 있습니다.

![KOSIS통합검색 URL생성 화면](../images/147-1.png)

## JSON 활용방법

### 호출 URL

```
http://kosis.kr/openapi/statisticsSearch.do?method=getList
```

### 입력 변수

| 항목명(영문) | 변수타입 | 항목설명 | 비고 |
|---|---|---|---|
| `apiKey` | String | 발급된 인증키 | 필수 |
| `searchNm` | String | 검색명 | 필수 |
| `sort` | String | 정렬 (정확도: RANK, 최신순: DATE). 호출 파라미터에 sort가 없을 경우 자동으로 RANK로 정렬 | 선택 |
| `startCount` | String | 페이지 번호 | 선택 |
| `resultCount` | String | 데이터 출력 개수. resultCount=20, startCount=1 → 1~20번 결과 리턴. resultCount=20, startCount=2 → 21~40번 결과 리턴 | 선택 |
| `format` | String | 결과유형 (json) | 필수 |
| `content` | String | 헤더 유형 (html, json) | 선택 |

### 출력 변수

| 항목명(영문) | 항목설명 | 형식 |
|---|---|---|
| `ORG_ID` | 기관코드 | VARCHAR2(40) |
| `ORG_NM` | 기관명 | VARCHAR2(300) |
| `TBL_ID` | 통계표ID | VARCHAR2(40) |
| `TBL_NM` | 통계표명 | VARCHAR2(300) |
| `STAT_ID` | 조사코드 | VARCHAR2(40) |
| `STAT_NM` | 조사명 | VARCHAR2(400) |
| `VW_CD` | KOSIS 목록구분 | VARCHAR2(40) |
| `MT_ATITLE` | KOSIS 통계표 위치 | VARCHAR2(4000) |
| `FULL_PATH_ID` | 통계표 위치 | VARCHAR2(400) |
| `CONTENTS` | 통계표 주요내용 | CLOB |
| `STRT_PRD_DE` | 수록기간 시작일 | VARCHAR2(20) |
| `END_PRD_DE` | 수록기간 종료일 | VARCHAR2(20) |
| `ITEM03` | 통계표 주석 | CLOB |
| `REC_TBL_SE` | 추천통계표 여부 | VARCHAR2(10) |
| `TBL_VIEW_URL` | 통계표 이동URL (KOSIS 목록으로 이동) | VARCHAR2(4000) |
| `LINK_URL` | 통계표 이동URL (KOSIS 통계표로 이동) | VARCHAR2(4000) |
| `STAT_DB_CNT` | 검색결과 건수 | VARCHAR2(4000) |
| `QUERY` | 검색어명 | VARCHAR2(4000) |
