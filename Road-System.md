**Road 오브젝트를 이동하는 방법**
* Scene에 있는 First Road ~ Fourth Road 오브젝트를 List에 저장합니다.

* Update( )함수에서 List의 크기만큼 반복문을 통해 List에 있는 원소로 접근한 다음 Translate( ) 함수를 통해 이동합니다.

**Road 오브젝트의 위치를 바꾸는 방법**
* GameObject 변수를 선언한 다음 List의 가장 앞에 있는 원소를 참조합니다.

* 리스트에서 GameObject 변수로 참조되어 있는 객체를 리스트에서 제거합니다.

![제목 없음](https://github.com/Unity2033/Endless-Run/assets/82032086/8c1c9f07-ced9-4a9d-9614-8f8e7d7fac40)

* float 변수를 선언한 다음 새로운 Z 값을 넣어주기 위해 리스트에 있는 마지막 원소의 z 값과 offset 값을 더합니다.

![제목 없음](https://github.com/Unity2033/Endless-Run/assets/82032086/d2c48e46-a82a-4a8f-8d00-5c6029a89fe0)

* 리스트에서 제거된 객체에 다시 새로운 position 값을 저장합니다.

* 리스트에 제거된 객체를 다시 추가합니다.

 


 