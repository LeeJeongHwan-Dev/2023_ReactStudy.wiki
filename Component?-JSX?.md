# 📑 JSX란 무엇일까?
JSX는 JavaScript에 XML을 추가한 확장형 문법이다. 아래 코드를 참고해보자.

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

위 코드를 보고 느낀게 없는가? img 쪽 코드를 참고하면, <코드 /> 형식으로 작성됐다.<br/>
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
