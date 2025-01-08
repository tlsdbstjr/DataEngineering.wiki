이 리포지토리에서는 HMG Softeer Bootcamp에서 배운 것을 정리합니다.

# 0,1 주차

## [회고](https://github.com/tlsdbstjr/DataEngineering/wiki/0,1주차%20회고)

## M1

pandas와 matplotlib을 이용하여 데이터를 가공하고 시각화 하여 출력하는 과정을 다룬다.


## M2

sql과 관련된 튜토리얼을 진행한다.
이하는 sql을 다루고 난 뒤 팀원과 잘 이해가 안되는 것을 상의한 내용이다.

* EXISTS: 반환형이 TRUE/FALSE라고 하는데, 왜 쓰는지 이해를 하지 못했음. 결론적으로, EXISTS 내부에 있는 SUB QUERY가 우선 실행되어서 결과를 받고 바깥에 있는 주 쿼리문이 작동하는줄 알았는데, 실상은 바깥의 쿼리문이 돌면서 각 행에 대해서 EXISTS문을 작동시키면서 중간에 TRUE가 나오면 바로 멈추게 하는 문법이었다. 실질적으로는 EXISTS를 안쓰고 조건을 주 쿼리문에 AND로 이어줘도 되는데 이렇게 하면 복수의 테이블을 계속 순회해서 느려지게 된다. 따라서 EXISTS 문을 쓰는 이유는 반복문을 돌면서 break를 넣어주기 위함이다.
* JOIN: FROM에서 불러오지 않고 JOIN에서 불러온 테이블을 SELECT에서 쓰는데 이것이 가능한지 몰랐다. 결론적으로 우리팀은 JOIN에서 불러온 테이블도 FROM에서 불러온 테이블처럼 쓸 수 있다고 결론내렸다.

## M3

### 개요
wikipedia로부터 표를 읽어오거나 IMF로부터 gdp데이터를 받아와서 gdp가 100B$ 이상인 국가의 리스트를 출력하고, 지역별 GDP 상위 5개국의 평균 GDP를 출력하는 프로그램을 작성하였다.

### ETL단계
||단계|wikipedia|IMF|
|-|--|---------------------|-----------------|
|E|추출|wikipedia html table|IMF API json data|
|T|변환|html->pandas dataFrame|json->pandas dataFrame|
|L|로드|json 파일 출력|데이터 베이스 저장|

위와 같이 ETL 단계를 정의했고 이에 따라 프로그램을 작성하였다.

![etl flow from wikipedia to json](https://github.com/tlsdbstjr/DataEngineering/blob/main/W1/M3/wikipedia%20etl%20flow.png?raw=true)

* Extract 함수는 같은 홈페이지에서 표를 받아오는 것이기 때문에 url만 달리하여 똑같이 사용한다.
* Transform 함수는 받아온 표를 pandas 데이터프레임으로 만들고, 데이터 내부의 주석을 지운다.
* 추가로 GDP table의 경우는 string으로 되어있는 년도 값을 정수값으로, GDP값을 실수로 바꾸면서 1000으로 나누고 소수점 2자리만 남기고 반올림을 해서 Billion달러 단위로 바꾼다.
* merge 함수는 gdp 테이블과 region 테이블을 하나로 합친다.
* 이후 load 함수를 실행하여 json으로 파일을 저장한다.
* Transform 하면서 나온 데이터프레임을 이용해서 원하는 정보를 출력한다.

![elt flow from IMF api to database](https://github.com/tlsdbstjr/DataEngineering/blob/main/W1/M3/IMF%20etl%20flow.png?raw=true)

* Extract는 url에 요청을 보내면 json으로 데이터를 받아오기 때문에 json 형식의 파일을 반환한다.
* Transform은 받은 json 형식의 파일을 데이터프레임으로 저장한다. 이때, 데이터 처리를 용이하게 하기 위해 transpose를 한다. (최종적으로 함수 반환시 각 열은 년도 정보, 각 행은 국가 정보를 의미한다)
* Load는 공통으로 Transform에서 받은 데이터프레임을 다시 데이터 베이스로 저장한다.
* region 정보는 별도로 [ISO-3166-Countries-with-Regional-Codes](https://github.com/lukes/ISO-3166-Countries-with-Regional-Codes) 레포지토리에서 얻어온 csv파일을 읽어와서 데이터 프레임으로 변환한 뒤, load함수를 이용해서 데이터 베이스에 저장한다.
* 이후, 원하는 데이터는 sql 쿼리문으로 얻어온다.

### 데이터 가공

wikipedia에서 받아온 데이터는 row 하나가 각 국가를 의미하고 column으로는 gdp데이터, 국가 지역 구분 정보가 모두 들어있다. GDP가 100B$를 넘는 row를 출력하기 위해서는 조건문을 이용해서 데이터 프레임의 일부를 받아오는 기능을 사용하였다.
```
df[df['gdp'] >= 100.0]['country']
```
또한 각 지역별 top5 GDP를 받아오기 위해서는 Group by 함수를 두번 이용해 지역별 top 5 국가를 추리고, 지역별 평균을 찾았다.
```
top5 = gdpData.groupby('Geographical subregion').apply(lambda x: x.sort_values('IMF Forecast').head(5))
top5 = top5.reset_index(level = 0, drop=True)
top5 = top5.groupby('Geographical subregion')['IMF Forecast'].mean()
```

반면, 데이터베이스를 이용한 IMF데이터 가공을 위해서는 SQL 쿼리문을 이용해서 처리했다.
```
SELECT DISTINCT i.name
FROM imf_gdp g
JOIN iso_country_name i ON i."alpha-3" = g.country
WHERE g."2024" >= 100.0;
```
위의 방법을 이용해서 2024년도에 100.0 Bilion을 넘는 데이터의 국가명을 출력해준다.
```
WITH ranked_countries AS (
    SELECT 
        g.country,
        i."sub-region",
        g."1980" as gdp,
        RANK() OVER (PARTITION BY i."sub-region" ORDER BY g."1980" DESC) as rank
    FROM imf_gdp g
    JOIN iso_country_name i ON i."alpha-3" = g.country
    WHERE g."1980" IS NOT NULL
)
SELECT 
    "sub-region",
    COUNT(country) as country_count,
    ROUND(AVG(gdp), 2) as avg_gdp
FROM ranked_countries
WHERE rank <= 5
GROUP BY "sub-region"
ORDER BY avg_gdp DESC;"
```

### 고찰

* wikipeida 페이지가 아닌, IMF 홈페이지에서 직접 데이터를 가져오는 방법은 없을까요? 어떻게 하면 될까요?

> 이 부분은 IMF 홈페이지를 찾다가 국가별 GDP 정보를 json으로 보내주는 API를 찾아서 쉽게 해결할 수 있었다. API 없이 웹 페이지를 찾으면 시각화 된 자료만 있어서 데이터 추출 난이도가 상승할 것으로 예상된다.

* 만약 데이터가 갱신되면 과거의 데이터는 어떻게 되어야 할까요? 과거의 데이터를 조회하는 게 필요하다면 ETL 프로세스를 어떻게 변경해야 할까요?

>우선 "과거 데이터"의 정의와 과거 데이터 조회의 목적을 명확하게 정의할 필요가 있다. "과거 데이터"가 이전에 인터넷에서 받아온 데이터 전체를 의미하는지, 과거(지난 년도)의 GDP정보를 의미하는지를 우선 정의해야 할 필요가 있다. 우선 후자라면 그냥 IMF 홈페이지에서 받아온 정보를 사용하면 된다. url에 쿼리로 년도 지정을 안하면 1980년도 자료부터 순차적으로 2D데이터로 전해준다. 전자라면, 한 번 받을 때마다 2D 데이터가 쌓이는 꼴이 된다. 데이터베이스에 넣을때도 생각을 해봐야 한다. 매번 받을 때마다 페이지를 새로 만들것인지 다른 방법을 사용할 것인지. 우리팀의 해답은 다음과 같았다:

	* 새로운 데이터를 추가할 때, 열을 계속 추가로 붙이면서 데이터를 저장한다.

	* 위 방법의 연장으로 새로운 데이터를 추가할 때, 기존 데이터는 JSON으로 바꿔서 데이터 베이스에 넣고, 기존 테이블은 새로운 데이터로 채운다. 이 방법은 기존의 데이터가 이후로 자주 쓰이지 않는다는 전제에서 고민한 방법이다.

	* 시계열 데이터를 위한 데이터베이스를 사용한다. 아키텍쳐가 달라서 시계열 데이터 입출력이 훨씬 빠르다고 한다.

IMF에서 넘겨주는 데이터는 국가명을 알파벳 3글자로 보내준다. ISO 기준과 부합하는 이름이라 ISO 자료와 맵핑이 쉬웠다. 반면에 유저가 작성하는 wikipedia의 경우에는 통일된 국가명 기준이 없어서 매칭이 잘 되지 않았다. 당장 미국부터 매칭이 되지 않는다. 표준화의 중요성을 느낄 수 있었지만, 데이터 프로덕트를 만드는 과정은 결국 표준이 없는 데이터를 표준으로 가공해야 할 수도 있다. 데이터의 예외처리를 세심하게 할 필요가 있음을 느꼈다.