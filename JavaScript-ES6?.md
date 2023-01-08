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

fuel = 0;

  static create(fuel) {
    return new Car(fuel);
  }

  constructor(fuel) {
    this.fuel = fuel;
  }

  printFuel() {
    console.log(this.fuel);
  }

}

var redCar = new Car(100); //
redCar.printFuel();

var blueCar = Car.create(50); // static 선언된 정적 메소드는 객체를 생성하지 않아도 바로 호출할 수 있다.
blueCar.printFuel();

```
위와 같이 ES6 문법을 적용하면 JavaScript에서도 class 개념을 사용할 수 있다. 또한, 정적 메소드를 이용하면 클래스를 이용한 함수 호출도 가능하다.<br/>

## ➡️ 화살표 함수?
우리는 익명 함수라는 것을 알고 있을것이다. 말그대로 이름이 없는 함수를 익명 함수라한다. 왜 갑자기 익명 함수 이야기를 하는지 아래 코드를 살펴보자. <br/>

```javaScript
var sum = (num1,num2) =>{
   return num1 + num2;
};

var sum2 = function(num1,num2){
  return num1 + num2;
};

console.log(sum(1,2));
console.log(sum2(1,2));

```
위 결과를 실행하면 똑같이 3이 출력되는걸 확인할 수 있다. 그럼 sum 함수와 sum2 함수는 어떤 차이가 있을까? <br/>
먼저 sum은 화살표를 사용하여 함수를 구현한 변수이다. <br/><br/>

반대로, sum2는 이름이 없는 함수 즉, 익명 함수이다. <br/>
두 함수를 잘 비교하면 화살표의 유/무와 function 키워드 사용 유/무를 확인할 수 있다. <br/><br/>

## 🤔 this 바인딩?

ES6에서 function 안에서 this를 사용하면 상당히 당황스러운 일이 발생한다. 
아래 코드를 살펴보자. <br/>

```javascript
const cat = {
  sounds: "meow",
  foo1: function () {
    const foo2 = function () {
      console.log(this.meow);
    };
    foo2();
  }
};
```
~~~
undefined
~~~

위 코드를 실행하면 결괏값이 어떻게 나올까? 우리는 meow를 예상할 것이다. 하지만 undefined이 출력된다. <br/>
왜 그럴까? javaScript의 function 안에서 사용되는 this는 함수 호출 시에 함수 내부의 this는 지정되지 않는다. <br/> <br/>

충격적이다. 그럼 우리는 이와 같은 상황을 어떤 식으로 해결해야 할까? 그때 사용되는 게 화살표 함수이고 this 바인딩이다. <br/>
아래 코드를 살펴보자. <br/>

```javascript
const cat2 = {
  sounds: "meow",
  foo1: function () {
    const foo2 = () => {
      console.log(this.sounds);
    };
    foo2();
  },
};
```
~~~
meow
~~~

위 코드를 살펴보면 아주 작은 차이가 하나 있다. 바로 foo2의 기존 Function을 화살표 함수로 변경했다. <br/>
그 결과 meow가 정상 출력된 걸 확인할 수 있다.<br/><br/>

어떤 차이점이 있을까? <br/>
**결론부터 말하자면 화살표 함수에는 this가 없다.**<br/>
**하지만 이로 인해 그 상위 환경에서 this를 참조하여 사용한다. 이로 인해 cat 함수에서 발생한 문제가 해결되는 것이다.** <br/><br/>
**⚠ 메서드에서 사용하게 되면 의도치 않게 undefined가 출력될 수 있으니 참조 범위를 잘 생각해서 사용해야 한다.** <br/><br/>

## ⚙️ 구조 분해와 구조 할당 사용 방법
우리가 기존 javaScript 문법에서는 key - value 형식으로 obj을 구성하면 obj.key1 형식으로 값을 가져와 변수에 할당해 줘야 했다.<br/>
하지만 ES6부터는 위 과정이 매우 편해졌다. 아래 코드를 참고해 보자.<br/>

```javaScript
let list = [0, 1];
let [num1, num2, num3 = -1] = list;

console.log(num1);

let obj = {
  key: "one",
  key2: "two",
};

let { key: newKey, key2, key3 = "default key" } = obj;

console.log(key2);
```

정말 심플하지 않은가? 기존 javaScript는 인덱스를 지정하여 변수에 복사해 줘야 했다. 하지만 위의 코드처럼 ES6 문법을 사용하면 손쉽게 구조를 분해하고 할당할 수 있다.

## 🗂️ 라이브러리 의존성 관리
해당 부분은 간략하게 설명하고 차후 실습을 통해 알아보는게 좋을것 같다.

```javascript
import name from './path';
```

위와 같이 호출할 이름과 from은 해당 모듈의 경로를 작성하여 javaScript가 실행될 때 관련된 의존 파일을 모두 내려 받고 코드를 구동한다. </br>

## 🚃 배열 함수

ES5에서 이미 여러 배열 함수들이 있지만 해당 파트에서는 forEach(), map(), reduce() 함수와 같이 자주 사용되는 함수를 살펴보겠다.

**forEach()?** <br/>

```javascript
let item = [0, 1, 2, 3, 4, 5];

item.forEach((item) => {
  console.log(item);
});
```

위와 같이 기본 for문에서 순번과 배열의 크기 지정 과정을 생략할 수 있다. <br/><br/>

**map()?** <br/>
map과 forEach의 가장 큰 차이는 가변 변수(let)과 불변 변수 const 사용 가능 유/무이다. <br/>
또한, map은 각 배열 요소를 정의된 함수를 통해 변환한 결괏값들로 새 배열을 반환한다. 아래 코드를 보자. <br/>

```javascript
let item = [0, 1, 2, 3, 4, 5];

const item_list = item.map((item) => {
  return item;
});

console.log(item_list);

```

해당 코드를 실행하면 정상적으로 배열이 출력된다. 하지만 map 부분을 forEach()로 변경하면 undefined가 출력되는 것을 확인할 수 있다. <br/>
이처럼 map()은 새로운 배열을 만들고 return 한다는 점을 인지하고 있자. <br/><br/>

**reduce()?** <br/>

reduce 함수는 특정 형식을 객체로 변환하고 싶을 때 사용하는 함수이다. 이번 예제에서는 0 ~ 10의 합을 구하는 함수로 살펴보겠다. <br/>
아래 코드에서 reduce(함수식, 초기값)으로 구성되어 있고, reduce 함수는 배열을 순회하며 함수에 할당하며 실행된다. <br/>
그 결과, 55라는 값이 출력되는 것을 확인할 수 있다. <br/><br/>

우리는 이를 단순히 배열 더해주는 코드 정도로 생각하면 안 된다. 배열을 숫자로 바꿔주는 코드로 생각하여 차후 응용할 수 있어야 한다.<br/>
```javascript
function numberSum(numbers) {
  return numbers.reduce((total, num) => total + num, 0);
}

console.log(numberSum([0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10]));
```
## ⏰ 비동기 함수

우리가 작성한 코드는 순서에 맞게 적절하게 실행된다.<br/> 
하지만 Web 특성상 서버의 응답을 기다리기도 하고, 늦게 작업을 처리해야하는 경우와 같이 특정 시기에 특정 작업을 해야한다.<br/>
이를 위해 존재하는게 비동기 함수이다. setTimeout() 함수를 사용하면된다.<br/><br/>

아래 예제를 살펴보자.<br/><br/>

```javascript
function work1() {
  setTimeout(() => console.log("ok"), 100);
}

function urgentWork() {
  console.log("first ok");
}

work1();
urgentWork();
```

위 코드를 실행하면 어떤 결과가 나올까? first ok가 먼저 출력된다. <br/>

이유는 간단하다. setTimeout() 함수는 첫 번째 인자 값으로 작동할 내용을 입력받고,<br/> 
두 번째 인자 값으로 지연 시간을 할당하기 때문에 위와 같은 결과가 일어난 것이다.<br/>

이외에도 비동기 함수 사용 방법은 무궁무진하지만 우선 이런 느낌이구나를 익히고 차후 실습에서 사용해 보며 적용해 보는 게 좋을 것 같다. <br/>

