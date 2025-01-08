이 리포지토리에서는 HMG Softeer Bootcamp에서 배운 것을 정리합니다.

# 0,1 주차

## [회고](https://github.com/tlsdbstjr/DataEngineering/wiki/0,1주차)

## M1

pandas와 matplotlib을 이용하여 데이터를 가공하고 시각화 하여 출력하는 과정을 다룬다.


## M2

sql과 관련된 튜토리얼을 진행한다.
이하는 sql을 다루고 난 뒤 팀원과 잘 이해가 안되는 것을 상의한 내용이다.

* EXISTS: 반환형이 TRUE/FALSE라고 하는데, 왜 쓰는지 이해를 하지 못했음. 결론적으로, EXISTS 내부에 있는 SUB QUERY가 우선 실행되어서 결과를 받고 바깥에 있는 주 쿼리문이 작동하는줄 알았는데, 실상은 바깥의 쿼리문이 돌면서 각 행에 대해서 EXISTS문을 작동시키면서 중간에 TRUE가 나오면 바로 멈추게 하는 문법이었다. 실질적으로는 EXISTS를 안쓰고 조건을 주 쿼리문에 AND로 이어줘도 되는데 이렇게 하면 복수의 테이블을 계속 순회해서 느려지게 된다. 따라서 EXISTS 문을 쓰는 이유는 반복문을 돌면서 break를 넣어주기 위함이다.
* JOIN: FROM에서 불러오지 않고 JOIN에서 불러온 테이블을 SELECT에서 쓰는데 이것이 가능한지 몰랐다. 결론적으로 우리팀은 JOIN에서 불러온 테이블도 FROM에서 불러온 테이블처럼 쓸 수 있다고 결론내렸다.

## M3

wikipedia로부터 표를 읽어오거나 IMF로부터 gdp데이터를 받아와서 gdp가 100B$ 이상인 국가의 리스트를 출력하고, 지역별 GDP 상위 5개국의 평균 GDP를 출력하는 프로그램을 작성하였다.

wikipedia로부터 표를 읽어와서 데이터를 처리하는 ETL프로세스는 다음과 같다.

![etl flow from wikipedia to json](https://github.com/tlsdbstjr/DataEngineering/blob/main/W1/M3/wikipedia%20etl%20flow.png?raw=true)
