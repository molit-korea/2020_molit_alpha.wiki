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