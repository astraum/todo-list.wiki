
| URL                | 기능      |
|--------------------|---------|
| GET /api/todo     | todo/ongoing/completed 3개의 List 반환 |
| GET /api/todo/card/{id}    | id 해당 하는 카드 정보 반환 |
| POST /api/todo     | 새 카드 등록 |
| PATCH /api/todo/card/{id} | 카드 수정하기 |
| DELETE /api/todo/card/{id} | 카드 삭제하기 |
| PATCH /api/todo/card/{id}/move | 카드 수정하기 |
| GET /api/todo/my-activity-record  | 나의 활동 기록 List 반환 |


### URL 별 필요 정보
- **GET /api/todo** 
  - Header에 "user"로 userId값을 담아 요청 합니다.
    - ex : "user" : 1
  - 응답 데이터 
    - 각각의 data키 값을 통해 status 별 개수, 리스트 목록 반환
    - 각각의 status : todo, ongoing, completed
    - 각 status 별 order 역순정렬로 반환

<br>

![1](https://user-images.githubusercontent.com/96989782/162831442-0ce3bf39-9a70-46b9-b26d-a17839dadf07.PNG)




- **POST /api/todo** 
  - Request Body : userId, title, content, status
  - PRG 패턴 결과 응답코드 : 200
  - POST 이후 GET /card/{id} 로 redirect 요청

| json key        | subject | content | todo/ongoing/completed | order | userId |
|-----------------|-------|---------|--------------------------|---------|---------|
| description     |  제목 |  내용  | 해야할일/하고있는일/완료한일 |   순서   | 사용자id |
