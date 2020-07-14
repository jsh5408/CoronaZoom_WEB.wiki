# 파일 목록
## html
- index.html: 국내 코로나 현황 [Main]
- Region.html: 지역별 코로나 현황
- Town.html: 우리동네 코로나 현황
- Bootstrap_index.html: 부트스트랩 index (참고용)
## js
- card.js: 감염 현황 카드 JSON 파싱 [index.html, Region.html에서 사용]
- dotmap.js: JSON 파싱 + 점 찍기 [index.html에서 사용]
- polygon.js: JSON 파싱 + 행정구역 폴리곤 그리기 [Region.html에서 사용]
- getCurrendPosition.js: 현재 위치의 위도, 경도 받아오기 [Town.html에서 사용]
## Resources
- jquery.ajax-cross-origin.min.js: 크롬 CORS 정책 해결 위한 코드


**나머지는 부트스트랩 파일입니다.**

***

# 테이블 정보 (참고용으로 위키에 써뒀어요)

## CoronaTotalStatus [감염증 현황]
- ID // ID
- UpdateDateTime // 날짜 및 시간
- TotalCase // 총 확진자
- TotalRecovered // 격리해제
- NowCase // 격리중
- TotalDeath // 사망
- NowChecking // 검사중

## ConfirmerInfo [확진자 기본 정보]
- C_id // 확진자 ID
- Status // 상태
- Birthyear // 출생년도
- Sex // 성별
- R_id // 지역별 ID
- InfectionRoute // 감염경로
- H_id // 입원기관
- UpperRegld
- ConfirmDate // 확진날짜

## ConfirmerVisitedPlaces [확진자 방문 장소]
- P_id // 방문장소 ID
- C_id // 확진자 ID
- VisitDate // 방문한 시각
- Lat // 위도
- Lon // 경도
- AdditionalInfo // 비고

## RegionInfo [지역 정보]
- R_id // 행정구역 코드
- City // 시/도
- County // 시/군/구

## CoronaCityStatus [지역별 확진자 수]
- R_id // 지역별 ID
- RegionCase // 총 확진자
- RegionNow // 격리중
- RegionRecovered // 격리해제
- RegionDeath // 사망

## HospitalInfo [진료소 리스트]
- H_id // 진료소 ID
- H_name // 진료소 이름
- R_id // 지역 ID
- Phone // 전화번호
- SignCode // 구분코드
> A0: 국민안심병원 / 
> 97: 코로나 검사 실시기관 / 
> 99: 코로나 선변진료소 운영기관