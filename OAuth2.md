id , pw , client id , client secret 로 accesstoken 을 endpoint 로 부터 받아서 데이터를 가져옴
사전 협의 된 Client 여야함 ( client id , client secret ) < 을 받아야지 협의 하는 곳과 
유저에게 요구되는 것은 login .. 보통 webview 에서 oauth 를 위한 login 창을 띄우면 redirect 를 통해 token 을 보내줌 webview 에서 overring 을 통해 해당 token 을 catch 할 수 있음 해당 token 을 통해 로그인 시도 
https://www.ibm.com/docs/ko/acfc?topic=endpoint-tutorial-securing-api-by-using-oauth-20