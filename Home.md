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

-20.89

<pre>
<code>
# 전 연령 년도별 지하철 이용 인원 합계
allage_card_sub1= allage_card_sub.pivot_table('이용 인원','년도',aggfunc='sum')
allage_card_sub1
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105147125-15686900-5b44-11eb-8ef8-e6b501a9d67e.png)


<pre>
<code>
#지하철 증갑률 계산(2020-2019)/2019*100
allage_card_sub1.reset_index(drop=True,inplace=True)
allsubupdown=round((allage_card_sub1['이용 인원'][1]-allage_card_sub1['이용 인원'][0])/allage_card_sub1['이용 인원'][0]*100,2)
allsubupdown
</code>
</pre>

-23.74

<pre>
<code>
# 코로나 전,후 월 별 전연령 버스 이용 증감률 구하기
allage_bus_sub_updown=allage_card_bus.pivot_table('이용 인원','년월','년도', aggfunc='sum')
allage_bus_sub_updown 
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105147271-4d6fac00-5b44-11eb-9984-ab748f94b4b8.png)


<pre>
<code>
#버스 2019년 대비 2020년 증감률 구하기

b2019 = [0, 0, 0, 0, 0]
b19 = [58266908.0,50201719.0,60822158.0,60653528.0,62107587.0]
b29 = [54546466.0,47107718.0,40586588.0,42281059.0,46510338.0]
for i, (b19i, b29i) in enumerate(zip(b19, b29)):
    b2019[i] = round((b29i - b19i)/b19i*100,2)

b2019
</code>
</pre>

[-6.39, -6.16, -33.27, -30.29, -25.11]

<pre>
<code>
# 코로나 전,후 월 별 전연령 지하철 이용 증감률 구하기
allage_card_sub_updown=allage_card_sub.pivot_table('이용 인원','년월','년도', aggfunc='sum')
allage_card_sub_updown
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105147394-7a23c380-5b44-11eb-80f9-b19eb3ec82b9.png)

<pre>
<code>
#지하철 2019년 대비 2020년 증감률 구하기

s2019 = [0, 0, 0, 0, 0]
a19 = [60217071.0,52082904.0,62617478.0,63089595.0,65066408.0]
a29 = [57351066.0,46678500.0,39054737.0,41718144.0,46327637.0]
for i, (a19i, a29i) in enumerate(zip(a19, a29)):
    s2019[i] = round((a29i - a19i)/a19i*100,2)

s2019
</code>
</pre>

[-4.76, -10.38, -37.63, -33.87, -28.8]

### 코로나 전,후(2019, 2020) 대중교통 이용 증감률 시각화


<pre>
<code>
#화면 분할해서 그래프 생성
plt.figure(figsize=(15,8))
plt.subplots_adjust(hspace=0.5, wspace=0.4)
gridshape=(4,3)

#코로나 전,후 년도 별 대중교통 이용 증감률: 막대 그래프
x1 = ['버스','지하철']
y = [-20.89,-23.74,]

loc=(0,0)
plt.subplot2grid(gridshape, loc, colspan=2)
plt.bar(x1, y,color='#A52A2A')

xlabel = x1
plt.ylabel('증감률')
plt.title("코로나 전, 후 대중교통 년도 별 증감률 비교")
plt.xticks(x1, xlabel)
plt.yticks(sorted(y))

#코로나 전,후 월 별 대중교통 이용 증감률: 꺾은선 그래프
x=['1월','2월','3월','4월','5월']

loc=(0,2)
plt.subplot2grid(gridshape, loc, rowspan=2)
plt.plot(x,b2019,color='#9AFE2E',marker='o',label='버스') #b2019 2019년 대비 2020년 버스 증감률 
plt.plot(x,s2019,color='#086A87', marker='o',label='지하철') #s2019 2019년 대비 2020년 지하철 증감률 

plt.legend(loc='upper right', bbox_to_anchor=(1.0, 1.0), fontsize='x-large')
plt.title("코로나 전, 후 대중교통 월 별 증감률 비교")
plt.xlabel("월")
plt.ylabel("총 이용 인원")

for x, y in enumerate( list(b2019) ):
    txt = "%d%%" % y
    plt.text(x, y, txt, fontsize=14, color='#A52A2A', 
                    horizontalalignment='center', verticalalignment='bottom')
for x, y in enumerate( list(s2019) ):
    txt = "%d%%" % y
    plt.text(x, y, txt, fontsize=14, color='#A52A2A', 
                    horizontalalignment='center', verticalalignment='bottom')


plt.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105147511-a50e1780-5b44-11eb-9487-74cef2c30f24.png)


### 결과 분석

* 신천지 사태로 코로나가 지역 확산 되었던 3월에 전년 대비 대중교통 이용률이 급격하게 줄어들음(버스:33% 감소, 지하철:37% 감소)
* 2월부터 전년 대비 지하철 이용 감소폭이 버스 이용 감소폭보다 컸음
* 코로나 전(2019),후(2020) 버스 이용 증감률 -20.89%
* 코로나 전(2019),후(2020) 지하철 이용 증감률 -23.74%
* 전체적으로 버스보다 지하철 이용량이 더 줄어들음.


## 2. 코로나 데이터 분석을 통한 고령층의 코로나 치명성 검증

<pre>
<code>
# 데이터 불러오기 : covid_TimeAge.csv
covid_TimeAge = pd.read_csv('../data/TimeAge.csv')

# 컬럼명 변경 : 테이블 정의서 참고
covid_TimeAge.columns = ['날짜','시간','환자의 나이','누적 확진자 수','누적 사망자 수']

# 불필요한 컬럼 제거
covid_TimeAge.drop(['시간'], axis=1, inplace=True)

covid_TimeAge.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105147745-ef8f9400-5b44-11eb-9e15-aa352ee45521.png)

<pre>
<code>
# 마지막 집계일(2020.06.30)만 추출
total_0630 = covid_TimeAge[covid_TimeAge['날짜']=='2020-06-30']

# 연령대별 치료일수 비교
# 나이 중 숫자만 비교하기 위해 추출
total_0630['나이_int'] = total_0630['환자의 나이'].apply(lambda x : x[:-1]).astype('int')

## Age_Group 추가
def age(x):
    if x <= 10 : return '미성년자'
    elif x <= 30: return '청년층'
    elif x <= 50 : return '중년층'
    else: return '고령층'
        
total_0630['연령층'] = total_0630['나이_int'].apply(age)

# 컬럼 추가
total_0630['누적 확진자 수 비율'] = round(total_0630['누적 확진자 수']/(total_0630['누적 확진자 수'].sum()) * 100,2)
total_0630['누적 사망자 수 비율'] = round(total_0630['누적 사망자 수']/(total_0630['누적 사망자 수'].sum()) * 100,2)

total_0630.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105147833-0b933580-5b45-11eb-82e9-d875b201fdb2.png)


## 연령별 누적 확진자 수 및 누적 사망자 수

<pre>
<code>
# line charts : 연령별 누적 확진자 수 추이 그래프
fig = px.bar(covid_TimeAge, x='날짜', y='누적 확진자 수', 
             color = "환자의 나이", color_discrete_sequence = px.colors.qualitative.Pastel)

fig.update_layout(title='<b>연령별 누적 확진자 수 추이</b>', 
                  plot_bgcolor="#FFFFFF",yaxis_gridcolor = '#D5D5D5')

fig.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105148010-3aa9a700-5b45-11eb-9005-7a6346469427.png)

<pre>
<code>
# pie chart :연령별 확진자 비중
fig = px.pie(total_0630, names='연령층' ,values='누적 확진자 수', 
             title='<b>연령별 확진자 수(2020.06.30)</b>',
             color_discrete_sequence = px.colors.colorbrewer.Set2)
                
fig.update_traces(textinfo='percent+label', textfont_size=13, hole=.3)

fig.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105148099-56ad4880-5b45-11eb-9b2e-d39de22e9d3c.png)

<pre>
<code>
# line charts :연령별 누적 확진자 수 추이 그래프
fig = px.bar(covid_TimeAge, x='날짜', y='누적 사망자 수', 
             color = "환자의 나이", color_discrete_sequence = px.colors.qualitative.Pastel)

fig.update_layout(title='<b>연령별 누적 사망자 수 추이</b>', 
                  plot_bgcolor="#FFFFFF", yaxis_gridcolor = '#D5D5D5')

fig.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105148307-95db9980-5b45-11eb-8576-cde99644c5d9.png)


<pre>
<code>
# pie chart : 연령별 사망자 비중
fig = px.pie(total_0630, names='연령층' ,values='누적 사망자 수',
             title='<b>연령별 사망자 수 (2020.06.30)</b>',
             color_discrete_sequence = px.colors.colorbrewer.Set2)
                
fig.update_traces(textinfo='percent+label', textfont_size=13, hole=.3)

fig.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105148432-b60b5880-5b45-11eb-9a70-c1492ca5c416.png)


### 결과 분석

* 2020년 6월 30일을 기준으로 연령별 확진자 수는 청년층(38%, 4,858명), 중년층(31%, 3,967명), 고령층(24%, 3,074명), 미성년자(7%, 901명) 순
* 반면, 2020년 6월 30일을 기준으로 연령별 사망자 수를 보았을 때 고령층이 전체 사망자(282명) 중 92.9%(262명)으로 압도적으로 많음
* 고령층은 다른 연령군보다 코로나가 생사에 치명적


## 연령별 치사율 비교

<pre>
<code>
# 치사율 컬럼 추가(소수점 둘째 자리까지만 표시)
covid_TimeAge['치사율'] = round(covid_TimeAge['누적 사망자 수']/covid_TimeAge['누적 확진자 수']*100, 2)
</code>
</pre>

<pre>
<code>
# 치사율 그래프
# 데이터 전처리
# 불필요한 컬럼 제외 및 순서 변경
covid_ifr = covid_TimeAge[['날짜','환자의 나이','치사율']]

# 연령별 치사율 추이 데이터 프레임 생성
covid_ifr = covid_ifr.pivot_table('치사율','날짜','환자의 나이')

# line charts
layout = go.Layout(
    title="<b>Covid-19 IFR(Infection Fatality Rate) by age</b>",    
    plot_bgcolor="#FFFFFF",
    hovermode="x",
    xaxis=dict(title="날짜", 
               linecolor="#A6A6A6",
               showspikes=True,
               spikethickness=2,
               spikedash="dot",
               spikecolor="#8C8C8C",
               spikemode="across"),
    yaxis=dict(title="IFR",
               gridcolor = '#D5D5D5',
               linecolor="#A6A6A6"))

covid_ifr.iplot(layout=layout, width=3, color = px.colors.colorbrewer.Spectral)
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105148600-ebb04180-5b45-11eb-9b8d-37731de4970a.png)

### 결과 분석

* 시간이 흐름에 따라, 연령이 높아짐에 따라 치사율이 높아짐
* 3,4월의 대구, 경북 지역의 신천지 교회발 집단 감염 확산 이후로 80대의 치사율이 치솟음
* 5,6월에 접어들면서 코로나의 확산속도 및 감염추세가 완화되면서 각 연령별 치사율도 유지 및 감소 추세지만, 여전히 고령자의 치사율은 높은 상태로 유지되는 편
* 코로나가 다시 집단감염으로 확산하게 된다면 고연령층의 치사율은 다시 높아질 가능성 존재

## 연령별 코로나 평균 치료일수


<pre>
<code>
# 데이터 불러오기 : covid_PatientInfo.csv
covid_PatientInfo = pd.read_csv('../data/PatientInfo.csv')

# 컬럼명 변경 : 테이블 정의서 참고
covid_PatientInfo.columns = ['ID','성별','나이','국가','지방','도시',
                             '감염경로','감염시킨 사람의 ID','사람들과의 접촉 수',
                             '증상 발현 날짜','확진날짜','퇴원날짜','사망날짜','격리상태']

# 필요 컬럼만 추출하여 변수에 저장
covid_hospital=covid_PatientInfo[['나이','확진날짜','퇴원날짜']]

# 결측치 제거
covid_hospital = covid_hospital.dropna(axis=0)

# Age 열 추가 
covid_hospital['Age'] = covid_hospital['나이'].apply(lambda x : x[:-1]).astype('int')

# 연령층 열 추가
def age(x):
    if x <= 10 : return '미성년자'
    elif x <= 30: return '청년층'
    elif x <= 50 : return '중년층'
    else: return '고령층'
        
covid_hospital['연령층'] = covid_hospital['Age'].apply(age)

covid_hospital.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105148818-27e3a200-5b46-11eb-9737-e2e7531dbf46.png)

<pre>
<code>
# 결측치 제거
covid_hospital = covid_hospital.dropna(axis=0)

# 계산하기 위해 날짜 변환
covid_hospital['확진날짜']=pd.to_datetime(covid_hospital['확진날짜'])
covid_hospital['퇴원날짜']=pd.to_datetime(covid_hospital['퇴원날짜'])

# 치료일수 계산(치료일수 = 퇴원날짜 - 확진날짜)
covid_hospital['치료일수'] = covid_hospital['퇴원날짜'] - covid_hospital['확진날짜']

# 확진날짜 5월달 까지만
covid_hospital = covid_hospital[covid_hospital['확진날짜']<='2020-05-30']

# 치료일수 숫자로 변환
covid_hospital['치료일수']=round(pd.to_numeric(covid_hospital['치료일수'].dt.days, downcast='integer'),2)

# 시각화
# 연령층별 치료일수 평균 도출
age_group_period = covid_hospital[['치료일수','연령층']].groupby(by='연령층').mean()

# 연령순으로 변경
age_group_period = age_group_period.reindex(index=['미성년자','청년층','중년층','고령층'])

# 인덱스 정리
age_group_period =  age_group_period.reset_index()
</code>
</pre>

<pre>
<code>
# 연령별 평균 치료일수 그래프
fig = px.bar(age_group_period, x='연령층', y='치료일수',
             color='연령층', color_discrete_sequence = px.colors.colorbrewer.Set2)

fig.update_layout(title='<b>연령층별 평균 치료일수</b>', plot_bgcolor="#FFFFFF")

fig.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105148963-56fa1380-5b46-11eb-87ea-432969f64d62.png)


### 결과 분석

* 미성년자(0-10세), 청년층(20-30대), 중년층(40-50대), 고령층(60세 이상)으로 연령대를 구분하여 평균 치료일수를 계산
  * 중년층(23.85일), 청년층(23.41일), 미성년자(21.68일) 순
  * 고령층이 압도적으로 치료일수(약 30일, 29.96일)가 길었음
  * 결론적으로, 연령이 높을수록 치료일수도 길어진다는 사실 알 수 있었음


# 3. 고령층 지하철 이용현황

## 서울시 대중교통 이용인원 중 고령자 비율


<pre>
<code>
# 전연령 년도 년월 이용인원 나와 있는 파일(allage_card_sub) 확인
allage_card_sub
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105149162-96c0fb00-5b46-11eb-82cf-8966b2141e87.png)


<pre>
<code>
#pivot_table로 불러올 시 이용자 유형 코드에 0(숫자)이 붙어서 인덱스가 붙는 오류 확인
allage_card_sub_total = allage_card_sub.pivot_table('이용 인원','이용자 유형 코드',aggfunc='sum')
allage_card_sub_total
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105149264-b2c49c80-5b46-11eb-8d18-3afecda5d2ac.png)

<pre>
<code>
#01 같이 0(숫자)이 붙은 인덱스 다시 한자리수로 변경
allage_card_sub_total.rename(index={'01':1,'03':3,'04':4,'05':5,'06':6,'07':7},inplace=True)
allage_card_sub_total
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105149369-cff96b00-5b46-11eb-8b6b-f6528154a34e.png)

<pre>
<code>
#다시 피벗테이블로 이용자 유형 코드 별 총 이용 인원 합산
allage_card_sub_total1 = allage_card_sub_total.groupby(by='이용자 유형 코드').sum()
allage_card_sub_total1
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105149534-f9b29200-5b46-11eb-8d07-472b36715e3c.png)

<pre>
<code>
# 이용자 유형 별 대중교통 이용 파이 그래프 그리기
labels = ['일반인','어린이','청소년','경로','장애인','국가유공자','외국인']
values=allage_card_sub_total1['이용 인원']

fig = go.Figure(data=[go.Pie(labels=labels, values=values, hole=.3,textinfo='label+percent',
                             insidetextorientation='radial')])
fig.update_layout(title_text="이용자 유형 별 지하철 이용 비율")
fig.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105149721-33839880-5b47-11eb-9743-d527016d81a9.png)

### 결과 분석

* 일반인을 제외하면 전체 이용자 유형 중 경로자 지하철 이용률이 제일 높았음

## 고령층의 서울시 지하철 이용인원 비교

<pre>
<code>
senior_card_sub
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105149889-64fc6400-5b47-11eb-9ab3-8b6c8be84e27.png)

<pre>
<code>
# 그래프를 그릴 때 필요한 열만 추출
senior_sub_pop = senior_card_sub[['년도','년월','시군구','이용 인원']]
</code>
</pre>

<pre>
<code>
senior_sub_pop
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105149995-85c4b980-5b47-11eb-82f1-2cc16998a3ac.png)

<pre>
<code>
# 데이터 타입 확인
senior_sub_pop.info()
</code>
</pre>

<pre>
<code>
<class 'pandas.core.frame.DataFrame'>
Int64Index: 110470 entries, 0 to 110469
Data columns (total 4 columns):
 #   Column  Non-Null Count   Dtype 
---  ------  --------------   ----- 
 0   년도      110470 non-null  int64 
 1   년월      110470 non-null  int64 
 2   시군구     110470 non-null  object
 3   이용 인원   110470 non-null  int64 
dtypes: int64(3), object(1)
memory usage: 4.2+ MB

</code>
</pre>


<pre>
<code>
# '년월' 형 변환
#     - 변환 예시 : 201901 -> 1, 202001 -> 1
#     - 데이터 타입 int -> 문자 형태로 변화시키기    
    
senior_sub_pop['년월'] = [str(value) for value in senior_sub_pop['년월']]
</code>
</pre>

<pre>
<code>
# '년월' 열 분리 후 '월' 열 추가
month = []

for m in senior_sub_pop['년월']:
    month.append(m[-1])
    
senior_sub_pop['월'] = month
senior_sub_pop.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105150128-b73d8500-5b47-11eb-83ff-9a37991ce010.png)

<pre>
<code>
# 열 정리 - '년월' 열 삭제, 순서 재배열
# 열 순서 변경
senior_sub_pop = senior_sub_pop[['년도','월','시군구','이용 인원']]
senior_sub_pop.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105150413-1602fe80-5b48-11eb-905f-1c154318bffc.png)

<pre>
<code>
# 그래프 그리기 위한 피봇테이블 생성
senior_sub_pop2 = senior_sub_pop.pivot_table('이용 인원', ['년도','월'], aggfunc='sum')
senior_sub_pop2.reset_index(inplace=True)
senior_sub_pop2.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105256874-f44a5b80-5bc9-11eb-9dab-f61a28ec7efe.png)


<pre>
<code>
# 묶음 세로 막대그래프 - seaborn

sns.barplot(x='월', y='이용 인원', hue='년도', data=senior_sub_pop2, dodge=True, palette='Set2') # default : dodge=True
plt.rcParams['figure.figsize'] = [13,8]
plt.title('고령자 지하철 이용인원 비교', fontsize=15)

plt.legend(fontsize=15, loc=3)

for x, y in enumerate(list(senior_sub_pop2['이용 인원'])):
    t = 0
    if x > 4:
        x = x - 5 
        t = 0.4   
    txt = "%d" % y
    plt.text(x-0.2 + t, y, txt, fontsize=13, color='#ff0000', 
                    horizontalalignment='center', verticalalignment='bottom')
    

plt.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105257140-7e92bf80-5bca-11eb-868d-e11dd6240258.png)

### 코로나 관련 주요 이슈

* 1월 말 첫 확진자 발생
* 2월 후반 대구 신천지 교회 발 대규모 감염자 발생, 지역사회 불안 확산
* 3월 22일 ~4월 19일 강력한 사회적 거리두기 시행
* 5월 6일부터 '생활 속 거리두기' 시행

### 결과해석

* 2019년 대비 2020년 1~5월 모두 고령층 지하철 이용인원이 감소 추세
* 코로나 확산세가 가장 심했던 3월의 이용인원이 가장 적음
* 강력한 사회적 거리두기의 영향으로 지하철 이용인원 감소세는 4월까지 계속 이어짐.
* 5월부터는 생활 속 거리두기가 시행되고 황금 연휴가 겹치면서 전년 대비 감소비중이 3~4월에 비해 적음

# 4. 유동인구와 코로나 감염과의 상관관계 분석

# 가설 검증 : 유동인구 수가 많은 지역에 코로나 감염자 수도 많을 것이다

## 서울시 자치구별 전체 유동인구와 고령 유동인구 상관관계 분석

<pre>
<code>
# 행정동 코드 파일 불러오기 : adstrd_master.csv
# 변수명 : loc
loc = pd.read_csv('../data/adstrd_master.csv')

# 컬럼명 변경
loc.columns = ['행정동 코드', '동명', '시', '시군구']

loc.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105257406-0e386e00-5bcb-11eb-85ce-ab473ac47ef4.png)

<pre>
<code>
# 2019년 1~3월 유동인구 파일(KT) 불러오기 : fpopl_2019.csv
# 변수명 : pop2019_kt
pop2019_kt = pd.read_csv('../data/fpopl_2019.csv')

# 컬럼명 변경
pop2019_kt.columns = ['일자', '시간대', '성별', '나이대', '행정동 코드', '유동인구 수']

# 결과 확인
# pop2019_kt.head()
</code>
</pre>

<pre>
<code>
# 2019년 4, 5월 유동인구 파일(SKT) 불러오기 : FLT_SEOUL_04MONTH.csv, 'FLT_SEOUL_05MONTH.csv
skt_4 = pd.read_csv('../data/FLT_SEOUL_04MONTH.csv')
skt_5 = pd.read_csv('../data/FLT_SEOUL_05MONTH.csv')

# 4,5월 데이터 병합 : pop2019_skt
pop2019_skt = pd.concat([skt_4, skt_5])

# 컬럼명 변경
pop2019_skt.columns = ['일자', '시간대', '나이대', '성별', '시', '시군구', '유동인구 수']

# 결과 확인
# pop2019_skt.head()
</code>
</pre>

<pre>
<code>
# 2020년 1~3월 유동인구 파일 불러오기 : fpopl_2020.csv
# 변수명 : pop2020
pop2020_kt = pd.read_csv('../data/fpopl_2020.csv')

# 컬럼명 변경
pop2020_kt.columns = ['일자', '시간대', '성별', '나이대', '행정동 코드', '유동인구 수']

# 결과 확인
# pop2020_kt.head()
</code>
</pre>

<pre>
<code>
# 2020년 4, 5월 유동인구 파일(SKT) 불러오기 : Floating_Population_2004.csv, Floating_Population_2005.csv
skt_4 = pd.read_csv('../data/Floating_Population_2004.csv')
skt_5 = pd.read_csv('../data/Floating_Population_2005.csv')

# 4,5월 데이터 병합 : pop2020_skt
pop2020_skt = pd.concat([skt_4, skt_5])

# 컬럼명 변경
pop2020_skt.columns = ['일자', '시간대', '나이대', '성별', '시', '시군구', '유동인구 수']

# 결과 확인
# pop2020_skt.head()
</code>
</pre>

<pre>
<code>
# 2019년 전연령 유동인구 데이터 전처리 (1~5월)

# 행정동 코드를 기준으로 2019 유동인구 데이터에 '동명', '시', '구' 열 추가 후 병합
pop2019_kt = pd.merge(pop2019_kt, loc, on='행정동 코드')

# '시' == 서울특별시 조건 충족 열 추출 : pop2019_seoul
pop2019_seoul = pop2019_kt[pop2019_kt['시']=='서울특별시']

# kt와 skt 유동인구 데이터 병합을 위해 필요한 열만 저장
pop2019_all_kt = pop2019_kt[['일자','시군구','유동인구 수']]
pop2019_all_skt = pop2019_skt[['일자','시군구','유동인구 수']]

# pop2019_kt, pop2019_skt 데이터를 행 병합 : pop2019
pop2019 = pd.concat([pop2019_all_kt,pop2019_all_skt])

pop2019.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105257710-b0585600-5bcb-11eb-8183-2249dcd60f22.png)


<pre>
<code>
# 구별로 전연령 유동인구 수 합산 : pop2019_all_gu
pop2019_all_gu = pop2019.groupby(pop2019.시군구)[['유동인구 수']].sum()

# 전연령 유동인구 수 기준으로 내림차순 정렬
pop2019_all_gu.sort_values('유동인구 수',ascending=False).head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105257714-b0f0ec80-5bcb-11eb-8385-25b757f52c41.png)

<pre>
<code>
# 2019년 구별로 60대 이상 고령자 유동인구 수 추출

# pop2019_seoul에서 나이대가 60대 이상인 행 추출 
# 데이터 프레임 생성 : pop60, pop65, pop70
pop60 = pop2019_seoul[pop2019_seoul['나이대']=='age_60']
pop65 = pop2019_seoul[pop2019_seoul['나이대']=='age_65']
pop70 = pop2019_seoul[pop2019_seoul['나이대']=='age_70']

# 데이터 병합 : pop2019_old_kt
pop2019_old_kt = pd.concat([pop60,pop65,pop70])

# pop2019_skt에서 나이대가 60대 이상인 행 추출
# 데이터 프레임 생성 : pop60, pop70
pop60 = pop2019_skt[pop2019_skt['나이대']==60]
pop70 = pop2019_skt[pop2019_skt['나이대']==70]

# 데이터 병합 : pop2019_old_skt
pop2019_old_skt = pd.concat([pop60,pop70])

# pop2019_old_kt, pop2019_old_skt 데이터 병합하기 위해 필요한 열만 추출
pop2019_old_kt2 = pop2019_old_kt[['일자','시군구','유동인구 수']]
pop2019_old_skt2 = pop2019_old_skt[['일자','시군구','유동인구 수']]

# pop2019_kt, pop2019_skt 데이터를 행 병합 : pop2019_old
pop2019_old = pd.concat([pop2019_old_kt2,pop2019_old_skt2])

# pop2019_old.head()
</code>
</pre>

<pre>
<code>
# 구별로 고령자 유동인구 수 합산 : pop2019_old_gu 
pop2019_old_gu = pop2019_old.groupby(pop2019_old.시군구)[['유동인구 수']].sum()

# 유동인구 수 기준으로 내림차순 정렬
# pop2019_old_gu.sort_values('유동인구 수',ascending=False).head()
</code>
</pre>

<pre>
<code>
# 전연령 유동인구와 고령자 유동인구 데이터 열로 병합
# 인덱스 해제
pop2019_all_gu.reset_index(inplace=True)
pop2019_old_gu.reset_index(inplace=True)

# 컬럼명 변경
pop2019_all_gu.rename(columns = {'유동인구 수':'전연령_유동인구_2019'}, inplace=True)
pop2019_old_gu.rename(columns = {'유동인구 수':'고령_유동인구_2019'}, inplace=True)

# 구를 기준으로 열 병합 : pop2019__gu
pop2019_gu = pd.merge(pop2019_all_gu, pop2019_old_gu, on='시군구', left_index=True)

pop2019_gu.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105257840-ef86a700-5bcb-11eb-9d67-7c0ad5e4f0e7.png)


<pre>
<code>
# 2020년 전연령 유동인구 데이터 전처리 (1~5월)

# 행정동 코드를 기준으로 2020 유동인구 데이터에 '동명', '시', '구' 열 추가 후 재할당
pop2020_kt = pd.merge(pop2020_kt, loc, on='행정동 코드')

# '시'가 서울특별시인 곳만 추출  : pop2020_seoul
pop2020_seoul = pop2020_kt[pop2020_kt['시']=='서울특별시']

## kt와 skt 유동인구 데이터 병합을 위해 필요한 열만 저장
pop2020_all_kt = pop2020_seoul[['일자','시군구','유동인구 수']]
pop2020_all_skt = pop2020_skt[['일자','시군구','유동인구 수']]

# pop2020_kt, pop2020_skt 데이터를 행 병합 : pop2020
pop2020 = pd.concat([pop2020_all_kt,pop2020_all_skt])

# pop2020.head()
</code>
</pre>

<pre>
<code>
# 구별로 전연령 유동인구 수 합산 후 pop2020_all_gu 로 저장
pop2020_all_gu = pop2020.groupby(pop2020.시군구)[['유동인구 수']].sum()

# 전연령 유동인구 수 기준으로 내림차순 정렬
pop2020_all_gu.sort_values('유동인구 수',ascending=False).head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105257915-17760a80-5bcc-11eb-872e-12a196067e3e.png)

<pre>
<code>
# 2020년 구별로 60대 이상 고령자 유동인구 수 추출

# pop2020_seoul에서 나이대가 60대 이상인 행만 추출
# 데이터 프레임 생성 : pop60, pop65, pop70
pop60 = pop2020_seoul[pop2020_seoul['나이대']=='age_60']
pop65 = pop2020_seoul[pop2020_seoul['나이대']=='age_65']
pop70 = pop2020_seoul[pop2020_seoul['나이대']=='age_70']

# 데이터 병합 : pop2020_old_kt
pop2020_old_kt = pd.concat([pop60,pop65,pop70])

# pop2020_skt에서 나이대가 60대 이상인 행만 추출
pop60 = pop2020_skt[pop2020_skt['나이대']==60]
pop70 = pop2020_skt[pop2020_skt['나이대']==70]

# 데이터 병합 : pop2020_old_skt
pop2020_old_skt = pd.concat([pop60,pop70])

# pop2020_old_kt, pop2020_old_skt 데이터 병합하기 위해 필요한 열만 추출
pop2020_old_kt2 = pop2020_old_kt[['일자','시군구','유동인구 수']]
pop2020_old_skt2 = pop2020_old_skt[['일자','시군구','유동인구 수']]

# pop2020_kt, pop2020_skt 데이터를 행 병합 : pop2020_old
pop2020_old = pd.concat([pop2020_old_kt2,pop2020_old_skt2])

# pop2020_old.head()
</code>
</pre>

<pre>
<code>
# 구별로 고령자 유동인구 수 합산 : pop2020_old_gu
pop2020_old_gu = pop2020_old.groupby(pop2020_old.시군구)[['유동인구 수']].sum()

# 고령자 유동인구 수 기준으로 내림차순 정렬
# pop2020_old_gu.sort_values('유동인구 수',ascending=False).head()
</code>
</pre>

<pre>
<code>
# 전연령 유동인구와 고령자 유동인구 데이터 열로 병합
# 인덱스 해제
pop2020_all_gu.reset_index(inplace=True)
pop2020_old_gu.reset_index(inplace=True)

# 컬럼명 변경
pop2020_all_gu.rename(columns = {'유동인구 수':'전연령_유동인구_2020'}, inplace=True)
pop2020_old_gu.rename(columns = {'유동인구 수':'고령_유동인구_2020'}, inplace=True)

# 구를 기준으로 열 병합 후 pop2020_gu로 저장
pop2020_gu = pd.merge(pop2020_all_gu, pop2020_old_gu, on='시군구', left_index=True)

pop2020_gu.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105258022-3e344100-5bcc-11eb-957b-025cfb55f7a8.png)

<pre>
<code>
# 사용할 데이터셋 : pop2019_gu , pop2020_gu
# pop2019_gu.head()

# 2019년
# 전연령 유동인구 수와 60대 이상 고령자 유동인구 수 상관관계 분석
sns.lmplot(x='고령_유동인구_2019', y='전연령_유동인구_2019',
          data=pop2019_gu, height=8)
plt.title("2019년 전연령 유동인구 수와 고령자 유동인구 수 상관관계", size = 15)
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105258116-6328b400-5bcc-11eb-986f-b97995d918a5.png)

<pre>
<code>
# 구체적인 상관계수 확인
np.corrcoef(pop2019_gu['고령_유동인구_2019'], pop2019_gu['전연령_유동인구_2019'])
# 결과 : 높은 상관관계 
</code>
</pre>

array([[1.        , 0.89264262],
       [0.89264262, 1.        ]])


### 결과 분석

* 코로나 데이터에 결측치가 다수 존재. 확진자의 연령 구분이 어려움
* 전체 확진자 수를 분석하는 대신 전체 유동인구와 60대 이상 고령 유동인구의 상관관계를 분석
* 2019년, 2020년 1~5월 자치구별 유동인구 수를 전연령, 60대 이상 고령자로 나누어 둘의 상관관계를 분석
* 2019년의 상관계수가 0.892 , 2020년의 상관계수가 0.896로, 매우 높은 상관관계가 있음을 확인

**" 전체 유동인구가 많은 지역일수록 60대 이상의 고령 유동인구도 많다 "**

## 시간대별 최대 고령 유동인구를 기록한 자치구 추출

<pre>
<code>
# 2019년 시간대별 고령 유동인구 수 최대 자치구 

# 사용할 데이터셋 : pop2019_old_kt, pop2019_old_skt

# 필요한 열만 추출 후 변수에 저장
pop2019_old_kt3 = pop2019_old_kt[['일자','시간대','시군구','유동인구 수']]
pop2019_old_skt3 = pop2019_old_skt[['일자','시간대','시군구','유동인구 수']]

# pop2019_old_kt3, pop2019_old_skt3 병합 : pop2019_old_time
pop2019_old_time = pd.concat([pop2019_old_kt3,pop2019_old_skt3])

# 고령 유동인구 데이터를 시간대별, 자치구별로 합산 후 재할당
pop2019_old_time = pop2019_old_time.groupby(['시군구','시간대']).agg({'유동인구 수':np.sum})

# 분석을 위해 인덱스 해제
pop2019_old_time.reset_index(inplace=True)
# pop2019_old_time.head()

# 2019년 시간대별 최대 유동인구 추출 후 변수에 재할당
pop2019_old_time_max = pop2019_old_time.groupby(pop2019_old_time.시간대)[['유동인구 수']].max()
pop2019_old_time_max.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105258882-075f2a80-5bce-11eb-853b-57dbc1fab975.png)

<pre>
<code>
# 시간, max에 해당되는 '시군구' 찾아서 반환하는 함수 : get_code() 
def get_code(data, cnt, index):
    mask = (data['유동인구 수']==cnt) & (data['시간대'] == index)
    return data.loc[mask, '시군구'].values

# 시간대별 고령 인구 최대 유동량에 해당하는 시군구 열 추가 함수 : add_col() 
def add_col(data, time_data) :
    adstrd_nm_list = []
    # index(시간)와 max 전달하고 'adstrd_code' 받아서 리스트에 추가
    for i, cnt in enumerate(time_data['유동인구 수'], 0):
        adstrd_nm_list.append(get_code(data, cnt, time_data.index[i]).tolist()[0])
        # 'adstrd_code' 리스트 값을 '시군구' 열로 추가    
    time_data['시군구'] = adstrd_nm_list
    
# 함수 적용
add_col(pop2019_old_time, pop2019_old_time_max)

pop2019_old_time_max.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105259028-573df180-5bce-11eb-8884-7ea20637a238.png)

<pre>
<code>
# 2020년 시간대별 고령 유동인구 수 최대 자치구 

# 사용할 데이터셋 : pop2020_old_kt, pop2020_old_skt

# 필요한 열만 추출 : pop2020_old_kt3, pop2020_old_skt3
pop2020_old_kt3 = pop2020_old_kt[['일자','시간대','시군구','유동인구 수']]
pop2020_old_skt3 = pop2020_old_skt[['일자','시간대','시군구','유동인구 수']]

# 데이터 병합 : pop2020_old_time
pop2020_old_time = pd.concat([pop2020_old_kt3,pop2020_old_skt3])

pop2020_old_time.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105259138-8ce2da80-5bce-11eb-9d7c-fbc0c764d520.png)

<pre>
<code>
# 고령 유동인구 데이터를 시간대별, 자치구별로 합산 후 재할당
pop2020_old_time = pop2020_old_time.groupby(['시군구','시간대']).agg({'유동인구 수':np.sum})

# 분석을 위해 인덱스 해제
pop2020_old_time.reset_index(inplace=True)

# 2020년 시간대별 최대 유동인구 추출 후 변수에 재할당
pop2020_old_time_max = pop2020_old_time.groupby(pop2020_old_time.시간대)[['유동인구 수']].max()

# 함수 적용
add_col(pop2020_old_time, pop2020_old_time_max)

pop2020_old_time_max.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105259269-d92e1a80-5bce-11eb-8de6-f72a28788f61.png)

<pre>
<code>
# 2019, 2020 시간대별 최대 고령 유동인구가 기록된 자치구 그래프 그리기
x = pop2020_old_time_max.index

plt.figure(figsize=(10,8))
plt.bar(x,-pop2020_old_time_max['유동인구 수']/10000, facecolor='#9999FF', edgecolor='white')
plt.bar(x,pop2019_old_time_max['유동인구 수']/10000, facecolor='#ff9999', edgecolor='white')
plt.xticks(x, pop2020_old_time_max.index)

# 막대에 시군구 표시
n = 0
for x,y in zip(pop2019_old_time_max.index, pop2019_old_time_max['유동인구 수']/10000):
    plt.text(x-0.1, y/1.5, pop2019_old_time_max['시군구'][n], rotation=90)
    n += 1

n = 0
for x,y in zip(pop2020_old_time_max.index, pop2020_old_time_max['유동인구 수']/10000):
    plt.text(x-0.1, -y/1.5, pop2020_old_time_max['시군구'][n], rotation=90)
    n += 1

plt.xlabel('시간대(1시간 단위)')
plt.ylabel('최대 유동인구 수(만 명)')
plt.title('2019년, 2020년 시간대별 최대 고령 유동인구 (1~5월)', size=15)
plt.legend(['2020년','2019년'],loc=1,prop={'size': 15})
plt.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105259443-26aa8780-5bcf-11eb-9878-4fb9d485ddf8.png)

### 결과 분석

* 2019, 2020년 모두 송파구와 강남구에서 가장 높은 고령 유동인구가 기록됨
* 2020년도 기준, 개인 생활시간인 0시에서 7시까지, 17시에서 23시까지 송파구에서 가장 많은 고령 유동인구가 측정됨
* 주요 활동시간인 9시에서 16시까지 강남구에서 가장 많은 고령 유동인구가 측정됨

**" 송파, 강남 모두 유동인구 수가 높은 자치구지만, 송파구는 거주지의 성격을 띠고 강남구는 상업지의 성격을 띠고 있음 "**


## 서울시 자치구별 유동인구와 코로나 확진자 수 상관관계 분석

<pre>
<code>
# covid_PatientInfo
# 서울만 추출
covid_seoul = covid_PatientInfo[covid_PatientInfo['지방']=='서울']

# 확진날짜 5월달 까지만 추출
covid_seoul = covid_seoul[covid_seoul['확진날짜']<='2020-05-30']

# 필요 컬럼만 추출
covid_seoul = covid_seoul[['나이','지방','도시']]

# 서울 자치구 기타로 된 데이터는 제외
covid_seoul = covid_seoul[covid_seoul['도시'] !='기타']

# 데이터 확인
covid_seoul.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105259641-902a9600-5bcf-11eb-9c8f-41994b389a2a.png)

<pre>
<code>
# 자치구별 전연령 확진자 수 
covid_all = covid_seoul['도시'].value_counts()
covid_all = pd.DataFrame(covid_all)

# 자치구별 60세 이상 확진자 수
# 결측치 제거
covid_seoul.dropna(axis=0, inplace=True)

# 나이 중 숫자만 비교하기 위해 추출
covid_seoul['나이_int'] = covid_seoul['나이'].apply(lambda x : x[:-1]).astype('int')

# 연령층 열 추가
def age(x):
    if x <= 10 : return '미성년자'
    elif x <= 30: return '청년층'
    elif x <= 50 : return '중년층'
    else: return '고령층'
        
covid_seoul['연령층'] = covid_seoul['나이_int'].apply(age)

# 고령층(60세 이상)만 추출
covid_over_60 = covid_seoul[covid_seoul['연령층']=='고령층']

# 자치구 기준으로 확진자 수 합치기
covid_over_60 = covid_over_60['도시'].value_counts()
covid_over_60 = pd.DataFrame(covid_over_60)

# 서울시 자치구별 전연령 및 60세 이상 확진자 수
# 데이터 병합
covid_all_vs_60 = pd.concat([covid_all, covid_over_60], axis=1)
covid_all_vs_60.columns = ['전연령','60세이상']

# 결측치 0으로 변경
covid_all_vs_60 = covid_all_vs_60.fillna(0)

# 컬럼 추가
covid_all_vs_60 = covid_all_vs_60.reset_index()
covid_all_vs_60.rename(columns ={'index':'시군구'}, inplace=True)

# 동구 구 > 동작구로 변경
covid_all_vs_60['시군구'] = covid_all_vs_60['시군구'].replace('동구 구', '동작구')

# 데이터 확인
covid_all_vs_60.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105259775-c536e880-5bcf-11eb-8356-94328f758d8f.png)


<pre>
<code>
# pop2019_gu와 covid_all_vs_60 병합 후 covid_num으로 저장
covid_num = pd.merge(pop2019_gu, covid_all_vs_60, on='시군구')

# covid_num 컬럼명 변경
covid_num.columns = ['시군구', '전연령_유동인구_2019', '고령_유동인구_2019','전연령 확진자 수','고령 확진자 수']
# covid_num.head()

# 구를 기준으로 covid_num, pop2020_gu 병합
pop19_20 = pd.merge(covid_num, pop2020_gu, on='시군구')

pop19_20.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105259833-e4ce1100-5bcf-11eb-80cb-64af0f5f6637.png)

<pre>
<code>
# 유동인구 수 증감률 열 추가
# 열 이름 : 전연령 증감률, 고령 증감률
pop19_20['전연령 증감률'] = round((pop19_20['전연령_유동인구_2020'] - pop19_20['전연령_유동인구_2019']) / pop19_20['전연령_유동인구_2019'] * 100, 2)
pop19_20['고령 증감률'] = round((pop19_20['고령_유동인구_2020'] - pop19_20['고령_유동인구_2019']) / pop19_20['고령_유동인구_2019'] * 100, 2)

# 열 순서 변경
pop19_20 = pop19_20[['시군구', '전연령_유동인구_2019', '고령_유동인구_2019', '전연령_유동인구_2020', 
                     '고령_유동인구_2020','전연령 증감률', '고령 증감률', '전연령 확진자 수', '고령 확진자 수']]
pop19_20.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105260419-21e6d300-5bd1-11eb-8149-ea7bab5b7f67.png)


<pre>
<code>
# 사용할 데이터셋 : pop19_20
pop19_20.sort_values('전연령 확진자 수', ascending=False).head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105260506-3f1ba180-5bd1-11eb-8722-5b385e6aa79c.png)

<pre>
<code>
# 도시=기타 제외한 누적 확진자 수와 2019년 고령 유동인구 상관관계 분석
sns.lmplot(x='전연령 확진자 수', y='전연령_유동인구_2019',
          data=pop19_20, height=8, scatter_kws={'color': 'red'}, line_kws={'color': 'red'})
plt.title("2019년 유동인구 수와 2020년 확진자 수 상관관계(1~5월)", size = 15)
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105260653-86099700-5bd1-11eb-966c-1c8bacada270.png)

<pre>
<code>
# 구체적인 상관계수 확인
np.corrcoef(pop19_20['전연령 확진자 수'], pop19_20['전연령_유동인구_2019'])
# 결과 : 높은 상관관계 존재
</code>
</pre>

array([[1.        , 0.77714857],
       [0.77714857, 1.        ]])

<pre>
<code>
# 자치구별 1~5월 고령 유동인구 수와 확진자 수 상관관계 분석
sns.lmplot(x='전연령 확진자 수', y='고령_유동인구_2019',
          data=pop19_20, height=8, scatter_kws={'color': 'red'}, line_kws={'color': 'red'})
plt.title("2019년 고령 유동인구 수와 2020년 확진자 수 상관관계(1~5월)", size = 15)
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105260768-b8b38f80-5bd1-11eb-8b32-d5c70ca5ba91.png)

<pre>
<code>
# 구체적인 상관관계 분석
np.corrcoef(pop19_20['전연령 확진자 수'], pop19_20['고령_유동인구_2019'])
# 결과 : 높은 상관관계 존재
</code>
</pre>

array([[1.        , 0.74672829],
       [0.74672829, 1.        ]])


### 결과 분석

* 자치구별 2019년 전체 유동인구, 고령 유동인구와 2020년 코로나 확진자 수 간의 상관관계를 분석
* 전체 유동인구와의 상관계수가 0.777, 고령 유동인구와 상관계수는 0.746

**" 유동인구가 많은 지역일수록 확진자 수도 많다는 사실을 확인. 가설이 검증됨 "**


<pre>
<code>
# 위 데이터를 산점도로 표현
fig = px.scatter(data_frame=pop19_20, x='전연령 확진자 수', y='고령_유동인구_2019', color='시군구',
                title = "자치구별 2019년 고령 유동인구 수와 2020년 확진자 수 산점도 (1~5월)")
fig.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105260923-03350c00-5bd2-11eb-96dc-2f94681c13aa.png)

### 결과 분석

* 그래프 상에서 우측 상위 자치구를 주목
* 확진자 수도 많으면서 유동인구도 많은 지역

**" 강남구, 관악구, 송파구, 강서구, 서초구 = 코로나 감염 위험 지역으로 상정 "**


# 5. 유동인구와 지하철 이용인원간의 상관관계 분석

## 서울시 자치구별 유동인구와 지하철 이용률 상관관계 분석

<pre>
<code>
# 서울시 자치구별 연도별 지하철 이용인원 추출
subway=senior_card_sub.pivot_table('이용 인원','시군구','년도',aggfunc='sum')
subway=subway.sort_values([2019],ascending=[False])

# pop19_20에서 고령 유동인구수만 추출하여 pop19_20_old로 저장
pop19_20_old = pop19_20[['시군구','고령_유동인구_2019', '고령_유동인구_2020']]
pop19_20_old
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105261452-0381d700-5bd3-11eb-9026-345675b68dc5.png)

<pre>
<code>
# subway, pop19_20_old 병합하여 gu_old로 저장
gu_old = pd.merge(subway, pop19_20_old, on = '시군구')

# 칼럼명 변경
gu_old.columns = ['시군구','지하철_이용량_2019', '지하철_이용량_2020',
                  '고령_유동인구_2019', '고령_유동인구_2020']
# 결과 확인
gu_old
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105261527-244a2c80-5bd3-11eb-8d70-bbd760605213.png)

<pre>
<code>
# 지역구별 고령자의 2019년 유동인구 수와 지하철 이용량 상관관계 그래프 작성
sns.lmplot(x='고령_유동인구_2019', y='지하철_이용량_2019',
          data=gu_old, height=8, scatter_kws={'color': 'green'}, line_kws={'color': 'green'})
plt.title('2019년 자치구별 고령 유동인구와 지하철 이용량 상관관계 (1~5월)', size = 15)
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105262336-6ffcd600-5bd3-11eb-9b82-80d922258182.png)

<pre>
<code>
# 구체적인 상관계수 확인
np.corrcoef(gu_old['고령_유동인구_2019'], gu_old['지하철_이용량_2019'])
# 결과 : 높은 상관관계가 존재
</code>
</pre>

array([[1.       , 0.8595286],
       [0.8595286, 1.       ]])

<pre>
<code>
# 지역구별 고령자의 2020년 유동인구 수와 지하철 이용량 상관관계 그래프 작성
sns.lmplot(x='고령_유동인구_2020', y='지하철_이용량_2020',
          data=gu_old, height=8, scatter_kws={'color': 'green'}, line_kws={'color': 'green'})
plt.title('2020년 자치구별 고령 유동인구와 지하철 이용량 상관관계 (1~5월)', size = 15)
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105263256-ae929080-5bd3-11eb-9a27-6e517b03a58c.png)

<pre>
<code>
# 구체적인 상관관계 확인
np.corrcoef(gu_old['고령_유동인구_2020'], gu_old['지하철_이용량_2020'])
# 결과 : 높은 상관관계가 존재
</code>
</pre>

array([[1.        , 0.84387036],
       [0.84387036, 1.        ]])


# 6. 유동인구, 지하철 이용인원 모두 많은 구를 선정하고 해당 자치구의 지하철역 추출

## 2019년, 2020년 자치구별 고령자의 유동인구 및 지하철 이용인원 비교

<pre>
<code>
# 2019년 고령 유동인구수가 많은 상위 5개 구 그래프 작성
# 사용할 데이터셋 : pop19_20
pop19_20.sort_values(by='고령_유동인구_2019',ascending=False).head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105264624-00d3b180-5bd4-11eb-9d95-d95f9ddb8d44.png)

<pre>
<code>
# 2019년 60세 이상 고령 유동인구 수 상위 5개 구 (1~5월)
x = range(0,5)

pop19_20.sort_values(by='고령_유동인구_2019',ascending=False).head(5)['고령_유동인구_2019'].plot(kind='barh', color='yellowgreen', figsize=(8,6))
plt.yticks(x, pop19_20.sort_values(by='고령_유동인구_2019',ascending=False).시군구)

plt.xlabel('유동인구 수(명)')
plt.ylabel('자치구')
plt.title('2019년 60세 이상 고령 유동인구 수 상위 5개 구 (1~5월)', size=15)
plt.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105265159-206ada00-5bd4-11eb-9c24-478f1d5afeba.png)


<pre>
<code>
# 2020년 60세 이상 고령 유동인구 수 상위 5개 구 (1~5월)
x = range(0,5)

pop19_20.sort_values(by='고령_유동인구_2020',ascending=False).head(5)['고령_유동인구_2020'].plot(kind='barh', color='orange', figsize=(8,6))
plt.yticks(x, pop19_20.sort_values(by='고령_유동인구_2020',ascending=False).시군구)

plt.xlabel('유동인구 수(명)')
plt.ylabel('자치구')
plt.title('2020년 60세 이상 고령 유동인구 수 상위 5개 구 (1~5월)', size=15)
plt.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105265519-44c6b680-5bd4-11eb-978c-62f848848cb7.png)

### 결과 분석

* 전체적인 이용인원의 변화 거의 없음.
* 유동인구가 많은 상위 5개 구의 순위는 약간 바뀌었지만 2019년의 top5 구가 2020년에도 그대로 유지


## 서울시 자치구별 고령자의 지하철역 이용 현황 분석


<pre>
<code>
# 지하철 이용인원 상위 10개, 하위 5개 구( 2019, 2020년 비교)
sub_year_sum = senior_card_sub.pivot_table('이용 인원','시군구','년도', aggfunc='sum')
# sub_year_sum

senior_pop_large_19 = pd.DataFrame(sub_year_sum[2019].sort_values(ascending=False).head())
senior_pop_large_19.reset_index(inplace=True)
senior_pop_large_19.rename(columns = {2019:'이용인원'}, inplace=True)
# senior_pop_large_19

senior_pop_large_20 = pd.DataFrame(sub_year_sum[2020].sort_values(ascending=False).head())
senior_pop_large_20.reset_index(inplace=True)
senior_pop_large_20.rename(columns = {2020:'이용인원'}, inplace=True)
# senior_pop_large_20
</code>
</pre>


<pre>
<code>
# 구별 고령자의 지하철 이용인원 – 2019년, 2020년 비교
np.random.seed(0)

plt.figure(figsize=(15,10))

plt.subplot(221)
sns.barplot(x='이용인원', y='시군구', data=senior_pop_large_19, palette='Reds_d')
plt.title("2019년 고령자 지하철 이용인원 top5", fontsize=21)

plt.subplot(222)
sns.barplot(x='이용인원', y='시군구', data=senior_pop_large_20, palette='Blues_d')
plt.title("2020년 고령자 지하철 이용인원 top5", fontsize=21)

# 플롯 간의 간격을 자동으로 맞춤
plt.tight_layout()
plt.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105267381-cae2fd00-5bd4-11eb-9234-e8f0f9581f0d.png)


## 결과 해석

* 전체적인 이용인원은 모두 줄었지만, 고령자 지하철 이용인원이 많은 구 top5 순위는 변화 없음
* 송파구, 강남구, 노원구, 강서구, 은평구 순

### 유동인구와 지하철 이용인원 모두 top5인 구 확인

=> 송파구, 강남구, 노원구, 강서구


## 서울시 자치구별 집단감염 확진자 수 분석

<pre>
<code>
# 코로나 집단감염 데이터 전처리 : Case.csv

# 'Case.csv' 데이터 불러오기 : covid_infection
covid_infection = pd.read_csv('../data/Case.csv', sep=',')

# 칼렴 이름 변경
columns = ['감염 사례의 ID', '지방', '도시', '집단감염 여부', '감염 위치',
           '누적 확진자 수' ,'위도', '경도'] 

covid_infection.columns = columns

# 수도권만 추출
covid_infection = covid_infection.loc[(covid_infection['지방'] == '서울')]

# 위경도 값 없는 결측값 제외
covid_infection = covid_infection[covid_infection['위도'] != '-']

# 불필요한 열 삭제
covid_infection.drop(['감염 사례의 ID', '집단감염 여부'], 
                     axis=1,inplace=True)

# 형변환
covid_infection = covid_infection.astype({'누적 확진자 수': 'float'},)
covid_infection['위도'] = pd.to_numeric(covid_infection['위도'])
covid_infection['경도'] = pd.to_numeric(covid_infection['경도'])

covid_infection.head()</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105268142-0382d680-5bd5-11eb-856d-ffc44da829c2.png)


<pre>
<code>
# googlemaps : 구글 키 설정
gmaps_key = "AIzaSyDT-R4SNhLWD9rOiU9OqKzR1eIqxbPwbGI" # 코드 실행 시 구글키 입력 
gmaps = googlemaps.Client(key=gmaps_key)
</code>
</pre>

<pre>
<code>
# 파일 불러와서 저장 : covid_group_map, covid_group_map_mk, 
covid_group_map = pd.read_csv('../data/Case.csv', sep=',')
covid_group_map_mk = pd.read_csv('../data/Case.csv', sep=',')

# 칼렴 이름 변경
columns = ['감염 사례의 ID', '지방', '도시', '집단감염 여부', '감염 위치',
           '누적 확진자 수' ,'위도', '경도'] 
covid_group_map.columns = columns
covid_group_map_mk.columns = columns

# covid_infection 데이터 복사 : covid_group_map, covid_group_map_mk
covid_group_map = covid_group_map[(covid_group_map['지방'] == '서울') 
                                    & (covid_group_map['도시'] != '-') 
                                    & (covid_group_map['도시'] != '타도시')].sort_values(by='도시')
covid_group_map_mk = covid_group_map_mk[(covid_group_map_mk['지방'] == '서울') 
                                    & (covid_group_map_mk['도시'] != '-') 
                                    & (covid_group_map_mk['도시'] != '타도시')].sort_values(by='도시')

covid_group_map.head()
covid_group_map_mk.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105268279-4349be00-5bd5-11eb-8da9-fb412fe298f3.png)

<pre>
<code>
# 감염 장소별 누적 확진자 수 도출
covid_group_map.drop(['위도', '경도'], axis=1, inplace=True)
covid_group_map.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105268414-8b68e080-5bd5-11eb-97ab-abaa980af8f1.png)

<pre>
<code>
# 집단감염 지역 누적 확진자 수 합
# 지도 데이터로 활용 : covid_group_map_sum
covid_group_map_sum = covid_group_map.groupby(by=['도시']).sum()
covid_group_map_sum.drop(['감염 사례의 ID', '집단감염 여부'], axis=1, inplace=True)
covid_group_map_sum.sort_values(by='누적 확진자 수', ascending=False)
# covid_group_map_sum.head()

# 마커 데이터로 활용 : covid_group_map_mk
covid_group_map_mk = covid_group_map_mk.loc[(covid_group_map_mk['위도'] != '-')]
covid_group_map_mk.set_index('도시', inplace=True)
covid_group_map_mk.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105268479-ad626300-5bd5-11eb-8d07-f6a1a1b4e607.png)

<pre>
<code>
# 서울시 구별 경계선을 그리기 위한 json 파일
geo_path = '../data/02. skorea_municipalities_geo_simple.json'
geo_path
# 한글 지명 때문에 utf-8로 인코딩해서 사용
geo_str = json.load(open(geo_path, encoding='utf-8'))
# geo_str
</code>
</pre>

<pre>
<code>
# 자치구별 집단감염 확진자 인원 분포 : covid_infection_sum_map
covid_group_sum_map = folium.Map(location = [37.5502, 126.982],
                                 zoom_start = 11,
                                 tiles='cartodbpositron')

plugins.Fullscreen(position='topright', 
                   title='Expand me', 
                   title_cancel='Exit me', 
                   force_separate_button=True).add_to(covid_group_sum_map) 


folium.Choropleth(geo_data = geo_str,
                  data = covid_group_map_sum['누적 확진자 수'],
                  columns = [covid_group_map_sum.index, 
                             covid_group_map_sum['누적 확진자 수']],
                  fill_color="OrRd", #PiYG YlGnBu, BuPu, YlOrBr, PuBuGn
                  key_on='feature.id',
                  legend_name='집단감염으로 인한 확진자 수').add_to(covid_group_sum_map)


for n in range(len(covid_group_map_mk.index)) :
        folium.Marker([covid_group_map_mk['위도'][n], covid_group_map_mk['경도'][n]],
                      icon=folium.Icon(color='black'),
                      tooltip = covid_group_map_mk['감염 위치'][n] 
                      + " (" + str(covid_group_map_mk['누적 확진자 수'][n]) + "명)"
                     ).add_to(covid_group_sum_map)
covid_group_sum_map                                  
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105268618-e8649680-5bd5-11eb-9c5d-d019a62d0907.png)

## 서울시 자치구별 고령자의 지하철 이용이 많은 자치구 분석

### 전처리1 : 정류장 데이터 및 이용현황 데이터 가공

* 서울 지하철역(정류장) 데이터('stationIDs.csv') 가공
* 60대 이상 노인 서울 지하철 이용현황 데이터('senior_card_sub.csv') 가공

### 전처리2 : Choropleth 시각화 위한 지도 및 마커 데이터 만들기

* 지도 데이터 변수 만들기: 지하철역 및 법정동 주소 추출('seoul_station_20_tot')
* 마커 데이터 변수 만들기(seoul_station_2020_mk)

### 시각화 : Choropleth를 활용한 역별 이용인원을 나타낸 단계구분도 구성

<pre>
<code>
# 정류장 데이터 및 이용현황 데이터 가공

# 사용할 데이터셋 : stationIDs.csv, senior_card_sub.csv
# 정류장 데이터 불러오기
stationid=pd.read_csv('../data/가공/stationIDs.csv',
                        encoding='euc-kr',sep=',', index_col=0, header=0)
# stationid.head()

# '정류장 ID' 열 중복값 제거 : final_stationid
final_stationid = stationid.drop_duplicates('정류장 ID')

# '정류장 ID' 데이터의 불필요한 열 삭제 : 시도코드 제거
del final_stationid['시도 코드']
final_stationid.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105268803-2cf03200-5bd6-11eb-85ce-193d750b05a5.png)


<pre>
<code>
# 이용현황 데이터 불러오기
senior_card = pd.read_csv('../data/가공/senior_card_sub_1.csv', 
                           encoding='euc-kr', sep=',',header=0)
senior_card

# 고령자 지하철 데이터의 불필요한 열 삭제
# 년도, 년월, 운행일자, 정류장ID, 시군구코드, 이용지역코드, 이용인원
senior_card.drop(['요일 구분', '이용자 유형 코드', '정산사 ID', '정산 지역 코드', 
                  '교통수단 구분 코드', '노선 ID', '시도 코드'], axis = 1, inplace = True)
senior_card.head()
</code>
</pre>

<pre>
<code>
C:\Anaconda3\lib\site-packages\IPython\core\interactiveshell.py:3071: DtypeWarning:

Columns (8) have mixed types.Specify dtype option on import or set low_memory=False.
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105269179-c61f4880-5bd6-11eb-8f37-4db992d8398c.png)


<pre>
<code>
# senior_card, final_stationid 병합 : senior_station_total
senior_station_total = pd.merge(senior_card, final_stationid, how='outer', on='정류장 ID')

# 열 이름 변경 : 시군구 코드, 지하철 역명
senior_station_total = senior_station_total.rename(columns={'시군구 코드_x' : '시군구 코드', '정류장 명칭' : '역명' })

# 필요없는 열 제거 : 시군구 코드_y, 정류장 ID, 년월, 운행일자
senior_station_total.drop(['시군구 코드_y', '정류장 ID', '년월', '운행 일자'], axis=1, inplace=True)
                          
# 결측값 제거 : NaN 있는 것은 전부 제거
senior_station_total = senior_station_total.dropna(how='any')

# 지하철 역명 라인 뺴고 역명만 도출
station = []
for a in range(len(senior_station_total['역명'])) : 
    station.append(senior_station_total['역명'][a].split('[')[0])
# print(station)
senior_station_total['역명'] = station

# senior_station_total 데이터형변환
senior_station_total = senior_station_total.astype({'년도' : 'int', '시군구 코드': 'int', 
                                                    '이용 지역 코드' : 'int', '이용 인원' : 'int'})
senior_station_total.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105269179-c61f4880-5bd6-11eb-8f37-4db992d8398c.png)

<pre>
<code>
# Choropleth 시각화 위한 지도 및 마커 데이터 만들기

# 지도 데이터 변수 만들기 : seoul_station_20_tot
# 이용지역코드 데이터('DD_AREA.dat') 불러오기
seoul_area = pd.read_csv('../data/DD_AREA.dat', header=None, sep='|')

# 서울 지역만 추출
seoul_area = seoul_area[(seoul_area[1] == 11)]

# 불필요한 열 삭제
seoul_area.drop([0,1,4], axis=1, inplace=True)

# 열 이름 변경
seoul_area = seoul_area.rename(columns= {2 : '시군구 코드', 3 : '이용 지역 코드', 5 : '구', 6 : '동'})

# senior_card , final_stationid 병합 : seoul_station
seoul_station = pd.merge(seoul_area, senior_station_total, how='outer', on= '이용 지역 코드')

# 불필요한 열 삭제 
seoul_station.drop(['시군구 코드_x','시군구 코드_y'], axis=1, inplace=True)

# 결측값 제거 : NaN
seoul_station = seoul_station.dropna(how='any')
seoul_station.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105270301-e6500700-5bd8-11eb-820b-a779611d840f.png)

<pre>
<code>
# 2020년 데이터 추출 : seoul_station_20_tot
seoul_station_20_tot = seoul_station[(seoul_station['년도'] == 2020)]

# 년도, 이용 지역 코드 삭제
del seoul_station_20_tot['이용 지역 코드']
del seoul_station_20_tot['년도']

# 년도 별 합계 구하기
seoul_station_20_tot = seoul_station_20_tot.groupby(by='구').sum()

# 이용 인원 기준으로 내림차순 정렬
seoul_station_20_tot.sort_values(by='이용 인원', ascending=False).head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105270456-26af8500-5bd9-11eb-93c2-4b7b2ea09bdb.png)


<pre>
<code>
# 마커 데이터 변수 만들기 : seoul_station_2020_mk

# 위경도 데이터 만들기
# 이용 지역 코드 중복값 제거
seoul_station_geo = seoul_station.drop_duplicates('이용 지역 코드')

# geocode로 위경도 불러오기
station_lat = [] # 위도
station_lng = [] # 경도

for name in seoul_station_geo['동'] : 
    tmp = gmaps.geocode(name, language='ko')
    tmp_loc = tmp[0].get('geometry')
    station_lat.append(tmp_loc['location']['lat'])
    station_lng.append(tmp_loc['location']['lng'])
    
# 경도, 위도 열 추가
seoul_station_geo['lat'] = station_lat
seoul_station_geo['lng'] = station_lng
seoul_station_geo.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105270734-a2113680-5bd9-11eb-8f46-802a71aefa93.png)

<pre>
<code>
# 역별 이용인원 데이터 변수 재정의 : 역별 이용 인원 합계 도출
# - 변수 재정의 : seoul_station_2020_a, seoul_station_2020_b
# 이용인원 년도별로 구분
seoul_station_2020 = seoul_station.loc[seoul_station['년도'] == 2020]

# 이용 지역 코드 + 역명 : seoul_station_2020_a
seoul_station_2020_a = seoul_station.loc[seoul_station['년도'] == 2020]

# 이용 지역 코드 + 이용 인원 : seoul_station_2020_b
seoul_station_2020_b = seoul_station.loc[seoul_station['년도'] == 2020]
seoul_station_2020_b.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105270835-c53be600-5bd9-11eb-9bc5-d9bc62dfaa06.png)


<pre>
<code>
# 이용 지역 코드 + 역명 : seoul_station_2020_a 
# 불필요한 열 삭제
del seoul_station_2020_a['이용 인원']
del seoul_station_2020_a['년도']

# 중복값 제거
seoul_station_2020_a = seoul_station_2020_a.drop_duplicates('이용 지역 코드')

# '이용 지역 코드' 인덱싱
seoul_station_2020_a = seoul_station_2020_a.set_index('이용 지역 코드')
seoul_station_2020_a.head()

# 이용 지역 코드 + 이용 인원 : seoul_station_2020_b 
seoul_station_2020_b = seoul_station_2020.groupby(by=['이용 지역 코드']).sum()

# 불필요한 열 삭제
del seoul_station_2020_b['년도']
seoul_station_2020_b.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105270959-fd432900-5bd9-11eb-8796-affb4ae3d8b0.png)


<pre>
<code>
# seoul_station_2020_a + seoul_station_2020_b 데이터 병합 : seoul_station_2020_mk 
seoul_station_2020_mk = pd.merge(seoul_station_2020_a, seoul_station_2020_b, 
                                  how='outer', on=['이용 지역 코드'])
# 경도, 위도 열 추가
seoul_station_2020_mk['lat'] = station_lat
seoul_station_2020_mk['lng'] = station_lng

# '구'로 인덱싱
seoul_station_2020_mk = seoul_station_2020_mk.set_index('구')
seoul_station_2020_mk.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105271104-44c9b500-5bda-11eb-9320-6f747e62a86d.png)

<pre>
<code>
# 역별 이용인원을 나타낸 단계구분도 만들기

# 역별 이용 인원 많은 순으로 단계구분도
seoul_station_2020_map = folium.Map(location = [37.5502, 126.982],
                                 zoom_start = 10.5,
                                 tiles='cartodbpositron')

# 전체 화면 불러오기
plugins.Fullscreen(position='topright', 
                   title='Expand me', 
                   title_cancel='Exit me', 
                   force_separate_button=True).add_to(seoul_station_2020_map) 

# 자도
folium.Choropleth(geo_data = geo_str,
                  data = seoul_station_20_tot['이용 인원'],
                  columns = [seoul_station_20_tot.index, '이용 인원'],
                  fill_color="PuBuGn",#YlOrB, PuBuGn
                  key_on='feature.id').add_to(seoul_station_2020_map)

# 마커
for n in range(len(seoul_station_2020_mk.index)) : 
    folium.CircleMarker(location = [seoul_station_2020_mk['lat'][n], 
                                    seoul_station_2020_mk['lng'][n]],
                        radius = seoul_station_2020_mk['이용 인원'][n]*0.00005, 
                        color='ffffgg', fill_color='ffffgg',
                        popup = [seoul_station_2020_mk['역명'][n], 
                                 seoul_station_2020_mk['이용 인원'][n]]
                 ).add_to(seoul_station_2020_map)    
    
seoul_station_2020_map
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105271237-7e9abb80-5bda-11eb-987a-d12972c840db.png)



# 7. 제언 : 향후 활용 방안

## 태그리스(Tagless) : 우대자용 게이트 시범운행 구 지정

### 태그리스(Tagless) 게이트(출처: 서울교통공사)

* 2023년 서울지하철 1~8호선 전 역에 교통카드를 찍지 않고 개찰구를 통과만 해도 요금이 자동 결제되는‘100% 비접촉식 게이트’도입 예정
* 2021년 우대자용 게이트에 시범 구축-> 2022년 게이트 개소 당 1개 통로 구축(556개소)-> 2023년 전체 게이트 확대(약 3340 통로)

### 정부 정책 활용 방안: 고령자 유동인구, 지하철 이용량 많은 구 시범 운행 거점으로 제시

* 고령자 유동인구가 많고 고령자 지하철 이용량이 많았던 4구(강남,송파,노원,강서구)에 우선적으로 설치

1) 노원구,강서구: 이용량이 많은 역 중심

* 고령자 지하철 이용량이 전체 역 중 1,3위를 차지하는 당고개역(노원구), 우장산역(강서구)와 같이 자치구 내 지하철 이용이 편중된 역 우선 설치

2) 강남구,송파구: 전체 지하철 역 균등하게 설치

* 고령자는 강남구, 송파구 내 모든 지하철역 비슷하게 이용,

* 송파&강남구는 고령자 지하철 이용량이 1,2위였던만큼 자치구 내 모든 역에 전체적으로 설치

### 정부 정책 활용 방안: 태그리스 게이트 사용 교육

* 태그리스 게이트 사용시 어플리케이션,블루투스 사용법에 대한 숙지 필요
* 하지만 고령층 모바일 서비스 이용에 취약
* 앞선 4개 구 노인여가시설 활용


<pre>
<code>
# 앞서 게이트를 설치한 4구(강남,송파,노원,강서구)의 노인 여가시설 보유량 확인

# 서울특별시 노인여가시설 현황 파일 불러오기
senior_center = pd.read_excel('../data/서울시 노인여가 복지시설 (구별) 통계.xlsx', encoding='euc-kr')
</code>
</pre>

<pre>
<code>
# 필요없는 행, 열 정리
#     - 노인복지관 종사자수 열 삭제
#     - 열 이름과 중복된 행 삭제
senior_center.drop(['기간','노인복지관.1'], axis=1, inplace=True)
senior_center.drop([0,1], inplace=True)
senior_center.set_index('자치구', inplace=True)
</code>
</pre>

<pre>
<code>
# 시설합계를 기준으로 정렬
senior_center.sort_values('시설합계', inplace=True)
</code>
</pre>

<pre>
<code>
# 그래프 시각화
senior_center[['노인복지관','경로당','노인교실']].plot(kind='barh', stacked=True, rot=0, figsize=(8,8))
plt.title("서울시 노인여가시설 개수", fontsize=18)
# plt.box(False)
plt.show()
</code>
</pre>


![](https://user-images.githubusercontent.com/38639197/105271475-e7823380-5bda-11eb-8d22-290997f6856f.png)

### 정부 정책 활용 방안: 태그리스 게이트 사용 교육

* 노원구, 강서구, 강남구, 송파구는 지하철 이용인원과 유동인구가 상위권인 동시에
* 서울시 노인여가시설 개수 역시 상위 10위권 내에 포함
* 특히 노원, 강서구는 노인여가시설 개수로 서울권 내 1,2위임.
* 따라서 이 4개 구의 노인여가시설과 연계하여 테그리스 게이트 설치 및 사용 교육 실시 권장



***

### 본 저작물의 저작권은 Apache License v2.0을 따릅니다