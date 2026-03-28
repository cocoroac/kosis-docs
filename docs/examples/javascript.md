# JavaScript (JSP) 예제

KOSIS OpenAPI를 JavaScript(JSP)로 활용하는 예제입니다.

> **유의사항**: Ajax를 활용하여 개발을 진행하실 때에는 CrossDomain으로 인한 통신문제가 발생할 수 있습니다. JSON 방식으로 제공받으실 때에는 개발홈페이지에 임의의 JSP를 생성하여 호출함으로써 CrossDomain에 대한 제약을 우회하실 수 있는 개발소스를 제공합니다.

## 통계목록 조회 (트리)

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
  "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<%@ page contentType="text/html; charset=utf-8" %>

<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="ko">
<head>
<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
<title>통계청 - 공유서비스</title>

<script type="text/javascript" src="dojo.js"></script>
<script type="text/javascript" src="json.js"></script>
<script type="text/javascript" src="ajax.js"></script>
<script type="text/javascript" language="JavaScript">

var mapData;

dojo.addOnLoad(function() {
    getSubList("MT_ZTITLE", 0, "");
});

/****** 통계목록 리스트 조회 함수 ******/
function getSubList(vwcd, listLev, parentId) {
    var paraObj = {
        url: "http://[개발자 홈페이지 주소]/devGuidePop.jsp?method=getList"
            + "&key=YOUR_API_KEY"
            + "&vwcd=MT_ZTITLE&parentId=" + parentId
            + "&type=json",
        sync: true,
        load: function(resObj, a, b) { mapData = resObj; },
        error: function(resObj, e) { alert(dojo.toJson(resObj)); }
    }
    sendPost(paraObj);
    makeNode(Number(listLev) + 1);
}

/****** 통계목록 리스트 화면 출력 함수 ******/
function makeNode(listLev) {
    var nodeInfo = "";
    nodeInfo = nodeInfo + "<ul>";

    for (var cnt = 0; cnt < mapData.length; cnt++) {
        nodeInfo = nodeInfo + "<li>";
        if (mapData[cnt].TBL_ID != null) {
            nodeInfo = nodeInfo + "<a target='_blank' href='http://kosis.kr/start.jsp?orgId="
                + mapData[cnt].ORG_ID + "&tblId=" + mapData[cnt].TBL_ID + "'>"
                + mapData[cnt].TBL_NM + "</a>";
        } else {
            nodeInfo = nodeInfo + "<a href='javascript:getSubList(\""
                + mapData[cnt].VW_CD + "\", " + listLev + ", \""
                + mapData[cnt].LIST_ID + "\")'>" + mapData[cnt].LIST_NM + "</a>";
        }
        nodeInfo = nodeInfo + "</li>";
    }
    nodeInfo = nodeInfo + "</ul>";

    var r_node = document.getElementById("content");
    var v_node = document.getElementById("depth" + listLev);
    if (typeof(v_node) != "undefined" && v_node != null) {
        v_node.innerHTML = nodeInfo;
    } else {
        v_node = document.createElement("div");
        v_node.setAttribute("id", "depth" + listLev);
        v_node.className = "category0" + listLev;
        v_node.innerHTML = nodeInfo;
        r_node.appendChild(v_node);
    }
}
</script>
</head>
<body>
<div id="content"></div>
</body>
</html>
```

**실행 결과:**

![통계목록 트리뷰 예제 결과](../images/27-1.png)

## 통계자료 조회 (바차트)

```html
<%@ page contentType="text/html; charset=utf-8" %>

<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="ko">
<head>
<script type="text/javascript" src="dojo.js"></script>
<script type="text/javascript" src="json.js"></script>
<script type="text/javascript" src="ajax.js"></script>
<script type="text/javascript" src="jquery.SimpleChart.js"></script>
<script type="text/javascript" language="JavaScript">

dojo.addOnLoad(function() {
    getList();
});

function getList() {
    var paraObj = {
        url: "http://[개발자 홈페이지 주소]/devGuidePop.jsp?method=getList"
            + "&key=YOUR_API_KEY"
            + "&format=json&userStatsId=openapisample/101/DT_1IN1502/2/1/20191106094026_1"
            + "&prdSe=Y&newEstPrdCnt=3",
        sync: true,
        load: function(mapData, a, b) {
            var aData = new Array();
            for (var i = 0; i < mapData.length; i++) {
                aData[i] = [mapData[i].DT.replace(/,/gi, ''), mapData[i].PRD_DE, 'pink'];
            }
            var options = {'BarSize': '20px', 'BarSpace': '2px', 'type': 'horizontal', 'Font': '2px'}
            $('#chart2').SimpleChart(aData, options);
        },
        error: function(resObj, e) {
            alert(dojo.toJson(resObj));
        }
    }
    sendPost(paraObj);
}
</script>
</head>
<body>
<div id="chart2" style="padding-top:30px;"></div>
</body>
</html>
```

## Cross Domain 우회용 JSP (devGuidePop.jsp)

```jsp
<%@ page contentType="text/html; charset=utf-8" pageEncoding="utf-8" %>
<%@ taglib prefix="c" uri="http://java.sun.com/jstl/core" %>

<c:set var="method"><%out.println(request.getParameter("method") == null ? "" : (request.getParameter("method")));%></c:set>
<c:set var="key"><%out.println(request.getParameter("key") == null ? "" : (request.getParameter("key")));%></c:set>
<c:set var="userStatsId"><%out.println(request.getParameter("userStatsId") == null ? "" : (request.getParameter("userStatsId")));%></c:set>
<c:set var="newEstPrdCnt"><%out.println(request.getParameter("newEstPrdCnt") == null ? "" : (request.getParameter("newEstPrdCnt")));%></c:set>
<c:set var="prdSe"><%out.println(request.getParameter("prdSe") == null ? "" : (request.getParameter("prdSe")));%></c:set>
<c:set var="format"><%out.println(request.getParameter("format") == null ? "" : (request.getParameter("format")));%></c:set>

<c:import url="http://mgmk.kosis.kr/openapi_dev/Expt/statisticsData.do?method=${method}&apiKey=${key}&format=${format}&userStatsId=${userStatsId}&prdSe=${prdSe}&newEstPrdCnt=${newEstPrdCnt}" charEncoding="utf-8"/>
```

> **참고**: devGuidePop.jsp는 서버 사이드에서 KOSIS API를 호출하여 CrossDomain 문제를 우회합니다. 개발자의 운영환경에 따라 수정이 필요합니다.
