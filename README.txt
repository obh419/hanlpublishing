하늘퍼블리싱 홈페이지 파일 안내
================================

index.html  화면(디자인). 평소에는 고칠 일이 없습니다.
books.json  모든 책 정보. 새 책, 판매처는 여기에만 더하면 됩니다.
img/        표지(…_cover.jpg), 저자 사진(…_author.jpg), 기사 캡처(press/…)

■ 판매처 넣기
books.json에서 해당 책의 "buy": [] 부분을 아래처럼 바꿉니다.
  "buy": [
    {"name": "Amazon", "url": "https://www.amazon.de/..."},
    {"name": "교보문고", "url": "https://product.kyobobook.co.kr/..."}
  ]
판매처 이름이 버튼으로, 주소가 연결 링크로 나타납니다.

■ 새 책 넣기
가장 쉬운 방법: 원고·표지·저자 사진·기사 캡처를 Claude에게 보내면
한글 자료 파일, 도서 정보표, books.json과 이미지를 함께 만들어 드립니다.
받은 books.json과 새 이미지 파일만 서버에 덮어쓰면 됩니다.

직접 넣을 때는 books.json의 "books" 목록에 기존 책 하나를 복사해 붙이고
id(예: poetry-65), genre(poetry/fiction/prose/children), no, 제목, 저자,
cover 등의 값을 바꾸면 됩니다. 순서는 상관없습니다. 번호순으로 자동 정렬됩니다.
