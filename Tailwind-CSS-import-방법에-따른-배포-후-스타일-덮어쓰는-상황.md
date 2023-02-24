### 문제가 발생한 위치

1. tui-editor에서 배포후에 에디터의 옵션들이 상위 CSS요소에 덮어씌워져서 가려지는 상황이 발생했다.
    
![Untitled](https://user-images.githubusercontent.com/49237205/221211866-562d7dbf-ea48-456b-a547-5f3549132a37.png)

2. 빌드 한 뒤에 문제가 발생했기 떄문에 초기에 배포 문제로 인식함 → 이미지 파일이 실제로 올라가지 않았음
    - nginx 경로 설정을 통해 해결함
3. index.html 에 스크립트 에 테일윈드가 선언되어 있었고, 
스타일을 임포트 하는 순서 가 정해져야하는데 , 토스트가 밑, 테일윈드가 위로 되버렸다.
    - 테일윈드 임포트, 토스트 임포트 순서로 했어야했다.
    - 스타일 태그는 import 순서 위에서 아래로 내려갔다.

### 우리의 코드 상황은?

1. Tailwindcss를 index.html의 header에서 따로 삽입함
2. Tailwindcss를 node package를 다운로드 받고 사용 중
3. CSS import 순서가 반대로 됨

### 해결한 방법

1. 스크립트에서 제외하기
<img width="822" alt="스크린샷 2023-02-24 오후 7 40 13" src="https://user-images.githubusercontent.com/49237205/221211914-6cc0a0ff-81b7-4bec-8b85-d82d13a354d7.png">

2. CSS import 순서를 개선한다.
<img width="866" alt="스크린샷 2023-02-24 오후 7 39 55" src="https://user-images.githubusercontent.com/49237205/221211929-8d1b2e81-a971-41db-975a-1bf1bd79553f.png">