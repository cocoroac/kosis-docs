# 메타자료 API

통계자료에 대한 메타자료 제공을 위한 OpenAPI입니다.

## 특징

- 자료 제공형태 : XML, JSON

## 서비스 활용

### URL생성

개발가이드 > 통계표 설명 > URL생성에서 기관 ID, 통계표 ID, 메타자료 유형을 선택하여 URL을 생성합니다.

'작성기관', '통계조사명', '통계표명' 등을 입력하여 사용하고자 하는 자료를 조회한 뒤 조회결과에서 생성할 통계표를 (1)선택하고, (2)통계표 설명 분류선택, (3)세부정보 입력하여 (4)URL생성 버튼을 누르면 결과 값을 제공받을 수 있는 URL이 생성됩니다.

(5)통계표조회 버튼을 클릭하면 해당 자료의 통계표를 볼 수 있습니다.

![메타자료 URL생성 화면](../images/137-1.png)

## 호출 URL (Base URL)

```
http://kosis.kr/openapi/statisticsData.do?method=getMeta
```

---

## 활용방법

### JSON 방식

#### 2.5.2.1 통계표 명칭 (type=TBL)

- 호출 URL : `http://kosis.kr/openapi/statisticsData.do?method=getMeta&type=TBL`

**입력 변수**

| 항목명(영문) | 변수타입 | 항목설명 | 비고 |
|---|---|---|---|
| apiKey | String | 발급된 인증키 | 필수 |
| orgId | String | 기관 ID | 필수 |
| tblId | String | 통계표 ID | 필수 |
| format | String | 결과유형(JSON, SDMX) | 필수 |
| content | String | 헤더 유형(html, json) | 선택 |

**출력 변수**

| 항목명(영문) | 항목설명 | 형식 |
|---|---|---|
| TBL_NM | 통계표 국문명 | VARCHAR2(300) |
| TBL_NM_ENG | 통계표 영문명 | VARCHAR2(300) |

---

#### 2.5.2.2 기관 명칭 (type=ORG)

- 호출 URL : `http://kosis.kr/openapi/statisticsData.do?method=getMeta&type=ORG`

**입력 변수**

| 항목명(영문) | 변수타입 | 항목설명 | 비고 |
|---|---|---|---|
| apiKey | String | 발급된 인증키 | 필수 |
| orgId | String | 기관 ID | 필수 |
| format | String | 결과유형(JSON, SDMX) | 필수 |
| content | String | 헤더 유형(html, json) | 선택 |

**출력 변수**

| 항목명(영문) | 항목설명 | 형식 |
|---|---|---|
| ORG_NM | 기관 국문명 | VARCHAR2(300) |
| TORG_NM_ENG | 기관 영문명 | VARCHAR2(300) |

---

#### 2.5.2.3 수록정보 (type=PRD)

- 호출 URL : `http://kosis.kr/openapi/statisticsData.do?method=getMeta&type=PRD`

**입력 변수**

| 항목명(영문) | 변수타입 | 항목설명 | 비고 |
|---|---|---|---|
| apiKey | String | 발급된 인증키 | 필수 |
| orgId | String | 기관 ID | 필수 |
| tblId | String | 통계표ID | 필수 |
| format | String | 결과유형(JSON, SDMX) | 필수 |
| detail | String | 전체시점 정보 제공 | 선택 |
| content | String | 헤더 유형(html, json) | 선택 |

**출력 변수**

| 항목명(영문) | 항목설명 | 형식 |
|---|---|---|
| PRD_SE | 수록주기 | VARCHAR2(300) |
| PRD_DE | 수록시점 | VARCHAR2(8) |

---

#### 2.5.2.4 분류/항목 (type=ITM)

- 호출 URL : `http://kosis.kr/openapi/statisticsData.do?method=getMeta&type=ITM`

**입력 변수**

| 항목명(영문) | 변수타입 | 항목설명 | 비고 |
|---|---|---|---|
| apiKey | String | 발급된 인증키 | 필수 |
| orgId | String | 기관 코드 | 필수 |
| tblId | String | 통계표ID | 필수 |
| objId | String | 분류코드 | 선택 |
| itmId | String | 자료코드 | 선택 |
| format | String | 결과유형(json, xml) | 필수 |
| content | String | 헤더 유형(html, json) | 선택 |

**출력 변수**

| 항목명(영문) | 항목설명 | 형식 |
|---|---|---|
| OBJ_ID | 분류 ID | VARCHAR2(40) |
| OBJ_NM | 분류 국문명 | VARCHAR2(3000) |
| OBJ_NM_ENG | 분류 영문명 | VARCHAR2(3000) |
| ITM_ID | 자료코드 ID | VARCHAR2(40) |
| ITM_NM | 자료코드 국문명 | VARCHAR2(3000) |
| ITM_NM_ENG | 자료코드 영문명 | VARCHAR2(3000) |
| UP_ITM_ID | 상위 자료코드 | VARCHAR2(40) |
| OBJ_ID_SN | 분류값 순번 | NUMBER(3) |
| UNIT_ID | 단위ID | VARCHAR2(40) |
| UNIT_NM | 단위 국문명 | VARCHAR2(1000) |
| UNIT_ENG_NM | 단위 영문명 | VARCHAR2(1000) |

---

#### 2.5.2.5 주석 (type=CMMT)

- 호출 URL : `http://kosis.kr/openapi/statisticsData.do?method=getMeta&type=CMMT`

**입력 변수**

| 항목명(영문) | 변수타입 | 항목설명 | 비고 |
|---|---|---|---|
| apiKey | String | 발급된 인증키 | 필수 |
| orgId | String | 기관 ID | 필수 |
| tblId | String | 통계표ID | 필수 |
| format | String | 결과유형(JSON, SDMX) | 필수 |
| content | String | 헤더 유형(html, json) | 선택 |

**출력 변수**

| 항목명(영문) | 항목설명 | 형식 |
|---|---|---|
| CMMT_NM | 주석유형 | VARCHAR2(40) |
| CMMT_DC | 주석 | VARCHAR2(3000) |
| OBJ_ID | 분류 ID | VARCHAR2(40) |
| OBJ_NM | 분류 명 | VARCHAR2(3000) |
| ITM_ID | 자료코드 ID | VARCHAR2(40) |
| ITM_NM | 자료코드 명 | VARCHAR2(3000) |

---

#### 2.5.2.6 단위 (type=UNIT)

- 호출 URL : `http://kosis.kr/openapi/statisticsData.do?method=getMeta&type=UNIT`

**입력 변수**

| 항목명(영문) | 변수타입 | 항목설명 | 비고 |
|---|---|---|---|
| apiKey | String | 발급된 인증키 | 필수 |
| orgId | String | 기관코드 | 필수 |
| tblId | String | 통계표ID | 필수 |
| format | String | 결과유형(JSON, SDMX) | 필수 |
| content | String | 헤더 유형(html, json) | 선택 |

**출력 변수**

| 항목명(영문) | 항목설명 | 형식 |
|---|---|---|
| UNIT_NM | 단위 국문명 | VARCHAR2(1000) |
| UNIT_NM_ENG | 단위 영문명 | VARCHAR2(1000) |

---

#### 2.5.2.7 출처 (type=SOURCE)

- 호출 URL : `http://kosis.kr/openapi/statisticsData.do?method=getMeta&type=SOURCE`

**입력 변수**

| 항목명(영문) | 변수타입 | 항목설명 | 비고 |
|---|---|---|---|
| apiKey | String | 발급된 인증키 | 필수 |
| orgId | String | 기관 ID | 필수 |
| tblId | String | 통계표ID | 필수 |
| format | String | 결과유형(json, xml) | 필수 |
| content | String | 헤더 유형(html, json) | 선택 |

**출력 변수**

| 항목명(영문) | 항목설명 | 형식 |
|---|---|---|
| JOSA_NM | 조시명 | VARCHAR2(300) |
| DEPT_NM | 통계표 담당부서 | VARCHAR2(300) |
| DEPT_PHONE | 단위 담당부서 전화번호 | VARCHAR2(100) |
| STAT_ID | 통계조사ID | VARCHAR2(40) |

---

#### 2.5.2.8 가중치 (type=WGT)

- 호출 URL : `http://kosis.kr/openapi/statisticsData.do?method=getMeta&type=WGT`

**입력 변수**

| 항목명(영문) | 변수타입 | 항목설명 | 비고 |
|---|---|---|---|
| apiKey | String | 발급된 인증키 | 필수 |
| orgId | String | 기관 ID | 필수 |
| tblId | String | 통계표ID | 필수 |
| 분류코드1~분류코드8 | String | 분류코드1~분류코드8 | 선택 |
| ITEM | String | 항목 | 선택 |
| format | String | 결과유형(json, xml) | 필수 |
| content | String | 헤더 유형(html, json) | 선택 |

**출력 변수**

| 항목명(영문) | 항목설명 | 형식 |
|---|---|---|
| C1 ~ C8 | 분류값 ID1 ~ 분류값 ID8 | VARCHAR2(40) |
| C1_NM ~ C8_NM | 분류값 명1 ~ 분류값 명8 | VARCHAR2(3000) |
| ITM_ID | 항목 ID | VARCHAR2(40) |
| ITM_NM | 항목명 | VARCHAR2(3000) |
| WGT_CO | 가중치 | NUMBER(23,10) |

---

#### 2.5.2.9 자료갱신일 (type=NCD)

- 호출 URL : `http://kosis.kr/openapi/statisticsData.do?method=getMeta&type=NCD`

**입력 변수**

| 항목명(영문) | 변수타입 | 항목설명 | 비고 |
|---|---|---|---|
| apiKey | String | 발급된 인증키 | 필수 |
| orgId | String | 기관 ID | 필수 |
| tblId | String | 통계표ID | 필수 |
| prdSe | String | 수록주기 | 선택 |
| format | String | 결과유형(json, xml) | 필수 |
| content | String | 헤더 유형(html, json) | 선택 |

**출력 변수**

| 항목명(영문) | 항목설명 | 형식 |
|---|---|---|
| ORG_NM | 기관명 | VARCHAR2(300) |
| TBL_NM | 통계표명 | VARCHAR2(300) |
| PRD_SE | 수록주기 | VARCHAR2(300) |
| PRD_DE | 수록시점 | VARCHAR2(8) |
| SEND_DE | 자료갱신일 | VARCHAR2(20) |

---

### XML 방식

#### 2.5.2.10 통계표 명칭 (type=TBL)

- 호출 URL : `http://kosis.kr/openapi/statisticsData.do?method=getMeta&type=TBL`

**입력 변수**

| 항목명(영문) | 변수타입 | 항목설명 | 비고 |
|---|---|---|---|
| apiKey | String | 발급된 인증키 | 필수 |
| orgId | String | 기관 ID | 필수 |
| tblId | String | 통계표ID | 필수 |
| format | String | 결과유형(JSON, SDMX) | 필수 |

**출력 변수**

| 항목명(영문) | 항목설명 | 형식 |
|---|---|---|
| tblNm | 통계표 국문명 | VARCHAR2(300) |
| tblNmEng | 통계표 영문명 | VARCHAR2(300) |

---

#### 2.5.2.11 기관 명칭 (type=ORG)

- 호출 URL : `http://kosis.kr/openapi/statisticsData.do?method=getMeta&type=ORG`

**입력 변수**

| 항목명(영문) | 변수타입 | 항목설명 | 비고 |
|---|---|---|---|
| apiKey | String | 발급된 인증키 | 필수 |
| orgId | String | 기관 ID | 필수 |
| format | String | 결과유형(JSON, SDMX) | 필수 |

**출력 변수**

| 항목명(영문) | 항목설명 | 형식 |
|---|---|---|
| orgNm | 기관 국문명 | VARCHAR2(300) |
| orgNmEng | 기관 영문명 | VARCHAR2(300) |

---

#### 2.5.2.12 수록정보 (type=PRD)

- 호출 URL : `http://kosis.kr/openapi/statisticsData.do?method=getMeta&type=PRD`

**입력 변수**

| 항목명(영문) | 변수타입 | 항목설명 | 비고 |
|---|---|---|---|
| apiKey | String | 발급된 인증키 | 필수 |
| orgId | String | 기관 ID | 필수 |
| tblId | String | 통계표ID | 필수 |
| format | String | 결과유형(JSON, SDMX) | 필수 |
| detail | String | 전체시점 정보 제공 | 선택 |

**출력 변수**

| 항목명(영문) | 항목설명 | 형식 |
|---|---|---|
| prdSe | 수록주기 | VARCHAR2(300) |
| PrdDe | 수록시점 | VARCHAR2(8) |

---

#### 2.5.2.13 분류/항목 (type=ITM)

- 호출 URL : `http://kosis.kr/openapi/statisticsData.do?method=getMeta&type=ITM`

**입력 변수**

| 항목명(영문) | 변수타입 | 항목설명 | 비고 |
|---|---|---|---|
| apiKey | String | 발급된 인증키 | 필수 |
| orgId | String | 기관 ID | 필수 |
| tblId | String | 통계표ID | 필수 |
| objId | String | 분류코드 | 선택 |
| itmId | String | 자료코드 | 선택 |
| format | String | 결과유형(JSON, SDMX) | 필수 |

**출력 변수**

| 항목명(영문) | 항목설명 | 형식 |
|---|---|---|
| objId | 분류 ID | VARCHAR2(40) |
| objNm | 분류 국문명 | VARCHAR2(3000) |
| objNmEng | 분류 영문명 | VARCHAR2(3000) |
| itmId | 자료코드 ID | VARCHAR2(40) |
| itmNm | 자료코드 국문명 | VARCHAR2(3000) |
| itmNmEng | 자료코드 영문명 | VARCHAR2(3000) |
| upItmId | 상위 자료코드 | VARCHAR2(40) |
| objIdSn | 분류값 순번 | NUMBER(3) |
| unitId | 단위ID | VARCHAR2(40) |
| unitNm | 단위 국문명 | VARCHAR2(1000) |
| unitEngNm | 단위 영문명 | VARCHAR2(1000) |

---

#### 2.5.2.14 주석 (type=CMMT)

- 호출 URL : `http://kosis.kr/openapi/statisticsData.do?method=getMeta&type=CMMT`

**입력 변수**

| 항목명(영문) | 변수타입 | 항목설명 | 비고 |
|---|---|---|---|
| apiKey | String | 발급된 인증키 | 필수 |
| orgId | String | 기관 ID | 필수 |
| tblId | String | 통계표ID | 필수 |
| format | String | 결과유형(JSON, SDMX) | 필수 |

**출력 변수**

| 항목명(영문) | 항목설명 | 형식 |
|---|---|---|
| CMMT_NM | 주석유형 | VARCHAR2(40) |
| CMMT_DC | 주석 | VARCHAR2(3000) |
| OBJ_ID | 분류 ID | VARCHAR2(40) |
| OBJ_NM | 분류 명 | VARCHAR2(3000) |
| ITM_ID | 자료코드 ID | VARCHAR2(40) |
| ITM_NM | 자료코드 명 | VARCHAR2(3000) |

---

#### 2.5.2.15 단위 (type=UNIT)

- 호출 URL : `http://kosis.kr/openapi/statisticsData.do?method=getMeta&type=UNIT`

**입력 변수**

| 항목명(영문) | 변수타입 | 항목설명 | 비고 |
|---|---|---|---|
| apiKey | String | 발급된 인증키 | 필수 |
| unitId | String | 단위코드 | 필수 |
| format | String | 결과유형(JSON, SDMX) | 필수 |

**출력 변수**

| 항목명(영문) | 항목설명 | 형식 |
|---|---|---|
| unitNm | 단위 국문명 | VARCHAR2(1000) |
| unitNmEng | 단위 영문명 | VARCHAR2(1000) |

---

#### 2.5.2.16 출처 (type=SOURCE)

- 호출 URL : `http://kosis.kr/openapi/statisticsData.do?method=getMeta&type=SOURCE`

**입력 변수**

| 항목명(영문) | 변수타입 | 항목설명 | 비고 |
|---|---|---|---|
| apiKey | String | 발급된 인증키 | 필수 |
| orgId | String | 기관 ID | 필수 |
| tblId | String | 통계표ID | 필수 |
| format | String | 결과유형(JSON, SDMX) | 필수 |

**출력 변수**

| 항목명(영문) | 항목설명 | 형식 |
|---|---|---|
| josaNm | 조시명 | VARCHAR2(300) |
| deptNm | 통계표 담당부서 | VARCHAR2(300) |
| deptPhone | 통계표 담당부서 전화번호 | VARCHAR2(100) |
| statId | 통계조사 ID | VARCHAR2(40) |

---

#### 2.5.2.17 가중치 (type=WGT)

- 호출 URL : `http://kosis.kr/openapi/statisticsData.do?method=getMeta&type=WGT`

**입력 변수**

| 항목명(영문) | 변수타입 | 항목설명 | 비고 |
|---|---|---|---|
| apiKey | String | 발급된 인증키 | 필수 |
| orgId | String | 기관 ID | 필수 |
| tblId | String | 통계표ID | 필수 |
| 분류코드1~분류코드8 | String | 분류코드1~분류코드8 | 선택 |
| ITEM | String | 항목 | 선택 |
| format | String | 결과유형(JSON, SDMX) | 필수 |

**출력 변수**

| 항목명(영문) | 항목설명 | 형식 |
|---|---|---|
| C1 ~ C8 | 분류값 ID1 ~ 분류값 ID8 | VARCHAR2(40) |
| C1_NM ~ C8_NM | 분류값 명1 ~ 분류값 명8 | VARCHAR2(3000) |
| ITM_ID | 항목 ID | VARCHAR2(40) |
| ITM_NM | 항목명 | VARCHAR2(3000) |
| WGT_CO | 가중치 | NUMBER(23,10) |

---

#### 2.5.2.18 자료갱신일 (type=NCD)

- 호출 URL : `http://kosis.kr/openapi/statisticsData.do?method=getMeta&type=NCD`

**입력 변수**

| 항목명(영문) | 변수타입 | 항목설명 | 비고 |
|---|---|---|---|
| apiKey | String | 발급된 인증키 | 필수 |
| orgId | String | 기관 ID | 필수 |
| tblId | String | 통계표ID | 필수 |
| prdSe | String | 수록주기 | 선택 |
| format | String | 결과유형(json, xml) | 필수 |

**출력 변수**

| 항목명(영문) | 항목설명 | 형식 |
|---|---|---|
| orgNm | 기관명 | VARCHAR2(300) |
| tblNm | 통계표명 | VARCHAR2(300) |
| prdSe | 수록주기 | VARCHAR2(300) |
| prdDe | 수록시점 | VARCHAR2(8) |
| sendDe | 자료갱신일 | VARCHAR2(20) |
