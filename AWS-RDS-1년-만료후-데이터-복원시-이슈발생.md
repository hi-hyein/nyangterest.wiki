## AWS RDS 1년 만료후 데이터 복원시 이슈발생

### 어떤 이슈가 발생하였는가

* AWS RDS가 생성한지 1년 넘은걸 한달지나서 확인하게 되어서 부랴부랴 다른 계정 RDS를 만들었고 미리 백업해 둔 SQL데이터를 불러와서 실행했는데 데이터가 제대로 접속이 안되었는지 멤버리스트 페이지에 빈화면만 나온다 🐱

// server.js
```javascript
app.get("/admin/member", (req, res) => {
	connection.query("SELECT * FROM member", (err, rows, fields) => {
		res.send(rows);
		console.log(rows[0].id);
	});
});

```  

* DB상에서 데이터는 분명히 조회가 되는데 웹상에서는 빈화면에서 콘솔을 찍어도 에러가 나온다.

![주석 2020-05-27 011808](https://user-images.githubusercontent.com/2981954/82925519-bf452500-9fb8-11ea-8991-63aafbc8e635.jpg)

![주석 2020-05-27 011632](https://user-images.githubusercontent.com/2981954/82924743-bdc72d00-9fb7-11ea-9c08-f4122e133063.jpg)
  
<pre>console.log(row[0].id)</pre>

![주석 2020-05-27 193557](https://user-images.githubusercontent.com/2981954/83009252-683f5e80-a051-11ea-8012-1954375cf076.jpg)


### 이슈가 난 이유를 찾다, 그런데 왜 그런건지는 잘 모르겠다.


* 신기하게도 며칠을 붙들고 있다가 멘토님께 이슈를 남기고 피드백을 받고나서 이슈가 일부분 해결되긴 했는데

// server.js

```javascript
app.get("/admin/member", (req, res) => {
	connection.query("SELECT * FROM `member`", (err, rows, fields) => {
		res.send(rows);
		console.log(rows[0].id);
	});
});

```  

* 위와 같이 table명인 member를 백틱으로 감싸주면 웹상에도 제대로 데이터가 들어온 것을 확인할 수가 있었다.
  

###  이슈의 원인 추측

* 기존 RDS에서의 mysql 버전과 이번에 새로 만든  mysql의 버전이 다른게 원인인거 같다. 기존에는 8.0이었고 지금은 8.0.17이다.
  
### 나머지 이슈들은?

* 접속과 db저장은 가능해졌으나 로그인이나 가입시 에러가 난다. 
  
![주석 2020-05-27 200255](https://user-images.githubusercontent.com/2981954/83011605-1a2c5a00-a055-11ea-9469-bfc0e0198813.jpg)


![주석 2020-05-27 195757](https://user-images.githubusercontent.com/2981954/83011189-704ccd80-a054-11ea-8c78-f75789218a12.jpg)


  
//login.js

```javascript
passport.deserializeUser((id, done) => { // 매개변수 user는 serializeUser의 done의 인자 user를 받은 것
	console.log('deserializeUser', id)
	connection.query(`SELECT * FROM member WHERE email='${id}'`, (err, rows, fields) => {
		done(null, rows[0].email); // 여기의 user가 req.user가 됨
	})
});
```
 
* 이것 또한 table명을 백틱으로 감싸지 않아서 그런거 같아서 넣어보았으나  ts문법오류(타입스크립트는 사용하지도 않는데 )가 난다.
  
![주석 2020-05-27 200600](https://user-images.githubusercontent.com/2981954/83011843-85762c00-a055-11ea-8c97-91a90d0cc6b8.jpg)

#### 이슈 해결방법은?

* 열심히 구글링중인데 해결방법을 찾지는 못하였다. ts문법이슈를 skip할만한 주석처리가 있을거 같은데..  
* 정안되면 RDS mysql버전을 낮춰봐야겠다.




