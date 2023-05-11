## 지난 회의 이후로 한 일

- 공통
  - 깃 위키 사용을 위해 리포지토리 public으로 전환
  - eslint 와 pretier 설정이 충돌하는 부분이 있으면 다음회의에 해당 부분 얘기해볼것
  - 특정 컴포넌트와 해당 컴포넌트 하위에서 쓰일 createSlice 를 통한 상태 파일 생성 시 Naming에 관해서 생각해보기
  ![slice](./images/23-05-07/slice1.png)    
  ![slice2](./images/23-05-07/slice2.png)    
    
  - 위의 논지와 비슷하게 특정 컴포넌트 하위에서 공유될 상태가 아닌 여러 컴포넌트에서 많이 사용될 상태를 관리하는 slice가 포함될 파일의 네이밍은 어떻게 할지 고민해볼 것
  - styled-coomponent 특정 컴포넌트 위치에 이동시키기
  - [PR #11](https://github.com/MofMof-KR/MofMof-FE/pull/11) 현우님이 작성해주신 버튼 코드리뷰해주기 

## 다음 회의까지 할 일 (계획)  
오늘의 목표 (📌 ), 도전(🔥 )  
- 종석
  - 📌 데스크톱 헤더기준 dropdown 컴포넌트, 각 게시판 레이아웃 , css작성
  - 📌 style-components 분리 알아보기
- 원준:
  - 📌 상태관리할 상태변수들은 리덕스로 빼 두기
  - 📌 normal-post-creation 페이지 내부에서 사용할 컴포넌트들 분리
  - 📌 이미지, 동영상, url임베드를 textArea에 표시할 방법 고민해보기
- 현우
  - 📌 모프계산기 layout 어느정도 짜오기
  - 📌 mofwiki 만들어오기
- 소린
  - 📌 swiper 만들어오기