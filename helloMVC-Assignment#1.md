 MVC를 이용해 쇼핑홈페이지에서 계정 생성(아이디, 비밀번호, 이름, 성별, 이메일)을 하고, 로그인을 할 수 있으며, 잘못된 계정 정보(아이디 혹은 비밀번호)가 입력되었다면, 로그인 할 수 없다. 

src에서 Controller는 doLogin, doRegister, doHome 서블릿들이고, Model은 Customer의 아이디, 비밀번호, 이름, 성별, 이메일과 Getter, Setter을 가지고 있는 객체이다.