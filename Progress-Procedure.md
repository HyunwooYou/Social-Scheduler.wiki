# Login

웹사이트를 방문 할 때 처음 보여지는 페이지입니다. 배경 이미지는 초단위로 잔상을 남기며 지속적으로 바뀝니다. 상단에는 ID, PW를 작성하는 TextArea가 있습니다. Twitter 데이터는 Spring Boot 자체적으로 제공하는 H2 데이터베이스에 저장됩니다. Tweets은 사용자의 데이터 접근 인증을 과정을 거쳐서 추출할 수 있습니다. 가입을 마친 후에 권장 추천 받을 수 있는 페이지로 이동합니다. 

<br>

![](http://postfiles13.naver.net/MjAxNzA0MTdfODAg/MDAxNDkyNDA5NTg0MzQ2.BjDuiR6LaQAiJlwf59FhlzPK4mKdMPoT_XFcFbwml4wg.5tHJ1BGWNhkja1uQ7AuPM9hTBRyJFyFHU6nHcTYDsFsg.PNG.rmard/1.png?type=w2)

<br>

# Getting Twitter Authorization

사용자가의 Tweets 추출을 허가하는 Twitter에서 제공하는 인증 페이지입니다. 인증 과정 중에 사용자별 Access Token이 페이지로 전달됩니다. Access Token이 이미 등록 된 경우에는 페이지로 전달 과정을 거치지 않고 Tweets을 추출합니다. 인증 과정을 거친 뒤에는 Index 페이지로 이동하고, '도' 단위로 지역을 선택한 뒤에 추천 페이지로 이동합니다. ex) 제주도

<br>

![](http://postfiles1.naver.net/MjAxNzA0MTdfNDAg/MDAxNDkyNDA5NTg0OTM2.HBsJ56Z5BT3ps0rMwyhT6DOendjPtdST-3sC4pdc0zwg.RCziWh5brqUdsLEr0fxr04yRADEeeEpgf6RXvgmI_44g.PNG.rmard/2.png?type=w2)

<br>

# Main Page

사용자의 관심사와 친구들의 관심사에 가중치를 설정한 결과로 관광지 목록이 시각화되는 페이지입니다. 좌측에 있는 그림은 사용자마다 관심사에 근거하여 다르게 순서가 매겨집니다. 중앙에 보이는 제주도 지도를 기준으로 사용자가 좌측에 있는 그림을 클릭하면, 제주도에서 관광지의 위치가 적색으로 표시됩니다. 우측 목록은 사용자가 선택한 관광 명소 목록입니다. 사용자는 원하는 여행 시작 시간과 종료 시간을 목록에 기록하고 버튼을 클릭하여 결과 페이지로 이동합니다.  

<br>

![](http://postfiles16.naver.net/MjAxNzA0MTdfNjcg/MDAxNDkyNDA5NTg3MTAw.Jq8IHtWVlnLNvaO_s2OZSCgZRSdTtJdq3yKftLSg5wsg.AxIbFK7g7IFpoZoBNW0I0CSCI6wSXaBhqEQKJCmCiiYg.PNG.rmard/6.png?type=w2)

<br>

# Result Page

The result page maps the optimal route based on the travel schedule created in the previous page. The user can efficiently travel in the order of time. If you click the red button, user can see tourist information. <br>

![](http://postfiles7.naver.net/MjAxNzA0MTdfMTY5/MDAxNDkyNDA5ODc2MDA1.t7TXEJAckWgm-ZIqT9R77HfeGeB6uJsFN7BXJM0Amo4g.8VUmURsr3gQFXmWVBj5qw4n9oRSlG1rAMw3gyhuzi4Ug.PNG.rmard/xxx.png?type=w2)
