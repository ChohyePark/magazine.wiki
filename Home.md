#  ✨  리팩토링 후기


##  📁 폴더 구조 수정

 * ### **리팩토링 전 폴더 구조**

처음 프로젝트를 시작할때 폴더 구조를 잡지 않고 시작해서 나중에 파일을 찾거나 수정할때 정말 고생했다. <br/>
특히 재사용하지 않는 컴포넌트까지 컴포넌트 폴더에 분리를 해놔서 컴포넌트 폴더가 굉장히 난잡했다. 🥲 <br/>


 * ### **리팩토링 후 폴더 구조**

리팩토링 할때는 기준을 확실히 잡았다. <br/>
1. 해당 페이지에서만 사용하고, 코드의 복잡성 때문에 분리한 컴포넌트는 pages 폴더에 넣는다.  </br>
2. 페이지별 재사용 하는 컴포넌트들은 components에 하위 폴더를 만들어서 관리한다. </br>
3. components layout 폴더에는 헤더와 푸터, 그리고 shared 폴더에는 전역에서 재사용하는 컴포넌트들을 관리한다. </br>



## 💅 스타일 컴포넌트 사용

*  ### **리팩토링 전 css-module**
처음 프로젝트를 진행할때 css-module 을 사용한 이유는 리액트를 배운지 얼마 안됐을 때라 비교적 학습 난이도가 쉬워서 선택했다. <br/>
css-module 방식으로 프로젝트를 진행하고 느낀점은

장점 : 학습 난이도가 낮다. <br/>
단점 : 폴더 구조가 굉장히 길어지고, 중복 코드가 많다. <br/>


* ### **리팩토링 후 css in js (styled components)**
리팩토링을 하면서 스타일 컴포넌트를 사용한 이유는 props를 참조해서 재사용할 수 있고, scss를 배운 직후라서 네스팅 문법을 <br/>
적용 할 수 있어서 사용 하기로 했다. <br/>

장점 : 1. js 파일에 바로 스타일을 넣을 수 있다. (하지만 이 점이 장점이면서 또 단점이다..css 파일과 js 파일이 한 곳에 같이 있다 보니 <br/>
js파일이 굉장히 복잡해진다.) <br/>
2. 네스팅 문법을 사용할 수 있다. <br/>
3. props를 참조해서 재사용 할 수 있다. <br/>

스타일 컴포넌트의 장점을 느낄 수 있었던 실제 프로젝트 코드 

```
const BannerItem = styled.div`
  position: relative;
  top: ${(props) => props.$top};
  right: ${(props) => props.$right};
  width: ${(props) => props.$width};
  height: ${(props) => props.$height};

  img {
    width: ${(props) => props.$imgwidth};
    height: ${(props) => props.$imgheight};
  }
  @media (max-width: 980px) {
    display: none;
  }
`;
```



단점 : 1. 처음 시작할때 학습 난이도가 조금 있다. <br/>
2. 컴포넌트 태그인지 styled 태그인지 헷갈린다. <br/>
3. 장점에 적었다시피 js 파일이 복잡해진다.


*****

💡스타일 컴포넌트 오류 해결<br/>
<img width="1246" alt="스크린샷 2023-09-29 오후 10 07 07" src="https://github.com/ChohyePark/macaroonProject/assets/122193843/6a24e1b8-b2f4-4a31-bd48-ebaa660cffdd"> <br/>

스타일 컴포넌트를 사용하다가 이런 오류를 만났다. (오류 보다는 경고메세지..?) props를 dom에서 인식하지 않게 스타일 컴포넌트에서만 사용할 수 있도록 <br/>
transient props로 넘겨주라는 메세지였다. 적혀있는대로 $ 접두사를 사용하여 해결했다.


****







 

 



































