# 과제
Chapter 5  Map Making에서  5.6.1부터 5.6.4까지 따라하기 

OSM 자료뿐만아니라, AirBNB 부분도 다 따라하기

# 결과
![image](https://user-images.githubusercontent.com/112858519/198818283-214e070c-216b-4425-ba42-2ed177e87c18.png)
# 과정
<details>
<summary>HOW TO?</summary>
<div markdown="1">


- 필요한 .shp로 .gpkg 만들기  

![image](https://user-images.githubusercontent.com/112858519/198818617-19dcf23b-f3da-4730-90e7-e4938b60e482.png)  
- 레이어 좌표계 재투영(WGS84 -> OSGB36)

![image](https://user-images.githubusercontent.com/112858519/198818660-54de2108-f143-4999-bfa7-f3ac7afd3616.png)
- gis_osm_pois_a_free_1.shp 파일 가져와서 좌표계 재투영

![image](https://user-images.githubusercontent.com/112858519/198818812-2c9ba76a-70d8-4c96-bdd8-43f0f135d603.png)
- osm파일에서 호텔 속성을 가진 값들만 추출하여 표시 (fclass = hotel)

![image](https://user-images.githubusercontent.com/112858519/198818826-ebe1dacc-0465-4fc9-a443-9f6a56992d62.png)
- 추출된 호텔들 중에서 London borough 내부의 호텔들만 표시

![image](https://user-images.githubusercontent.com/112858519/198818990-87b34b29-2d47-42db-b7a9-f9eda81675f9.png)
- 추출된 호텔들의 갯수를 원래의 London borough 레이어에 결합시켜줌(osm_id의 count를 이용)

![image](https://user-images.githubusercontent.com/112858519/198819023-1dbf3635-0fad-4e19-bd5a-ef7aa1033197.png)
- airbnb의 자료 QGIS에 불러오기 (데이터 원본 관리자 -> 구분자로 분리된 텍스트)

![image](https://user-images.githubusercontent.com/112858519/198819031-c6006c7f-2141-49a6-a9fc-bceb81aeac38.png)
- 좌표계를 OGSB36으로 설정하니 오류 발생 -> WGS 84로 좌표계 설정하니 런던 레이어 위에 올바르게 위치됨, 이유는 불명

![image](https://user-images.githubusercontent.com/112858519/198819065-0a8de183-f3c6-4972-b4c8-c7f6c96155a7.png)
![image](https://user-images.githubusercontent.com/112858519/198819072-091662de-4238-4330-bc4a-a51a57da775e.png)

- 이 리스트에서 Entire home/apt 와 365일 이용 가능한 숙소만 추출
> room_type에서 entire를 포함하는 값만 추출해냄(contains 이용)
![image](https://user-images.githubusercontent.com/112858519/198819083-a779b187-3254-4eee-9792-d045bad7cee6.png)
![image](https://user-images.githubusercontent.com/112858519/198819087-bf9d9185-e39e-4f55-bdbf-864f4ebd72a0.png)

- 추출해낸 숙소들 중 London boroughs 내에 있는 숙소들만 추출

![image](https://user-images.githubusercontent.com/112858519/198819151-5e3b5aa2-c88a-4f7e-9efb-0bab7d892536.png)

- 여태 집 전체와 365일 이용 가능한 숙소들을 추출했고, 이 결과를 London boroughs 레이어에 결합

![image](https://user-images.githubusercontent.com/112858519/198819196-6b15e4d2-eaf1-4d0d-ace8-d953a55ad3c5.png)

- 숙소 분포도를 보기 쉽게 나타내기 위해 심볼로 이동, id_count를 기준으로 분류

![image](https://user-images.githubusercontent.com/112858519/198819228-425facb6-d574-4dcc-a6af-f96d4558928e.png)
![image](https://user-images.githubusercontent.com/112858519/198819259-13b4e483-6092-4431-868d-9cefbafc2597.png)

- 런던 시내 호텔에 대해서도 위와 같이 지도를 만들 수 있다. 그 다음 인쇄 조판을 위해 새 인쇄 조판 생성

![image](https://user-images.githubusercontent.com/112858519/198819283-e3b3edb8-5552-486f-ae72-e3ef405a268f.png)
![image](https://user-images.githubusercontent.com/112858519/198819290-72062a0a-7139-4d61-8740-e6f74b3fcf41.png)

- 지도 삽입(항목 추가 -> 지도)

![image](https://user-images.githubusercontent.com/112858519/198819298-85909281-5c69-4c27-bf4d-a6605cf95ef0.png)

- 축척 막대 추가

![image](https://user-images.githubusercontent.com/112858519/198819301-0b5d921a-8d65-42f0-be8d-30f74cbd2c21.png)
![image](https://user-images.githubusercontent.com/112858519/198819303-6c2194a2-3da9-45a5-a9b0-7c53a43e1c1b.png)

- 범례 추가

![image](https://user-images.githubusercontent.com/112858519/198819305-ffdd9a27-3895-421b-b998-75d1b32042e2.png)
![image](https://user-images.githubusercontent.com/112858519/198819311-8a4fc973-69f7-4e74-b16b-189ca5871ed1.png)

- 런던 호텔 지도도 추가

![image](https://user-images.githubusercontent.com/112858519/198819328-bb087789-0cc9-462d-a586-a7422c8a285e.png)

- 인터넷에서 UK.shp 파일 받아서 로드, 좌표계 재투영

![image](https://user-images.githubusercontent.com/112858519/198819343-0c579c18-649e-49ee-8d9f-91a78d3c90cd.png)
![image](https://user-images.githubusercontent.com/112858519/198819354-0a927724-7086-4d00-8e8b-1a9f87adc060.png)

- 지도 꾸며주기(symbol)

![image](https://user-images.githubusercontent.com/112858519/198819392-93a6b673-87fc-4519-a602-8e2b82773cf7.png)


- 도시들을 구분하기 위해 라벨 달아주기

![image](https://user-images.githubusercontent.com/112858519/198819377-128392f7-8fbf-44f0-b26e-b093bf43426d.png)
![image](https://user-images.githubusercontent.com/112858519/198819396-18637a55-3494-4b3f-84f0-bcdf9ef65c82.png)

- 인쇄 조판에 추가

![image](https://user-images.githubusercontent.com/112858519/198819424-f20284c4-302f-4692-a4f9-0d48e3d6329f.png)

- 이를 파일로 변환하기 위해 이미지로 내보내기 -> .png 파일 생성

![image](https://user-images.githubusercontent.com/112858519/198819456-f6a98410-a768-4223-80ff-ecc39d25c42d.png)
![image](https://user-images.githubusercontent.com/112858519/198819485-04a627d1-a40c-4f77-90e6-f4c7dfa3119a.png)


</div>
</details>
