# 통계주요지표 API

지표 Open API 서비스를 이용하기 위한 JSON, XML 기반의 데이터형식, 요청변수, 반환되는 코드값을 제공합니다.

## 특징

- 자료 제공형태: XML, JSON

## 서비스 활용

### URL생성

서비스선택, 상세기능선택 후 URL생성/URL복사를 통해 API 호출 URL을 생성할 수 있습니다.

![통계주요지표 URL생성 화면](../images/149-1.png)

## 활용방법

### 1. 지표 고유번호별 설명자료조회

**URL**

```
http://kosis.kr/openapi/pkNumberService.do?method=getList&service=1&serviceDetail=pkAll
```

**입력변수**

| 항목명 | 설명 | 비고 |
|---|---|---|
| `apiKey` | 발급된 인증키 | 필수 |
| `jipyoId` | 지표 고유번호 | 필수 |
| `pageNo` | 페이지 번호 | 선택 (default: 1) |
| `numOfRows` | 한 페이지 결과 수 | 선택 (default: 10) |
| `format` | 데이터 형식 (`json` 또는 `xml`) | 필수 |
| `content` | 내용 | 선택 |

**출력변수**

| 항목명 | 데이터타입 | 설명 |
|---|---|---|
| `statJipyoId` | NUMBER(20) | 통계지표 고유번호 |
| `statJipyoNm` | VARCHAR2(300) | 통계지표명 |
| `jipyoExplan` | VARCHAR2(100) | 지표설명 |
| `jipyoExplan1` | CLOB | 지표설명 상세 |

---

### 2. 지표명별 설명자료조회

**URL**

```
http://kosis.kr/openapi/indExpService.do?method=getList&service=2&serviceDetail=indAll
```

**입력변수**

| 항목명 | 설명 | 비고 |
|---|---|---|
| `apiKey` | 발급된 인증키 | 필수 |
| `jipyoNm` | 지표명 | 필수 |
| `pageNo` | 페이지 번호 | 선택 |
| `numOfRows` | 한 페이지 결과 수 | 선택 |
| `format` | 데이터 형식 (`json` 또는 `xml`) | 필수 |
| `content` | 내용 | 선택 |

**출력변수**

| 항목명 | 데이터타입 | 설명 |
|---|---|---|
| `statJipyoId` | NUMBER(20) | 통계지표 고유번호 |
| `statJipyoNm` | VARCHAR2(300) | 통계지표명 |
| `jipyoExplan` | VARCHAR2(100) | 지표설명 |
| `jipyoExplan1` | CLOB | 지표설명 상세 |

---

### 3. 목록별 지표조회

**URL**

```
http://kosis.kr/openapi/indiListService.do?method=getList&service=3
```

**입력변수**

| 항목명 | 설명 | 비고 |
|---|---|---|
| `apiKey` | 발급된 인증키 | 필수 |
| `listId` | 목록 ID | 필수 |
| `pageNo` | 페이지 번호 | 선택 |
| `numOfRows` | 한 페이지 결과 수 | 선택 |
| `format` | 데이터 형식 (`json` 또는 `xml`) | 필수 |
| `content` | 내용 | 선택 |

**출력변수**

| 항목명 | 데이터타입 | 설명 |
|---|---|---|
| `listId` | VARCHAR2(40) | 목록 ID |
| `listNm` | VARCHAR2(300) | 목록명 |
| `statJipyoId` | NUMBER(20) | 통계지표 고유번호 |
| `statJipyoNm` | VARCHAR2(300) | 통계지표명 |
| `unit` | VARCHAR2(200) | 단위 |
| `areaTypeName` | VARCHAR2(10) | 지역구분명 |
| `prdSeName` | VARCHAR2(10) | 수록주기명 |
| `strtPrdDe` | VARCHAR2(8) | 수록시작시점 |
| `endPrdDe` | VARCHAR2(8) | 수록종료시점 |
| `m` | NUMBER(5) | 수록시점개수 |
| `listSn1` | NUMBER(22) | 목록순번1 |
| `listSn2` | NUMBER(22) | 목록순번2 |
| `prdDe` | VARCHAR2(100) | 시점 |
| `repJipyoId` | NUMBER(20) | 대표지표 고유번호 |
| `repJipyoNm` | VARCHAR2(300) | 대표지표명 |
| `repJipyoUrl` | VARCHAR2(3000) | 대표지표 URL |
| `explainUrl` | VARCHAR2(3000) | 설명자료 URL |

---

### 4. 지표명별 목록조회

**URL**

```
http://kosis.kr/openapi/indListSearchRequest.do?method=getList&service=4&serviceDetail=indList
```

**입력변수**

| 항목명 | 설명 | 비고 |
|---|---|---|
| `apiKey` | 발급된 인증키 | 필수 |
| `jipyoNm` | 지표명 | 필수 |
| `pageNo` | 페이지 번호 | 선택 |
| `numOfRows` | 한 페이지 결과 수 | 선택 |
| `format` | 데이터 형식 (`json` 또는 `xml`) | 필수 |
| `content` | 내용 | 선택 |

**출력변수**

| 항목명 | 데이터타입 | 설명 |
|---|---|---|
| `statJipyoId` | NUMBER(20) | 통계지표 고유번호 |
| `statJipyoNm` | VARCHAR2(300) | 통계지표명 |
| `unit` | VARCHAR2(200) | 단위 |
| `areaTypeName` | VARCHAR2(10) | 지역구분명 |
| `prdSeName` | VARCHAR2(10) | 수록주기명 |
| `strtPrdDe` | VARCHAR2(8) | 수록시작시점 |
| `endPrdDe` | VARCHAR2(8) | 수록종료시점 |
| `m` | NUMBER(5) | 수록시점개수 |
| `prdDe` | VARCHAR2(100) | 시점 |

---

### 5. 고유번호별 목록조회

**URL**

```
http://kosis.kr/openapi/indListSearchRequest.do?method=getList&service=4&serviceDetail=indList
```

**입력변수**

| 항목명 | 설명 | 비고 |
|---|---|---|
| `apiKey` | 발급된 인증키 | 필수 |
| `jipyoId` | 지표 고유번호 | 필수 |
| `pageNo` | 페이지 번호 | 선택 |
| `numOfRows` | 한 페이지 결과 수 | 선택 |
| `format` | 데이터 형식 (`json` 또는 `xml`) | 필수 |
| `content` | 내용 | 선택 |

**출력변수**

| 항목명 | 데이터타입 | 설명 |
|---|---|---|
| `statJipyoId` | NUMBER(20) | 통계지표 고유번호 |
| `statJipyoNm` | VARCHAR2(300) | 통계지표명 |
| `unit` | VARCHAR2(200) | 단위 |
| `areaTypeName` | VARCHAR2(10) | 지역구분명 |
| `prdSeName` | VARCHAR2(10) | 수록주기명 |
| `strtPrdDe` | VARCHAR2(8) | 수록시작시점 |
| `endPrdDe` | VARCHAR2(8) | 수록종료시점 |
| `m` | NUMBER(5) | 수록시점개수 |
| `prdDe` | VARCHAR2(100) | 시점 |

---

### 6. 고유번호별 지표 상세조회

**URL**

```
http://kosis.kr/openapi/indIdDetailSearchRequest.do?method=getList&service=4&serviceDetail=indIdDetail
```

**입력변수**

| 항목명 | 설명 | 비고 |
|---|---|---|
| `apiKey` | 발급된 인증키 | 필수 |
| `jipyoId` | 지표 고유번호 | 필수 |
| `startPrdDe` | 시작 수록시점 | 선택 |
| `endPrdDe` | 종료 수록시점 | 선택 |
| `rn` | 행 번호 | 선택 |
| `srvRn` | 서비스 행 번호 | 선택 |
| `pageNo` | 페이지 번호 | 선택 |
| `numOfRows` | 한 페이지 결과 수 | 선택 |
| `format` | 데이터 형식 (`json` 또는 `xml`) | 필수 |
| `content` | 내용 | 선택 |

**출력변수**

| 항목명 | 데이터타입 | 설명 |
|---|---|---|
| `statJipyoId` | NUMBER(20) | 통계지표 고유번호 |
| `statJipyoNm` | VARCHAR2(300) | 통계지표명 |
| `prdSe` | VARCHAR2(20) | 수록주기 |
| `prdDe` | VARCHAR2(8) | 시점 |
| `itmNm` | VARCHAR2(300) | 항목명 |
| `val` | NUMBER(25,10) | 통계수치 |

---

### 7. 수록주기별 목록조회

**URL**

```
http://kosis.kr/openapi/prListSearchRequest.do?method=getList&service=4&serviceDetail=prList
```

**입력변수**

| 항목명 | 설명 | 비고 |
|---|---|---|
| `apiKey` | 발급된 인증키 | 필수 |
| `prdSe` | 수록주기 | 필수 |
| `pageNo` | 페이지 번호 | 선택 |
| `numOfRows` | 한 페이지 결과 수 | 선택 |
| `format` | 데이터 형식 (`json` 또는 `xml`) | 필수 |
| `content` | 내용 | 선택 |

**출력변수**

| 항목명 | 데이터타입 | 설명 |
|---|---|---|
| `statJipyoId` | NUMBER(20) | 통계지표 고유번호 |
| `statJipyoNm` | VARCHAR2(300) | 통계지표명 |
| `unit` | VARCHAR2(200) | 단위 |
| `areaTypeName` | VARCHAR2(10) | 지역구분명 |
| `prdSeName` | VARCHAR2(10) | 수록주기명 |
| `strtPrdDe` | VARCHAR2(8) | 수록시작시점 |
| `endPrdDe` | VARCHAR2(8) | 수록종료시점 |
| `m` | NUMBER(5) | 수록시점개수 |
| `prdDe` | VARCHAR2(100) | 시점 |

---

### 8. 지표명별 상세조회

**URL**

```
http://kosis.kr/openapi/indDetailSearchRequest.do?method=getList&service=4&serviceDetail=indDetail
```

**입력변수**

| 항목명 | 설명 | 비고 |
|---|---|---|
| `apiKey` | 발급된 인증키 | 필수 |
| `jipyoNm` | 지표명 | 필수 |
| `startPrdDe` | 시작 수록시점 | 선택 |
| `endPrdDe` | 종료 수록시점 | 선택 |
| `rn` | 행 번호 | 선택 |
| `srvRn` | 서비스 행 번호 | 선택 |
| `pageNo` | 페이지 번호 | 선택 |
| `numOfRows` | 한 페이지 결과 수 | 선택 |
| `format` | 데이터 형식 (`json` 또는 `xml`) | 필수 |
| `content` | 내용 | 선택 |

**출력변수**

| 항목명 | 데이터타입 | 설명 |
|---|---|---|
| `statJipyoId` | NUMBER(20) | 통계지표 고유번호 |
| `statJipyoNm` | VARCHAR2(300) | 통계지표명 |
| `prdSe` | VARCHAR2(20) | 수록주기 |
| `prdDe` | VARCHAR2(8) | 시점 |
| `itmNm` | VARCHAR2(300) | 항목명 |
| `val` | NUMBER(25,10) | 통계수치 |
