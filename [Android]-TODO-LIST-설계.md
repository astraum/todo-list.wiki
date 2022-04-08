
![위키](https://user-images.githubusercontent.com/95393311/162375109-1eaa3994-5039-4667-b63a-3486cd04a84c.JPG)



## 설계에 대한 간략한 소개

1. 서버로부터 ID, Status, Title, Body, Order 정보가 담긴 데이터 요청 및 응답 (Json 포맷)

2. 해당 데이터를 Task 클래스로 인스턴스화하고 각 Status에 맞는 레포지터리에 전달

3. 각 레포지터리에서 받은 객체를 리스트로 관리

4. 해당 리스트를 viewModel 의 요청에 따라 전달

5. ViewModel 에서 받은 리스트를 각 Status에 맞는 LiveData<List<Task>> 에 저장

6. 각 Adapter와 RecyclerView 는 LiveData 의 변화 감지에 따라 화면 갱신

## 라이브러리 설명

1. LiveData : 할당된 데이터(여기서는 List<Task>)에 대한 변화를 감지하고, 변화가 감지되면 observe 메서드와 옵저버 패턴을 통해 정의된 동작 실행

2. RecyclerView(리사이클러뷰) : oldItem과 newItem을 비교하여 다르면 데이터를 업데이트 (= 이전 아이템과 최신 아이템이 동등하지 않으면 화면 갱신). LiveData와의 조합으로 화면 갱신 가능

3. ItemTouchHelper (추후 업데이트) : 리사이클러뷰의 드래그 앤 드롭 관련 메서드
