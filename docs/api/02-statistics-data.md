# 통계자료 API

통계표의 수치자료 및 메타정보(수록정보, 출처, 단위 등) 제공을 위한 OpenAPI입니다.

## 특징

- 통계표의 수치자료를 시계열(단일계열, 여러시점) 또는 횡단면(다중계열, 단일시점)으로 제공
- 통계표의 수록정보, 분류/항목, 출처, 단위 등 메타정보 제공
- 자료 제공형태: SDMX (DSD, Generic, StructureSpecific), JSON, XML
- URL 생성에는 두 가지 방법이 있습니다:
  - **URL 선택 방법 (통계표선택)**: 별도의 자료등록없이, 바로 필요한 통계표/항목/분류를 선택하고 URL에 테이블 ID/항목/분류 파라메타를 제공합니다. 이 값을 이용자가 동적으로 변경가능 함으로서 이용할 자료를 미리 등록하는 과정이 불필요한 방식입니다. (등록한 자료의 통계표 메타정보가 변경될 경우 확인 불가능)
  - **자료등록 방법**: 생성내역의 통계표 및 URL이 저장되어 등록한 자료의 통계표 메타정보가 변경될 경우 이용자가 확인 가능하며 테이블/항목/분류 등 정보값을 이용자가 동적으로 변경할 수 없는 방식입니다.
- 시스템 부하를 줄이기 위해 통계자료 요청은 **4만셀 이하**로 제한

---

## 서비스 활용

### URL 생성 (통계표선택 방법)

개발가이드 > 통계자료 > URL생성 경로에서 URL을 생성할 수 있습니다.

1. '작성기관', '통계조사명', '통계표명' 등을 입력하여 사용하고자 하는 자료를 조회한 뒤 조회결과에서 생성할 통계표 (1)**선택**하면 하단에 (3)**URL생성 조건 설정**이 출력됩니다.
2. (2)**통계표조회** 버튼을 클릭하면 해당 자료의 통계표를 볼 수 있습니다.
3. URL생성 조건 설정에서 '분류/항목선택', '출력형태 설정', '조회기간 설정'을 입력 후 (4)**URL보기** 버튼을 클릭하면 생성된 URL이 조회되고, (5)**URL복사** 버튼을 누르면 생성된 URL이 클립보드에 복사됩니다.

![통계자료 URL생성 (통계표선택 방법)](../images/34-1.png)

#### URL 길이를 줄이기 위한 간판 키워드

URL길이를 줄이기 위해 항목/분류 파라메타에 간판 키워드를 적용할 수 있습니다.

| 키워드 | 설명 | 예시 |
|---|---|---|
| `all` | 항목과 분류별 전체선택 | `itmId=all`, `objL1=all` |
| `*` | 레벨로 구성된 분류의 경우 하위레벨 전체 선택 | 행정구역별에서 서울(11)의 하위레벨 전체를 포함하고자 할 경우 `objL1=11*` |
| `+` | 항목, 분류값 추가 | 행정구역별에서 서울(11)과 부산(21)을 선택할 경우 `objL1=11+21` |

---

### 자료등록 URL 생성

#### 자료 등록

개발가이드 > 통계자료 > URL생성 > 자료등록 경로에서 자료를 등록합니다.

'작성기관', '통계조사명', '통계표명' 등을 입력하여 사용하고자 하는 자료를 조회한 뒤 조회결과에서 등록할 자료의 (1)**사용여부** 항목을 선택하고 (2)**통계표 등록** 버튼을 누릅니다. (3)**통계표조회** 버튼을 클릭하면 해당 자료의 통계표를 볼 수 있습니다.

![자료등록 화면](../images/35-1.png)

#### 등록된 자료

마이페이지 > 등록한 자료 > 통계자료 > 등록된 자료

자료등록의 통계표 등록을 마치면, 이용자가 등록한 자료들의 목록이 나타나며, 등록된 자료 중 URL생성을 원하는 자료의 (1)**URL생성** 버튼을 누릅니다. (2)**통계표조회** 버튼을 클릭하면 해당 자료의 통계표를 볼 수 있습니다.

![등록된 자료 화면](../images/36-1.png)

마이페이지 > 등록한 자료 > 통계자료 > 등록된 자료 > 삭제

(1)버튼을 클릭한 후 하단에 조회되는 사용자 생성 URL 목록을 (2)**삭제**할 수 있습니다.

![등록된 자료 삭제](../images/36-2.png)

#### URL생성

마이페이지 > 등록한 자료 > 통계자료 > 등록된 자료 > 생성

URL생성 단계에서는 URL생성 조건 설정의 '활용 자료명', '분류/항목선택'을 입력 후 (1)**URL생성** 버튼을 누르면 URL생성 상세조건 화면으로 이동 후 URL이 하단에 생성됩니다. URL생성 상세조건 화면에서 상세설정 후 (2)**URL보기**, 결과값보기 버튼을 클릭하여 페이지 하단에서 결과를 확인할 수 있고, (3)**URL복사** 버튼을 누르면 생성된 URL이 클립보드에 복사됩니다.

![URL생성 조건 설정](../images/37-1.png)

![URL생성 결과](../images/38-1.png)

---

## JSON 방식

### 호출 URL

```
https://kosis.kr/openapi/statisticsData.do
```

### 입력 변수 (자료등록 방법)

| 항목명(영문) | | 변수타입 | 항목설명 | 비고 |
|---|---|---|---|---|
| `apiKey` | | String | 발급된 인증키 | 필수 |
| `userStatsId` | | String | 사용자 등록 통계표 | 필수 |
| `prdSe` | | String | 수록주기 | 필수 |
| 시점기준 | `startPrdDe` | String | 시작수록시점 | 선택 (시점기준 또는 최신자료기준 택1) |
| | `endPrdDe` | String | 종료수록시점 | |
| 최신자료기준 | `newEstPrdCnt` | String | 최근수록시점 개수 | |
| | `prdInterval` | String | 수록시점 간격 | |
| `format` | | String | 결과 유형 (`json`, `sdmx`) | 필수 |
| `content` | | String | 헤더 유형 (`html`, `json`) | 선택 |

### 입력 변수 (통계표선택 방법)

| 항목명(영문) | | 변수타입 | 항목설명 | 비고 |
|---|---|---|---|---|
| `apiKey` | | String | 발급된 인증키 | 필수 |
| `orgId` | | String | 기관 ID | 필수 |
| `tblId` | | String | 통계표 ID | 필수 |
| `objL1` | | String | 분류1(첫번째 분류코드) | 필수 |
| `objL2` ~ `objL8` | | String | 분류2(두번째 분류코드) ~ 분류8(여덟째 분류코드) | 선택 |
| `itmId` | | String | 항목 | 필수 |
| `prdSe` | | String | 수록주기 | 필수 |
| 시점기준 | `startPrdDe` | String | 시작수록시점 | 선택 (시점기준 또는 최신자료기준 택1) |
| | `endPrdDe` | String | 종료수록시점 | |
| 최신자료기준 | `newEstPrdCnt` | String | 최근수록시점 개수 | |
| | `prdInterval` | String | 수록시점 간격 | |
| `format` | | String | 결과 유형 (`json`, `sdmx`) | 필수 |

### 출력 변수

| 항목명(영문) | 항목설명 | 형식 | 비고 |
|---|---|---|---|
| `ORG_ID` | 기관코드 | VARCHAR2(40) | |
| `TBL_ID` | 통계표ID | VARCHAR2(40) | |
| `TBL_NM` | 통계표명 | VARCHAR2(300) | |
| `C1` ~ `C8` | 분류값 ID1 ~ 분류값 ID8 | VARCHAR2(40) | 2~8 분류값은 없을 경우 생략 |
| `C1_OBJ_NM` ~ `C8_OBJ_NM` | 분류명1 ~ 분류명8 | VARCHAR2(3000) | 2~8 분류값은 없을 경우 생략 |
| `C1_OBJ_NM_ENG` ~ `C8_OBJ_NM_ENG` | 분류 영문명1 ~ 분류 영문명8 | VARCHAR2(3000) | 2~8 분류값은 없을 경우 생략 |
| `C1_NM` ~ `C8_NM` | 분류값 명1 ~ 분류값 명8 | VARCHAR2(3000) | 2~8 분류값은 없을 경우 생략 |
| `C1_NM_ENG` ~ `C8_NM_ENG` | 분류값 영문명1 ~ 분류값 영문명8 | VARCHAR2(3000) | 2~8 분류값은 없을 경우 생략 |
| `ITM_ID` | 항목 ID | VARCHAR2(40) | |
| `ITM_NM` | 항목명 | VARCHAR2(3000) | |
| `ITM_NM_ENG` | 항목영문명 | VARCHAR2(3000) | |
| `UNIT_ID` | 단위ID | VARCHAR2(40) | |
| `UNIT_NM` | 단위명 | VARCHAR2(1000) | |
| `UNIT_NM_ENG` | 단위영문명 | VARCHAR2(1000) | |
| `PRD_SE` | 수록주기 | VARCHAR2(20) | |
| `PRD_DE` | 수록시점 | VARCHAR2(8) | |
| `DT` | 수치값 | VARCHAR2(100) | |
| `LST_CHN_DE` | 최종수정일 | VARCHAR2(8) | |

> **참고**: 2~8 분류값은 없을 경우 생략됩니다.

### 요청 예시 (통계표선택 방법)

```
https://kosis.kr/openapi/Param/statisticsParameterData.do?method=getList&apiKey={인증키}&orgId=101&tblId=DT_1B08024&objL1=ALL&objL2=&objL3=&objL4=&objL5=&objL6=&objL7=&objL8=&itmId=T+&format=json&prdSe=Y&startPrdDe=2020&endPrdDe=2022
```

---

## SDMX(DSD) 방식

### 호출 URL

```
https://kosis.kr/openapi/statisticsData.do
```

### 입력 변수 (자료등록 방법)

| 항목명(영문) | 변수타입 | 항목설명 | 비고 |
|---|---|---|---|
| `apiKey` | String | 발급된 인증키 | 필수 |
| `userStatsId` | String | 사용자 등록 통계표 | 필수 |
| `type` | String | SDMX의 유형 (`DSD`, `Generic`, `StructureSpecific`) | 필수 |
| `format` | String | 결과 유형 (`json`, `sdmx`) | 필수 |
| `version` | String | 결과값 구분 | 선택 (생략시 구버전으로 데이터 출력) |

### 입력 변수 (통계표선택 방법)

| 항목명(영문) | | 변수타입 | 항목설명 | 비고 |
|---|---|---|---|---|
| `apiKey` | | String | 발급된 인증키 | 필수 |
| `orgId` | | String | 기관 ID | 필수 |
| `tblId` | | String | 통계표 ID | 필수 |
| `objL2` ~ `objL8` | | String | 분류2(두번째 분류코드) ~ 분류8(여덟째 분류코드) | 선택 |
| `itmId` | | String | 항목 | 필수 |
| `type` | | String | SDMX의 유형 (`DSD`, `Generic`, `StructureSpecific`) | 필수 |
| `prdSe` | | String | 수록주기 | 필수 |
| 시점기준 | `startPrdDe` | String | 시작수록시점 | 선택 (시점기준 또는 최신자료기준 택1) |
| | `endPrdDe` | String | 종료수록시점 | |
| 최신자료기준 | `newEstPrdCnt` | String | 최근수록시점 개수 | |
| | `prdInterval` | String | 수록시점 간격 | |
| `format` | | String | 결과 유형 (`json`, `sdmx`) | 필수 |
| `version` | | String | 결과값 구분 | 선택 (생략시 구버전으로 데이터 출력) |

### DSD 출력 변수

| 구분 | | 항목명 | | 항목설명 |
|---|---|---|---|---|
| Header | | Id | | 기관코드_통계표ID |
| Header | | Name | | 통계표명 |
| Header | | Prepared | | 전송시간 |
| Header | Sender | Id | | 전송기관 |
| Header | Sender | Name | | 전송기관명 |
| Header | Sender > Contact | Department | | 담당부서 |
| Header | Sender > Contact | Telephone | | 담당부서 연락처 |
| Header | | Source | | 출처 |
| Codelist | Codelist | Id | | 코드리스트ID |
| Codelist | Codelist | Name | | 코드리스트명 |
| Codelist | Codelist | Description | | 코드리스트영문명 |
| Codelist | Codelist > Code | Id | | 코드ID |
| Codelist | Codelist > Code | Name | | 코드명 |
| Concepts | ConceptsScheme | Id | | 컨셉스키마ID |
| Concepts | ConceptsScheme | Name | | 컨셉스키마명 |
| Concepts | ConceptsScheme | Description | | 컨셉스키마영문명 |
| Concepts | ConceptsScheme > Concept | Id | | 컨셉ID |
| Concepts | ConceptsScheme > Concept | Name | | 컨셉명 |
| Concepts | ConceptsScheme > Concept | Description | | 컨셉영문명 |
| DataStructures | DataStructure | Id | | 통계표ID |
| DataStructures | DataStructure | Name | | 통계표명 |
| DataStructures | DataStructureComponents > Dimension | Id | | 디멘전Id |
| DataStructures | DataStructureComponents > Dimension | conceptIdentity > Id | | 컨셉객체Id |

---

## SDMX(Generic) 방식

### 호출 URL

```
https://kosis.kr/openapi/statisticsData.do
```

### 입력 변수 (자료등록 방법)

| 항목명(영문) | | 변수타입 | 항목설명 | 비고 |
|---|---|---|---|---|
| `apiKey` | | String | 발급된 인증키 | 필수 |
| `userStatsId` | | String | 사용자 등록 통계표 | 필수 |
| `type` | | String | SDMX의 유형 (`DSD`, `Generic`, `StructureSpecific`) | 필수 |
| `prdSe` | | String | 수록주기 | 필수 |
| 시점기준 | `startPrdDe` | String | 시작수록시점 | 선택 (시점기준 또는 최신자료기준 택1) |
| | `endPrdDe` | String | 종료수록시점 | |
| 최신자료기준 | `newEstPrdCnt` | String | 최근수록시점 개수 | |
| | `prdInterval` | String | 수록시점 간격 | |
| `format` | | String | 결과 유형 (`json`, `sdmx`) | 필수 |
| `version` | | String | 결과값 구분 | 선택 (생략시 구버전으로 데이터 출력) |

### 입력 변수 (통계표선택 방법)

| 항목명(영문) | | 변수타입 | 항목설명 | 비고 |
|---|---|---|---|---|
| `apiKey` | | String | 발급된 인증키 | 필수 |
| `orgId` | | String | 기관 ID | 필수 |
| `tblId` | | String | 통계표 ID | 필수 |
| `objL2` ~ `objL8` | | String | 분류2(두번째 분류코드) ~ 분류8(여덟째 분류코드) | 선택 |
| `itmId` | | String | 항목 | 필수 |
| `type` | | String | SDMX의 유형 (`DSD`, `Generic`, `StructureSpecific`) | 필수 |
| `prdSe` | | String | 수록주기 | 필수 |
| 시점기준 | `startPrdDe` | String | 시작수록시점 | 선택 (시점기준 또는 최신자료기준 택1) |
| | `endPrdDe` | String | 종료수록시점 | |
| 최신자료기준 | `newEstPrdCnt` | String | 최근수록시점 개수 | |
| | `prdInterval` | String | 수록시점 간격 | |
| `format` | | String | 결과 유형 (`json`, `sdmx`) | 필수 |
| `version` | | String | 결과값 구분 | 선택 (생략시 구버전으로 데이터 출력) |

### Generic 출력 변수

| 구분 | | 항목명 | 항목설명 |
|---|---|---|---|
| Header | | ID | 기관코드_통계표ID |
| Header | | Name | 통계표명 |
| Header | | Prepared | 전송시간 |
| Header | Sender | Id | 전송기관 |
| Header | Sender | Name | 전송기관명 |
| Header | Sender > Contact | Department | 담당부서 |
| Header | Sender > Contact | Telephone | 담당부서 연락처 |
| Header | | Source | 출처 |
| Series | SeriesKey > Value | Id | 시리즈키ID |
| Series | SeriesKey > Value | value | 시리즈키값 |
| Series | SeriesKey > Value | UNIT | 단위 |
| Series | Obs > ObsDimension | Value | 시점 |
| Series | Obs > ObsValue | Value | 수치자료값 |
| Series | Obs > LstChnDe | Value | 최종수정일 |

---

## SDMX(StructureSpecific) 방식

입력 변수는 Generic과 동일하며, 출력 형태만 다릅니다. StructureSpecific 형식에서는 각 Obs 요소의 속성으로 데이터가 표현됩니다.
