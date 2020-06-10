
### 드디어 이슈의 원인을 파악했다!
 
* 원인은 mysql 버전 8.0.17부터 member가 예약어가 된 것이었다.
   * 참고자료
      https://www.python2.net/questions-259989.htm
      https://dev.mysql.com/doc/refman/8.0/en/keywords.html


### 이슈를 파악하는 과정

* 기존 RDS와 현재 RDS의 다른점은 mysql버전밖에 없다고 생각하였다. 그래서 의심을 하였고

* 마침 이번 이슈때 로컬의 mysql도 버전맞춘다고 8.0.17로 설치한 상태니 로컬에서 테스트를 해보자 싶었다. 

* 데이터베이스를 검색해보니 예전에 로컬에서 만든 nyangterst도 있었다.

![주석 2020-05-28 022410](https://user-images.githubusercontent.com/2981954/83052485-5a59ff80-a08a-11ea-82e5-a631e871c909.jpg)

* 우선 로컬에서 간단한 쿼리문을 실행해보았다.

![주석 2020-05-28 023139](https://user-images.githubusercontent.com/2981954/83053350-8e81f000-a08b-11ea-865f-e4edd30dc601.jpg)

* 결과는 syntax error , 이번에는 member를 백틱으로 감싸서 쿼리문을 실행하였다.

![주석 2020-05-28 023202](https://user-images.githubusercontent.com/2981954/83053385-99d51b80-a08b-11ea-8169-fd27f58f681a.jpg)

*  테이블은 비어있어도 제대로 실행이 되었다.

*  이제 다른 데이타베이스로 변경하여서 쿼리문을 실행해보았다.

![주석 2020-05-28 023237](https://user-images.githubusercontent.com/2981954/83053406-9fcafc80-a08b-11ea-98fc-dcd0b664f0b9.jpg)

* 백틱을 넣지 않아도 제대로 실행되는걸 확인하고 '아 member가 예약어가 되었을 수도 있겠다' 라는 생각이 들었고 구글링을 해보았다.

* 검색어는 <code>mysql 8.0.17 member 예약어</code>를 넣었고 제일 첫번째 링크에서 발견하게 되었다.


### 그럼 이슈 해결은?

* 이제 원인파악은 확실히 되었으니 세가지 해결방법이 있다.
  
  1. 쿼리문이 있는 파일의 member table명을 전부 백틱으로  감싼다.
      * 1번은 ts문법오류문제가 있다. 
![image](https://user-images.githubusercontent.com/2981954/83054721-d30e8b00-a08d-11ea-8999-6fa5ec718148.png)

  2. AWS RDS의 mysql 버전을 낮춘다.
      * 2번은 기존의 DB를 삭제하고 새로 세팅해야하는 번거로움이 있다.

  3. table명을 변경한다.
      * 3번은 검색해보니 RENAME이라는 명령어로 비교적 쉽게 변경가능할것 같다.


### 그래서 내가선택한 방법은

* 3번을  선택하고  대신 1번의 해결방법에 대해서 알아봐야겠다.


### 이슈 해결 과정

* 1번을 먼저 시도하였으나  백틱안에 백틱을 넣을 수 있는 방법은 없는 거 같다.

* 그래서 3번을 시도하여 접속은 성공하였다. 그러나 패스워드가 틀리다고 나온다. 이슈를 하나 해결하고 나면 또 다른 이슈가 기다리고 있다. 😅

