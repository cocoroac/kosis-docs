# KOSIS 공유서비스(OpenAPI) 개발가이드

> 통계청 국가통계포털(KOSIS) OpenAPI 개발가이드를 AI 접근성을 높이기 위해 마크다운으로 재구성한 문서입니다.

## 개요

KOSIS 공유서비스는 외부(기관, 개인)에서 국가통계포털(KOSIS)의 통계정보를 서비스 또는 컨텐츠 개발에 활용할 수 있도록 인터페이스(API)를 제공하는 서비스입니다.

## 제공 서비스

| 서비스 | 설명 | 제공 형태 |
|---|---|---|
| [통계목록](docs/api/01-statistics-list.md) | 통계표 목록구성 정보 제공 | JSON, SDMX |
| [통계자료](docs/api/02-statistics-data.md) | 약 7만여개 통계표의 수치자료 및 메타정보 | JSON, SDMX |
| [대용량 통계자료](docs/api/03-bulk-data.md) | 통계자료와 동일하나 대량의 자료를 한번에 제공 | XLS, SDMX |
| [통계설명](docs/api/04-statistics-description.md) | 통계조사에 대한 상세 설명자료 | JSON, XML |
| [메타자료](docs/api/05-metadata.md) | 통계자료에 대한 메타자료 제공 | JSON, XML |
| [KOSIS통합검색](docs/api/06-integrated-search.md) | 통계표 목록구성 정보 통합검색 | JSON |
| [통계주요지표](docs/api/07-key-indicators.md) | 주요 통계지표 정보 제공 | JSON, XML |

## 시작하기

1. [개요 및 서비스 소개](docs/01-overview.md)
2. [시작하기 (회원가입, 인증키 발급)](docs/02-getting-started.md)

## API 레퍼런스

- [통계목록 API](docs/api/01-statistics-list.md)
- [통계자료 API](docs/api/02-statistics-data.md)
- [대용량 통계자료 API](docs/api/03-bulk-data.md)
- [통계설명 API](docs/api/04-statistics-description.md)
- [메타자료 API](docs/api/05-metadata.md)
- [KOSIS통합검색 API](docs/api/06-integrated-search.md)
- [통계주요지표 API](docs/api/07-key-indicators.md)

## 예제 코드

- [Python 예제](docs/examples/python.md)
- [R 예제](docs/examples/r.md)
- [JavaScript (JSP) 예제](docs/examples/javascript.md)

## 참고자료

- [에러 코드](docs/reference/error-codes.md)
- [SDMX 포맷 가이드](docs/reference/sdmx.md)

## 원본 문서

- 통계청 KOSIS 공유서비스(OpenAPI) 개발가이드 v1.0
- 원본 PDF: `openApi_manual_v1.0.pdf`

## 라이선스

본 문서는 통계청의 KOSIS 공유서비스 개발가이드를 기반으로 재구성되었습니다.
통계자료와 대용량 통계자료는 국제통계 등 라이선스 제약에 해당되는 자료는 서비스 제외됩니다.
