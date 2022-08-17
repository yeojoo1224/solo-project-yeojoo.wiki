# 1. 전체 회원 조회

|Parameter|Description|필수값|
|---|---|---|
|page|page 번호|true|
|size|page 크기|true|

http request
<pre><code>GET v1/users?page=1?size=10
host: localhost:8080
</pre></code>

http response
<pre><code>HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
{
"data" : [ {
"id" : 1,
"name" : "김일남",
"company_name" : "일남 의원",
"company_type" : "의료",
"company_location" : "Korea"
}, {
"id" : 2,
"name" : "James",
"company_name" : "Apple",
"company_type" : "It",
"company_location" : "America"
} ],
"pageInfo" : {
"page" : 1,
"size" : 10,
"totalElements" : 2,
"totalPages" : 1
}
}
</code></pre>

# 2. 특정 회원 조회
|Parameter|Description|필수값|
|---|---|---|
|page|page 번호|true|
|size|page 크기|true|
|location|회사 위치 : 나라||
|type|회사 타입||

http request
<pre><code>GET v1/users?page=1?size=10?location=Korea
host: localhost:8080
</pre></code>

http response
<pre><code>HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
{
"data" : [ {
"id" : 1,
"name" : "김일남",
"company_name" : "일남 의원",
"company_type" : "의료",
"company_location" : "Korea"
} ],
"pageInfo" : {
"page" : 1,
"size" : 10,
"totalElements" : 1,
"totalPages" : 1
}
}</pre></code>
