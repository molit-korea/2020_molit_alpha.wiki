# 주제

## 포스트 코로나, 고령자의 안전한 이동을 위한 서울시 자치구 및 지하철역 분석

# 목차

### 1. 코로나가 서울시 대중교통에 미친 영향

- 코로나 전후 서울시 대중교통 이용 증감률 비교

### 2. 코로나 데이터 분석을 통한 고령층의 코로나 치명성 검증

- 연령별 누적 확진자 수 및 누적 사망자 수
- 연령별 치사율 비교
- 연령별 코로나 평균 치료일수

### 3. 고령층 지하철 이용현황

- 서울시 대중교통 이용인원 중 고령자 비율
- 고령층의 서울시 지하철 이용인원 비교

### 4. 유동인구와 코로나 감염과의 상관관계 분석

- 가설 검증 : 유동인구 수가 많은 지역에 코로나 감염자 수도 많을 것이다
- 서울시 자치구별 전체 유동인구와 고령 유동인구 상관관계 분석
- 시간대별 최대 고령 유동인구를 기록한 자치구 추출
- 서울시 자치구별  유동인구와  코로나 확진자 수 상관관계 분석

### 5. 유동인구와 지하철 이용인원간의 상관관계 분석

- 서울시 자치구별  유동인구와  지하철 이용률 상관관계 분석

### 6. 유동인구, 지하철 이용인원 모두 많은 구를 선정하고 해당 자치구의 지하철역 추출

- 2019년, 2020년 자치구별 고령자의 유동인구 및 지하철 이용인원 비교
- 서울시 자치구별 고령자의 지하철역 이용 현황 분석 
- 서울시 자치구별 집단감염 확진자 수 분석
- 서울시 자치구별 고령자의 지하철 이용이 많은 자치구 분석

### 7. 제언 : 향후 활용 방안

- 태그리스(Tagless) : 우대자용 게이트 시범운행 구 지정

# 활용 데이터

[DACON 제공 데이터]

* DS4C COVID-19 데이터
* KT 행정동별 유동인구 데이터
* 한국교통안전공단 교통카드 데이터

[외부 데이터]

* SKT 서울시 유동인구
* 서울시 노인여가 복지시설 자치구별 통계

# 데이터 기간 통일

* 2019년 1월 ~ 5월, 2020년 1월 ~ 5월

# 고령자: 60대 이상으로 정의

* 도로교통법 상 고령자 : 도로교통법 제 11조 고령자 (노인) 65세 이상
* 코로나확진자데이터(PatientInfo.csv)가 10세 단위로 연령이 구분되어 있음(10s, 20s, 30s, …)
* 따라서 60대 이상을 고령자로 설정

## 주제 선정 이유1. 대중교통 중 지하철 선택

1) 2019년 대비 2020년 대중교통(버스,지하철) 이용인원 증감률 확인

* 코로나 전(2019),후(2020) 버스 이용 증감률 -20.89%
* 코로나 전(2019),후(2020) 지하철 이용 증감률 -23.74%
* 버스보다 지하철 감소폭이 더 컸음

2) 2월부터 5월까지 지하철 이용 감소폭이 버스 이용 감소폭보다 더 큼

## 주제 선정 이유2. 고령자가 다른 연령층에 비해 코로나에 훨씬 더 취약함

* 누적 확진자 수는 20대 및 50대가 많은 반면 누적 사망자 수는 60대 이상이 대부분임
* 2020.06.30 기준 고령층 사망자가 92.9%를 차지함
* 치사율(Infection Fatality Rate = 사망자수/확진자수 * 100): 3월 중순 대구, 경북 지역의 신천지 교회발 집단 감염 사태 이후로 80대의 치사율이 치솟음

## 주제 선정 이유3. 지하철 이용 인원 중 고령층이 차지하는 비율 높음

* 일반인을 제외하면 특정 이용자 유형 중 고령층(15%)의 지하철 사용 비율이 눈에 띔


# 필요한 모듈 가져오기

<pre>
<code>
# 필요 라이브러리 실행
# folium이 설치 되어 있지 않다면 주석 풀고 설치하시면 됩니다.

import pandas as pd
import json
#!pip install folium
import folium
import numpy as np
import datetime as dt
import matplotlib.pyplot as plt
%matplotlib inline 
import seaborn as sns

#plotly
import plotly
import plotly.express as px
from plotly.subplots import make_subplots
import plotly.graph_objects as go
from plotly import tools

# for offline ploting
import plotly.offline as offline 

# cufflinks
import cufflinks as cf
cf.go_offline()

# for folium plugins(지도 및 마커 시각화)
import os 
import folium
from folium import plugins 
print(folium.__version__)

#googlemap
import googlemaps

#json 파일 불러오기
import json
</code>
</pre>

0.11.0

<pre>
<code>
# matplotlib 폰트 변경(한글 사용)
import platform

from matplotlib import font_manager, rc
plt.rcParams['axes.unicode_minus'] = False

if platform.system() == 'Darwin': 
    rc('font', family='AppleGothic')
elif platform.system() == 'Windows': 
    path = "c:/Windows/Fonts/malgun.ttf"
    font_name = font_manager.FontProperties(fname=path).get_name()
    rc('font', family=font_name)
else:
    print('Unknown system')
</code>
</pre>

# 한국교통안전공단 교통카드 데이터 전처리

## 대중교통 이용인원 데이터 불러오기

<pre>
<code>
# 첫 번째 40,000,000 rows 분할해서 불러오기
df_card_1 = pd.read_csv('../data/DM_PUBTRF_USESTF_T.dat', skiprows = range(0, 0), nrows=4e7, sep='|', header=None, )
columns = ['년도','년월','운행 일자','요일 구분','이용자 유형 코드','정산사 ID',
           '정산 지역 코드','교통수단 구분 코드','노선 ID','정류장 ID','시도 코드',
          '시군구 코드', '이용 지역 코드', '이용 인원']
df_card_1.columns = columns

</code>
</pre>

<pre>
<code>
C:\Anaconda3\lib\site-packages\IPython\core\interactiveshell.py:3071: DtypeWarning:

Columns (4,6,8,9) have mixed types.Specify dtype option on import or set low_memory=False.
</code>
</pre>

<pre>
<code>
df_card_1
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105146040-dab20100-5b42-11eb-9be1-e7a3cb012b3d.png)

<pre>
<code>
# 두 번째 40,000,000 rows 분할해서 불러오기
df_card_2 = pd.read_csv('../data//DM_PUBTRF_USESTF_T.dat', skiprows = range(0, 40000001), nrows=4e7, sep='|', header=None, )
df_card_2.columns = columns
</code>
</pre>

<pre>
<code>
df_card_2
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105146159-fe754700-5b42-11eb-9386-c6742b59a2b9.png)

<pre>
<code>
# 세 번째 40,000,000 rows 분할해서 불러오기
df_card_3 = pd.read_csv('../data/DM_PUBTRF_USESTF_T.dat', skiprows = range(0, 80000001), nrows=4e7, sep='|', header=None, )
df_card_3.columns = columns
</code>
</pre>

<pre>
<code>
df_card_3
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105146260-22d12380-5b43-11eb-9f19-0f36f7117d76.png)

<pre>
<code>
# 네 번째 40,000,000 rows 분할해서 불러오기
df_card_4 = pd.read_csv('../data/DM_PUBTRF_USESTF_T.dat', skiprows = range(0, 120000001), nrows=3e7, sep='|', header=None, )
df_card_4.columns = columns
</code>
</pre>

<pre>
<code>
C:\Anaconda3\lib\site-packages\IPython\core\interactiveshell.py:3071: DtypeWarning:

Columns (6,8,9) have mixed types.Specify dtype option on import or set low_memory=False.

</code>
</pre>

## 이용자 유형 데이터(DW_USER_TYPE.dat) - 경로자 코드 확인

<pre>
<code>
# 데이터 불러오기
user_type = pd.read_csv('../data/DW_USER_TYPE.dat',
                        encoding='utf-8',sep='|',header=None)

# 컬럼이름 정해주고, 인덱스 행 설정
user_type.columns=['code','user_type']
user_type.set_index('code')

# 이용자 유형 코드 확인 결과 : 경로자 코드(4)
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105146461-5f9d1a80-5b43-11eb-8af4-7118d460f81c.png)

## 지역 코드 데이터 확인(DD_AREA.dat) - 시군구 코드 확인


<pre>
<code>
# 데이터 불러오기
area = pd.read_csv('../data/DD_AREA.dat',encoding='utf-8',sep='|')

# 컬럼명 변경
area.columns = ['지역구분','시도 코드','시군구 코드','이용지역 코드','시도','시군구','읍면동']

# 구별 지역코드 추출
# '시도'열이 서울특별시인 행만 추출
area_code_seoul = area[area['시도']=='서울특별시']

# 구만 나오는 행 추출
area_code_seoul = area_code_seoul[area_code_seoul['시군구']==area_code_seoul['읍면동']]

# 필요하지 않는 열 제거 - 지역구분, 이용지역 코드, 읍면동
area_code_seoul.drop(['지역구분','이용지역 코드','읍면동'], axis=1, inplace=True)

# 인덱스 정리
# 필요한 지역코드 데이터 추출 완료
area_code_seoul.reset_index(drop=True, inplace=True)
area_code_seoul.head()

# 시도 코드 확인 결과 : 서울특별시(11)
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105146603-86f3e780-5b43-11eb-9964-a531dd5ab9ae.png)

<pre>
<code>
# 필요한 조건의 행 추출하기
# - 이용자 유형 코드 : 경로(4)
# - 시도 코드 : 서울특별시(11)
# - 교통수단 구분 코드 : 지하철(T)
senior_card_1 = df_card_1[(df_card_1['이용자 유형 코드']==4) & (df_card_1['교통수단 구분 코드']=='T') & (df_card_1['시도 코드']==11)]
senior_card_2 = df_card_2[(df_card_2['이용자 유형 코드']==4) & (df_card_2['교통수단 구분 코드']=='T') & (df_card_2['시도 코드']==11)]
senior_card_3 = df_card_3[(df_card_3['이용자 유형 코드']==4) & (df_card_3['교통수단 구분 코드']=='T') & (df_card_3['시도 코드']==11)]
senior_card_4 = df_card_4[(df_card_4['이용자 유형 코드']==4) & (df_card_4['교통수단 구분 코드']=='T') & (df_card_4['시도 코드']==11)]


</code>
</pre>

<pre>
<code>
# 데이터 병합
senior_card_sub = pd.concat([senior_card_1, senior_card_2, senior_card_3, senior_card_4])

# 열 정리 : '년도', '년월', '시도 코드', '시군구 코드', '이용 인원'
senior_card_sub.drop(['이용자 유형 코드','정산사 ID','정산 지역 코드',
                      '교통수단 구분 코드','노선 ID','정류장 ID','이용 지역 코드'], axis=1, inplace=True)

# 인덱스 정리
senior_card_sub.reset_index(drop=True,inplace=True)
senior_card_sub.head()
</code>
</pre>

<pre>
<code>
# 지하철이용인원 데이터에 지역코드 데이터 merge()
# 사용 데이터 : 지하철 이용인원 데이터(senior_card_sub), 지역코드 데이터(DD.AREA.dat) 

# 데이터 병합
senior_card_sub = pd.merge(area_code_seoul, senior_card_sub, how='outer',on=['시도 코드','시군구 코드'])

# 시군구코드 == 11000 인 행 제거(서울특별시 | 서울특별시 : 11000)
senior_card_sub = senior_card_sub[senior_card_sub['시군구 코드'] != 11000]
senior_card_sub
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105146762-b0147800-5b43-11eb-899c-5c78b956377d.png)

## 1. 코로나가 서울시 대중교통에 미친 영향

### 버스 vs 지하철 코로나 전후(2019, 2020) 증감률 비교

<pre>
<code>
# 전 연령 버스 이용 증감률 계산하기 위한 새 변수 생성: 서울특별시(11), 버스(B)
allage_bus_1 = df_card_1[(df_card_1['교통수단 구분 코드']=='B') & (df_card_1['시도 코드']==11)][['년도','년월','이용자 유형 코드','시군구 코드','이용 인원']]
allage_bus_2 = df_card_2[(df_card_2['교통수단 구분 코드']=='B') & (df_card_2['시도 코드']==11)][['년도','년월','이용자 유형 코드','시군구 코드','이용 인원']]
allage_bus_3 = df_card_3[(df_card_3['교통수단 구분 코드']=='B') & (df_card_3['시도 코드']==11)][['년도','년월','이용자 유형 코드','시군구 코드','이용 인원']]
allage_bus_4 = df_card_4[(df_card_4['교통수단 구분 코드']=='B') & (df_card_4['시도 코드']==11)][['년도','년월','이용자 유형 코드','시군구 코드','이용 인원']]

# 전 연령 지하철 이용 증감률 계산하기 위한 새 변수 생성:서울특별시(11), 지하철(T)
allage_card_1 = df_card_1[(df_card_1['교통수단 구분 코드']=='T') & (df_card_1['시도 코드']==11)][['년도','년월','이용자 유형 코드','시군구 코드','이용 인원']]
allage_card_2 = df_card_2[(df_card_2['교통수단 구분 코드']=='T') & (df_card_2['시도 코드']==11)][['년도','년월','이용자 유형 코드','시군구 코드','이용 인원']]
allage_card_3 = df_card_3[(df_card_3['교통수단 구분 코드']=='T') & (df_card_3['시도 코드']==11)][['년도','년월','이용자 유형 코드','시군구 코드','이용 인원']]
allage_card_4 = df_card_4[(df_card_4['교통수단 구분 코드']=='T') & (df_card_4['시도 코드']==11)][['년도','년월','이용자 유형 코드','시군구 코드','이용 인원']]
</code>
</pre>

<pre>
<code>
# 데이터 병합 : allage_card_bus, allage_card_sub
allage_card_bus= pd.concat([allage_bus_1, allage_bus_2, allage_bus_3, allage_bus_4])
allage_card_sub= pd.concat([allage_card_1, allage_card_2, allage_card_3, allage_card_4])
</code>
</pre>

<pre>
<code>
# 전 연령 년도별 버스 이용 인원 합계
allage_bus_total = allage_card_bus.pivot_table('이용 인원','년도',aggfunc='sum')
allage_bus_total
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105146975-e520ca80-5b43-11eb-9199-5fec904984f1.png)

<pre>
<code>
# 버스 증갑률 계산(2020-2019)/2019*100
allage_bus_total.reset_index(drop=True,inplace=True)
allbusupdown=round((allage_bus_total['이용 인원'][1]-allage_bus_total['이용 인원'][0])/allage_bus_total['이용 인원'][0]*100,2)
allbusupdown
</code>
</pre>

<pre>
<code>
</code>
</pre>

<pre>
<code>
</code>
</pre>

<pre>
<code>
</code>
</pre>