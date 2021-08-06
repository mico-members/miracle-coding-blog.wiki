### 설계
- 팀원 : 2명
  - 양이 많지 않다, 나누기 애매한 단위다
- 기간 : 2주
- 목표 : 배포!
- rule

  - 환경설정 : React + TS + recoil
  

- story & task
  - `API` PR 리스트 가져오기
  - 가져온 리스트 렌더링
    - lexer
    - parser
  - 무한스크롤
  - filter ( 필터 버튼 UI ? )
    - date (처음에는 input date => 추후 개선)
    - 작성자(복수입력가능) to branch
  - 구조
    - Header (라벨)
      - 아티클(pr) 총 개수
      - 저장소 링크
    - 타이틀
    
    - 필터
      - date 필터
      - 작성자 필터
    
    - 리스트
      - title
      - date
      - body
      - author


- todo
    - [X] 레포지 토리 파기
    - [X] 환경설정
    - [X] header + 반응형
    - [x] story & task 설계
    - [ ] 깃헙 api 연결
    - [ ] UI 설계
    - [ ] 인피니티 스크롤
    - [ ] 필터
    - [ ] 출석체크, 로그인, DB?
    - [ ] 배포, 서버
    - [ ] node-js
      - 장고? 몽고? mySQL
    - [ ] 개인별 그래프


버전 0
git hub api 를 이용해서 TIL 을 가지고 옴


버전 1

로그인 기능 구현 -> git-Auth // 로그인은 되지만 접근 못하게

유저들의 출석 , TIL 저장한뒤에 user 상세페이지에서 분석


버전 2 

기수 별로 다른 페이지 ?? 토큰?? 



- 고민중인 것
1. 필터할 것
    1) 유저와 날짜
    2) 필터 방법
2. 달력의 유무
3. 미디어 쿼리 (유저 체크상자) 블랙커피블로그는 max width가 600px
4. 역할 분담

- 배포방법 ( 배포담당 - 1 필터담당 - 2 // 유저 필터 // 날짜 필터 ) 이런식으로 역할분담?

- UI 이대로 괜찮은가!

죄송합니다 ㅎ흐그흐그흐그흑 색은 좀더 마음에 드는색으로 

- 다크모드 적용 (오올?)

- api 요청해보기 (형식에 맞지 않는 pr 어떻게 걸러낼건가)

https://docs.github.com/en/rest/reference/pulls#list-pull-requests
  fetch('https://api.github.com/repos/GleamingStar/miracle-coding/pulls?state=closed')
    .then((res) => res.json())
    .then((json) => console.log(json));

### 많은 목록을 불러오는 방법

- 처음요청 : N개 목록 받아옴
- 스크롤이 바닥에 닿으면 추가로 N개 받아오기

### 필터링

- 유저 필터링: branch 로 가능  &base=adela
(중복 필터 시 생각좀해봐야함)

array.filter(base: !== adela)

스토리북 
TEST?

배포!!vercel , Surge


Story

version 0

사용자 이어몬

- 이어몬은 미라클로그 사이트에 접속한다.
- 이어몬은 첫 페이지에서 최신 순의 TIL 목록을 N개 볼 수 있다.
- 이어몬은 스크롤을 내려 추가로 TIL 목록을 M개 더 볼 수 있다.
- 이어몬은 user filter 창의 체크 토글을 통해 유저 별 필터링이 된 TIL 목록을 볼 수 있다.
    - 이어몬은 user filter 에서 어텀에 체크한다.
    - 이어몬은 어텀이 작성한 최신 순의 TIL 목록을 볼 수 있다.
    - 이어몬은 user filter 에서 성에 추가로 체크한다.
    - 이어몬은 어텀과 성이 작성한 최신 순의 TIL 목록을 볼 수 있다.
    - 이어몬은 user filter 에서 어텀을 체크 해제한다.
    - 이어몬은 어텀이 제외된, 성이 작성한 최신 순의 TIL 목록을 볼 수 있다.
- 이어몬이 브라우저 창 크기를 XXX px 이하로 줄이면 우측에 user filter UI가 사라진다.


성 - 바디 파서 -> 설계 

```js
{
    id: Number;
    link : String; (못함)
    condition : Number; (에러처리)
    userImgUrl : string;
    userName: string; (브랜치로 하기 base.ref)
    date: string; (에러처리) 21-00-00 -> 은근 까다로움
}
```

```
    오늘날짜 - today 
    어제 - a day ago 
    그제 - 날짜를 적자     
```


- 8/2 회의
- 돌림판 . 희망 

- userfilter 구현(2명) 
    - userfilter UI
    - userfilter 요청 로직 구현
        - selector 캐싱 
        - &base="eamon" page=1 N
        - &base="아델라" page N

요청을 보내서 atom 에 저장을 어떻게 하지?
두가지 방법이 있는 것 같다.
- 1. 컴포넌트에서 요청 data를 받아서 setRecoilValue
- 2. selector 에서 set 을 이용해서 atom 의 value 업데이트






.filter({base}=>base!==아델라)
10 20 30   11~20
const currentPages = 30 60 90
slice(0,currentPageAtom).map(el=><List props=el />)
60  currentList.length<60 => fetch


    - 필터후 인피니티스크롤
    -  



- 인피니티스크롤 구현(1명)
https://y0c.github.io/2019/06/30/react-infinite-scroll/

구현 방법 
- onScroll event
- Intersection Observer API

Intersection Observer API 방법이 더 깔끔한 방법인듯하나 저는 저번에 모모프로젝트 과제에서는 onScroll event 를 이용해서 구현을 했습니다.

- [구현로직](https://github.com/eamon3481/momo-food-Journey-test/blob/main/fe/src/pages/SearchPage.tsx) 


- 깔끔한 UI 보이기 
    - 반응형 UI
    - 스켈레톤?

- 정적페이지 배포
    - (여러가지 방법 조사 + 왜 그거로 선택했는지) ex) surge , vercel


<br>
<br>


### 인피니티 스크롤 (오톰의 메모)

- 현재 bodyParser 함수
    - input: 깃헙 API 응답을 json으로 바꾼 배열의 원소 하나

(나중에 추가할 기능) 클릭 시 새로운 탭에서 링크 열리도록 할 것

1. 우선 API 요청으로 받아온 데이터를 성이 파싱해준 걸로 `ArticleItem` 컴포넌트 렌더링해보기
    - CORB error 발생
    - GET 404 error 발생 👉 `'잘못된 링크입니다.'` 가 url에 들어가서 404 뜬거였음. 임시방편으로 한 번 더 필터링함.. 😢
    - 파싱할 때 길이가 16이 아닌 걸 필터링 해서, 표에 2개씩 넣은 경우 걸러짐 ㅠㅠ

2. 데이터가 많지 않기 때문에 `per_page` 를 작게 조정하여 인피니티 스크롤 구현해보기 (현재 총 데이터 16개)
    - `per_page=5` -> 4개 불러옴
    - 일단 10개씩 불러오기 위해 상수 `PER_PAGE = 11` 로 설정함
    - 

<br>
<br>
<br>
<br>
<br>

# 8/4 회의
- 필터 이슈
    - [ ] 닉네임필터 스타일
    - [ ] 댓글 이슈 논의
    - [ ] 사이드 닉넴 필터 (반응형) UI
    - [ ] 필터 요청 api 
        - [ ] 요청을 너무 많이 보냄 리팩토링이 필요함 

--------

상태 [ 델라 1  , 성1 ]

핵심 요청을 좀 줄이고싶다.

버튼을 누를 때 2명을 누르고 3명을 누를 때  상식적으로는 한번의 요청이가야한다고 생각했어요

저희로직에서는 3번의 요청이감 2번의 요청은 이미 보낸요청

셀렉트가 기억하는건 들어오는 atom 값이 같을 때 배열, /// 뇌피셜 
set 할 때 새로운  배열을 만들어서..... [...[]]

-> 우리가 선택한거랑 반대방향

------------

필터가 된 애들 인피니티스크롤 할수있게 슬라이스 하기 

10 , 10  => 20 

컴포넌트 상태값에 저장해서 20개 저장 IntersectionObserver 콜백 실행될때마다 10개씩 슬라이스해서 렌더링 다떨어지면 그제서야 pageNum++ 요청 

넵

3명 30 
4명 40 
10명 100

  맛저 여러분 저는 집에 가서 다시 들어올게요
눼~
맛저~~~

- 인피니티 스크롤 이슈
    - [ ] 닉네임 필터했을때 인피니티스크롤
    - 
    - [ ] 로딩 컴포넌트 -> 스켈레톤 , 다른 로딩 컴포넌트 할수도 있고 (상의)
- 어텀 도전

    - [ ] 마지막 아티클인지 확인하는 로직
        - [ ] 성 feature/bodyparser 템플릿 양식에 맞지 않는 애들도 렌더링 되게 만들기. (이유: 더 이상 불러올 데이터가 있는지 없는지 확인을 해야 해서)

- [x] 날짜 함수, 컨디션 함수  // 이어몬

- [ ] 사이드 렌더링


- 미코 저장소로 바로가는 깃헙 아이콘 버튼


- IntersectionObserver 코드가 어디에 들어있어야 깔끔한지 판단이 안들어요.

1. ref를 넘겨주는 방식
- 단점, forwardRef 로 컴포넌트를 감싸야 ref 라는 props 를 써서 ref 를 넘길수있다. ]
    - ref 라는 컴포넌트를 안써도 되는 경우가 많은데 일단 기본적으로 한번더 감싸는 느낌이다.
- 장점, view 와 상태관리를 분리할수 있다. (ArticleItem은 데이터 받아서 뷰만 보여주는 역할)

2. isLast 또는 isObserved 따위의 props를 넘겨주는 방식
- 장점, Articles의 코드가 깔끔해진다. 
- 단점, props가 유의미하지않다. 

판단이유 : view 와 상태관리를 분리할수 있다. 라는 장점이 너무 매력적이다. 👍
그러나 중복되는 코드 (현재 if else로 분기처리) 어떻게 리팩토링 할 것인지 생각 필요



<br>
<br>
<br>
<br>

## 스켈레톤 UI - 오톰의 메모

- loading 상태가 필요할 듯
    - loading true 일 때 스켈레톤 보여줌
    - loading false 일 때 스켈레톤 X




- 필터 하나를 누른다는 api 요청을 보낸다. 
page =2



[유저][page]

2021-00-00
2021-13-01 ???


배포 <>

스켈레톤 UI 
