# oAuth와 social login

-   사용모듈 : passport.js의 passport-google-oauth (구글먼저 진행)

## oAuth

OAuth는 인증을 위한 오픈 스탠더드 프로토콜로, 사용자가 Facebook이나 트위터 같은 인터넷 서비스의 기능을 다른 애플리케이션(데스크톱, 웹, 모바일 등)에서도 사용할 수 있게 한 것. OAuth와 로그인은 반드시 분리해서 이해해야 한다. (삼자간의 일)

### oAuth2.0

OAuth 1.0은 웹 애플리케이션이 아닌 애플리케이션에서는 사용하기 곤란하다는 단점이 있다. 또한 절차가 복잡하여 OAuth 구현 라이브러리를 제작하기 어렵고, 이런저런 복잡한 절차 때문에 Service Provider에게도 연산 부담이 발생한다. OAuth 2.0은 이러한 단점을 개선한 것이다.OAuth 1.0과 호환성이 없고, 아직 최종안이 발표된 것은 아니지만 여러 인터넷 서비스 기업에서 OAuth 2.0을 사용하고 있다.

-   웹 애플리케이션이 아닌 애플리케이션 지원 강화
-   암호화가 필요 없음 HTTPS를 사용하고 HMAC을 사용하지 않는다.
-   Siganature 단순화 정렬과 URL 인코딩이 필요 없다.
-   Access Token 갱신 OAuth 1.0에서 Access Token을 받으면 Access Token을 계속 사용할 수 있었다. 트위터의 경우에는 Access Token을 만료시키지 않는다.
-   OAuth 2.0에서는 보안 강화를 위해 Access Token의 Life-time을 지정할 수 있도록 했다.

### oAuth3.0

oAuth3.0에 대한 이야기는 있지만 많이 보급되진 않은 것 같다..?

### 인증과정

-   사용자가 내 홈페이지에서 구글로그인버튼을 클릭
-   사용자에게 구글 로그인화면을 보여줌(클라이언트의 구글 인증 정보를 담은)
-   사용자가 로그인을 완료함
-   구글에서는 내 인증정보 + 인증코드와 함께 로그인된 사용자를 클라이언트의 콜백url로 리다이렉트 시킴
-   클리아언트는 인증코드가 담긴 url을 받아 내 정보와 함께 구글로 다시 요청을 보냄
-   구글에서는 받은 요청을 이전에 받은 클라이언트 정보와 사용자에게 발급했던 코드를 비교하여 access token을 발급하여 클라이언트에게 전달
-   클라이언트는 access token을 session에 저장하여 인증 서비스를 이용한다.
-   access token의 유효시간이 끝나면 refresh token을 resource serve(authorization server)로 보내 access token을 재발급 받는다.

### 작업진행

-   `구글 클라우드 플랫폼 > api및 서비스 > 사용자 인증 정보` 에서 정보를 등록하고 계정,시크릿 코드를 발급받는다.
-   발급받은 계정을 사용하여 passport의 `Authentication strategies` 설정을 한다.
-   `Authentication strategies` 설정을 통해 사용자가 인증에 성공하면 `serializeUser`로 user정보가 넘어온다.
-   serializeUser, deserializeUser설정
-   `serializeUser`는 넘어온 정보를 `deserializeUser`로 보낸다.
-   `deserializeUser`는 넘어온 정보를 requery.user로 응답한다.
-   authenticate method를 사용하여 endpoint에 라우트 설정을 해준다.

### 필요한 것

-   Client ID : 나를 증명할 계정(유출되도 쏘쏘~)
-   Client Secret : 절대 유출되면 안될 나를 증명할 코드
-   cllbackURL(Redirect URI) : social에서 보내는 인증 결과를 받을 url
-   accessToken : 사용자의 인증이 성공하여 resource server에서(정확히는 authorization server)발급해주는 token
-   refreshToken : accessToken은 유효시간이 있기때문에 유효시간이 끝나면 재발급을 받아줘야한다. accessToken재발급을 위해 필요한 token이다.

### 대표 보안 취약점

-   CSRF 공격을 통한 계정 탈취
    resource serve에서 받은 인증코드를 사용자가 Client로 전달할 때 인증코드에 대한 검증이 누락되어 있거나 미흡할 경우 사용자 계정을 탈취할 수 있다.
    Client 서버로 전송하는 내용을 추출하여 만든 CSRF 공격 페이지에 사용자(피해자)가 접근하면, 사용자(피해자) 계정과 공격자 계정이 연동되며, 공격자의 SNS 계정을 통해 사용자(피해자) 계정으로 로그인을 할 수 있다.
-   Covert Redirect
    Redirect URI의 파라미터 값에 대해 검증이 누락되거나 미흡한경우 발생.
    Redirect URI를 보내 로그인을 유도하여 인증코드가 공격자 서버로 전달되게 하여 사용자 계정을 탈취

위와 같은 보안 취약점에 대응하려면 아래 이미지처럼 단계별로 검증을 확실히 해야한다.
![대응 방법](https://image.toast.com/aaaadh/alpha/2017/techblog/5%282%29.png)
