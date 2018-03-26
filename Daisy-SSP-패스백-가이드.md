# 개요
본 문서는 Daisy 프로젝트에서 미디에이션 Passback 사용법을 안내합니다.

## 1. 패스백 정의
Daisy 광고 호출시 광고가 없을 경우 Daisy 하우스 배너가 노출됩니다. 하지만 이때 passback 파라미터 값이 존재하게 되면 해당 url로 호출하게된다.

## 사용법

* Request URI

|Base Request URL|
|:-------|
|http://c6.daisy6.com/v1/adreq?code=rj7v0ot0&passback=aHR0cDovL25ld3MubmF0ZS5jb20vRXRjL0FkUmVjdGFuZ2xlSERGbG9hdGluZw==|
|passback 파라미터 value 값에 base64 encode 된 값을 호출합니다.|

* Request Parameter

|Name|Description|Mandatory|
|:---|:-----|:-----:|
|code|데이지에서 발급받은 인벤토리key<br/>ex) rj7v0ot0 |M|
|passback|Base64 encode 된 passback URL|-|