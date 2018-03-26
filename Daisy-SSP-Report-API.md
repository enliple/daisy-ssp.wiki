# 데이지SSP 리포트 API v1.0 이용 가이드

## 1. 개요
Report API 를 통해 퍼블리셔의 플랫폼에 통합할 수 있습니다.
퍼블리셔와 Daisy간 연동을 위한 데이터는 JSON으로 정의되며 HTTP 프로토콜을 사용합니다.

## 2. Release note
| 일자 | 내용 | 버전 |
|:------:|:--------|:---------:|
|2018-03-26|최초작성|v1.0|


## 3. 요청 API
요청 API는 특정 퍼블리셔가 Daisy에 API를 요청하는 API를 의미하며 해당 퍼블리셔는 이 문서를통해 Daisy가 제공하는 통계 정보를 제공 받을 수 있습니다.

### 3.1. 일자별성과
특정 Inventory에서 수집된 광고 노출수, 클릭수, CTR, eCPM, 수익을 날짜 검색 조건을 통해서 정보를 반환합니다.

* Request URI

| Base Request URL |
| :--------|
|http://c6.daisy6.com/medi/stat?stat_key=9dfeeccff960aca3e9e1b0dd28be99d50c595abdc61d9fa21b173db805619e56&start_date=20180202&end_date=20180203&currency=2|
|일자를 조건으로 Daisy 광고를 통해 발생한 노출수, 클릭수, eCPM, 수익 정보를 반환합니다.|


* Request parameter

| Name | Description | Mandatory |
| :--------| :-------- | :---------:|
| stat_key | 사용자 인증키 | M |
| start_date | 검색 시작 일자 | M |
| end_date | 검색 종료 일자 | M |
| currency | 화폐 단위 선택 (1=KRW, 2=USD (default : 2)| - |


* JASON [Content-Type : application/json]

`GET/ HTTP/1.1
Contents-Type : application/json; charset=UTF-8
Content-Length: 247
{
....
}
`

* Response parameter

| Name | Description | Type | Mandatory | Example |
| :--------| :-------- | :---------:|:---------:|:---------:|
| result_code | - 0 : OK (SUCCESS) <br /> - 10 : The API Key value is required. (KEY 값이 필수 입니다)<br /> - 12 : Not a valid date format. (올바르지 않는 포맷입니다.)<br /> - 13 : Invalid reporting date or date range. (시작, 종료일이 올바르지 않습니다.)<br /> - 14 : Invalid API key. (올바르지 않은 API Key 입니다)<br /> - 21 : DB Error. (DB에서 문제가 발생했습니다.)<br /> - 22 : Not Found Data (데이터가 없습니다.)<br />| String | M | 0000 |
| result_msg | | String | M | OK(success) |
| "result_list":[{ | 성과 리스트 | String | M | |
| start_date | 조회 시작일 | | | |
| end_date | 조회 종료일 | | | |
| currency | 1=KRW, 2=USD | | | |
| inven_key | 인벤토리(매체) 아이디, <br /> type이 total 일 경우 "" 값을 넣습니다.| String | O | 2056 |
| imps | 광고 노출수 | long | M | 12 |
| clicks | 광고 클릭수 | long | M | 13 |
| ecpm | 인벤토리의 eCPM <br /> USD는 전일자의 환율 적용 | long | M | 14 |
| prices | 광고 수익<br /> USD는 전일자의 환율 적용 | long | M | 14 |
| }]| | | | |


* Response Format 
JASON Example(Content-Type : application/json) <br />

<pre><code>
    {
    "resultCd":"0",
    "resultMsg":"OK (SUCCESS)
    " resultList ":
     [
      {
        “start_date”:”20180202”
        “end_date”:”20180202”
        “currency”:”USD”
        "invent_key":""
        "imps":100000,
        "clicks":2000,
        "ecpm":1.1,
        "prices”:”500”,
      },
      {
        “start_date”:”20180202”
        “end_date”:”20180202”
        “currency”:”USD”
        "invent_key":"bgksgtg1ls8vdnv8"
        "imps":10000,
        "clicks":100,
        "ecpm":0.45”,
        "prices”:”50”,
      }
     ]
    }
</pre></code>

## 4. stat_key 발급가이드

1. admin.daisy6.com 에 로그인 후, 우측 상단의 계정정보 메뉴로 이동합니다.

![](https://user-images.githubusercontent.com/36257621/37889918-7efc8daa-3109-11e8-87ec-0520714e27a9.png)


2. 비밀번호를 입력하여 보안절차를 거칩니다.

![](https://user-images.githubusercontent.com/36257621/37889919-7f254952-3109-11e8-9b2e-343c18d6e870.png)


3. 통계API KEY 를 복사하여 사용합니다.

![](https://user-images.githubusercontent.com/36257621/37889920-7f4c649c-3109-11e8-8387-0c3cf508a064.png)