살다보면 급하게 신원 증빙 서류를 준비해야하거나, 민원 처리를 해야하는 일이 생기기도 합니다. 그래서 사전에 행정기관의 위치를 인지해두는 것이 중요합니다.
그래서 부산 지역의 공공기관의 위치를 조사해보았습니다.

1. 국가공간정보포털에서 부산지역의 행정구역 경계 shp 파일을 다운로드 해줍니다. 압축도 풀어줍니다.

![사진1](https://github.com/JangSH11/SSS/assets/144186026/de8add5c-3e2e-4364-bd92-9599f921eeb4)

2. qgis에서 상단 바의 레이어-데이터 원본관리자-벡터를 클릭하고 벡터 데이터셋(들)에 다운받은 shp파일을 첨부합니다.

![사진 1](https://github.com/JangSH11/SSS/assets/144186026/55dd584f-a2d4-4567-9f3b-3c6618f35c15)

![사진3](https://github.com/JangSH11/SSS/assets/144186026/6a2184e5-d108-4c0e-b265-0d165e4f46d9)

3. 상단 바의 레이어-레이어 추가-XYZ 레이어 추가를 클릭하고 openstreetmap을 불러옵니다.

![사진4](https://github.com/JangSH11/SSS/assets/144186026/b53bea1c-9caf-43ab-9408-b48e724aab5a)

![사진5](https://github.com/JangSH11/SSS/assets/144186026/95a9b734-d357-4723-8dcc-ce0ea6e0a2db)

4. 부산공공데이터포털에서 행정기관 정보를 찾아줍니다.

![사진6](https://github.com/JangSH11/SSS/assets/144186026/3b6da81e-b6ef-40f9-832f-f0e675c1d0d9)

5. qgis에 다운받은 shp 파일을 첨부 해줍니다. (2번과 같은 방법)

![사진7](https://github.com/JangSH11/SSS/assets/144186026/095b96fa-77a1-4b3a-98b3-c940b61fcc00)

6. 대표적인 공공기관인 구청의 위치를 알아봅니다. 광고가 있는 부분은 강서구청, 해운대구청으로 치환해줍니다..

![사진8](https://github.com/JangSH11/SSS/assets/144186026/aa51cdb4-718d-420c-b27b-783f4ab4436a)

7. 레이어-지리참조자에서 위 사진을 첨부하고, 두 점의 좌표를 맵캔버스 지도에서 해당되는 지점을 눌러주고 지오레퍼런싱 시작을 눌러주면 완성됩니다.


정확도가 약간은 아쉬운데.. 그 이유로는 점의 좌표를 찍는 과정의 부정확함을 들 수 있을 것 같습니다.





