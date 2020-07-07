#227

6/28 ~ 7/5


### 배포 전 단계

1. ec2 계정 생성 및 설정
   
   키페어 생성 
   https://opentutorials.org/course/2717/11279

   https://teamnova0410-dev.tistory.com/7

2. ec2에 RDS연동

3. ec2 접속환경
   Xshell 설치 및 연결 
   https://teamnova0410-dev.tistory.com/7

   인바운드 규칙 추가 TCP, HTTP, HTTPS

4. node.js 설치   

5. npm 업데이트 

6. yarn 설치

7. pm2 설치  




### 배포 단계 

>1. 기본 (수동 배포)
   1. s3로 프론트엔드 파일 배포
   frontend 폴더에서 yarn build
   
   궁금한점: s3와 express 연동을 어떻게 해야 할까?

   https://stackoverflow.com/questions/40262009/how-can-i-serve-static-web-site-from-s3-through-node-expressjs

   https://aws.amazon.com/ko/premiumsupport/knowledge-center/ec2-instance-access-s3-bucket/

   https://aws.amazon.com/ko/premiumsupport/knowledge-center/connect-s3-vpc-endpoint/

   s3 git Action으로 배포방법

https://velog.io/@hwany/AWS-EC2-CodeDeploy-%EC%97%B0%EB%8F%99%ED%95%98%EA%B8%B0

   프로덕션일때는 80포트
   NODE_ENV=production PORT=80

   pm2문제 

   https://lahuman.github.io/listening_on_port_80_without_root/
   클러스터모드로 
   "start": "cross-env NODE_ENV=production PORT=80 pm2 start app.js -i -1"

   2. code deploy로 서버 배포

>2.   1 + CI/CD 

   1. Travis or Jenkins
   2. elasticbeanstalk

      * CI 지속석 통합
      * CD 지속석 배포


>3. 2 + nginx

배포 후 추가 옵션 
 1. aws 서버 지속
 2. Docker

>4. 3 + Clound Front


https://medium.com/harrythegreat/pm2-node-js-%EC%84%9C%EB%B2%84%EB%A5%BC-%EB%8D%94-%EC%89%BD%EA%B2%8C-%EA%B4%80%EB%A6%AC%ED%95%98%EA%B8%B0-1-12d30b0fedbe


CodeDeploy는 Amazon EC2 인스턴스, 온프레미스 인스턴스, 서버리스 Lambda 함수 또는 Amazon ECS 서비스로 애플리케이션 배포를 자동화하는 배포 서비스입니다.

Elastic Beanstalk 애플리케이션은 환경, 버전 및 환경 구성을 포함한 Elastic Beanstalk 구성 요소의 논리적 컬렉션입니다. Elastic Beanstalk에서 애플리케이션은 개념적으로 폴더와 유사합니다.

Amazon Simple Storage Service(Amazon S3)는 인터넷용 스토리지입니다. Amazon S3을 사용하면 웹을 통해 언제 어디서든 원하는 양의 데이터를 저장하고 검색할 수 있습니다. 간편하고 직관적인 웹 인터페이스인 AWS Management 콘솔을 사용하여 이러한 작업을 수행할 수 있습니다.

Amazon CloudFront는 .html, .css, .js 및 이미지 파일과 같은 정적 및 동적 웹 콘텐츠를 사용자에게 더 빨리 배포하도록 지원하는 웹 서비스입니다. CloudFront는 엣지 로케이션이라고 하는 데이터 센터의 전 세계 네트워크를 통해 콘텐츠를 제공합니다. CloudFront를 통해 서비스하는 콘텐츠를 사용자가 요청하면 지연 시간이 가장 낮은 엣지 로케이션으로 라우팅되므로 콘텐츠 전송 성능이 뛰어납니다.

AWS CodePipeline은 빠르고 안정적인 애플리케이션 및 인프라 업데이트를 위해 릴리스 파이프라인을 자동화하는 데 도움이 되는 완전관리형 지속적 전달 서비스입니다.

https://expressjs.com/ko/advanced/pm.html

프리티어 ami  선택
프리티어 mircro t2 선택
인스턴트 생성
키페어 생성
ssh 연결

ssh -i "nyangterest_2020.pem" ubuntu@ec2-15-165-204-128.ap-northeast-2.compute.amazonaws.com

PuTTY, xshell 접속

Xshell설치및  설정 후 접속

sg-0941601bd9d9d1659

vpc-b303a6d8


머터리얼 디자인 컬러 변경 문제 css js