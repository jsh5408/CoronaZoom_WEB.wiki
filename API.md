### Port : 3000
### URL : 코로나줌URL:3000
#### EX) http://[코로나줌URL]:3000/api/CoronaTotalStatus
<hr>

### 🟪 국내 코로나 현황 가져오기
- 전체 결과 : GET /api/CoronaTotalStatus
- 총 확진자 수 : GET /api/CoronaTotalStatus/TotalCase
- 현재 격리자 수 : GET /api/CoronaTotalStatus/NowCase
- 격리 해제 수 : GET /api/CoronaTotalStatus/TotalRecovered
- 검사 진행 수 : GET /api/CoronaTotalStatus/NowChecking
- 총 사망자 수 : GET /api/CoronaTotalStatus/TotalDeath
<hr>

### 🟪  지역별 코로나 현황 가져오기
- 전체 결과 : GET /api/CoronaCityStatus
- 지역별 ID로 결과 가져오기 : GET /api/CoronaCityStatus?R_id=[지역ID]
- `ex) /api/CoronaCityStatus?R_id=11`
<hr>

### 🟪  확진자 정보 가져오기
- GET /api/ConfirmerInfo
- 조건 검색 : GET /api/ConfirmerInfo?Sex=[성별]&MinBirth=[생년최솟값]&MaxBirth=[생년최댓값]&MinDate=[기간최솟값]&MaxDate=[기간최댓값]&Status=[상태]
- `ex) 전체 얻기
/api/ConfirmerInfo`
- `ex) 모두 검색할 시
/api/ConfirmerInfo?Sex=F&MinBirth=1970&MaxBirth=1980&MinDate=2020-03-01&MaxDate=2020-05-31&Status=격리중`
- `ex) 하나만 검색할 시
/api/ConfirmerInfo?Sex=F`
<hr>



### 🟪  지역 정보 가져오기
- GET /api/RegionInfo
<hr>

### 🟪  확진자 방문 장소 정보 가져오기
- 전체 결과 가져오기 : GET /api/ConfirmerVisitedPlaces
- 확진자 번호로 방문 장소 가져오기 : GET /api/ConfirmerVisitedPlaces?C_id=[확진자 번호]
- `ex) /api/ConfirmerVisitedPlaces?C_id=1`
<hr>

### 🟪  근처 선별진료소 정보 가져오기
- 전체 결과 가져오기 : GET /api/HospitalInfo
- 행정구역 코드(지역 id)로 선별진료소 정보 가져오기 : GET /api/HospitalInfo?R_id=[행정구역코드]
- `ex) /api/HospitalInfo?R_id=11110`
