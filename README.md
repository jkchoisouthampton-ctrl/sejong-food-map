# 세종시 맛집 지도

세종특별자치시 '세종사랑맛집' 98곳(2025년 44곳, 2026년 54곳)을 보여주는 지도입니다.
`index.html` 파일 하나로 되어 있으며, 내려받아 브라우저로 열면 됩니다. 지도 라이브러리와 글꼴을 불러오므로 인터넷 연결이 필요합니다.

## 식당 정보 고치기

`index.html` 안의 배열 `D`에 한 줄에 한 곳씩 있습니다.
순서: 공식 번호, 이름, 종류, 지역, 주소, 전화, 위도, 경도, 메뉴

## 출처

- 식당 위치, 주소, 전화, 메뉴: [세종미식여행](https://www.sjcf.or.kr/foodtrip/index.do)
- 동 이름과 일부 메뉴: [중도일보](https://www.joongdo.co.kr/web/view.php?key=20260924010007812), [특급뉴스](https://www.expressnews.co.kr/news/articleView.html?idxno=319098)
- 경계: 통계청 통계지리정보서비스(SGIS, https://sgis.kostat.go.kr)에서 공공누리 제1유형으로 개방한 행정동 경계를 가공한 [vuski/admdongkor](https://github.com/vuski/admdongkor) 자료(CC BY 4.0). 세종시만 추려 좌표를 반올림했습니다.

2026년 12월 23일 기준입니다. 영업시간, 휴무일, 평점, 현재 영업 여부는 확인하지 않았습니다.
