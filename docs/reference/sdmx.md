# SDMX 참고

KOSIS 공유서비스 자료 제공형태 중에서 SDMX는 XML의 일종으로서 통계에 특화된 XML로 보시면 됩니다.

## SDMX란?

SDMX는 Statistical Data and Metadata eXchange의 약어로 통계작성기구(기관)간의 다양한 형태의 통계자료를 XML 기반으로 제공하여 교환과 공유를 효율적으로 지원합니다.

국제결제은행(BIS), 유럽중앙은행, 유럽통계처(Eurostat), 국제통화기금(IMF), 경제협력개발기구(OECD), UN 통계국 및 세계은행의 국제기구들로부터 후원을 받고 있습니다.

현재 Version 2.1은 2013년 1월에 ISO(국제표준화기구) 17369로 국제표준 인증을 받았으며 각 국의 통계청과 여러 국제기구에 이르기까지 사용범위가 점차 확대되고 있습니다.

SDMX 표준 및 지침, 개발도구(software), 새로운 소식 등은 현재 [sdmx.org](https://sdmx.org) 웹사이트를 통해 제공되고 있습니다.

## SDMX 파일에 대한 설명 (SDMX Version 2.1)

| 구분 | 설명 |
|---|---|
| DSD | Data Structure Definition의 약어로 통계자료에 대한 의미와 구조를 정의. 통계표를 예로 들면 통계표에 대한 설명과 통계표의 형태를 파악할 수 있는 통계표의 구성정보와 분류, 분류값, 단위, 항목에 대한 상세정보(코드 및 명칭)를 담고 있음 |
| DATA | DATA 파일은 DSD에서 정의한 구성정보에 주기, 시점에 따른 수치정보를 정의. SDMX version 2.1에서는 Generic, StructureSpecific 두 가지 포맷으로 나뉘어짐 |

### DATA 포맷 상세

- **Generic**: 데이터를 담는 XML 구성요소가 구조를 정의하는 메세지와 독립적인 형태로 이루어져 있으며 통계구성정보 및 수치정보가 각 Element(요소, 항목)로 구성되어 있어 StructureSpecific에 비해 파일 용량이 큼
- **StructureSpecific**: 데이터를 담는 XML 구성요소는 구조를 정의하는 메세지에 의존적인 형태로 이루어져 있으며 통계구성정보 및 수치정보는 하나의 Element(요소, 항목)에 Attribute(속성)로 나열되어 있어 Generic에 비해 파일 용량이 작음
