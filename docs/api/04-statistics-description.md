# 통계설명 API

통계조사에 대한 설명자료 제공을 위한 OpenAPI

## 특징

- 자료 제공형태: XML, JSON

## 서비스 활용

### URL생성

통계조사, 설명항목, 설명자료를 선택한 후 URL복사 또는 결과값보기를 통해 URL을 생성합니다.

![통계설명 URL생성 화면](../images/110-1.png)

## JSON 활용방법

### 호출 URL

```
http://kosis.kr/openapi/statisticsExplData.do
```

### 입력 변수

| 항목명(영문) | 변수타입 | 항목설명 | 비고 |
|---|---|---|---|
| `apiKey` | String | 발급된 인증키 | 필수 |
| `statId` | String | 통계조사 ID. orgId(기관ID) + tblId(통계표ID) 로도 가능 | 필수 |
| `metaItm` | String | 요청 항목 (아래 표 참고) | 필수 |
| `format` | String | 결과 유형 (JSON, SDMX) | 필수 |
| `content` | String | 콘텐츠 유형 (html, json) | 선택 |

### metaItm 요청 항목

| 설명항목 | 요청값 |
|---|---|
| 전체 | All |
| 조사명 | statsNm |
| 작성유형 | statsKind |
| 통계종류 | statsEnd |
| 계속여부 | statsContinue |
| 법적근거 | basisLaw |
| 조사목적 | writingPurps |
| 조사기간 | examinPd |
| 조사주기 | statsPeriod |
| 조사체계 | writingSystem |
| 연락처 | writingTel |
| 통계(활용)분야실태 | statsField |
| 조사대상범위 | examinObjrange |
| 조사대상지역 | examinObjArea |
| 조사단위및조사대상규모 | josaUnit |
| 적용분류 | applyGroup |
| 조사항목 | josaItm |
| 공표주기 | pubPeriod |
| 공표범위 | pubExtent |
| 공표시기 | pubDate |
| 공표방법및URL | publictMth |
| 조사대상기간및조사기준시점 | examinTrgetPd |
| 자료이용시유의사항 | dataUserNote |
| 주요용어해설 | mainTermExpl |
| 자료수집방법 | dataCollectMth |
| 조사연혁 | examinHistory |
| 승인번호 | confmNo |
| 승인일자 | confmDt |

### 출력 변수

| 항목명(영문) | 변수타입 |
|---|---|
| `statsNm` | VARCHAR2(4000) |
| `statsKind` | VARCHAR2(4000) |
| `statsEnd` | VARCHAR2(4000) |
| `statsContinue` | VARCHAR2(4000) |
| `basisLaw` | VARCHAR2(4000) |
| `writingPurps` | VARCHAR2(4000) |
| `examinPd` | VARCHAR2(4000) |
| `statsPeriod` | VARCHAR2(4000) |
| `writingSystem` | VARCHAR2(4000) |
| `writingTel` | VARCHAR2(8000) |
| `statsField` | VARCHAR2(4000) |
| `examinObjrange` | VARCHAR2(4000) |
| `examinObjArea` | VARCHAR2(4000) |
| `josaUnit` | VARCHAR2(4000) |
| `applyGroup` | VARCHAR2(4000) |
| `josaItm` | VARCHAR2(4000) |
| `pubPeriod` | VARCHAR2(4000) |
| `pubExtent` | VARCHAR2(4000) |
| `pubDate` | VARCHAR2(4000) |
| `publictMth` | VARCHAR2(4000) |
| `examinTrgetPd` | VARCHAR2(4000) |
| `dataUserNote` | VARCHAR2(4000) |
| `mainTermExpl` | VARCHAR2(4000) |
| `dataCollectMth` | VARCHAR2(4000) |
| `examinHistory` | VARCHAR2(4000) |
| `confmNo` | VARCHAR2(4000) |
| `confmDt` | VARCHAR2(4000) |

### 예제 소스 결과

| 항목명 | 결과값 |
|---|---|
| `statsNm` | 조사명 값 |
| `statsKind` | 작성유형 값 |
| `statsEnd` | 통계종류 값 |
| `statsContinue` | 계속여부 값 |
| `basisLaw` | 법적근거 값 |
| `writingPurps` | 조사목적 값 |
| `examinPd` | 조사기간 값 |
| `statsPeriod` | 조사주기 값 |
| `writingSystem` | 조사체계 값 |
| `writingTel` | 연락처 값 |
| `statsField` | 통계(활용)분야실태 값 |
| `examinObjrange` | 조사대상범위 값 |
| `examinObjArea` | 조사대상지역 값 |
| `josaUnit` | 조사단위및조사대상규모 값 |
| `applyGroup` | 적용분류 값 |
| `josaItm` | 조사항목 값 |
| `pubPeriod` | 공표주기 값 |
| `pubExtent` | 공표범위 값 |
| `pubDate` | 공표시기 값 |
| `publictMth` | 공표방법및URL 값 |
| `examinTrgetPd` | 조사대상기간및조사기준시점 값 |
| `dataUserNote` | 자료이용시유의사항 값 |
| `mainTermExpl` | 주요용어해설 값 |
| `dataCollectMth` | 자료수집방법 값 |
| `examinHistory` | 조사연혁 값 |
| `confmNo` | 승인번호 값 |
| `confmDt` | 승인일자 값 |

## XML 활용방법

### 호출 URL

```
http://kosis.kr/openapi/statisticsExplData.do
```

### 입력 변수

JSON 활용방법과 동일한 입력 변수를 사용하며, `format=xml`로 설정합니다.

| 항목명(영문) | 변수타입 | 항목설명 | 비고 |
|---|---|---|---|
| `apiKey` | String | 발급된 인증키 | 필수 |
| `statId` | String | 통계조사 ID. orgId(기관ID) + tblId(통계표ID) 로도 가능 | 필수 |
| `metaItm` | String | 요청 항목 (JSON 활용방법의 metaItm 요청 항목 표 참고) | 필수 |
| `format` | String | 결과 유형 (xml) | 필수 |
| `content` | String | 콘텐츠 유형 (html, json) | 선택 |

### 출력 변수

JSON 활용방법의 출력 변수와 동일합니다.
