# R 예제

KOSIS OpenAPI를 R로 활용하는 예제입니다.

## 사전 준비

```r
library(httr)
library(rvest)
library(jsonlite)
library(ggplot2)
```

## 환경변수 설정

```r
# 환경변수에 사용자 key 정의
# usethis::edit_r_environ() 로 편집
v_apiKey = Sys.getenv('KOSIS_TOKEN')
```

## 통계자료 조회 (바차트)

```r
library(httr)
library(rvest)
library(jsonlite)
library(ggplot2)

rm(list = ls())  # 모든변수 초기화

v_apiKey = Sys.getenv('KOSIS_TOKEN')
baseurl <- 'https://kosis.kr/openapi/statisticsData.do'

url_page <-
  GET(
    url = baseurl,
    query = list(
      method = 'getList',
      format = 'json',
      jsonVD = 'Y',
      apiKey = v_apiKey %>% I(),
      userStatsId = 'openapisample/101/DT_1IN1502/2/1/20191106094026_1',
      prdSe = 'Y',
      newEstPrdCnt = 3,
      prdInterval = 1
    )
  )

url_page %>% content(as = 'text', encoding = 'UTF-8') %>% fromJSON() -> json

df_lists <-
  data.frame(
    C1_NM = c(json$C1_NM),
    ITM_NM = c(json$ITM_NM),
    prd_de = c(json$PRD_DE),
    dt = c(json$DT)
  )

# 바차트
ggplot(df_lists, aes(x = prd_de, y = dt, fill = prd_de)) +
  xlab("시점") + ylab("") +
  ggtitle(json$TBL_NM[1]) +
  geom_bar(stat = "identity")
```

**실행 결과:**

![바차트 예제 결과](../images/55-1.png)

## 통계자료 조회 (파이차트)

```r
library(httr)
library(rvest)
library(jsonlite)
library(ggplot2)

rm(list = ls())

v_apiKey = Sys.getenv('KOSIS_TOKEN')
baseurl <- 'https://kosis.kr/openapi/statisticsData.do'

url_page <-
  GET(
    url = baseurl,
    query = list(
      method = 'getList',
      format = 'json',
      jsonVD = 'Y',
      apiKey = v_apiKey %>% I(),
      userStatsId = 'openapisample/101/DT_1IN1502/2/1/20191106094026_1',
      prdSe = 'Y',
      newEstPrdCnt = 3,
      prdInterval = 1
    )
  )

url_page %>% content(as = 'text', encoding = 'UTF-8') %>% fromJSON() -> json

df_lists <-
  data.frame(
    C1_NM = c(json$C1_NM),
    ITM_NM = c(json$ITM_NM),
    prd_de = c(json$PRD_DE),
    dt = c(json$DT)
  )

pct <-
  round(as.numeric(df_lists$dt) / sum(as.numeric(df_lists$dt)) * 100, 1)
df_lists <- data.frame(df_lists, pct = pct)

# 파이차트
ggplot(df_lists, aes(
  x = factor(1),
  y = '',
  fill = factor(prd_de)
)) +
  geom_bar(stat = 'identity') +
  theme_void() +
  ggtitle(json$TBL_NM[1]) +
  coord_polar('y', start = 0) +
  geom_text(aes(label = paste0(round(pct, 1), '%')),
            position = position_stack(vjust = 0.5))
```

**실행 결과:**

![파이차트 예제 결과](../images/59-1.png)

## 통계목록 조회

```r
library(httr)
library(jsonlite)

rm(list = ls())

v_apiKey = Sys.getenv('KOSIS_TOKEN')
baseurl <- 'https://kosis.kr/openapi/statisticsList.do'
v_vwCd = 'MT_ZTITLE'
v_parentListId = 'A'

url_page <-
  GET(
    url = baseurl,
    query = list(
      method = 'getList',
      format = 'json',
      vwCd = v_vwCd,
      parentListId = v_parentListId,
      jsonVD = 'Y',
      apiKey = v_apiKey %>% I()
    )
  )

url_page %>% content(as = 'text', encoding = 'UTF-8') %>% fromJSON() -> json

df_lists <- data.frame(서비스뷰 = c(json$VW_CD))

if (is.null(json$LIST_ID) == FALSE) {
  df_lists <- cbind(df_lists, 목록ID = c(json$LIST_ID))
  df_lists <- cbind(df_lists, 목록명 = c(json$LIST_NM))
} else {
  df_lists <- cbind(df_lists, 기관코드 = c(json$ORG_ID))
  df_lists <- cbind(df_lists, 통계표ID = c(json$TBL_ID))
  df_lists <- cbind(df_lists, 통계표명 = c(json$TBL_NM))
}

View(df_lists)
```

## SDMX 데이터 조회 (바차트)

```r
library(httr)
library(rvest)
library(XML)

rm(list = ls())

v_apiKey = Sys.getenv('KOSIS_TOKEN')
baseurl <- 'https://kosis.kr/openapi/statisticsData.do'

res <-
  GET(
    url = baseurl,
    query = list(
      method = 'getList',
      format = 'sdmx',
      apiKey = v_apiKey %>% I(),
      userStatsId = 'openapisample/101/DT_1IN1502/2/1/20191106094026_1',
      jsonVD = 'Y',
      type = 'StructureSpecific',
      prdSe = 'Y',
      newEstPrdCnt = 3,
      prdInterval = 1,
      version = 'v2_1'
    )
  )

docParse <- xmlParse(res)
tbl_title <- xmlToList(docParse)$Header$Name
docList <- xmlToList(docParse)$DataSet$Series

df_lists <- data.frame()

for (i in 1:length(docList)) {
  if (length(docList[[i]]$Obs) == 2) {
    df_lists <-
      rbind(df_lists, cbind(
        prd_de = paste(docList[[i]]$Obs[2]),
        dt = paste(docList[[i]]$Obs[1])
      ))
  }
}

# 바차트
ggplot(df_lists, aes(x = prd_de, y = dt, fill = prd_de)) +
  xlab("시점") + ylab("") +
  ggtitle(tbl_title) +
  geom_bar(stat = "identity")
```

## SDMX 통계목록 조회

```r
library(httr)
library(rvest)
library(XML)
library(stringr)

rm(list = ls())

v_apiKey = Sys.getenv('KOSIS_TOKEN')
baseurl <- 'https://kosis.kr/openapi/statisticsList.do'
v_vwCd <- 'MT_ZTITLE'
v_parentListId <- 'A'

url_page <-
  GET(
    url = baseurl,
    query = list(
      method = 'getList',
      format = 'sdmx',
      vwCd = v_vwCd,
      parentListId = v_parentListId,
      apiKey = v_apiKey %>% I()
    )
  )

docParse <- xmlParse(url_page)
docList <-
  xmlToList(docParse)$Structures$CategorySchemes$CategoryScheme

df_lists <- data.frame()

for (i in 1:length(docList)) {
  v_len = length(docList[[i]]$Category)

  if (length(docList[[i]]$Category) == 2) {
    df_lists <-
      rbind(df_lists, cbind(
        목록ID = c(docList[[i]]$Category$.attrs),
        목록명 = c(docList[[i]]$Category$Name)
      ))
  } else if (v_len == 3) {
    tbl_info <- unlist(docList[2]$Category$.attrs)
    tbl_infos <- unlist(strsplit(tbl_info, 'WWW_'))
    v_org_id <- tbl_infos[1]
    v_tbl_id <-
      substr(
        tbl_info,
        str_length(v_org_id) + 2,
        str_length(tbl_info) - str_length(v_org_id) + 3
      )
    df_lists <-
      rbind(df_lists, cbind(
        기관코드 = v_org_id,
        통계표ID = v_tbl_id,
        통계표명 = c(docList[[i]]$Category$Name)
      ))
  }
}

View(df_lists)
```
