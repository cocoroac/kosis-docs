# 대용량 통계자료 API

통계표의 수치자료 및 메타정보를 제공하는 OpenAPI로, 통계표 전체, 분류 전체(일부), 항목 전체(일부)를 선택적으로 요청할 수 있습니다.

## 특징

- 통계표의 수치자료를 다중계열, 여러시점으로 제공
- 통계표의 수록정보, 분류/항목, 출처, 단위 등 메타정보 제공
- 자료 제공형태: SDMX(DSD, Generic, StructureSpecific), CSV

## 서비스 활용

### 자료등록

개발가이드 > 대용량 통계자료 > URL생성 > 자료등록

'작성기관', '통계조사명', '통계표명' 등을 입력하여 사용하고자 하는 자료를 조회한 뒤 조회결과에서 (1)사용여부 항목을 선택하고 (2)통계표 등록 버튼을 누릅니다. (3)통계표조회 버튼을 클릭하면 해당 자료의 통계표를 볼 수 있습니다.

![자료등록 화면](../images/102-1.png)

### 등록된 자료

마이페이지 > 등록한 자료 > 대용량통계자료

자료등록의 통계표 등록을 마치고 등록된 자료 탭을 클릭하면, 이용자가 등록한 자료들의 목록이 나타나며, 등록된 자료 중 URL생성을 원하는 자료의 (1)URL 생성 버튼을 누릅니다. (2)통계표조회 버튼을 클릭하면 해당 자료의 통계표를 볼 수 있습니다.

![등록된 자료 화면](../images/103-1.png)

마이페이지 > 등록한 자료 > 대용량통계자료 > 삭제

(1)버튼을 클릭한 후 하단에 조회되는 사용자 생성 URL 목록을 (2)삭제할 수 있습니다.

![등록된 자료 삭제](../images/103-2.png)

### URL생성

개발가이드 > 통계자료 > 자료등록 URL생성 > 등록된 자료 > URL 생성

URL생성 단계에서는 URL생성 조건 설정의 '활용 자료명', '분류/항목선택'을 입력 후 (1)URL생성 버튼을 누르면 URL생성 상세조건 화면으로 이동 후 URL이 하단에 생성됩니다. URL생성 상세조건 화면에서 상세설정 후 (2)URL보기, 결과값보기 버튼을 클릭하여 페이지 하단에서 결과를 확인할 수 있고, (3)URL복사 버튼을 누르면 생성된 URL이 클립보드에 복사됩니다.

![URL생성 조건 설정](../images/104-1.png)

![URL생성 결과](../images/105-1.png)

## 활용방법

### SDMX(DSD)

#### 호출 URL

```
http://kosis.kr/openapi/statisticsBigData.do
```

#### 입력 변수

| 항목명(영문) | 변수타입 | 항목설명 | 비고 |
| --- | --- | --- | --- |
| apiKey | String | 발급된 인증키 | 필수 |
| userStatsId | String | 사용자 등록 통계표 | 필수 |
| type | String | SDMX의 유형(DSD, Generic, StructureSpecific) | 필수 |
| format | String | 결과 유형(json, sdmx) | 필수 |
| version | String | 결과값 구분 | 생략시 구버전으로 데이터 출력 |

#### 출력 변수

| 구분 | 항목명(영문) | | | 항목설명 |
| --- | --- | --- | --- | --- |
| Header | ID | | | 기관코드_통계표ID |
| | Name | | | 통계표명 |
| | Prepared | | | 전송시간 |
| | Sender | Id | | 전송기관 |
| | | Name | | 전송기관명 |
| | | Contact | Department | 담당부서 |
| | | | Telephone | 담당부서 연락처 |
| | Source | | | 출처 |
| Codelist > Codelist | Id | | | 코드리스트ID |
| | Name | | | 코드리스트명 |
| | Description | | | 코드리스트영문명 |
| | Code | Id | | 코드ID |
| | | Name | | 코드명 |
| Concepts > ConceptsScheme | Id | | | 컨셉스키마ID |
| | Name | | | 컨셉스키마명 |
| | Description | | | 컨셉스키마영문명 |
| | concept | Id | | 컨셉ID |
| | | Name | | 컨셉명 |
| | | Description | | 컨셉영문명 |
| DataStructures > DataStructure | Id | | | 통계표ID |
| | Name | | | 통계표명 |
| | DataStructureComponents > Dimension | Id | | 디멘전Id |
| | | ConceptIdentity | Id | Id |

---

### SDMX(Generic)

#### 호출 URL

```
http://kosis.kr/openapi/statisticsBigData.do
```

#### 입력 변수

| 항목명(영문) | | 변수타입 | 항목설명 | 비고 |
| --- | --- | --- | --- | --- |
| apiKey | | String | 발급된 인증키 | 필수 |
| userStatsId | | String | 사용자 등록 통계표 | 필수 |
| type | | String | SDMX의 유형(DSD, Generic, StructureSpecific) | 필수 |
| prdSe | | String | 수록주기 | 필수 |
| 시점기준 | startPrdDe | String | 시작수록시점 | 선택 (시점기준 또는 최신자료기준 택1) |
| | endPrdDe | String | 종료수록시점 | |
| 최신자료 | newEstPrdCnt | String | 최근수록시점 개수 | |
| 기준 | prdInterval | String | 수록시점 간격 | |
| format | | String | 결과 유형(json, sdmx) | 필수 |
| version | | String | 결과값 구분 | 생략시 구버전으로 데이터 출력 |

#### 출력 변수

| 구분 | 항목명(영문) | | | 항목설명 |
| --- | --- | --- | --- | --- |
| Header | ID | | | 기관코드_통계표ID |
| | Name | | | 통계표명 |
| | Prepared | | | 전송시간 |
| | Sender | Id | | 전송기관 |
| | | Name | | 전송기관명 |
| | | Contact | Department | 담당부서 |
| | | | Telephone | 담당부서 연락처 |
| | Source | | | 출처 |
| Series | SeriesKey > Value | Id | | 시리즈키ID |
| | | value | | 시리즈키값 |
| | Obs | ObsDimension | Value | 시점 |
| | | ObsValue | Value | 수치자료값 |

---

### SDMX(StructureSpecific)

#### 호출 URL

```
http://kosis.kr/openapi/statisticsBigData.do
```

#### 입력 변수

| 항목명(영문) | | 변수타입 | 항목설명 | 비고 |
| --- | --- | --- | --- | --- |
| apiKey | | String | 발급된 인증키 | 필수 |
| userStatsId | | String | 사용자 등록 통계표 | 필수 |
| type | | String | SDMX의 유형(DSD, Generic, StructureSpecific) | 필수 |
| prdSe | | String | 수록주기 | 필수 |
| 시점기준 | startPrdDe | String | 시작수록시점 | 선택 (시점기준 또는 최신자료기준 택1) |
| | endPrdDe | String | 종료수록시점 | |
| 최신자료 | newEstPrdCnt | String | 최근수록시점 개수 | |
| 기준 | prdInterval | String | 수록시점 간격 | |
| format | | String | 결과 유형(json, sdmx) | 필수 |
| version | | String | 결과값 구분 | 생략시 구버전으로 데이터 출력 |

#### 출력 변수

| 구분 | 항목명(영문) | | | 항목설명 |
| --- | --- | --- | --- | --- |
| Header | ID | | | 기관코드_통계표ID |
| | Name | | | 통계표명 |
| | Prepared | | | 전송시간 |
| | Sender | Id | | 전송기관 |
| | | Name | | 전송기관명 |
| | | Contact | Department | 담당부서 |
| | | | Telephone | 담당부서 연락처 |
| | Source | | | 출처 |
| Series | UNIT | | | 단위 |
| | ITEM | | | 항목 |
| | FREQ | | | 주기 |
| | 분류 | | | 분류 |
| | Obs | ObsDimension | Value | 시점 |
| | | ObsValue | Value | 수치자료값 |

---

### XLS

#### 호출 URL

```
http://kosis.kr/openapi/statisticsBigData.do
```

#### 입력 변수

| 항목명(영문) | | 변수타입 | 항목설명 | 비고 |
| --- | --- | --- | --- | --- |
| apiKey | | String | 발급된 인증키 | 필수 |
| userStatsId | | String | 사용자 등록 통계표 | 필수 |
| prdSe | | String | 수록주기 | 필수 |
| 시점기준 | startPrdDe | String | 시작수록시점 | 선택 (시점기준 또는 최신자료기준 택1) |
| | endPrdDe | String | 종료수록시점 | |
| 최신자료기준 | newEstPrdCnt | String | 최근수록시점 개수 | |
| | prdInterval | String | 수록시점 간격 | |
| format | | String | 결과 유형(json, sdmx) | 필수 |

#### 출력 결과 예시

![XLS 출력 결과](../images/109-1.png)
