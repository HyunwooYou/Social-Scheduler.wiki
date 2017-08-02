# Login

   ![](https://cafeptthumb-phinf.pstatic.net/MjAxNzA4MDJfNzUg/MDAxNTAxNjUwMjQzMzA3.Dvzs2NyBkpzTUg12lfsjzkOqdTUX_w3NbGD1BgX1aIcg.X4eiF4ss7XCTGTG7t12n1PjbpZbvT_QBSOjWaEIhw3Ug.PNG.gusdn1460/1.png?type=w740)
<br>
웹사이트를 방문 할 때 처음 보여지는 페이지입니다. 배경 이미지는 초단위로 잔상을 남기며 지속적으로 바뀝니다. 상단에는 ID, PW를 작성하는 TextArea가 있습니다. Twitter 데이터는 Spring Boot 자체적으로 제공하는 H2 데이터베이스에 저장됩니다. Tweet은 사용자의 데이터 접근 인증을 과정을 거쳐서 추출할 수 있습니다. 가입을 마친 후에 권장 추천 받을 수 있는 페이지로 이동합니다. 
<br><br>

# Getting Twitter Authorization

![](https://cafeptthumb-phinf.pstatic.net/MjAxNzA4MDJfNjgg/MDAxNTAxNjUwNDkwOTg5.Xe4I-dsV-fOQjSC_699wGya-OyQzMPU5PREFkiDDjOcg.eDwsH-EeyLX1OzaGj4Oh3w2KbuPcmGQAilGsEZymmdQg.JPEG.gusdn1460/K-013.jpg?type=w740)
<br>
사용자가의 Tweet 추출을 허가하는 Twitter에서 제공하는 인증 페이지입니다. 인증 과정 중에 사용자별 Access Token이 페이지로 전달됩니다. Access Token이 이미 등록 된 경우에는 페이지로 전달 과정을 거치지 않고 Tweet을 추출합니다. 인증 과정을 거친 뒤에는 Index 페이지로 이동하고, 제주도와 같은 '도' 단위로 지역을 선택한 뒤에 추천 페이지로 이동합니다. 
<br><br> 

# Main Page

![](https://cafeptthumb-phinf.pstatic.net/MjAxNzA4MDJfNDkg/MDAxNTAxNjUwMjQ0MTcz.xzI2KugDB5DhofwtwFUszXRsqVpNLqSC1NPxaYK8SwUg.iQ1nDMA64KDSX97w9pp9f1XFZkVK7_ZYktRGpsxVdoMg.PNG.gusdn1460/3.png?type=w740)
<br>
사용자의 관심사와 친구들의 관심사에 가중치를 설정한 결과로 관광지 목록이 시각화되는 페이지입니다. 좌측에 있는 그림은 사용자마다 관심사에 근거하여 다르게 순서가 매겨집니다. 중앙에 보이는 제주도 지도를 기준으로 사용자가 좌측에 있는 그림을 클릭하면, 제주도에서 관광지의 위치가 적색으로 표시됩니다. 우측 목록은 사용자가 선택한 관광 명소 목록입니다. 사용자는 원하는 여행 시작 시간과 종료 시간을 목록에 기록하고 버튼을 클릭하여 결과 페이지로 이동합니다.  

<br><br> 

# Result Page

![](https://cafeptthumb-phinf.pstatic.net/MjAxNzA4MDJfMTQg/MDAxNTAxNjUwMjQ3MDI4.iBwxlP-UbknLVyKoNlYnojuPvFNwHdu3bUL0m4OC_NEg.j2RD3aJevr-9j-gpkXXRRzZ9WPEAtAGPpeSKLrss-Gcg.PNG.gusdn1460/4.png?type=w740)
<br>
결과 페이지는 이전 페이지에서 작성된 여행 일정에 따라 최적의 경로를 매핑합니다. 붉은 색 선으로 여행지가 연결되고, 사용자는 시간 순서대로 여행지를 효율적으로 이동할 수 있습니다. 빨간색 버튼을 클릭하면 여행지 위치를 파악할 수 있습니다. 사용자의 선호에 따라 지도의 크기도 조정 가능합니다. 
<br><br> 