## AWS 배포 계획(후)


### 배포 (수동)

#### EC2 접속환경(Ubuntu)


1. npm 초기화

<pre>npm init -y</pre>

2. git 초기화

<pre>git init</pre>
   
3. 배포할 프로젝트 git clone하기

<pre>git clone https://github.com/henyy1004/nyangterest.git</pre>

4. root, frontend, backand 각각 npm , yarn 설치

5. backend 폴더로 이동후  git에서 제외된 보안파일(.env, database) 생성 후 내용 추가 후 저장
   
<pre>nano .env</pre>
<pre>nano  db.json</pre>

6. packages.json에 내용 추가 (/backend)

* 프로덕트 환경일때는 80번 포트를 실행시키고 pm2 클러스터모드 로 서버를 관리하는 스크립트 추가 (뒤에 -i를 붙이면 클러스터 모드로 실행하고 node에서만 사용할 수 있고 프로세스가 여러 인스턴스에서 자동으로 분기되므로 구성이 0 인 프로세스 관리에 좋다고 한다.)
   
```javascript
 "start": "cross-env NODE_ENV=production PORT=80 pm2 start server.js -i -1",

```   

7. sever.js에 production 환경시 내용 추가

```javascript
// production

if (process.env.NODE_ENV === "production") {
  app.use(express.static("../frontend/build"));
}

app.get("/", (req, res) => {
        res.sendFile(path.join(__dirname, "../frontend/build", "index.html"));
});

```
8. 프로젝트의 root로 와서 yarn dev로 프로젝트 실행 

9. frontend 폴더로 이동 후 build 실행 

<pre>yarn build</pre>

10. http://ec2-15-165-204-128.ap-northeast-2.compute.amazonaws.com 접속 확인 


### 배포 (자동)

#### 로컬 환경 

1. travis 가입후 해당 프로젝트 활성화 

2. 기본 .travis.yml파일 작성 해서  커밋 후 테스트 성공 확인

```yml
language: node_js # 언어는 node_js
node_js:
    - "10.15.3" # node_js에 버전 10.15.3
before_install: # 패키지를 다운로드 받기 전
    - npm install -g yarn # yarn을 글로벌로 설치
branches:
    only:
        - master
notifications: # 성공 실패 여부 알림
    email:
        recipients:
            - tomorrowcho@gmail.com
```
![주석 2020-07-08 185050](https://user-images.githubusercontent.com/2981954/86904704-0bed5580-c14c-11ea-8c43-fe9a85f6d969.jpg)

3. 하지만 이후 작업은  계속 실패 ㅠㅠ 


### 내가 착각한 것

*  로컬에서 dev환경으로 frontend를 3000포트로 실행했었기 때문에 production 환경에서도 frontend 서버를 별도로 돌려야 하지 않나라는 착각을 했었다.
  
* 그래서 어렵게 생각했던 수동배포는 생각보다  간단했다(?)  


### 고민되는 부분

#### 가장 큰 문제는 자동 배포 이슈인데..

* 자동 배포를 여러 방법으로 시도해 보았었다.

1. S3에 frontend 폴더를 build한 파일을 업로드하고 server.js에 경로를 연결할수 있는 방법이 있을거 같아서 찾아보았고 나와 같은 고민을 하는 사람이 있었다. 

   [s3-proxy](https://www.npmjs.com/package/s3-proxy) 라는 라이브러리인데 사용자가 별로 많지 않아서 불안한 마음에 다른 방법을 더 찾아보기로 하였다.

2. travis와 AWS CodeDeploy 조합이 괜찮은거 같아서 시도해보았으나 실패했다.

3. Git Action으로 frontend만 build한 파일을 배포하는 방법은 해당 레파지토리에 AWS Secrets키를 추가해야하는데 혜인님 계정이라 내가 권한이 없고 또 backend와는 어떻게 연결해야할지 몰라서 보류하였다.   

4. 이건 자동배포가 해결되면 해결하고 싶은데 production 실행시 머터리얼 UI를 사용한 부분의 커스텀 컬러변경이 적용안되는 문제인데 heroku로 배포할때도 해당 문제가 있었으나  정말 임시방편으로 수습을 한 상태라 이번에는 제대로 해결하고 싶다.

5. Heroku는 좀 느려도 자동 배포가 되어서 정말 편리했던 툴이었다는걸 깨달았다.


### 참고자료

https://opentutorials.org/course/2717/11279

https://teamnova0410-dev.tistory.com/7

https://ndb796.tistory.com/226

https://stackoverflow.com/questions/40262009/how-can-i-serve-static-web-site-from-s3-through-node-expressjs

https://expressjs.com/ko/advanced/pm.html

https://velog.io/@hwany/AWS-EC2-CodeDeploy-%EC%97%B0%EB%8F%99%ED%95%98%EA%B8%B0

https://velog.io/@naljajm/EC2-%EC%83%9D%EC%84%B1-%EB%B0%8F-code-deploy%EB%A1%9C-%EB%B0%B0%ED%8F%AC%ED%95%98%EA%B8%B0





<!-- ### 배포 단계 

>1. 기본 (수동 배포)
   1. s3로 프론트엔드 파일 배포
   frontend 폴더에서 yarn build
   
   궁금한점: s3와 express 연동을 어떻게 해야 할까?

  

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

   https://ko.coder.work/so/node.js/50116

   1. code deploy로 서버 배포

>2.   1 + CI/CD 

   1. Travis or Jenkins
   2. elasticbeanstalk

      * CI 지속적 통합
      * CD 지속적 배포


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



PuTTY, xshell 접속

Xshell설치및  설정 후 접속

sg-0941601bd9d9d1659

vpc-b303a6d8


머터리얼 디자인 컬러 변경 문제 css js


참고자료
https://opentutorials.org/course/2717/11279
https://teamnova0410-dev.tistory.com/7
https://ndb796.tistory.com/226
https://teamnova0410-dev.tistory.com/7 -->