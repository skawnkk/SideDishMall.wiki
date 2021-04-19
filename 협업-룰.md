## Team-Name: jangbagoony



# Work-Rule



## issue

- 이슈 카드를 처음에 만들고 시작(처음부터 끝까지) 

  - 기능별(Task) 로 나눔 => 서로간 상의 하에 작은 task 는 하나의 issue 로 분류

  - 이슈 템플릿

   > 구체적인 Task

   >  Task 의 인수 조건 

  

  - 제목 

  > [Stoy]Task

  

  - 라벨 정리

  > urgency:high
  >
  > urgency:medium
  >
  > urgency:low
  >
  > be
  >
  > bug
  >
  > cooperation
  >
  > documentation
  >
  > fe
  >
  > help
  >
  > caution
  >
  > refactor

  

- 마일드 스톤: 진행상황  (Story 별로) => 앞에 [FE] , [BE] 적어두기

  

- 프로젝트: 두개로 나누기 (프론트엔드, 백엔드)

  

  

## Git 전략

```
  team12 (master)
  
   dev-be  -
  		L  feature 

   dev-fe - 
		L  feature 
```



- PR 규칙

1. FE와 BE 는 따로 PR을 날린다. dev-fe,  dev-be 브랜치 에서 코쿼 브랜치로
2. 머지 후에 team12 에 rebase and push
3. FE와 BE 가 동시에 PR을 날렸을 경우에는 먼저 머지가 된 쪽에서 빠르게   team12 에 rebase and push 후에 상대방에게 알려준다. 
4. 제목은 적당하게



- 커밋 규칙

  ```
    Feat: 새로운 기능 추가
  
    Fix: 버그 수정
  
    Refactor: 코드 리팩토링
  
    Style: 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
  
    Test: 테스트 코드
  
    Docs: 문서 수정
  
    Chore: 빌드 업무 수정, 패키지 매니저 수정
  ```

  - 중복되면 위에 있는 것 쓰기

  



## 회의

`게더방` https://gather.town/app/7FBsPTbzS5efhl3A/pengdori

회의 기록: wiki에 올리기

회의 시간: 5시 부터

회의 내용: 하루 회고, 진행 상황 공유 

=>회의 장소: 게더 https://gather.town/app/7FBsPTbzS5efhl3A/pengdori