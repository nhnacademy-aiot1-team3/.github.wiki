# 1. 시계열 데이터의 속성

* 분석에 앞서서 시계열 데이터의 특징과 처리 방식을 간단하게 정리해봅니다.

## 1-1. 시계열 데이터의 정의

* 데이터는 관측 시점과 변수에 따라 크게 2종류로 구분될 수 있습니다.
  * 횡단면(비시계열) 데이터 (Cross-Sectional)
    * 한 시점에 여러 변수에 대한 자료를 수집한 것
  * 시계열(종단면) 데이터 (Time-Series)
    * 시간의 흐름에 따라 한 변수에 대한 자료를 수집한 것
    * Longitudinal Data라고도 불립니다.
* 횡단면 데이터와 시계열 데이터가 병합된 데이터를 Panel 데이터라고 부릅니다.
  * 관측치(변량) 2개 이상을 시점 2개 이상으로 누적
  * 일반적으로 패널 데이터들은 Truncation(누락)되거나 Censoring(검열)되어있는 경우가 많은데, 이를 Unbalanced Panel Data라고 부릅니다.

## 1-2. 시계열 데이터의 특징과 형태

* 시계열 자료는 추세변동, 계절변동 등 크고 작은 다양한 변동요인들이 다중적으로 중첩되어 있습니다.
* 시계열 데이터의 구성 요소
  * 계절성(Seasonal)
  * 추세성(Trend)
  * 순환성(Cycle)
  * 불규칙요소(Irregular, Residual)
* 시계열 데이터의 형태는 크게는 다음과같이 분류됩니다.
  * 계절변동
  * 추세변동
  * 계절적추세변동
  * 순환변동
  * 우연변동 : 이를 White Noise라고도 불립니다.

## 1-3. 백색잡읍(White Noise)

* 백색잡음(White Noise)이란 패턴이 남아있지 않고 무작위로 야기되는 잡음을 의미합니다.
  * 시계열 데이터를 전처리한다는 것은 백색잡음으로 얻어내는 것을 의미한다 볼 수 있고, 이러한 백색잡음을 통해 모델에서 시계열 데이터 분석과 예측을 실시할 수 있게 됩니다.
* 백색잡음은 2가지 속성을 만족해야하고, 하나라도 만족하지 않으면 모델에 대한 개선여지가 있음을 의미합니다.
  * 잔차들은 평균이 0인 정규분포이며, 일정한 분산을 가져야 한다.
  * 잔차들이 시간의 흐름에 따른 상관성이 없어야 한다.
    * 이러한 상관성을 자기상관성(Autocorrelation)이라 부릅니다.
    * 각 데이터 포인트가 각각 독립성을 지니는 것은 시계열 데이터의 기본적인 가정이기도 하며 이를 i.i.d. 라고도 부릅니다. (individually and independently distributed)
    * 이러한 상관성은 ACF, PACF등과 같은 함수들을 통해 확인해 볼 수 있으며 이에 대한 내용은 뒤에서 자세히 다룰 것입니다.
* 시계열 예측 모델이 실제 현상의 트렌드 및 주기를 잘 반영할 수록 잔차의 변동이 작아지게 되고 이를 바탕으로 모델이 개선되었는지 여부를 파악할 수 있습니다.
  * 잔차 진단의 결과는 주로 시각화로 확인 할 수 있습니다.

## 1-4. 잔차 진단 (시계열 데이터 모델의 기본가정들)

* 잔차에 대한 진단은 정상성, 정규분포, 자기상관성, 등분산성 총 4가지를 검정하게 되며, 이러한 특성은 시계열 데이터 모델의 기본가정들이기도 합니다.
* 정상성(Stationarity)
  * 시간에 관계없이 일정한 상태를 유지하는 것
    * 자기상관성과 등분산성을 아우르는 개념입니다.
  * 내재적인 패턴의 존재를 의미하는 단위근(Unit Root) 존재여부를 검정합니다.
  * 대표적으로는 ADF 검정(Augemented Dickey-Fuller Test), KPSS 검정(Kwiatkowski-Phillips-Schmidt-Shin Test)이 있고, 이 둘의 귀무가설을 서로 반대임을 주의해야합니다.
    * ADF 검정의 귀무가설($H_0$) : 단위근(Unit Root) 존재한다 (비정상)
    * KPSS 검정의 귀무가설($H_0$) : 단위근(Unit Root)이 없다 (정상)
* 정규분포(Normal distribution)
  * 귀무가설($H_0$) : 정규분포를 따른다.
  * 대립가설($H_a$) : 정규분포를 따르지 않는다.
  * Shapiro-Wilk test, Kolmogorov-Smirnov test 등 다양한 방법들이 있습니다.
* 자기상관성(Autocorrelation)
  * 귀무가설($H_0$) : 시간이 지나면 autocorrelation 은 0이다. 자기상관관계가 없다.
  * 대립가설($H_a$) : 시간이 지나면 autocorrelation 은 0이 아니다. 자기상관관계가 있다.
  * Ljung-Box test, Portmanteau test 등 다양한 방법들이 있습니다.
* 등분산성(Homoscedasticity)
  * 귀무가설($H_0$) : 시간이 지나면 등분산이다.
  * 대립가설($H_a$) : 시간이 지나면 등분산이 아니다. 발산하는 분산이다.
  * Goldfeld-Quandt test, Breusch-Pagan test 등 다양한 방법들이 있습니다.

## 1-5. 시계열 데이터의 처리

* 시계열 데이터는 추세변동, 계절변동 등 크고 작은 다양한 변동요인들이 다중적으로 중첩되어 있습니다.
* 이러한 시계열 데이터의 분석을 수행할 때에는 크게 2가지의 접근법을 이용할 수 있습니다.
  * 요소분해법(Decomposision) : 내포된 변동요인이 고정적인 패턴을 보이는 경우
    * 가법모형(Additive)
      * $y_t = S_t + T_t + C_t + R_t$
      * 선형적이고, Trend, Seasonal, Cycle이 서로 독립적이라 가정할 수 있는 경우에 이용됩니다.
    * 승법모형(Multiplicative)
      * $y_t = S_t ∗ T_t ∗ C_t ∗ R_t$
      * 비선형적이고, Trend, Seasonal, Cycle이 서로 영향을 주고받는 경우에 이용됩니다.
  * 평활법(Smooting) : 다양한 변동요인이 고정적인 패턴을 보이지 않는 경우
    * 이동평균 평활법(MA Smoothing)
      * 과거로부터 현재까지의 시계열 자료를 대상으로 일정 기간별 이동평균을 계산하고 이들의 추세를 통해 다음 기간을 예측
    * 지수평균 평활법(Exponential Smooting)
      * 모든 시계열 자료를 사용하여 평균을 구하고, 시간의 흐름에 따라서 최근 시계열에 더 많은 가중치를 부여하여 미래의 값을 예측
* 시계열 데이터 처리 방법들
  * 변동폭이 일정하지 않은 경우 : log 변환
  * 추세, 계절성이 존재하는 경우 : 차분(differencing)

## 2. 시계열 확률모형(Stochastic Model)

* 분석 모형에 따라 추정값과 관측값의 차이인 잔차(Residual)의 시계열 자료(Residual Error Series)는 확률 과정을 통해 나타낼 수 있습니다.
  * 이때 고려되는 모델이 확률모형(Stochastic Model)입니다.
  * 시계열 분석 모델이 실제 현상과 적합한 경우에 시계열 자료는 백색잡음(White Noise)이 된다는 가정을 바탕으로 합니다.
  * $x_t = y_t − \hat{y_t} = ~ N(0,σ^2)$
  * 즉, 잔차는 서로 독립적인 경우에 시계열 분석 모델이 실제 현상을 잘 설명하고 있다고 해석할 수 있음을 의미합니다.
* 확률모형의 분석은 다음의 4가지 단계를 걸쳐 수행됩니다.
  * 모델 설정(Model Identification)
    * ACF, PACF 같은 지표와 ARMA, ARIMA와 같은 프로그램을 이용해 적합한 모형을 선택합니다.
  * 모수 추정(Parameter Estimation)
    * 설정한 모델에 따라 모수(계수)를 추청하고 적합성을 검토합니다.
  * 통계적 검정(Statistical Testing)
    * 모델의 적합도에 따른 잔차의 정상성과 분석결과에 대한 검정을 수행합니다.
  * 예측(Forecasting)
    * 시계열 분석 모델을 통해 미래의 값을 예측합니다.

### AR 모델 (AutoRegressive Model)

* 자기상관성을 시계열 모형으로 구성한 것으로, 변수의 과거 관측값의 선형 결합을 통해 변수의 미래값을 예측하는 모델입니다.
* 이전의 관측값이 이후의 관측값에 영향을 준다는 아이디어에 기반하고 있습니다.
* 파라미터 값으로는 p를 이용하며 AR(p)의 형태로 나타낼 수 있습니다.
* $y_t = c + ϕ_1 y_t−1 + ϕ_2 y_t−2 + ⋯ + ϕ_p y_t−p + ϵ_t$
* $y_t$는 t시점의 관측값, c는 상수, ϕ는 가중치, $ϵ_t$는 오차항을 의미합니다.
  * 오차항은 평균이 0, 분산이 1인 표준정규분포를 따르는 백색잡음입니다.

### MA 모델 (Moving Average Model)

* 예측 오차를 이용하여 미래값을 예측하는 모델입니다.
* 파라미터 값으로는 q를 이용하며 MA(q)의 형태로 나타낼 수 있습니다.
* $y_t = c + θ_1 ϵ_t−1 + θ_2 ϵ_t−2 + ⋯ + θ_q ϵ_t−q + ϵ_t$
​
### ARMA 모델 (안정시계열 모델)

* p개의 자기 자신의 과거값과 q개의 과거백색 잡음의 선형조합을 의미하고, AR(p) 모형과 MA(q)모형이 합쳐진 모델입니다.
* AR(p)모형의 정상성, MA(q)모형의 가역성 조건을 만족해야 합니다.
* 파라미터 값으로는 p,q를 이용하며, ARMA(p,q)의 형태로 나타낼 수 있습니다.
* $y_t = AR(p)+MA(q)$
* $y_t = c + ϕ_1 y_t−1 + ϕ_2 y_t−2 + ⋯ + ϕ_p y_t−p + ϵ_t + θ_1 ϵ_t−1 + θ_2 ϵ_t−2 + ⋯ + θ_q ϵ_t−q$
* ARMA는 값을 0을 주게 되면 AR, MA 모델과 동일해집니다.
  * ARMA(1, 0) = AR(1)
  * ARMA(0, 1) = MA(1)
* ARMA(1,1)은 가장 흔한 형태의 정상시계열 모델입니다.
  * 성능 벤치마크로써 베이스 모델의 역할도 수행할 수 있습니다.

### ARIMA 모델 (불안정 시계열 모델)

* ARMA 모델에서 d차 차분을 추가적으로 적용시킨 모델로 비정상시계열에도 바로 적용할 수 있다는 장점이 있습니다.
* ARIMA(p,d,q) : d차 차분한 데이터에 AR(p)모형과 MA(q)모형을 합친 모델
* I는 Integrated를 뜻하고 이는 '누적'을 의미합니다.
* ARIMA 모델 -> AR, MA
  * ARIMA(p,0,0) = AR(p)
  * ARIMA(0,0,q) = MA(q)
* p,d,q 값은 AIC, BIC, ACF, PACF등 다양한 방법을 통해서 선택할 수 있습니다.
  * 자기상관(p,q)은 ACF, PACF 그래프를 그려서 확인합니다.

## 2-2. 자기상관함수(ACF, PACF)

### ACF(AutoCorrelation Function)

* 시차(lag)에 따른 연속적인 관측값 사이의 상호 연관관계를 의미하며, 시차가 커질 수록 0에 수렴하게 됩니다.
* 동일한 변수를 시점을 달리하여 관측했을 때 시점에 따라 다른값 사이의 상호 연관관계를 척도로 나타낸 것입니다.
* ACF를 통해서 시계열 자료의 정상성을 파악할 수 있습니다.
* 정상시계열인 경우엔 상대적으로 빠르게 0에 수렴하고, 비정상시계열은 천천히 감소합니다.
* $y_t$와 $y_t+k$의 자기상관을 구하는 식
  * ![image](https://github.com/nhnacademy-aiot1-team3/.github/assets/143979590/19558053-51a9-4394-acfd-8d12773f18b4)

* MA, ARMA, ARIMA에서 q값을 구하는 경우에 ACF 그래프를 통해서 구할 수 있으며, 0으로 수렴하게되는 시점을 q값으로 잡으면 됩니다.
  * 정확하게는 0을 중심으로하는 신뢰구간(95%에선 $0±{{1.96} \over \sqrt{n}}$)에 진입하는 최초의 시점을 q값으로 설정합니다.
* 시계열 데이터가 MA의 특성을 띄는 경우 ACF는 급격하게 감소합니다.

### PACF(Partial ACF)

* 부분자기상관함수
* 시차(lag)에 따른 편자기상관을 의미하며, 시차가 다른 두 시계열간의 순수한 상호연관관계를 의미합니다.
* $y_t$와 $y_t+k$의 순수한 상관관계로 두 시점 사이에 포함된 모든 값($y_t−1$, $y_{t_2}$, ⋯, $y_t−k+1$)들의 영향을 제거하여 상관관계를 정의합니다.
* $y_t$와 $y_t+k$의 편자기상관을 구하는 식
  * ![image](https://github.com/nhnacademy-aiot1-team3/.github/assets/143979590/d7170a01-a8fc-4235-8e34-b62d4acf6323)
* AR, ARMA, ARIMA에서 p값을 구하는 경우에 PACF 그래프를 통해서 구할 수 있으며, 0으로 수혐하게 되는 시점을 p값으로 잡으면 됩니다.
  * 정확하게는 0을 중심으로하는 신뢰구간(95%에선 $0±{{1.96} \over \sqrt{n}}$)에 진입하는 최초의 시점을 p값으로 설정합니다.
* 시계열 데이터가 AR의 특성을 띄는 경우 PACF는 급격하게 감소합니다.

---
# 예제

## 3. Python 실습 (ARIMA)

* Bindukuri 지역의 일간 평균기온 시계열 데이터를 통한 python 실습입니다.

```python
# 라이브러리 불러오기
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
```

### 데이터 불러오기

```python
# 데이터 불러오기
df0 = pd.read_csv('Bindukuri_temperature.csv')
print(df0.shape)
display(df0.head(5))
display(df0.tail(5))
```

* ![image](https://github.com/nhnacademy-aiot1-team3/.github/assets/143979590/de2c2c24-496f-4751-8bac-e0dd9c343085)
* 데이터 확인하기 (결측치여부, column 타입)

```python
df0.info()
'''
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 751 entries, 0 to 750
Data columns (total 2 columns):
 #   Column    Non-Null Count  Dtype  
---  ------    --------------  -----  
 0   Date      751 non-null    object 
 1   MeanTemp  751 non-null    float64
dtypes: float64(1), object(1)
memory usage: 11.9+ KB
'''
```

### EDA(탐색적 데이터 분석)

* 'Date' 열을 datetime형으로 변환하기

```python
ts0 = df0.copy()
ts0['Date'] = pd.to_datetime(ts0.Date, format='%Y-%m-%d')
ts0.info()
'''
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 751 entries, 0 to 750
Data columns (total 2 columns):
 #   Column    Non-Null Count  Dtype         
---  ------    --------------  -----         
 0   Date      751 non-null    datetime64[ns]
 1   MeanTemp  751 non-null    float64       
dtypes: datetime64[ns](1), float64(1)
memory usage: 11.9 KB
'''
```

* (번외) 연,월,일,요일 정보를 추출해보기
  * 필요에 따라서 분석을 진행하고자 할 때 유용하게 쓰일 수 있습니다.

```python
ts1 = ts0.copy()
# 연도
ts1['Year'] = ts1.Date.dt.year
# 월
ts1['Month'] = ts1.Date.dt.month
# 일
ts1['Day'] = ts1.Date.dt.day
# 요일
ts1['Day_name'] = ts1.Date.dt.day_name()
ts1
```

* ![image](https://github.com/nhnacademy-aiot1-team3/.github/assets/143979590/dbd0942e-3d1a-4221-9cca-27edf3db2b83)
* 필요한 Column만 남기고 날짜를 인덱스로 변환하기

```python
# 필요한 column만 남기기
ts = ts1.loc[:, ['Date', 'MeanTemp']]
# 인덱스 설정 후 drop
ts.index = ts.Date
ts = ts.drop(columns="Date")
ts
```

* ![image](https://github.com/nhnacademy-aiot1-team3/.github/assets/143979590/f0a8937d-1c3f-4634-99c8-217bb83e6f74)
* 시각화 함수 정의 및 분포 시각화

```python
# 시각화 함수 정의
def plot_ts(data, color, alpha, label):
    
    plt.figure(figsize=(11,5))
    plt.plot(data, color=color, alpha=alpha, label=label)
    plt.title("Mean Temperature of Bindukuri")
    plt.ylabel('Mean temperature')
    plt.legend()
    plt.show()

plot_ts(ts, 'blue', 0.25, 'Original')
```

* ![image](https://github.com/nhnacademy-aiot1-team3/.github/assets/143979590/3e108412-4f69-44b0-b264-549b35768e45)

### 시계열 데이터의 정상성 검정: ADF

* statsmodels의 adfuller 함수를 통해 검정 실시
  * 출력값 순서
    * ADF 통계량
    * p-value
    * usedlag (The number of lags used)
    * nobs (The number of observations used for the ADF regression and calculation of the critical values.)
    * critical values (기각역)
    * icbest (The maximized information criterion if autolag is not None.)

```python
from statsmodels.tsa.stattools import adfuller

adfuller(ts, autolag='AIC')

'''
(-1.4095966745887758,
 0.5776668028526356,
 11,
 739,
 {'1%': -3.439229783394421,
  '5%': -2.86545894814762,
  '10%': -2.5688568756191392},
 2474.854578321788)
'''
```

* ADF 결과 중 통계량, p-value, 기각역을 계산하고 출력하는 함수 정의 및 실행

```python
def ADF_test(data):
	# ADF 실시
    results = adfuller(data, autolag='AIC')
    
    # 통계량
    s = results[0]
    # p-value
    p = results[1]
    # 기각역
    cv = results[4]
    
    # 출력
    print('-'*30)
    print('Augemented Dickey-Fuller Test')
    print('H0 : 단위근이 존재한다 (비정상 시계열)')
    print('Ha : 단위근이 없다 (정상 시계열)')
    print('Critical Values : {}'.format(cv))
    print('-'*30)
    print('Test Statistics : {:.4f}'.format(s))
    print('p-value : {:.4f}'.format(p))
    print('-'*30)

# ts 데이터로 ADF 실행해보기
ADF_test(ts)

'''
------------------------------
Augemented Dickey-Fuller Test
H0 : 단위근이 존재한다 (비정상 시계열)
Ha : 단위근이 없다 (정상 시계열)
Critical Values : {'1%': -3.439229783394421, '5%': -2.86545894814762, '10%': -2.5688568756191392}
------------------------------
Test Statistics : -1.4096
p-value : 0.5777
------------------------------
'''
# 영가설 기각 불가 : 단위근이 존재함. 비정상 시계열이다.
```

* 이동 평균 함수를 이용한 평균 및 표준편차 분포 시각화

```python
def plot_rolling(data, roll_size):
    # 이동평균함수(rolling) - 평균, 표준편차
    roll_mean = data.rolling(window=roll_size).mean()
    roll_std = data.rolling(window=roll_size).std()
    
    # 시각화
    plt.figure(figsize=(11,5))
    plt.plot(data, color='blue', alpha=0.25, label='Original')
    plt.plot(roll_mean, color='black', label='Rolling mean')
    plt.plot(roll_std, color='red', label='Rolling std')
    plt.title('Rolling Mean & Standard Deviation')
    plt.ylabel("Mean Temperature")
    plt.legend()
    plt.show()

# 함수 실행
plot_rolling(ts, 6)
```

* ![image](https://github.com/nhnacademy-aiot1-team3/.github/assets/143979590/e90d8058-5385-46d5-b190-fbde6a9724be)

### 차분(Differencing)으로 정상시계열 만들기

* 방법1 : .shift()함수를 이용

```python
# ts에서 ts.shift(1)을 빼기 (1차 차분)
ts_diff = ts - ts.shift() # default=1임

# 시각화
plot_ts(ts_diff, color='blue', alpha=0.25, label='differencing')
```

* ![image](https://github.com/nhnacademy-aiot1-team3/.github/assets/143979590/36921a11-35b5-440c-9e2d-76bdc60e14be)

* 이동평균 시각화 및 ADF 테스트 실시

```python
plot_rolling(ts_diff, 6)
ADF_test(ts_diff.dropna())
```

* ![image](https://github.com/nhnacademy-aiot1-team3/.github/assets/143979590/0ae90815-8f32-4c23-aa9c-7af6390a8436)

```python
'''
------------------------------
Augemented Dickey-Fuller Test
H0 : 단위근이 존재한다 (비정상 시계열)
Ha : 단위근이 없다 (정상 시계열)
Critical Values : {'1%': -3.439229783394421, '5%': -2.86545894814762, '10%': -2.5688568756191392}
------------------------------
Test Statistics : -11.6790
p-value : 0.0000
------------------------------
'''
```

* 방법2 : .diff()함수 이용
  * 이게 더 간단하고 결측치 처리도 한번에 실시할 수도 있음

```python
# 차분
ts_diff2 = ts.diff().dropna()

# ADF 테스트
ADF_test(ts_diff2)
'''
------------------------------
Augemented Dickey-Fuller Test
H0 : 단위근이 존재한다 (비정상 시계열)
Ha : 단위근이 없다 (정상 시계열)
Critical Values : {'1%': -3.439229783394421, '5%': -2.86545894814762, '10%': -2.5688568756191392}
------------------------------
Test Statistics : -11.6790
p-value : 0.0000
------------------------------
'''
# 영가설 기각 : 단위근이 없다. 정상시계열이다.
```

### ARIMA로 평년 기온 예측하기

* ACF, PACF 실시 및 시각화

```python
# ACF and PACF 
from statsmodels.tsa.stattools import acf, pacf

# ACF
acf_20 = acf(x=ts_diff2, nlags=20)
# PACF
pacf_20 = pacf(x=ts_diff2, nlags=20, method='ols')

# 95% 신뢰구간 계산하기
confidence = 1.96/np.sqrt(len(ts_diff2))

# 시각화
plt.figure(figsize=(8,4))
# ACF
plt.subplot(1,2,1)
plt.plot(acf_20)
plt.axhline(y=0, linestyle='--', alpha=0.5)
plt.axhline(y=-confidence, linestyle='--', alpha=0.5)
plt.axhline(y=confidence, linestyle='--', alpha=0.5)
plt.title('AutoCorrelation Function')
# PACF
plt.subplot(1,2,2)
plt.plot(pacf_20)
plt.axhline(y=0, linestyle='--', alpha=0.5)
plt.axhline(y=-confidence, linestyle='--', alpha=0.5)
plt.axhline(y=confidence, linestyle='--', alpha=0.5)
plt.title('Partial AutoCorrelation Function')

plt.tight_layout()
```

* ![image](https://github.com/nhnacademy-aiot1-team3/.github/assets/143979590/f231e7ef-2687-42bf-a70d-5db9b5b2fce3)

* lag를 20에서 10정도로 줄여서 봐도 무방할 듯

```python
# ACF
acf_10 = acf(x=ts_diff2, nlags=10)
# PACF
pacf_10 = pacf(x=ts_diff2, nlags=10, method='ols')

# 95% 신뢰구간
confidence = 1.96/np.sqrt(len(ts_diff2))

# 시각화
plt.figure(figsize=(8,4))

plt.subplot(1,2,1)
plt.plot(acf_10)
plt.axhline(y=0, linestyle='--', alpha=0.5)
plt.axhline(y=-confidence, linestyle='--', alpha=0.5)
plt.axhline(y=confidence, linestyle='--', alpha=0.5)
plt.title('AutoCorrelation Function')

plt.subplot(1,2,2)
plt.plot(pacf_10)
plt.axhline(y=0, linestyle='--', alpha=0.5)
plt.axhline(y=-confidence, linestyle='--', alpha=0.5)
plt.axhline(y=confidence, linestyle='--', alpha=0.5)
plt.title('Partial AutoCorrelation Function')

plt.tight_layout()
```

* ![image](https://github.com/nhnacademy-aiot1-team3/.github/assets/143979590/6d6bb20e-3b5f-4090-a70b-cb64d6879d57)

```python
# ARIMA(p, d, q)
# 최적 q값 (신뢰구간 최초 진입 시점)
	# ACF (q, MA) = 3
# 최적 p값 (신뢰구간 최초 진입 시점)
	# PACF (p, AR) = 6 

# 예상되는 최적의 ARIMA 모델
	# ARIMA(6, 1, 3)
```

* ARMA(1,1) = ARIMA(1,0,1) 실시해보기 (벤치마크)

```python
# ARIMA
from statsmodels.tsa.arima.model import ARIMA

# index를 period로 변환해주어야 warning이 뜨지 않음
ts_copy = ts.copy()
ts_copy.index = pd.DatetimeIndex(ts_copy.index).to_period('D')

# 예측을 시작할 위치(이후 차분을 적용하기 때문에 맞추어주었음
start_idx = ts_copy.index[1]

# ARIMA(1,0,1)
model1 = ARIMA(ts_copy, order=(1,0,1))
# fit model
model1_fit = model1.fit()

# 전체에 대한 예측 실시
forecast1 = model1_fit.predict(start=start_idx)
```

* 예측 시각화 및 오차함수(MSE) 함수 정의 및 실시

```python
from sklearn.metrics import mean_squared_error

def plot_and_error(data, forecast):
    # MSE 계산
    mse = mean_squared_error(data, forecast)
    # 시각화
    plt.figure(figsize=(11,5))
    plt.plot(data, color='blue', alpha=0.25 , label='Original')
    plt.plot(forecast, color='red', label='predicted')
    plt.title("Time Series Forecast")
    plt.ylabel("Mean Temperature")
    plt.legend()
    plt.show()
    # MSE 출력
    print('Mean Squared Error : {:.4f}'.format(mse))

plot_and_error(ts[1:], forecast1)
```

* ![image](https://github.com/nhnacademy-aiot1-team3/.github/assets/143979590/414e4daa-b5d2-4442-b776-6044bf252103)

* 최적화 파라미터로 ARIMA실시해보기

```python
# 모델 파라미터 최적화 (p=6, d=1, q=3)
model2 = ARIMA(ts_copy, order=(6,1,3))
# fit
model2_fit = model2.fit()
# 예측
forecast2 = model2_fit.predict(start=start_idx)
# 시각화 및 MSE 연산
plot_and_error(ts[1:], forecast2)
```

* ![image](https://github.com/nhnacademy-aiot1-team3/.github/assets/143979590/1f76f7d8-1ba9-49df-9ea4-70b547bb2796)

* MSE가 상대적으로 줄어들었으므로(1.8389 -> 1.7304)성능의 개선이 이루어 졌음을 확인 가능!

## 4. Python 실습 2 - Auto ARIMA

* 현재까지는 ARIMA의 p,d,q값을 직접적으로 설정하는 방식을 통해 모델링과 최적화를 진행하였지만, ACF나 PACF의 경우엔 다소 주관적으로 판단해야하는 경우가 있었습니다.
* Auto ARIMA는 이러한 파라미터의 탐색과정을 자동화하여 보다 쉽고 정확하게 가장 높은 성능을 이끌어 낼 수 있도록 최적화할 수 있도록 하는 Tool이며, Auto ARIMA를 지원하는 다양한 라이브러리들이 있습니다.
  * 보통 머신러닝에서는 Grid Search나 Bayesian Search를 통해 하이퍼파라미터를 최적화하는데, Auto ARIMA는 Bayesian Search의 방식에 좀 더 가까운 방식으로 동작합니다.
  * stepwise algorithm : Hyndman and Khandakar (2008)의 알고리즘으로 가능한 모든 조합을 찾는 것이 아닌 주어진 상황에서 확률적으로 파라미터들을 바꾸어보면서 최적화를 진행하는 방식
* 본 실습에서는 pmdarima라는 파이썬 라이브러리를 통해 Auto ARIMA를 실시하였습니다.
  * 2017년의 주식정보를 통해 2018년도의 주식가격을 예측해보고, 실제값과 얼만큼의 차이가 나는지를 확인해보는 것이 목표!

```python
# 기본 라이브러리 불러오기
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
```

### 데이터 불러오기

* 어느정도 가공을 거친 데이터를 이용하였고, 기업명은 익명으로 처리하였습니다.

```python
# 데이터 불러오기 (첫 열을 datetime형태로 인덱스로 지정하여 불러오기)
df0 = pd.read_csv('stock_data.csv', index_col=0, parse_dates=True)
df0.info()
'''
<class 'pandas.core.frame.DataFrame'>
DatetimeIndex: 312 entries, 2017-01-03 to 2018-03-29
Data columns (total 2 columns):
 #   Column     Non-Null Count  Dtype  
---  ------     --------------  -----  
 0   company_A  312 non-null    float64
 1   company_M  312 non-null    float64
dtypes: float64(2)
memory usage: 7.3 KB
'''
```

* 불러온 데이터 확인

```python
print(df0.shape)
display(df0.head())
display(df0.tail())
```

* ![image](https://github.com/nhnacademy-aiot1-team3/.github/assets/143979590/49e384ad-7ad1-4099-9a90-f1f65f955d38)

* 결측치 확인

```python
df0.isnull().sum()
'''
company_A    0
company_M    0
dtype: int64
'''
```

* 필요한 column만 남기기 (A회사 데이터만 남기기)

```python
stock_a = df0[['company_A']]
stock_a
```

* 