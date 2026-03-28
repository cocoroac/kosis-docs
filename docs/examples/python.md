# Python 예제

KOSIS OpenAPI를 Python으로 활용하는 예제입니다.

## 사전 준비

```python
import json
from urllib.request import urlopen  # Python 3.x
# Python 2.x의 경우: from urllib import urlopen
import matplotlib.pyplot as plt
```

## 통계자료 조회 (바차트)

```python
import json
from urllib.request import urlopen
import matplotlib.pyplot as plt

# 한글 폰트 설정
from matplotlib import font_manager, rc
font_path = "C:/Windows/Fonts/malgun.ttf"  # 환경에 맞게 수정
font = font_manager.FontProperties(fname=font_path).get_name()
rc('font', family=font)

# API 호출
api_key = "YOUR_API_KEY"
url = f"https://kosis.kr/openapi/statisticsData.do?method=getList&apiKey={api_key}&format=json&jsonVD=Y&userStatsId=openapisample/101/DT_1IN1502/2/1/20191106094026_1&prdSe=Y&newEstPrdCnt=3"

with urlopen(url) as response:
    json_file = response.read()

py_json = json.loads(json_file.decode('utf-8'))

# 데이터 추출
xAxis = []
yAxis = []
title = ''

for i, v in enumerate(py_json):
    xAxis.append(v['PRD_DE'])
    yAxis.append(int(v['DT']))
    if i == 0:
        title = v['TBL_NM']

# 바차트 그리기
plt.bar(xAxis, yAxis)
plt.title(title)
plt.gca().axes.yaxis.set_visible(False)

for i, v in enumerate(xAxis):
    plt.text(v, yAxis[i], yAxis[i],
             fontsize=9, color='blue',
             horizontalalignment='center',
             verticalalignment='bottom')

plt.show()
```

**실행 결과:**

![바차트 예제 결과](../images/55-1.png)

## 통계자료 조회 (파이차트)

```python
import json
from urllib.request import urlopen
import matplotlib.pyplot as plt

from matplotlib import font_manager, rc
font_path = "C:/Windows/Fonts/malgun.ttf"
font = font_manager.FontProperties(fname=font_path).get_name()
rc('font', family=font)

api_key = "YOUR_API_KEY"
url = f"https://kosis.kr/openapi/statisticsData.do?method=getList&apiKey={api_key}&format=json&jsonVD=Y&userStatsId=openapisample/101/DT_1IN1502/2/1/20191106094026_1&prdSe=Y&newEstPrdCnt=3"

with urlopen(url) as response:
    json_file = response.read()

py_json = json.loads(json_file.decode('utf-8'))

labels = []
ratio = []
title = ''

for i, v in enumerate(py_json):
    labels.append(v['PRD_DE'])
    ratio.append(v['DT'])
    if i == 0:
        title = v['TBL_NM']

plt.pie(ratio, labels=labels, autopct='%.1f%%')
plt.title(title)
plt.show()
```

**실행 결과:**

![파이차트 예제 결과](../images/59-1.png)

## 통계자료 조회 (표차트)

```python
import json
from urllib.request import urlopen
import matplotlib.pyplot as plt

from matplotlib import font_manager, rc
font_path = "C:/Windows/Fonts/malgun.ttf"
font = font_manager.FontProperties(fname=font_path).get_name()
rc('font', family=font)

api_key = "YOUR_API_KEY"
url = f"https://kosis.kr/openapi/statisticsData.do?method=getList&apiKey={api_key}&format=json&jsonVD=Y&userStatsId=openapisample/101/DT_1IN1502/2/1/20191106094026_1&prdSe=Y&newEstPrdCnt=3"

with urlopen(url) as response:
    json_file = response.read()

py_json = json.loads(json_file.decode('utf-8'))

data = []
for i, v in enumerate(py_json):
    value = []
    value.append(v['PRD_DE'])
    value.append(v['DT'])
    data.append(value)

fig, ax = plt.subplots(1, 1)
column_labels = ['시점', '총인구(전국)']
ax.axis('tight')
ax.axis('off')
ax.table(cellText=data, colLabels=column_labels, colColours=['yellow'] * 2, loc='center', cellLoc='center')

plt.show()
```

**실행 결과:**

| 시점 | 총인구(전국) |
|---|---|
| 2017 | 51422507 |
| 2018 | 51629512 |
| 2019 | 51779203 |

> 출처: 「인구총조사」

## 통계목록 조회 (트리 구조)

```python
import json
from urllib.request import urlopen
from PyQt5 import QtWidgets
from PyQt5.QtWidgets import *
import functools as fc
import sys

api_key = "YOUR_API_KEY"

def Setting(self, parentId):
    url = f"https://kosis.kr/openapi/statisticsList.do?method=getList&apiKey={api_key}&vwCd=MT_ZTITLE&parentListId={parentId}&format=json&jsonVD=Y"
    with urlopen(url) as response:
        json_file = response.read()
    py_json = json.loads(json_file.decode('utf-8'))

    for i, v in enumerate(py_json):
        if 'LIST_NM' in v:
            btn = QCommandLinkButton(v['LIST_NM'], self)
            btn.setStyleSheet("Text-align: left; border: none;")
            btn.setGeometry(100, 50 * i, 500, 40)
            btn.clicked.connect(fc.partial(Action, self, v['LIST_ID']))
        else:
            lbl = QLabel(v['TBL_NM'], self)
            lbl.setGeometry(100, 50 * i, 500, 40)
```

## SDMX 데이터 조회

```python
import matplotlib.pyplot as plt
import requests
from bs4 import BeautifulSoup

from matplotlib import font_manager, rc
font_path = "C:/Windows/Fonts/malgun.ttf"
font = font_manager.FontProperties(fname=font_path).get_name()
rc('font', family=font)

api_key = "YOUR_API_KEY"
url = f"https://kosis.kr/openapi/statisticsData.do?method=getList&apiKey={api_key}&format=sdmx&type=StructureSpecific&userStatsId=openapisample/101/DT_1IN1502/2/1/20191106094026_1&prdSe=Y&newEstPrdCnt=3&version=v2_1"

res = requests.get(url)
soup = BeautifulSoup(res.content, 'html.parser')

xAxis = []
yAxis = []
title = soup.find('common:name').text

dataList = soup.find_all('obs')
for item in dataList:
    xAxis.append(item.get('time_period'))
    yAxis.append(int(item.get('obs_value')))

plt.bar(xAxis, yAxis)
plt.title(title)
plt.show()
```
