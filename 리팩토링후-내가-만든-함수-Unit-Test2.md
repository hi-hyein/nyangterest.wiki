## 내가 만든 함수 Unit Test하기

### 유닛테스트의 목적

* 내가 짠 로직대로 테스트가 제대로 되는가

###  현재 문제 (ft. 멘토님)

* 테스트 코드에 내가 짠 로직을 실행할수 있는 함수가 없다. 

###  진행 단계

#### 1. 무엇을 테스트 해야할까? 
 
 * 리팩토링 후 검색어 필터링, 이중배열을 만드는 함수를 감싼 함수안에 Mock Object를 넣어서 테스트해야 한다.

#### 2. 내가 만든 함수를 어떻게 내보내고 테스트파일에서는 어떻게 불러와야 하지?

* 이 부분이 제일 문제였다. 
  
* 맨처음 나는 어짜피 server.js안에 있는 함수이고 내보내기가 되어있는 상태니 테스트파일에서도 그냥 불러올 수 있을거라고 생각했었다.

  
  // server.js
  ```javascript
  // 중략
  module.exports = app;

  ```
// server.test.js
```javascript
const app = require('../server')
console.log(app.filterArr())

```

* 하지만 아래와 같은 에러가 나왔다.

<pre>TypeError: app.filterArr is not a function</pre>
  
  
* 이후로는 구글링 후 아래와 같이 분리를 하였었다.

// server.js
```javascript

// 중략
module.exports = app;

const filterArr = async (defaultItem, searchField) => {
// 중략
exports.filterArr = filterArr; 

```

// server.test.js
```javascript
const app = require('../server')
const filter = require('../server')

```

* 역시나 에러메세지가 나왔다.
<pre>TypeError: filter.filterArr is not a function</pre>


* 멘토님께 조언을 받고(module.exports와 exports 둘중에 하나로 통일하기)app과 filterArr을 객체로 만들고 테스트파일에서는 변수이름을 server로 불러왔다.

// server.js
```javascript

// 중략

module.exports = {
    app: app,
    filterArr: filterArr
};

```

// server.test.js
```javascript
const server = require('../server')

```

#### 3. 불러온 함수는 어떻게 테스트해야 할까?

* 2번을 해결하고 테스트코드를 작성했고 콘솔로 찍어보았으나 빈배열만 반환하는걸 확인하였다.
// server.test.js
```javascript
const result = await server.filterArr(data, "흰색");
console.log(result)
``` 

<pre>[]</pre>

* 생각해보니 내가 만든 Mock Oject인 body는 이중배열이라 데이터구조가 맞지 않아서 빈배열만 반환한거 같아서 이중배열에서 배열로 body를 변경하였고 이후 제대로 데이터가 들어오는걸 확인하였고 PASS되었다.

* PASS된 코드 일부
```javascript
	test('Test colorCd function async/await', async () => {
			const result = await server.filterArr(data, "흰색");
			expect((result.length) > 0).toBeTruthy();
			expect(result[0].colorCd).toEqual("흰색")

		})

```

#### 4. 항상 PASS할 수 있는 시나리오 생각하기

* 품종코드(변하지 않는값), 데이터에 고양이가 포함되어 있는지 확인, 검색어 입력시 필터링된 데이터에 검색어가 들어가 있는지 

#### 5. 예외처리

* null, undefined, length check, array check



### 참고자료

https://www.daleseo.com/js-module-require


#### 느낀점

* 기존에 API Unit Test를 했을때 고민되었던 부분(테스트한 날짜에 변동사항이 있어서 테스트가 PASS 하지 못하였을 때 )이 정적인 Mock Object를 만들어서 실제 내가 만든 함수를 호출하여 테스트를 하니 내 테스트코드에 대한 신뢰감이 생겼다.

