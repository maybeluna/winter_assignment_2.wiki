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