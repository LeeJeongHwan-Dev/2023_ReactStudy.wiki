# 💡 Property?
React에서 프로퍼티란 뭘 까?<br/>
프로퍼티란 상위 컴포넌트에서 하위 컴포넌트로 전달되는 읽기 전용 데이터를 뜻한다.<br/><br/>

이것만 들으면 무슨 내용인지 전혀 감이 잡히지 않는다. 아래 예제를 살펴보자.

```javaScript
...
class App extends React.Component{
 render(){
  return({
   <MyName name = "Lee"/>
  });
 }
}

```
<br/>
위 코드는 App.jsx의 파일 내용이다. 내용을 살펴보자.<br/>
App.jsx는 MyName.jsx를 하위에 두고 있는 상위 컴포넌트이다.<br/><br/>

즉, App -> MyName으로 데이터가 흐르는 단방향 통신이라는 것이다.<br/>
그럼 위 코드에서 프로퍼티는 뭘 까? 바로 name이다.<br/><br/>

name이라는 이름을 가진 프로퍼티를 사용하여 "Lee"라는 문자열을 넘겨준 것이다.<br/>
여기서 기억해야 할 중요 내용 중 하나는 "읽기 전용"으로 넘겨준다는 것이다. <br/><br/>

**만약, 임의로 값을 수정하려 한다면 콘솔에서 오류가 출력되는 것을 확인할 수 있다.**<br/><br/>

## 📝 프로퍼티 자료형 선언하기

프로퍼티에 자료형을 왜 선언할까?<br/>
프로퍼티에 자료형은 미리 선언해 주는 게 좋다.<br/>

React 엔진이 효율적으로 값의 변화를 감지할 수 있고<br/>
개발자가 실수로 올바르지 않은 형식을 넘겨주면 경고 메시지로 알려줘 버그를 사전에 예방할 수 있다.<br/><br/>

아래 코드를 통해 자료형 선언에 대해 실습해 보자.

```javaScript
import React from 'react';
import PropTypes from 'prop-types';

class PropsComponent extends React.Component {
  render() {
    return <div className="message-container">{this.props.name}</div>;
  }
}

PropsComponent.propTypes = {
  name: PropTypes.string,
};
...
```
<br/>
위와 같이 React에서 제공하는 'prop-types'을 사용해 프로퍼티의 자료형을 지정할 수 있다.<br/>
위 코드는 name 프로퍼티의 자료형을 String으로 선언한 경우이다.<br/><br/>

**String 이외에도 [불리언, 숫자 값, 배열 값, 객체 값, 노드 값, 함수값]등 다양한 자료형을 가질 수 있다.**<br/><br/>

## ⭐️ 필수 프로퍼티 사용하기

특정 컴포넌트에 꼭 값을 전달해야 하는 경우 해당 프로퍼티를 필수 프로퍼티로 설정하면 된다.<br/>
아래 예제를 살펴보자.<br/>

```javascript
import React from 'react';
import PropsTypes from 'prop-types';

class ChildComponent2 extends React.Component {
  render() {
    const { objValue, requiredStringValue } = this.props;
    return (
      <div>
        <div>객체값: {String(Object.entries(objValue))}</div>
        <div>필수값: {requiredStringValue}</div>
      </div>
    );
  }
}

ChildComponent2.propTypes = {
  objValue: PropsTypes.shape({
    name: PropsTypes.string,
    age: PropsTypes.number,
  }),

  requiredStringValue: PropsTypes.string.isRequired,
};
```
<br/>
위 코드를 참고해 보면 isRequired를 사용해 requiredStringValue 프로퍼티에 string 자료형을 가진 값을 꼭 전달해 줘야 함을 지정했다. <br/>
만약 requiredStringValue 값을 비워놓고 name에 다른 자료형 값을 넘겨주면 console에서 오류가 출력되는 것을 확인할 수 있다. <br/><br/>

## ✅ 프로퍼티에 기본값 지정하기
만약 프로퍼티가 특정 값이 들어오면 그 값을 적용하고 특정 값이 들어오지 않으면 default 값을 적용하고 싶다면 어떻게 해야 할까?<br/>
그럴 때 사용하는 게 defaultProps 값이다. 선언 방법은 간단하다.<br/>

```javascript
...
ChildComponent2.defaultProps = {
 name: "Lee",
}
...
```
<br/>
ChildComponent2 코드를 예로 추가된 내용이다. 프로퍼티 자료형을 지정해 주는 것과 별반 다를것이 없다. <br/>
단지 defaultProps를 사용하여 "프로퍼티명 : 지정 값" 을 입력하면 된다.<br/><br/>

## 🔍 State?

State란 상태를 뜻한다. 좀 더 쉽게 말해보자면 우리가 상품에 댓글을 남기거나 쇼핑몰에서 물건 수량을 입력할 때 사용되는 게 State이다.<br/>
아래 예제를 통해 state를 컨트롤하는 법을 알아보자.<br/>

```javascript
import React, { Component } from 'react';

class StateExample extends Component {
  constructor(props) {
    super(props);

    this.state = {
      count: 0,
    };

    this.increaseCount = this.increaseCount.bind(this);
  }

  increaseCount() {
    this.setState({
      count: this.state.count + 1,
    });

    console.log('작동');
  }

  render() {
    return (
      <div>
        <div>카운트 : {this.state.count}</div>
        <button onClick={this.increaseCount}>카운트 증가</button>
      </div>
    );
  }
}

```
<br/>
위 예제를 간단하게 살펴보자. 버튼이 클릭되면 increaseCount() 함수가 호출된다. 해당 함수는 setState를 포함하고 있다. <br/>
해당 함수가 작동하면 setState에 의해 count state가 + 1 되는 간단한 코드이다. <br/><br/>

**하지만, setState() 작동하면 즉각적인 반응이 일어나는 것처럼 보이지만 setState()는 기본적으로 비동기 방식으로 작동한다.**<br/>
**또한, setState()가 호출되고 값에 변화가 생기면 render()가 작동하여 화면이 그려진다는 것을 알고 있자.**<br/><br/>

## ⚠️ forceUpdate()?<br/>
꼭 setState()를 사용해 화면을 업데이트할 필요는 없다. state의 검증 작업 없이 화면을 새로 출력하고 싶다면<br/>
forceUpdate()를 사용하면 된다. 아래 예제를 통해 학습해 보자.

```javascript
import React, { Component } from 'react';

class ForceUpdateExample extends Component {
  constructor(props) {
    super(props);

    this.loading = true;
    this.formData = 'no data';
    this.handleData = this.handleData.bind(this);
    setTimeout(this.handleData, 4000);
  }

  handleData() {
    const data = 'new data';
    this.loading = false;
    this.formData = data + this.formData;
    this.forceUpdate();
  }

  render() {
    return (
      <div>
        <span>로딩중 : {String(this.loading)}</span>
        <span>결과 : {this.formData}</span>
      </div>
    );
  }
}
```
<br/>
위 예제 코드를 살펴보자. 생성자를 사용해 초기 state를 정의하고, 4초 후에 작동할 handleData 함수를 지정했다.<br/>
이후 handleData 함수에 의해 state 값이 변경되고 forceUpdate()를 호출해 화면을 render 했다.<br/><br/>

**주의! forceUpdate()는 성능에 제약이 있으므로 매번 새롭게 화면을 출력해야 되는 경우가 아니라면 가급적 사용하지 말자.**