# 통계목록 API

통계표의 목록구성 정보 제공을 위한 OpenAPI입니다.

## 특징

- 통계표 서비스 목록으로서 레벨 형태로 구성
- 자료 제공 형태 : SDMX, JSON

## 서비스 활용

### URL생성

개발가이드 > 통계목록 > URL생성에서 목록구분, 목록조회, 결과유형을 입력한 뒤 'URL복사', '결과값보기' 중 원하는 서비스에 해당하는 버튼을 누르면 결과값을 제공받을 수 있습니다.

![통계목록 URL생성 화면](../images/18-1.png)

## 호출 URL

```
https://kosis.kr/openapi/statisticsList.do
```

## JSON 방식

### 입력 변수

| 항목명(영문) | 변수타입 | 항목설명 | 비고 |
|---|---|---|---|
| `apiKey` | String | 발급된 인증키 | 필수 |
| `vwCd` | String | 서비스뷰 코드 (아래 표 참조) | 필수 |
| `parentListId` | String | 시작목록 ID | 필수 |
| `format` | String | 결과 유형(json, sdmx) | 필수 |
| `content` | String | 헤더 유형(html, json) | 선택 |

### 서비스뷰 코드

| 코드 | 설명 |
|---|---|
| `MT_ZTITLE` | 주제별 통계 |
| `MT_OTITLE` | 기관별 통계 |
| `MT_CHOSUN_TITLE` | 광복이전통계(1908~1943) |
| `MT_HANKUK_TITLE` | 대한민국통계연감 |
| `MT_STOP_TITLE` | 작성중지통계 |
| `MT_ATITLE01` | 지역통계 (주제별) |
| `MT_ATITLE02` | 지역통계 (기관별) |
| `MT_GTITLE01` | e-지방지표(주제별) |
| `MT_ETITLE` | 영문KOSIS |

### 출력 변수

| 항목명(영문) | 항목설명 | 형식 |
|---|---|---|
| `VW_CD` | 서비스뷰ID | VARCHAR2(40) |
| `VW_NM` | 서비스뷰명 | VARCHAR2(300) |
| `LIST_ID` | 목록ID | VARCHAR2(40) |
| `LIST_NM` | 목록명 | VARCHAR2(300) |
| `ORG_ID` | 기관코드 | VARCHAR2(40) |
| `TBL_ID` | 통계표ID | VARCHAR2(40) |
| `TBL_NM` | 통계표명 | VARCHAR2(300) |
| `STAT_ID` | 통계조사ID | VARCHAR2(40) |
| `SEND_DE` | 최종갱신일 | VARCHAR2(8) |
| `REC_TBL_SE` | 추천 통계표 여부 | VARCHAR2(10) |

### 요청 예시

```
https://kosis.kr/openapi/statisticsList.do?method=getList&apiKey={인증키}&vwCd=MT_ZTITLE&parentListId=A&format=json&jsonVD=Y
```

### 응답 예시 (JSON)

```json
[
  {
    "VW_CD": "MT_ZTITLE",
    "VW_NM": "",
    "LIST_ID": "A_7",
    "LIST_NM": "주민등록인구현황",
    "ORG_ID": "",
    "TBL_ID": "",
    "TBL_NM": "",
    "STAT_ID": "",
    "SEND_DE": "",
    "REC_TBL_SE": ""
  }
]
```

## SDMX(Category) 방식

### 입력 변수

| 항목명(영문) | 변수타입 | 항목설명 | 비고 |
|---|---|---|---|
| `apiKey` | String | 발급된 인증키 | 필수 |
| `vwCd` | String | 서비스뷰 코드 (JSON 방식과 동일) | 필수 |
| `parentListId` | String | 시작목록 ID | 필수 |
| `format` | String | 결과 유형(json, sdmx) | 필수 |
| `version` | String | 결과값 구분 | 선택 (생략시 구버전으로 데이터 출력) |

### 출력 변수

| 구분 | | | | 항목설명 |
|---|---|---|---|---|
| **Header** | Id | | | 서비스뷰ID |
| | Name | | | 서비스뷰명 |
| | Prepared | | | 전송시간 |
| | Sender | Id | | 전송기관 |
| | | Name | | 전송기관명 |
| **Structures** | CategorySchemes | CategoryScheme | | |
| | | | Id | 상위목록 ID |
| | | | Name | 상위목록 명 |
| | | Category | Id | 목록ID |
| | | | Name | 목록명칭 |
| | | Description | Description | 기관코드_통계표ID |
| | | StatId | StatId | 통계조사ID |
| | | SendDe | SendDe | 최종갱신일 |
| | | RecTblSe | RecTblSe | 추천 통계표 여부 |
