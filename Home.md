이 리포지토리에서는 HMG Softeer Bootcamp에서 배운 것을 정리합니다.

# 0,1 주차

## [회고](https://github.com/tlsdbstjr/DataEngineering/wiki/0,1주차%20회고)

## M1

### 개요

pandas와 matplotlib을 이용하여 데이터를 가공하고 시각화 하여 출력하는 과정을 다룬다.

### 과정

#### pandas 사용해보기

pandas를 이용해서 데이터프레임의 각종 멤버변수와 멤버함수를 다뤄본다.

* .head(n), .tail(n)
> n번 열만큼 출력하는 멤버변수이다.

* .shape
> 데이터프레임의 행, 열 개수를 반환한다.

* .columns
> 데이터프레임의 column의 이름을 리스트로 반환한다. 새로운 리스트를 대입하면 리스트 내용에 맞춰 column명이 변화한다. 비슷하게 .index로 row의 이름도 확인할 수 있다.

* .info(), .dtyptes
> 각 column의 정보를 확인하는 함수이다. info를 쓰면 각 column별로 이름은 무엇인지, 데이터는 몇개가 있는지, 데이터 타입은 몇개인지를 알려준다. dtypes를 쓰면 간단하게 각 column별 데이터 타입을 알려준다.

* .describe()
> 각 column data의 통계량을 출력한다.

* 각 변수들 간의 상관 관계를 알아 보기 위해 상관계수를 구하는 표를 출력하세요.
> 이 부분은 기능 요구사항의 맨 마지막 부분이지만 pandas의 기능을 이용하는 부분이므로 이 부분으로 옮겨졌다. .corr()함수를 이용하면 된다. 파라미터로 method를 지정할 수 있는데 pearson / kendall / spearman 셋 중 하나로 지정 가능하다.

#### 데이터 가공하기

기어 수와 변속기 조건에 따른 자동차 모델 수를 구해본다.
원하는 데이터는 (기어 수, 변속기 조건) 순서 쌍에 대한 자동차 모델의 개수이다.

우선 간단하게 crosstab 함수로 데이터를 가공할 수 있다.
```python
gearDataCrosstab = pd.crosstab(index = [mtcars.gear, mtcars.am], columns = [''])
```
gearDataCrosstab 변수에는 index를 (gear, am)을 순서쌍으로 갖고, 이름 없는 column 하나를 가진 데이터프레임이 생성된다. column 데이터는 index조건을 만족하는 자동차의 대수가 기록되어 있다.
cross tab을 쓰지 않고 이러한 데이터를 얻고 싶다면 다음과 같이 데이터를 가공해 볼 수 있다.
```python
gearData = pd.DataFrame()
for i in mtcars['am'].value_counts().index:
    gearData = pd.concat([gearData, mtcars[mtcars['am'] == i]['gear'].value_counts().rename('am: '+str(i))],
                   axis = 1)
```
우선 빈 데이터 프레임을 만들어 두고, am의 종류에 따라 반복문 내부 내용을 반복하게 된다. am의 종류를 만족하는 데이터 중 각 gear 수를 가진 차의 개수를 얻고 이를 데이터 프레임에 계속해서 열로 붙이는 것이다. 그러면 기어수와 변속기 조건에 따른 자동차 모델 수를 얻을 수 있다.

#### matplotlib 사용하기

* 결과값을 바 그래프로 그리세요. 타이틀은 '# of Cars by Gear x Transmission'로, x축 레이블은 '(Gear, Auto Transmission)', y축 레이블은 '# of Cars'로 만드세요.
> 다음을 실행하면 된다.
```python
gearDataCrosstab.plot(kind = "bar", title = '# of Cars by Gear', xlabel = '(Gear, Auto Transmission)', ylabel = '# of Cars')
plt.show()
```

* 데이터셋에 포함된 모든 features의 히스토그램을 그리세요.
> subplots 함수를 잘 이용해야 한다.
```python
histMtcar = mtcars.copy()
del histMtcar["name"]

fig, axs = plt.subplots(3,4,figsize=(20, 10))
#fig.subplots_adjust(wspace = 0.25, hspace = 0.25)
plt.suptitle('Histograms of Variables', fontsize = 20)

for num, idx in enumerate(histMtcar.columns):
    plt.subplot(3,4,num + 1)
    mtcars[idx].plot(kind = "hist", title = idx)
plt.show()
```
> 인자로 세로로 표시할 그래프의 개수, 가로로 표시할 그래프의 개수, figsize로 전체 그래프의 크기를 튜플로 넣어준다. 그 후, 히스토그램에 표시해 줄 데이터를 반복문을 이용해 잘 출력해주면 된다. 이때, subplot함수를 이용해서 위치를 지정해 줄 수 있다.

* scatter 차트를 그리세요.
> pandas와 matplotlib을 이용하여 쉽게 그릴 수 있다.
```python
df.plot(kind = "scatter", x = '?', y = '?')
plt.show()
``` 
> 기존 데이터 프레임에 plot함수를 이용하여 바로 그래프로 출력 가능하다. x축에 원하는 column을, y축에 원하는 column을 이름으로 각각 기입해주면 손쉽게 그래프로 나오게 된다.

### 팀 활동

* 데이터 셋을 분석해서 얻을 수 있는 경제적 가치

> 경영 관점에서 봤을 때, 레드오션과 블루오션을 확인할 수 있다. 단일 히스토그램 데이터를 확인했을 때, 가장 빈도가 높은 데이터는 잘 팔리는 차거나 만들기 쉬운 차라는 점을 알 수 있다. 이 점을 이용해서 비슷한 사양의 자동차를 제작하여 시장에 진입하는 전략을 세울 수 있다. 혹은 현재 데이터 이외의 소비자 니즈를 알 수 있다면, 해당 니즈에 맞는 차량을 설계할 때 위의 데이터를 참조하여 기존에는 없는 새로운 사양의 자동차를 만든다던가 할 수 있다.

* 변수 간의 상관관계가 높은 조합을 임의로 2개 선택하여 해당 데이터 간의 상관관계를 그래프로 그리고 결론을 내리자

>임의로 변수를 선택하되, 중점이 되는 변수 하나를 고르고 그것과 관련있는 것을 찾고자 하였다. 우리 팀의 주제는 연비였다. 아무래도 연비가 좋은 차가 연료비가 적게 들어가니까 자동차를 판매하고 구매할 때 중요한 기준이라고 할 수 있다.

우선 연비(mpg, mile per gallon) 상관관계는 다음과 같았다:
```
mpg     1.000000
cyl    -0.852162
disp   -0.847551
hp     -0.776168
drat    0.681172
wt     -0.867659
qsec    0.418684
vs      0.664039
am      0.599832
gear    0.480285
carb   -0.550925
```
상관관계의 절대값이 큰 변수가 disp와 wt를 꼽을 수 있었다. 이 리포지토리의 W1/M1폴더의 리포지토리에 자세한 산포도 그래프가 포함되어 있으니 확인하길 바란다. 결론적으로, 연비는 배기량과 자동차 무게와 연관이 있음을 데이터로 확인할 수 있었다. 연비를 중요시 하는 소비자를 타깃으로 하는 차를 만든다면 저배기량, 저중량 차량을 만들면 좋을 것이라는 결론을 데이터로부터 도출할 수 있었다.

## M2

### 개요
sql과 관련된 튜토리얼을 진행한다.

### 팀 활동
팀 활동으로는 이해가 안되는 부분을 서로 물어보기로 하였다.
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

![etl flow from wikipedia to json](https://github.com/tlsdbstjr/DataEngineering/blob/main/wiki_image/W1/wikipedia%20etl%20flow.png?raw=true)

* Extract 함수는 같은 홈페이지에서 표를 받아오는 것이기 때문에 url만 달리하여 똑같이 사용한다. 이때, 처음 받는 것이라면 디스크에 받아온 데이터를 저장하고 나중에 다시 받아올 때, http 헤더의 if-Modified-Since 요소를 사용하여 서버쪽에서 업데이트 되지 않았다면 디스크 IO로 처리한다.
* Transform 함수는 받아온 표를 pandas 데이터프레임으로 만들고, 데이터 내부의 주석을 지운다.
* 추가로 GDP table의 경우는 string으로 되어있는 년도 값을 정수값으로, GDP값을 실수로 바꾸면서 1000으로 나누고 소수점 2자리만 남기고 반올림을 해서 Billion달러 단위로 바꾼다.
* merge 함수는 gdp 테이블과 region 테이블을 하나로 합친다.
* 이후 load 함수를 실행하여 json으로 파일을 저장한다.
* Transform 하면서 나온 데이터프레임을 이용해서 원하는 정보를 출력한다.

![elt flow from IMF api to database](https://github.com/tlsdbstjr/DataEngineering/blob/main/wiki_image/W1/IMF%20etl%20flow.png?raw=true)

* Extract는 url에 요청을 보내면 json으로 데이터를 받아오기 때문에 json 형식의 파일을 반환한다. 이때, 처음 받는 것이라면 디스크에 받아온 데이터를 저장하고 나중에 다시 받아올 때, http 헤더의 if-Modified-Since 요소를 사용하여 서버쪽에서 업데이트 되지 않았다면 디스크 IO로 처리한다.
* Transform은 받은 json 형식의 파일을 데이터프레임으로 저장한다. 이때, 데이터 처리를 용이하게 하기 위해 transpose를 한다. (최종적으로 함수 반환시 각 열은 년도 정보, 각 행은 국가 정보를 의미한다)
* Load는 공통으로 Transform에서 받은 데이터프레임을 다시 데이터 베이스로 저장한다.
* region 정보는 별도로 [ISO-3166-Countries-with-Regional-Codes](https://github.com/lukes/ISO-3166-Countries-with-Regional-Codes) 레포지토리에서 얻어온 csv파일을 읽어와서 데이터 프레임으로 변환한 뒤, load함수를 이용해서 데이터 베이스에 저장한다.
* 이후, 원하는 데이터는 sql 쿼리문으로 얻어온다.

### 데이터 가공

wikipedia에서 받아온 데이터는 row 하나가 각 국가를 의미하고 column으로는 gdp데이터, 국가 지역 구분 정보가 모두 들어있다. GDP가 100B$를 넘는 row를 출력하기 위해서는 조건문을 이용해서 데이터 프레임의 일부를 받아오는 기능을 사용하였다.
```python
df[df['gdp'] >= 100.0]['country']
```
또한 각 지역별 top5 GDP를 받아오기 위해서는 Group by 함수를 두번 이용해 지역별 top 5 국가를 추리고, 지역별 평균을 찾았다.
```python
top5 = gdpData.groupby('Geographical subregion').apply(lambda x: x.sort_values('IMF Forecast').head(5))
top5 = top5.reset_index(level = 0, drop=True)
top5 = top5.groupby('Geographical subregion')['IMF Forecast'].mean()
```

반면, 데이터베이스를 이용한 IMF데이터 가공을 위해서는 SQL 쿼리문을 이용해서 처리했다.
다음은 2024년 GDP데이터 중 100.0 Billion 달러를 넘는 데이터를 가진 국가명을 받아오는 쿼리이다.
```sql
SELECT DISTINCT i.name
FROM imf_gdp g
JOIN iso_country_name i ON i."alpha-3" = g.country
WHERE g."2024" >= 100.0;
```
다음은 1980년 GDP데이터에서 각 sub-region별 상위 5개국 GDP의 평균을 가져오는 쿼리문이다.
```sql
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
쿼리로 받아온 데이터를 유저에게 보기 쉬운 방식으로 보여준다.

### 고찰

* wikipeida 페이지가 아닌, IMF 홈페이지에서 직접 데이터를 가져오는 방법은 없을까요? 어떻게 하면 될까요?

> 이 부분은 IMF 홈페이지를 찾다가 국가별 GDP 정보를 json으로 보내주는 API를 찾아서 쉽게 해결할 수 있었다. API 없이 웹 페이지를 찾으면 시각화 된 자료만 있어서 데이터 추출 난이도가 상승할 것으로 예상된다.

* 만약 데이터가 갱신되면 과거의 데이터는 어떻게 되어야 할까요? 과거의 데이터를 조회하는 게 필요하다면 ETL 프로세스를 어떻게 변경해야 할까요?

>우선 "과거 데이터"의 정의와 과거 데이터 조회의 목적을 명확하게 정의할 필요가 있다. "과거 데이터"가 이전에 인터넷에서 받아온 데이터 전체를 의미하는지, 과거(지난 년도)의 GDP정보를 의미하는지를 우선 정의해야 할 필요가 있다. 우선 후자라면 그냥 IMF 홈페이지에서 받아온 정보를 사용하면 된다. url에 쿼리로 년도 지정을 안하면 1980년도 자료부터 순차적으로 2D데이터로 전해준다. 전자라면, 한 번 받을 때마다 2D 데이터가 쌓이는 꼴이 된다. 데이터베이스에 넣을때도 생각을 해봐야 한다. 매번 받을 때마다 페이지를 새로 만들것인지 다른 방법을 사용할 것인지. 우리팀의 해답은 다음과 같았다:
> * 새로운 데이터를 추가할 때, 열을 계속 추가로 붙이면서 데이터를 저장한다.
> * 위 방법의 연장으로 새로운 데이터를 추가할 때, 기존 데이터는 JSON으로 바꿔서 데이터 베이스에 넣고, 기존 테이블은 새로운 데이터로 채운다. 이 방법은 기존의 데이터가 이후로 자주 쓰이지 않는다는 전제에서 고민한 방법이다.
> * 시계열 데이터를 위한 데이터베이스를 사용한다. 아키텍쳐가 달라서 시계열 데이터 입출력이 훨씬 빠르다고 한다.

IMF에서 넘겨주는 데이터는 국가명을 알파벳 3글자로 보내준다. ISO 기준과 부합하는 이름이라 ISO 자료와 맵핑이 쉬웠다. 반면에 유저가 작성하는 wikipedia의 경우에는 통일된 국가명 기준이 없어서 매칭이 잘 되지 않았다. 당장 미국부터 매칭이 되지 않는다. 표준화의 중요성을 느낄 수 있었지만, 데이터 프로덕트를 만드는 과정은 결국 표준이 없는 데이터를 표준으로 가공해야 할 수도 있다. 데이터의 예외처리를 세심하게 할 필요가 있음을 느꼈다.

함수 실행의 안정성 측면에서도 생각해 볼 점이 있다. 지금 다루는 데이터는 row가 많아봐야 250 정도밖에 되지 않는 정보이다. 따라서 처리하는 데이터의 크기가 1MB가 채 되지 않아 간단하게 함수를 작성해도 잘 작동한다. 하지만 row나 column이 많아지면서 컴퓨터가 처리하기 버거운 크기를 가진 데이터를 처리한다면 여러가지 처리가 추가로 필요할 것이다. 다음을 생각해 볼 수 있다:

> * 함수의 출력을 안전한 곳에 저장하기
> * 기능별로 함수를 나누고 최대한 범용성 있게 데이터를 처리하기
>   * 이렇게 함수를 나눠 놓으면 단계별로 데이터 프로세싱이 진행되며 중간에 백업/복원하기 쉬워진다.

결론적으로 데이터 프로세싱이 엄청 오래 걸리는 작업의 경우에는 프로세싱에 투입한 시간, 자원을 중간에 어떤 요소에 의해 날리지 않게 하기 위한 노력을 해야할 것이다.