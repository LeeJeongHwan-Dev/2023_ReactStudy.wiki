# 🔎 React는 무엇일까?

<br/>

<div align="center">
  <img src = "https://user-images.githubusercontent.com/93726941/210681935-e2758adb-95b6-4529-b19f-ac92f1d8bbcf.png" align = "center"/>
</div>

<br/> 

**React는 FaceBook에서 개발한 프런트엔드 라이브러리이다.** <br/>
**React 이외에도 많은 프런트엔드를 도와주는 라이브러리/프레임워크가 존재하지만(Vue.js / Angular ..) React의 높은 사용성을 고려하여 이번 Study를 진행하게 됐다.**

#### 그럼 React를 우리는 왜 사용해야 하고, 어떤 장점을 가지고 있을까?

# ⭐️ React의 장점

<br/>

<div align="center">
  <img src = "https://user-images.githubusercontent.com/93726941/210683808-13bc5d84-5ee2-435e-8956-a7dac06df6ca.png" width="300" height="300"/>
</div>

<br/>

**우리가 흔히 Web 페이지를 만들어보면 버튼 하나를 클릭했을 때, 사이트 전체가 새로고침되는 걸 볼 수 있을 것이다.** <br/>
**이는 페이지의 정보가 일부분만 수정되어도 화면 전체를 다시 그리기 때문이다. 하지만 React를 사용하면 정확히 바뀐 부분만 사용자에게 새로 보여줄 수 있다.** <br/>
#### 즉, React는 '화면 출력에 특화된 라이브러리'라는 것이다. <br/>

<div align="center">
  <img src = "https://user-images.githubusercontent.com/93726941/210684180-6c72311b-26d6-49d1-8ad6-f2c9b7543414.png" width="300" height="300"/>
</div>

<br/>

**React는 컴포넌트로 구성되어 있다. 컴포넌트는 독립적인 코드 블록을 뜻하며, React에서는 이를 조합하여 새로운 화면을 손쉽게 구성 및 제작할 수 있다.** <br/>
**또한, React는 Virtual DOM이라는 개념을 사용하여 화면 출력 속도를 빠르게 개선하였다.**

# 💭 Virtual DOM?

<br/>

<div align="center">
  <img src = "https://user-images.githubusercontent.com/93726941/210686572-d1900b13-4072-450a-887c-ae27dbb70e57.png"/>
  <em> https://coding-medic.com/2020/11/10/the-virtual-dom </em>
</div>

<br/><br/>

#### Virtual Dom을 설명하기 전에 우리는 Dom이 무엇인지 알아야 한다. <br/>
**Dom은 Document Object Model로 HTML에 작성한 코드를 브라우저 안에 나타내고, 사용자의 입력을 처리하는 객체들이 실체화된 형태를 뜻한다.**

**그럼 Virtual Dom은 뭘까? Virtual Dom은 메모리상에만 존재한다.** <br/>
**좀 더 쉽게 접근해 보자.**<br/><br/>

**1. 사용자가 Web 페이지 정보를 변경하는 특정 이벤트를 진행했다.** <br/>
**2. Virtual Dom에 사용자의 처리에 따른 결과를 적용한다.** <br/>
**3. Virtual Dom과 실제 Dom을 비교하여 바뀐 부분만 실제 Dom에 적용한다.** <br/>

**이처럼 React는 Virtual Dom 개념을 적용하여 Dom에서 떨어지는 효율성을 올려주고, 사용자에게 보다 자연스러운 웹 페이이지를 제공하기 때문에 React를 사용해야 한다.**