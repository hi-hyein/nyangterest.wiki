## AWS 배포 계획(전)

### AWS 배포하려는 이유

냥터레스트를 Heroku로 배포는 하였으나 처음 접속할때나 무한 스크롤링시 데이터를 받아 화면에 렌더링 해주는 속도가 느린게 계속 마음에 걸렸다.

또한 Heroku에서는 MySql 지원이 안되어서 혜인님이 작업하신 로그인 영역은 제외했었는데

이미 AWS RDS를 사용하고 있으니 Ec2에 기존 RDS를 연결하면 되겠다는 생각이 들었다.

AWS 계정 생성과 설정 단계가 헷갈릴 수 있어서 문서로 정리해보려고 한다. 

### 배포 전 단계


#### EC2 계정 생성 및  설정

1. EC2 계정 생성

![200702](https://user-images.githubusercontent.com/2981954/86874630-b4cf8c80-c11b-11ea-8d25-fee974278bad.gif)

   
2. 키페어 생성 (Window10 기준) 

![주석 2020-07-02 160246](https://user-images.githubusercontent.com/2981954/86874656-c5800280-c11b-11ea-9089-b85e514b533f.jpg)


3. 보안그룹 생성


* 인스턴스 생성시 보안그룹 ID를 복사해두고 해당 보안그룹 인바운드 규칙에 아래와 같이 MySql 관련 규칙을 추가한다.  포트는  3306 , 소스에 보안그룹 ID를 넣는다.

* 80, 3000,8080 포트도 추가한다. (dev 환경 실행 포트)
  

![주석 2020-07-08 161543](https://user-images.githubusercontent.com/2981954/86890092-c32ba180-c137-11ea-8c55-1a270f8c3e6a.jpg)


![주석 2020-07-08 182042](https://user-images.githubusercontent.com/2981954/86901674-e78f7a00-c147-11ea-9267-e98edd79623f.jpg)



#### EC2 접속환경(Ubuntu)

1. Xshell(https://www.netsarang.com/ko/xshell-download/) 설치 및 연결 

![주석 2020-07-08 135744](https://user-images.githubusercontent.com/2981954/86881549-89ec3500-c129-11ea-9348-7da3f464d4bd.jpg)


![주석 2020-07-08 140145](https://user-images.githubusercontent.com/2981954/86882329-10eddd00-c12b-11ea-922d-778e40784f9a.jpg)


2. MySql 설치

![주석 2020-07-08 163003](https://user-images.githubusercontent.com/2981954/86890583-801dfe00-c138-11ea-804f-d2ede77fe7cf.jpg)


3. Ec2에 RDS연동하기 

![200708](https://user-images.githubusercontent.com/2981954/86883527-1a784480-c12d-11ea-83a3-836a26ce986a.gif)


4. node.js 설치   

<pre>

curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -
sudo apt-get install -y nodejs
sudo npm install -g npm

</pre>


5. yarn 설치

<pre>sudo apt-get update && sudo apt-get install yarn</pre>


6. pm2 설치  (ec2환경에 접속하지 않은 상태에서 서버가 유지되는 관리도구)

<pre>npm install pm2 -g</pre>


