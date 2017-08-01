# Login

웹사이트를 방문 할 때 처음 보여지는 페이지입니다. 배경 이미지는 초단위로 잔상을 남기며 지속적으로 바뀝니다. 상단에는 ID, PW를 작성하는 TextArea가 있습니다. Twitter 데이터는 Spring Boot 자체적으로 제공하는 H2 데이터베이스에 저장됩니다. Tweets은 사용자의 데이터 접근 인증을 과정을 거쳐서 추출할 수 있습니다. 가입을 마친 후에 권장 추천 받을 수 있는 페이지로 이동합니다. 

<br>


![](http://postfiles13.naver.net/MjAxNzA0MTdfODAg/MDAxNDkyNDA5NTg0MzQ2.BjDuiR6LaQAiJlwf59FhlzPK4mKdMPoT_XFcFbwml4wg.5tHJ1BGWNhkja1uQ7AuPM9hTBRyJFyFHU6nHcTYDsFsg.PNG.rmard/1.png?type=w2)

<br>

# Getting Twitter Authorization

This page authorizes the extraction of the text contained in the Twitter account. During the authentication process, the accessToken is passed to the page. If the accessToken is already registered, it will not go through this page. It is an authentication site provided by Twitter.<br>

![](http://postfiles1.naver.net/MjAxNzA0MTdfNDAg/MDAxNDkyNDA5NTg0OTM2.HBsJ56Z5BT3ps0rMwyhT6DOendjPtdST-3sC4pdc0zwg.RCziWh5brqUdsLEr0fxr04yRADEeeEpgf6RXvgmI_44g.PNG.rmard/2.png?type=w2)

<br>

# Main Page

This page visualizes the customized tourist destination list at the bottom through interest extraction. When the user clicks on the left list, the location of the tourist spot is displayed in red on the Jeju Island. The list on the right is a list of tourist attractions user has selected. User writes the desired travel time to list on the right and click the button to go to the result page. <br>

![](http://postfiles16.naver.net/MjAxNzA0MTdfNjcg/MDAxNDkyNDA5NTg3MTAw.Jq8IHtWVlnLNvaO_s2OZSCgZRSdTtJdq3yKftLSg5wsg.AxIbFK7g7IFpoZoBNW0I0CSCI6wSXaBhqEQKJCmCiiYg.PNG.rmard/6.png?type=w2)

<br>

# Result Page

The result page maps the optimal route based on the travel schedule created in the previous page. The user can efficiently travel in the order of time. If you click the red button, user can see tourist information. <br>

![](http://postfiles7.naver.net/MjAxNzA0MTdfMTY5/MDAxNDkyNDA5ODc2MDA1.t7TXEJAckWgm-ZIqT9R77HfeGeB6uJsFN7BXJM0Amo4g.8VUmURsr3gQFXmWVBj5qw4n9oRSlG1rAMw3gyhuzi4Ug.PNG.rmard/xxx.png?type=w2)
