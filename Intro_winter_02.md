# Pandas

**kaggle에서 [COVID-19 DATASET](https://www.kaggle.com/imdevskp/corona-virus-report)을 사용**  

## Pandas 시작하기

### 1. 복습 : Table
- Pandas는 테이블 역할 대체하기 위해 많이 사용한다.  
- 행과 열을 이용해서 데이터를 저장하고 관리하는 자료구조이다. (컨테이너)    
- 주로 행은 개체, 열은 속성을 나타낸다.  

### 2. Pandas library 설치 및 시작하기
명령 프롬프트 > `pip install pandas`  
jupyter notebook > `import pandas`  
```python
import pandas as pd
```

## Pandas로 1차원 데이터 다루기 - Series

### 1. What is Series?

- 1차원이며 라벨링된 **array**
- 인덱스를 지정해줄 수 있다.
- 왼쪽에는 Index, 오른쪽에는 인덱스에 해당되는 Value가 나오며 마지막에는 dtype이 나온다.
```python
s = pd.Series([1, 3, 9, 16, 26])
t = pd.Series({'one':1, 'two':2, 'three':3, 'four':4, 'five':5})
```

### 2. Series는 numpy array와 유사하다.

- 인덱싱 기능 `s[1]`
- 슬라이싱 기능 `t[0:2]`
- 조건문 가능 `s[s > s.median()]`
- Series 안의 Series `s[[3, 1, 4]]`
- Numpy와 같이 사용 가능 `np.exp(s)`
- Series 데이터 타입 확인 가능 `s.dtype`

### 3. Series는 dict와 유사하다

**dictionary는 Key와 Value와 한 쌍으로 이루어진 자료형으로 `{key:value}` 형식으로 구성되어 있다.**
- Series의 값 추가 `t['six'] = 6`
- Series 안의 특정 Value 확인 `'six' in t`
- Series 안에 특정 Value 확인 후 없으면 0 반환 `t.get('seven',0)`

### 4. Series에 이름 붙이기

- `name` 속성을 가지고 있다.
- 처음 Series를 만들 때 이름을 붙일 수 있다.
```python
s = pd.Series(np.random.randn(5), name="random_nums")
s.name = "임의의 난수"
```

## Pandas로 2차원 데이터 다루기 - Dataframe

### 1. What is Dataframe?

- 2차원의 라벨링된 **Table**  
- 인덱스를 지정할 수 있다.
```python
d = {"height": [1, 2, 3, 4], "weight":[10, 20, 30, 40]}
df = pd. DataFrame(d)
df.dtypes ## 각 Column 별로 type 확인
```

### 2. CSV에서 Dataframe로

- Comma Seperated Value 파일을 DataFrame으로 생성한다.
- `.read_csv()`를 이용한다. ]
```python
covid = pd.read_csv("./Covid-19/country_wise_latest.csv")
```

## Pandas 활용하기

### 1. 일부만 관찰하기

- `head(n)` : 처음 n개의 데이터 추출
- `tail(n)` : 마지막 n개의 데이터 추출

### 2. 데이터 접근하기

- `df['column_name']` 
- `df.column_name` 
 
**Column의 type은 Dataframe의 각 Colum은 Series이다.**  
- `type(df['column_name'])`
- 인덱싱 가능
- 슬라이싱 가능

### 3. 조건을 이용해서 데이터 접근하기

- `df[df['column_name] > 100]`
- `df[df['column_name] == 'Value']`  

**범주 종류 확인**  
`df['column_name'].unique()` 

### 4. 행을 기준으로 데이터 접근하기

예시로 도서관 정보 데이터 만들기
```python
book_dict = {"Available":[True, True, False], "Location":[102, 806, 403], "Genre":["Poem", "Fantasy", "Biology"]}
books_df = pd.DataFrame(book_dict, index=['윤동주 시집', '보건교사 안은영', '이기적 유전자'])
```
- 인덱스를 이용해서 가져오기 : `.loc[row, col]` or `.loc[row][col]`
- 숫자 인덱스 이용해서 가져오기 : `.iloc[rowidx, colidx]` -> 슬라이싱 가능

### 5. groupby

- **Split** : 특정 기준을 바탕으로 DataFrame을 분할
- **Apply** : 통계함수`ex. sum(), mean()`를 적용해서 각 데이터 압축
- **Combine** : Apply된 결과를 바탕으로, 새로운 Series를 생성 (group_key : applied_value)  
- 간단한 통계함수
    - count : 요소개수
    - sum : 합
    - mean : 평균
    - abs : 절대값
    - median : 중앙값
    - min : 최소값
    - max : 최대값
    - mode : 최빈값
    - std : 표준편차
    - var : 편차
    - armin : 최소값을 가진 색인 위치
    - armax : 최대값을 가진 색인 위치
    - idxmin : 최소값을 가진 색인 값
    - idxmas : 최대값을 가진 색인 값
    - describe : 시리즈 혹은 데이터프레임 각 열에 대한 요약 통계