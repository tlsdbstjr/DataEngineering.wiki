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

wikipedia로부터 표를 읽어오거나 IMF로부터 gdp데이터를 받아와서 gdp가 100B$ 이상인 국가의 리스트를 출력하고, 지역별 GDP 상위 5개국의 평균 GDP를 출력하는 프로그램을 작성하였다.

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