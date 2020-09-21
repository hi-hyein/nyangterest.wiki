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

### 작업진행(passport google)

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

## FLOW
- 사용자가 소셜 로그인 시도
- DB > nyang_memeber table에서 email로 data filtering
- 중복된 계정(email)이 있다면 
  - DB > snsName filed로 data filtering
  - snsName filed가 null값이라면
    - 일반 로그인 로직으로 로그인 처리
  - snsName filed가 null값이 아니라면
    - 소셜 로그인 로직으로 로그인 처리
- 계정(email)이 없다면
  - DB > snsName , xpireDate filed에 정보 저장
  - 소셜 로그인 로직으로 로그인 처리

## 로그인 후 access token 처리
- oAuth2.0의 인증 방식의 특징은 access token과 refresh token을 사용하여 인증한다는 것
- access token과 refresh token은 인증성공시 동시에 발급되고, 만료시간이 정해져있다.
- access token의 만료시간은 짧고 refresh token은 길다.
- access token이 만료되면 refresh token을 사용하여 access token을 갱신해야됨

따라서
```
1. access token이 만료시 갱신해주는 로직 필요
2. refresh token 만료되면 로그아웃 처리 필요
```

- 로그아웃시/토큰 취소,삭제시 주의할 부분 : Access token이 유효할 때 로그아웃/삭제처리가 되니 먼저 Access token이 유효한지 검사한 후 로그아웃/삭제할 것

### 1. Google
#### 토큰 만료시간
| Acess Token    | Refresh Token                              |
|----------------|--------------------------------------------|
| 1시간 (3600초) | 만료시간이 따로 없고 만료되는 상황은 있다. |

##### Refresh Token이 만료되는 경우
* 사용자가 앱의 액세스를 취소
* 새로 고침 토큰이 6 개월 동안 사용되지 않았을 경우
* 사용자가 비밀번호를 변경했으며 새로 고침 토큰에 Gmail 범위가 포함되어 있을 경우
* 사용자 계정이 허용 된 (라이브) 새로 고침 토큰의 최대 수를 초과했을 경우
#### 토큰 갱신 방법
#### 1. passport-oauth2-refresh 모듈 사용
```javascript
const passport = require('passport');
const refresh = require('passport-oauth2-refresh');
const GoogleStrategy = require("passport-google-oauth20").Strategy;
 
const strategy = new GoogleStrategy({
  clientID: GOOGLE_APP_ID,
  clientSecret: GOOGLE_APP_SECRET,
  callbackURL: "http://www.example.com/auth/google/callback"
},
function(accessToken, refreshToken, profile, done) {
  // Make sure you store the refreshToken somewhere!
  User.findOrCreate(..., function(err, user) {
    if (err) { return done(err); }
    done(null, user);
  });
});
 
passport.use(strategy);
refresh.use(strategy);
```
```javascript
refresh.requestNewAccessToken('facebook', 'some_refresh_token', function(err, accessToken, refreshToken) {
  // You have a new access token, store it in the user object,
  // or use it to make a new request.
  // `refreshToken` may or may not exist, depending on the strategy you are using.
  // You probably don't need it anyway, as according to the OAuth 2.0 spec,
  // it should be the same as the initial refresh token.
 
});
```
#### 2. API
- 메서드 : GET / POST
- 요청 URL : https://oauth2.googleapis.com/token
- 출력 포맷 : json
- 파라미터 : 

| Name          | Type    | Description                               |
|---------------|---------|-------------------------------------------|
| client_id     | string  | API 콘솔 에서 얻은 클라이언트 ID 입니다.  |
| client_secret | string  | API 콘솔 에서 얻은 클라이언트 암호 입니다 |
| grant_type    | integer | refresh_token                             |
| refresh_token | string  | 인증에 성공하고 발급받은 갱신 토큰        |
- 응답 : 

| Name              | Type    | Description                                                              |
|-------------------|---------|--------------------------------------------------------------------------|
| access_token      | string  | 접근 토큰, 발급 후 expires_in 파라미터에 설정된 시간(초)이 지나면 만료됨 |
| token_type        | string  | 접근 토큰의 타입으로 Bearer와 MAC의 두 가지를 지원                       |
| expires_in        | integer | 접근 토큰의 유효 기간(초 단위)                                           |
| scope        | string | 애플리케이션이 사용자를 대신하여 액세스 할 수있는 리소스를 식별하는 공백으로 구분 된 범위 목록                                 |


### 2. 카카오
#### 토큰 만료시간
| Acess Token    | Refresh Token                              |
|----------------|--------------------------------------------|
| 2시간 (7200초) | 2개월 (만료가 1개월 남았을 때 access token이 갱신되면 둘다 재갱신된다) |

#### 갱신 방법
#### API
- 메서드 : GET / POST
- 요청 URL : https://kauth.kakao.com/oauth/token
- 출력 포맷 : json
- 파라미터 : 

| Name          | Type   | Description                                                                                                                      | Required |
|---------------|--------|----------------------------------------------------------------------------------------------------------------------------------|----------|
| grant_type    | String | "authorization_code"로 고정                                                                                                      | O        |
| client_id     | String | 앱 생성 시 발급 받은 REST API                                                                                                    | O        |
| redirect_uri  | String | 인증 코드가 리다이렉트된 URI                                                                                                     | O        |
| code          | String | 인증 코드 받기 요청으로 얻은 인증 코드                                                                                           | O        |
| client_secret | String | 토큰 발급 시, 보안을 강화하기 위해 추가 확인하는 코드  [내 애플리케이션] > [보안]에서 설정 가능  ON 상태인 경우 필수 설정해야 함 | X        |
- 응답 : 

| Name                     | Type    | Description                                                               |
|--------------------------|---------|---------------------------------------------------------------------------|
| token_type               | String  | 토큰 타입, "bearer"로 고정                                                |
| access_token             | String  | 사용자 액세스 토큰 값                                                     |
| expires_in               | Integer | 액세스 토큰 만료 시간(초)                                                 |
| refresh_token            | String  | 인증에 성공하고 발급받은 갱신 토큰                                                 |
| refresh_token_expires_in | Integer | 리프레시 토큰 만료 시간(초)                                               |
| scope                    | String  | 인증된 사용자의 정보 조회 권한 범위  범위가 여러 개일 경우, 공백으로 구분 |

### 3. 네이버
#### 토큰 만료시간
| Acess Token    | Refresh Token                              |
|----------------|--------------------------------------------|
| 1시간 (3600초) | ???????? |

#### 갱신 방법
#### API
- 메서드 : GET / POST
- 요청 URL : https://nid.naver.com/oauth2.0/token
- 출력 포맷 : json
- 파라미터 : 

| Name    | Type   | Required | Description                                                     |
|---------------|--------|----------|-----------------------------------------------------------------|
| grant_type    | string | Y        | refresh_token                                                   |
| client_id     | string | Y        | 애플리케이션 등록 시 발급받은 Client ID 값                      |
| client_secret | string |     Y    | 애플리케이션 등록 시 발급받은 Client secret 값                  |
| refresh_token | string |     Y    | 네이버 사용자 인증에 성공하고 발급받은 갱신 토큰(refresh token) |
- 응답 : 

| Name              | Type    | Description                                                              |
|-------------------|---------|--------------------------------------------------------------------------|
| access_token      | string  | 접근 토큰, 발급 후 expires_in 파라미터에 설정된 시간(초)이 지나면 만료됨 |
| token_type        | string  | 접근 토큰의 타입으로 Bearer와 MAC의 두 가지를 지원                       |
| expires_in        | integer | 접근 토큰의 유효 기간(초 단위)                                           |
| error             | string  | 에러 코드                                                                |
| error_description | string  | 에러 메시지                                                              |