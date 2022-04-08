
| URL                | 기능      |
|--------------------|---------|
| GET /api/todo     | todo/ongoing/completed 3개의 List 반환 |
| GET /api/todo/{id} | id 해당 카드 정보 반환 |
| POST /api/todo     | 새 카드 등록 |
| PATCH /api/todo/{id} | 카드 수정하기 |
| GET /api/todo/activity-record  | 나의 활동 기록 List 반환 |





### URL 별 필요 정보
- POST /api/todo  
  - userId, title, content, order, status

| json key        | subject | content | todo/ongoing/completed | order | userId |
|-----------------|-------|---------|--------------------------|---------|---------|
| description     |  제목 |  내용  | 해야할일/하고있는일/완료한일 |   순서   | 사용자id |
