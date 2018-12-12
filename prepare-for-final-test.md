### 20181011_Node.js기초
개요, 내장/외부 모듈

- 전역 변수(require) / 객체(console)
- os 모듈 - 운영체제와 관련된 유틸리티 메소드들 제공
- 서버 생성 및 실행
  1) npm install express
  2) server.js 파일 생성
  3) express() 함수로 객체 생성
  4) listen() 함수로 웹서버 설정 및 실행
- 미들웨어
- static 미들웨어
- routing 메소드
- 정적 파일과 라우터를 제공, html, json, xml 형식으로 출력
- 요청과 요청 매개변수
  - 요청 매개변수 - 클라이언트가 서버로 전달하는 데이터
- var name = req.query['변수명'] // /parameter
- var id = req.params.id // /parameter/:id
- app.get(), app.post()


### 20181101_Ajax
XMLHttpRequest, JQuery Ajax

- 데이터 전송 형식
  - CSV : split() 메소드로 분해
  - XML
  - JSON
- XMLHttpRequest객체
  - 자바스크립트가 Ajax를 사용할 때 사용하는 객체
  - var request = new XMLHttpRequest();
  - node/public/work1101_20141051
  - open() false - 동기 / true - 비동기
- JSON 요청과 조작
- JQuery Ajax
  - $.ajax 형태
  - $.para(), serialize, serializeArray
  
### 20181108_Node.js 내장 객체
전역객체, 이벤트, 내장 모듈

- console 객체
- process 객체
- 이벤트 연결 // process.on
- 이벤트 제거
- 이벤트 강제 발생 // process.emit
- exports 객체와 모듈
- url 모듈
  - var parseObject = url.parse('https://github.com/623nana');
  - console.log(parseObject);
  Url {
    protocol: 'https:',
    slashes: true,
    auth: null,
    host: 'github.com',
    port: null,
    hostname: 'github.com',
    hash: null,
    search: null,
    query: null,
    pathname: '/623nana',
    path: '/623nana',
    href: 'https://github.com/623nana' }
  - console.log(parseObject.pathname);
    /623nana
  - console.log(url.resolve(parseObject.pathname, 'test'));
    /test
  - console.log(parseObject.href, '/test');
    https://github.com/623nana /test
- Query String 모듈
- crypto 모듈
- File System 모듈
- http 모듈

### 20181115_Node.js express
모듈, 프레임워크

- express 모듈 // npm install express@4
- 기본 메소드들
- router 미들 웨어
- static 미들 웨어 // app.use(express.static(__dirname+'/public'));
- morgan 미들 웨어 // 웹요청이 들어왔을 때 로그를 출력
- body-parser 미들 웨어 // POST요청 데이터를 추출
- 쿠키와 세션
- cookie parser 미들 웨어 // npm install cookie-parser
- express-session 미들웨어 // npm install express-session
- connect-multiparty 미들웨어
- 지역 모듈과 전역 모듈
- npm 명령어의 init
- 모듈 버전 선택과 저장
- express 프레임 워크
  - 전역 모듈로 설치
    - npm install -g express-generator@4
  - 프로젝트 생성
    - express 프로젝트 명
    
### 20181122_Node.js
express 프레임워크, Mysql

- npm 명령어의 init
- express 프레임워크
- mysql 모듈
