## API 문서

|기능명|Method|URL|Request|Response|비고|
|------|---|---|---|---|---|
|홈트 검색|GET|/api/movies|{ 'q' : 검색어 }|{"items" : youtube api 검색 결과}|youtube data api 사용|
|||||||
|main 페이지 라우팅|GET|/main||main.html|메인 페이지|
|board list 페이지 라우팅|GET|/board-list||board-list.html|게시판 목록 페이지|
|board create 페이지 라우팅|GET|/board-create||board-create.html|게시판 작성 페이지|
|board-detail 페이지 라우팅|GET|/board-detail||board-detail.html|게시판 상세 페이지|
|board-update 페이지 라우팅|GET|/board-update||board-update.html|게시판 수정 페이지|
|movie 페이지 라우팅|GET|/movie||movie.html|movie list 페이지|
|movie-detail 페이지 라우팅|GET|/movie-detail||movie-detail.html|movie 상세 페이지|
|||||||
|board list 조회|GET|/api/board-list||{'all_logs': logs}|logs : 게시글 전체 목록|
|게시글 하나 조회|GET|/api/board/post|{ 'writer_give' : 작성자 }|게시글 상세 정보|id 추가후 request 변경 예정|
|수정할 게시글 조회|GET|/api/board-update|{ 'content_give' : 내용}|수정 될 게시글 정보|id 추가후 request 변경 예정|
|게시글 작성|POST|/api/board|{ 'writer_give' : 작성자, 'title_give' : 제목, 'content_give' : 내용 }| { msg : '저장 완료!' } |id 추가후 request 변경 예정|
|게시글 수정|POST|/api/board-update|{ 'content_give' : 변경 전 내용, ' update_content_give' : 변경 될 내용, 'title_give' : 변경 될 제목 }|{ result : success,'msg' : '완료' }|id 추가후 request 변경 예정|
|게시글 삭제|POST|/api/delete|{ 'title_give' : 제목 }|{ 'msg' : '삭제 완료' }|Api 변경 필요|
|조회수 증가|POST|/api/view|{ { 'writer_give' : 작성자 } }||게시글 상세페이지 클릭 시
조회수 1 증가|
|좋아요 증가|POST|/api/like|{ { 'writer_give' : 작성자 } }|{'msg': '좋아요 완료!'}|좋아요 클릭 시 좋아요 1 증가|
|movie 화면 이동 / 클릭한 데이터값 전달|POST|/movie|{ { 'writer_give' : 작성자 } }|url_for('movie', part=part)||


### image 문서

![image](https://user-images.githubusercontent.com/23308642/137853796-2eab0c90-1562-4b3a-a42c-e629553387b7.png)
![image](https://user-images.githubusercontent.com/23308642/137853928-c90333c0-f885-441e-99d4-4592c810371b.png)

### URL 링크

[두근득근 API 문서](https://woolen-avenue-a82.notion.site/e80d5775af3f439aa81e311ae970734a?v=c90a110829e242da8054fcc571f02f38)