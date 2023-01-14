# 📑 JSX란 무엇일까?

<div align = "center">
<img src ="https://user-images.githubusercontent.com/93726941/212445784-85c5fd35-40aa-4adf-9315-56c1fb4620c0.png" witdh="300" height = "300"/> <br/>
<em>https://github.com/OpenJSX</em>
</div>

<br/>
<br/>

JSX는 JavaScript에 XML을 추가한 확장형 문법이다. 아래 코드를 참고해 보자.

```javaScript
...
render(){
  return({
    <img src = "이미지 경로.형식자"/>
    <div>
      안녕하세요.
    </div>
  });
}
```

위 코드를 보고 느낀 게 없는가? img 쪽 코드를 참고하면, <코드 /> 형식으로 작성됐다.<br/>
이는 JavaScript 코드 안에 XML 문법이 사용된 것이다.<br/><br/>
이처럼 JSX를 사용하면 편리하게 화면을 구성할 수 있다.<br/><br/>

만약, JSX를 사용하지 않고 위와 같은 기능을 수행하려면 어떤 일이 일어날까??

```javascript
var img = document.createElement('img');
img.setAttribute('src','이미지 경로');
var divEl = document.createElement('div');
divEl.innerText = '안녕하세요';
var welcomeEl = document.createElement('div');
welcomeEl.append(img);
welcomeEl.append(divEl);

var root = document.getElementById('root');
root.append(welcomeEl);
```

끔찍하지 않은가? 처음 본 코드는 JSX를 사용해서 2줄만 입력하면 생각한 기능이 나왔는데<br/>
JSX를 사용하지 않을 경우 위와 같이 7줄이 사용된다. <br/><br/>

**이는 프로젝트가 커진다면 이는 엄청난 리스크로 돌아올 것이다.**<br/>


# ⚙️ Component?
Component는 React의 꽃이라 할 수 있다.<br/>
기존 Web 페이지는 MVC 패턴 즉 ( Model <-> Control <-> View)가 서로 상호작용하는 구조였다.<br/><br/>

**하지만, 위와 같은 방식은 재활용이 어려워 작업량이 불필요하게 증가했다**<br/><br/>

웹사이트는 반복적인 요소가 사용될 때가 많았다. 이점을 참고하여 만든 것이 컴포넌트이다.<br/>
컴포넌트는 MVC의 뷰를 독립적으로 구성하여 재사용도 할 수 있고 컴포넌트를 통해 새로운 컴포넌트를 쉽게 만들 수도 있다.<br/><br/>

간단한 예제를 살펴보자.
```javascript
import React from 'react';


class TodayPlan extends React.Component{
 render(){
  return({
    <div className = "message-container">
      놀러가자
    </div>
  });
 }
}
...
```

위와 같이 코드를 구성하면 우리는 "TodayPlan이라는 컴포넌트를 만든 것이다" 위 컴포넌트를 App.jsx에 장착해 보자.<br/>

```javaScript
import React from 'react';
import TodayPlan from './03/TodaysPlan';

class App extends React.Component {
  render() {
    return (
      <TodayPlan />
    );
  }
}
...
```

위와 같이 코드를 작성하면 "놀러 가자"가 정상 출력된 것을 볼 수 있다. 이처럼 React는 컴포넌트를 활용해 위와 같이 조합하여 사용할 수 있다.

** 컴포넌트에 대한 더 자세한 실습은 GitHub의 src 폴더의 03 내용을 확인해 보자.**