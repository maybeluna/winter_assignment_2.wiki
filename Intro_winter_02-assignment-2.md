# 인트로 팀 겨울 학기 과제 2

## 1. covid 데이터에서 100 case 대비 사망률 (Deaths / 100 Cases)이 가장 높은 국가는?

**데이터 확인**
```python
covid["Deaths / 100 Cases"]
```

**1차 시도 😂** 
```python
covid[covid['Deaths / 100 Cases'].max()][0, 0]
### max 자체가 색인 위치를 가져오는 것이 아니라서 그 값 그대로 가지고 와서 KeyError가 난 듯 하다.
```

**2차 시도 😊**
```python
covid['Country/Region'][covid['Deaths / 100 Cases'].argmax()]
### 최대값의 색인 위치를 색출하는 armax를 이용하였다.

covid['Country/Region'][covid['Deaths / 100 Cases'].idxmax()]
### 최대값의 색인의 값을 반환화는 idxmax를 이용하였다.

covid[covid['Deaths / 100 Cases']==covid['Deaths / 100 Cases'].max()].iloc[0, 0] 
### max()를 사용한 방법이다.
```

> **과제 2-1 느낀점**  
> 초반에는 max 함수를 `covid[covid['New cases'] > 100]` 이러한 방식으로 이용하려고 했는데 계속 에러가 났다. 곰곰히 생각 해보니까 `max()`의 경우 최대값을 추출하여 색인 위치를 알 수 없기 때문이라는 것을 깨닫고 방법을 변형 해보았다. armax의 경우 색인 위치를 찾을 수 있어 값을 도출하기 용이했다. 그 다음에는 max 함수를 이용해서 값을 도출해는 것도 시도해보았다. 사실 구글링을 통해 얻은 방법인데 `covid['Deaths / 100 Cases']==covid['Deaths / 100 Cases']` 왜 이런식으로 쓰이는지는 아직 이해를 못하겠다. 좀 더 생각해보아야 할 것 같다.

## 2. covid 데이터에서 신규 확진자가 없는 나라 중 WHO Region이 'Europe'를 모두 출력하면?  
💡 Hint: 한 줄에 동시에 두 가지 조건을 Apply하는 경우 Warning이 발생할 수 있습니다.

**1차 시도 😊**
```python
nczero = covid[covid['New cases'] == 0]
nczero[nczero['WHO Region'] == 'Europe']
### Hint를 바탕으로 두 가지 조건을 줄로 나누었다.
```

> **과제 2-2**  
> 과제 2-2는 hint 덕분에 용이하게 추출하였다.

### 3. [다음 데이터](https://www.kaggle.com/neuromusic/avocado-prices)를 이용해 각 Region 별로 아보카도가 가장 비싼 평균가격(AveragePrice)을 출력하면?

1. region 별로 데이터 나누기
2. 각 region에서 가장 비싼 평균 가격 찾고 출력

**Dataframe 생성**
```python
avopri = pd.rea뎅d_csv("./Avocado_prices/avocado.csv")
avopri.head(5)
```

**데이터 확인**
```python
avopri['region'].unique()
```

**1차 시도😊**
```python
avo_by_region = avopri['AveragePrice'].groupby(by = avopri["region"])
avo_by_region.groups ## 튜플 형식으로 그룹 별 데이터 확인
avo_by_region.max()
### 이미 평균 가격이 존재하여 max를 활용하여 가장 비싼 가격을 출력했다.
```

**확인**
```python
avo_region_idx = avopri.set_index(['region'])
avo_region_idx
avo_region_idx.loc["Albany"]["AveragePrice"].max()
### 최대값을 구했는 지 확인을 하였다.
```

> **과제2-3**  
> 사실 groupby 후 max 함수를 쓸 수 있는 지 모르고 엄청 다양한 방법으로 각 그룹 별 평균 가격을 추출해보려고 노력했다. 그러나 혹시나 하는 마음에 max 함수를 바로 써보았는데 쉽게 추출되어 생각보다 허무했다. 노력하는 중에 `set_index`를 발견하여 그것을 이용해서 실제로 최대값을 구했는지 점검해보았다.

