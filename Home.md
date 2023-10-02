#  ✨  리팩토링 후기


##  📁 폴더 구조 수정

 * ### **리팩토링 전 폴더 구조**

처음 프로젝트를 시작할때 폴더 구조를 잡지 않고 시작해서 나중에 파일을 찾거나 수정할때 정말 고생했다. <br/>
특히 재사용하지 않는 컴포넌트까지 컴포넌트 폴더안에 분리를 해서 컴포넌트 폴더가 굉장히 난잡했다. 🥲 <br/>


 * ### **리팩토링 후 폴더 구조**

리팩토링 할때는 기준을 확실히 잡았다. <br/>
1. 해당 페이지에서만 사용하고, 코드의 복잡성 때문에 분리한 컴포넌트는 해당 페이지 폴더의 하위 폴더에서 관리한다. </br>
2. 페이지별 재사용 하는 컴포넌트들은 components에 하위 폴더를 만들어서 관리한다. </br>
3. components layout 폴더에서는 헤더와 푸터, 그리고 shared 폴더에서는 전역에서 재사용하는 컴포넌트들을 관리한다. </br>


## 💅 스타일 컴포넌트 사용

*  ### **리팩토링 전 css-module**
처음 프로젝트를 진행할때 css-module 을 사용한 이유는 리액트를 배운지 얼마 안됐을 때라 비교적 학습 난이도가 쉬워서 선택했다. <br/>
css-module 방식으로 프로젝트를 진행하고 느낀점은

장점 : 학습 난이도가 낮다. <br/>
단점 : css파일 때문에 폴더 구조가 길어지고 중복 코드가 많다. <br/>


* ### **리팩토링 후 css in js (styled components)**
리팩토링을 하면서 스타일 컴포넌트를 사용한 이유는 props를 참조해서 재사용할 수 있고, scss를 배운 직후라서 네스팅 문법을 <br/>
적용 할 수 있어서 사용 하기로 했다. <br/>

장점 : 1. js 파일에 바로 스타일을 넣을 수 있다. (하지만 이 점이 장점이면서 또 단점이다..css 파일과 js 파일이 한 곳에 같이 있다 보니 <br/>
js파일이 굉장히 복잡해진다.) <br/>
2. 네스팅 문법을 사용할 수 있다. <br/>
3. props를 참조해서 재사용 할 수 있다. <br/>

스타일 컴포넌트의 장점을 느낄 수 있었던 프로젝트 코드 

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

스타일 컴포넌트를 사용하다가 이런 오류를 만났다. (오류 보다는 경고메세지..) props를 dom에서 인식하지 않게 <br/>
스타일 컴포넌트에서만 사용할 수 있도록 transient props로 넘겨주라는 메세지였다. 적혀있는대로 $ 접두사를 사용하여 해결했다.


****

## ⚙️ 리덕스로 상태관리 하기
### **리팩토링 전 데이터 공유 props**
리팩토링 전에는 props로 데이터를 공유했다. 솔직히 큰 규모의 프로젝트가 아니라서 props로 state를 전달하는게 문제가 되지는 않았다. <br/>
하지만 계속 코드를 짜면서 지금보다 프로젝트 규모가 더 커지면..? 그때는 state 관리하기가 복잡해지겠는데..? 라는 생각이 들었다. </br>

리팩토링 전 props를 통한 사용자 정보 공유 <br/>
<img width="402" alt="스크린샷 2023-10-01 오전 12 47 20" src="https://github.com/ChohyePark/macaroonProject/assets/122193843/3abe4092-38fb-4ad9-aad8-934637ce28b4">


### **리팩토링 후 데이터 공유 리덕스**

그래서 컴포넌트간 state 공유가 편한 Redux를 학습해서 사용하기로 했다. <br/>

store 폴더를 만들어서 store.js 파일을 만든 다음 state와 액션을 만드는 함수를 등록했다 <br/>


<img width="500" alt="스크린샷 2023-10-01 오전 12 58 26" src="https://github.com/ChohyePark/macaroonProject/assets/122193843/7df0339f-5df0-4443-9a3b-28a62aa42d79"><br/>


axios를 통해 사용자 정보를 받아오고, dispatch로 액션을 발생 시켜서 state (사용자 정보) 를 수정한다 <br/>

<img width="500" alt="스크린샷 2023-10-01 오전 1 06 23" src="https://github.com/ChohyePark/macaroonProject/assets/122193843/bee3b11f-0bca-4b64-91cd-5ecc74ab0edd"><br/>


useSelector를 통해 등록한 state(사용자 정보)를 가져온다. <br/>

<img width="500" alt="스크린샷 2023-10-01 오전 1 15 58" src="https://github.com/ChohyePark/macaroonProject/assets/122193843/617be0f4-7354-43f2-b3fb-b31266afcef8">
<br/>

리덕스는 처음에 학습해야할 것들이 있어서 진입장벽이 조금 있지만 컴포넌트 깊이가 깊어질수록 props로 전달하는데 한계가 있고 <br/>
props를 사용하지 않는 중간 단계에 있는 컴포넌트까지 props를 받아야 하기 때문에 (누가 드릴로 뚫는것 같다고 비유했는데 정말..그런것같다) <br/> 
큰 규모의 프로젝트에서는 필수라고 느꼈다.

state 관리 할때는 필수 인것 같다

##  🔍 반응형 검색 페이지  

게시판 검색 기능은 이미 구현했지만 내가 리팩토링 하면서 구현하고 싶었던 검색 기능은 게시판과 독립된 서치 페이지가 있고 <br/>
서치페이지에서 단어를 검색 하면 해당 단어가 검색 된 게시판 리스트로 이동하는 기능을 구현하고 싶었다. <br/>

먼저 완성본 


<img width="200" src = "https://github.com/ChohyePark/magazine/assets/122193843/ec28574b-3f66-4540-b6ea-f79be1212730">
<br/>
<br/>
<br/>

> 생각해보자 💭 <br/>
>
>    1. 페이지 이동을 해야한다. <br/>
>    2. 이동 할 때 입력한 검색어도 알려줘야 한다. <br/>
>
> 링크 이동을 하면서 state도 함께 가져갈 수 있는 useNavigate를 활용해보자! <br/>
> 그리고 게시판 페이지에서는 (조건) 만약 state가 있는 경우라면 해당 단어가 검색된 글들을 필터해서 보여주자!
<br/>
<br/>
Search.js

```
  const onClickSearchPostsHandler = () => {
    Navigate("/posts", { state: searchWord });
  };
``` 

PostList.js 

```
  const { state } = useLocation();

    if (state) {
      const item = posts
        .filter(() => search.category == "ALL")
        .filter((post) => post.title.includes(state.word) || post.contents.includes(state.word));
      setPagingPost(item);
      return;
    }

```

##  🔌 커스텀 Hooks

컴포넌트를 만들다 보니, 반복되는 로직이 보였다. 바로 input을 관리하는 코드인데 <br/>
코드를 재사용 할 수 있게 커스텀 Hooks로 만들어 보기로 했다. 커스텀 Hooks 를 만들 때에는 보통 use 라는 키워드로 <br/>
파일을 만들고 그 안에 함수를 작성한다고 한다. 나는 src 폴더 - hooks 폴더 - useInput 이라는 파일을 만들었다 <br/>

input을 관리할 때 필요한 것이 state , state 변경 함수, state 리셋 함수이다. <br/>
위 세 개를 함께 구현해서 하나의 훅을 호출하는 것 만으로도 세 개를 모두 사용할 수 있도록 만들었다 <br>

```
export default function (initialValue) {
  const [inputValue, setInputValue] = useState(initialValue);

  const handleChange = (e) => {
    const { name, value } = e.target;
    setInputValue((prev) => ({ ...prev, [name]: value }));
  };

  const submitEvent = (inputname) => {
    setInputValue({ [inputname]: "" });
  };

  return [inputValue, handleChange, submitEvent];
}

```

## 🙇‍♀️ 마무리

이 프로젝트를 리팩토링 한 이유는 리액트와 클린코드에 대해 공부할수록 과거에 작성했던 코드의 문제점들이 선명하게 보였다.<br/>
내가 찾는 코드가 어느 위치에 있는지 헷갈리고, 함수명도 어떤 기능을 하는 함수인지 모호하게 작성해서 코드를 읽어야 이해할 수 있었다. <br/>
그래서 내가 배운선에서 나쁜 코드를 최대한 개선해 나가면서 공부하고 싶었다. 먼저, 함수명도 직관적으로 이해할 수 있도록 <br/>
onclick 수행 이벤트 Handler~ 형식으로 고쳤다. 그리고 스타일 컴포넌트, 리덕스를 적용해 보고 과거에 사용했던 방식과 어떤 점이 다른지 <br/>
각각의 장단점이 무엇인지 정리하고 싶었다. 리팩토링 하면서 내가 목표했던 것들은 어느 정도 이룬 것 같다. 그리고 앞으로 공부하면서 수정해야 할 사항이
있다면 계속 리팩토링을 하고 싶다. </br>  











  






 

 



































