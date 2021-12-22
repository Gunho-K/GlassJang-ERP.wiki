전체적인 ERP 시스템의 구조

![전체 ERP 시스템](https://user-images.githubusercontent.com/59128962/147051781-4324336b-157e-4d73-a3ae-00041c8bca56.png)

이 중에서 구축한 기능은 영업관리 기능이다.


그래서 우리가 구현한 기능은 다음과 같다.
![ppt 시스템 구성도](https://user-images.githubusercontent.com/59128962/147052051-3e78b1a5-b3e0-4494-b33f-6f560112c6a8.png)

수주를 받아 수주 등록을 하고 매출 관리에서 출고 처리를 한 뒤에 매출 마감을 하면 그제서야 재고에서 갯수가 줄어든다. 

그 외로도 거래명세서와 세금계산서를 뗄 수 있다. 

기업 DB 서버를 우리 프로젝트에선 내 노트북으로 했다. 항상 컴퓨터를 켜놓고 공인IP 주소에서 포트포워딩을 마쳐 다른 사람들 역시 내 ip로 하여금 내 노트북의 로컬 DB에 접근 할 수 있게 만들어 서버처럼 이용했다.

![메뉴 구성도](https://user-images.githubusercontent.com/59128962/147052178-d23d1af6-f593-406b-abe9-0af710f18d4b.png)
각 페이지는 이와 같다. 

![불량 재고 검색](https://user-images.githubusercontent.com/59128962/147052567-435ad70e-1d92-406c-822e-1b9e43d6188f.png)
해당 페이지는 불량 재고 페이지인데 주요 기능 중 하나로 검색 기능도 있다. equls를 통해 a부터 z까지 맞아야 검색이 되는 게 아닌 단 한 글자라도 맞다면 검색이 되게끔 제작했다.

![DB 리스트](https://user-images.githubusercontent.com/59128962/147052874-907beaf6-77c1-485b-8da7-3e9ce4a0e4fa.png)
DB는 사실 나중엔 이것보다 컬럼이 훨씬 많아졌지만 따로 캡쳐를 하진 못했다. 

또한 특이사항이 몇 가지 있다.
![거래처 코드 자동 생성 규칙](https://user-images.githubusercontent.com/59128962/147053015-5829ebdd-95bc-4edf-b255-12bf2d5cf7ac.png)
이와 같이 거래처코드는 자동으로 생성이 되게끔 제작했다.

![세금 계산서 형식](https://user-images.githubusercontent.com/59128962/147053227-2a2c4a85-eb98-4c3e-bcd5-6c0b8114dea6.png)
또 세금 계산서 역시 이런 식으로 실제 기업에서 활용하는 것처럼 모든 형식을 갖춰서 제작했다.

아래는 시연 영상이다.
<iframe width="640" height="360" src="https://youtu.be/AshzDnaTuMg" frameborder="1" gesture="media" allowfullscreen=""></iframe>
