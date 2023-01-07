# 💭 JavaScript ES6?

<div align = "center">
  <img src = "https://user-images.githubusercontent.com/93726941/210976945-1ffb305c-c24a-4445-a937-ef92ee7bc4fe.png" width= "300" height= "300"/>
</div>

<br/>
<br/>

React는 기본적으로 JavaScript ES6 문법을 사용한다. ES6는 뭘까? <br/>
초기 JavaScript는 넷스케이프 커뮤니케이션즈로부터 개발되고, MS에서 JScript를 개발했다.<br/>

이는 크로스 브라우징 이슈(기능이 모든 브라우저에서 작동하지 않는 이슈)가 발생하는 원인이 되었다.<br/>
이를 해결하기 위해 등장한 게 ECMAScript이다.<br/>

쉽게 말해 JavaScript 표준화 버전인데 이때 버전/출시년마다 ES5, ES6처럼 이름이 붙여진 것이다.<br/>
기존 ES5 -> ES6로 넘어가면서 장점도 많고 현업에서 ES6 문법을 많이 요구하고 있기 때문에 ES6 문법을 간단하게 살펴보겠다. <br/>


## 📝 템플릿 문자열

우리가 흔히 변수안에 문자열과 또다른 변수를 사용하여 문자열을 구성할때 어떤식으로 선언하는가?
```javascript
const number = 1;
let str = 'hello' + number;
console.log(str);
```
<br/>

위와 같이 코드를 실행하면 'number1'이라는 문자열이 출력되는 것을 확인할 수 있다. <br/>
하지만 너무 불편하지 않은가? 이를 해결하기 위해 ES6에서는 백틱(``)으로 문자열을 표현한다. <br/>

<br/>

```javascript
const number = 1;
let str = `hello${number}`
console.log(str);
```

<br/>

어떤가? 백틱을 사용한 코드는 훨씬 간단해 보이지 않는가? 이처럼 백 틱으로 문장을 구성할 때 문자열에 안에 변수를 사용하고 싶으면 <br/>
${변수명}을 사용하면 된다. <br/>

## 💭 전개 연산자

ES6에서는 ' ... '을 사용하면 전개 연산자라는 것을 사용할 수 있다. <br/>
전개 연산자는 나열형 자료를 추출하거나 연결할 때 사용된다. <br/>
예제를 보고 이해해 보자.

<br/>

```javascript
let array1 = ['A','B'];
let array2 = ['C','D'];

let array3 = [array1[0],array1[1],array2[0],array2[1]];
console.log(array3);
```

위 코드는 array1과 array2의 배열을 합치기 위해 작성된 코드이다. 물론 concat() 함수를 사용하면 더욱 쉽게 합칠 수 있지만 전개 연산자의 편의성을<br/>
극단적으로 보여주기 위해 위와 같이 하드 코딩하였다.<br/>

<br/>

```javascript
let array1 = ['A','B'];
let array2 = ['C','D'];

let array3 = [...array1,...array2];
console.log(array3);
```

둘 다 똑같은 기능을 수행하는 코드이다. 하지만 코드의 가독성 면에서 봤을 때 ES6의 전개 연산자를 활용하는 게 훨씬 보기 좋지 않은가? <br/>
이처럼 배열, 객체, 함수 인자 표현식 안에 전개 연산자를 활용할 수 있다. <br/>

다음은 객체의 키나 값을 추출할 때 전개 연산자를 활용한 예시이다. <br/>

<br/>


```javascript
let array1 = { 0: 'A', 1: 'B' };
let array2 = { 2: 'C', 3: 'D' };

let array3 = { ...array1, ...array2 };
console.log(array3);

```
위 코드를 출력하면 { '0': 'A', '1': 'B', '2': 'C', '3': 'D' }라는 결괏값을 얻는다. <br/>
이처럼 전개 연산자를 활용하면 객체의 key-value 형태를 쉽게 합칠 수 있다. <br/>
또한, 똑같이 key가 0으로 시작하는 값이 들어오면, 전개 연산자를 사용한 변수의 값부터 차례대로 덮어씌워 값을 구성한다. <br/>

## ❌ 가변 변수와 불변 변수

우리가 흔히 ES5 문법을 사용할 때는 기본적으로 변수 선언에 var 키워드를 사용했다. <br/>
하지만 ES6에서는 가변 변수는 let, 불변 변수는 const로 구분하여 변수를 생성 및 사용한다. <br/>

<br/>

아래 예제를 살펴보자. <br/>

```javascript
let str = 'hello';
str = 'hello good!!';

console.log(str);
```

위의 코드를 실행하면 결괏값이 정상적으로 hello good!!으로 변경되어 출력되는 모습을 확인할 수 있다. <br/>
이는 str 변수를 가변 변수인 let으로 선언하여 가능한 과정이다. <br/>

<br/>

하지만 변수를 불변 변수로 선언하고 값을 바꾸면 어떤 일이 벌어질까?

```javascript
const str = 'hello';
const = 'hello good!!';

console.log(str);
```

~~~
TypeError: Assignment to constant variable.
~~~

위와 같은 오류가 출력되며 상수에 할당된 값을 바꾸려고 한다는 TypeError가 출력된다.
이처럼 우리는 let 과 const의 사용을 주의하여 사용해야한다.

## 🍱 클래스

기존 자바스크립트 문법은 클래스 표현식이 없었다. 하지만 ES6에서는 클래스를 정의하여 사용할 수 있다. <br/>
아래 예제를 참고하여 기본적인 class 정의를 살펴보자.<br/>

```javascript
class car{

작성중

}
```


