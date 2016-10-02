 MVC를 이용해 쇼핑홈페이지에서 계정 생성(아이디, 비밀번호, 이름, 성별, 이메일)을 하고, 로그인을 할 수 있으며, 잘못된 계정 정보(아이디 혹은 비밀번호)가 입력되었다면, 로그인 할 수 없다. 

src에서 Controller는 doLogin, doRegister, doHome 서블릿들이고, Model은 Customer의 아이디, 비밀번호, 이름, 성별, 이메일과 Getter, Setter을 가지고 있는 객체이다.

## 초기화면
초기화면은 index.jsp에서 실행되며, 이 화면에서의 기능은 login 혹은 register를 할 수 있다. login화면으로 이동할 경우 view폴더의 loginForm을 가지고 있는 페이지로 이동하고, register화면으로 이동할 경우에는 view폴더의 registerForm 페이지로 이동하게 된다.
![](https://github.com/SungtaekYoo/helloMVC/blob/master/helloMVC/captureImage/firstPage.tiff)
    
##login화면
login화면은 ID와 Password를 입력할 수 있고, 이 부분에서 Register되지 않은 아이디를 입력하거나, 비밀번호를 잘못 입력한 경우 로그인 할 수 없다. login에 실패할 경우, 화면은 view폴더의 loginFail로 이동한다. 반대로 성공할 경우에는 해당 아이디로의 로그인이 성공되었음을 나타내는 loginSuccess페이지가 열린다.
![](https://github.com/SungtaekYoo/helloMVC/blob/master/helloMVC/captureImage/loginForm.tiff)
##Register화면
Register화면은 아이디, 비밀번호, 이름, 성별, 이메일을 입력하여 CustomerService의 HashMap에 저장된다. 로그인할 때는 HashMap의 Key와 Value를 이용하여, 아이디와 비밀번호를 로그인정보를 확인한다.
![](https://github.com/SungtaekYoo/helloMVC/blob/master/helloMVC/captureImage/registerform.tiff)
![](https://github.com/SungtaekYoo/helloMVC/blob/master/helloMVC/captureImage/fillRegister.tiff)
![](https://github.com/SungtaekYoo/helloMVC/blob/master/helloMVC/captureImage/resultRegister.tiff)
 

자세한 사진을 첨부하고자 하였으나, 첨부가 잘 되지 않아 글로 작성합니다. Capture파일은 소스와 함께 첨부되어 있으며, 초기화면, 로그인페이지, 등록페이지, 등록 확인페이지, 등록하지 않은 아이디를 입력한 경우, 비밀번호를 틀린 경우, 올바른 아이디와 비밀번호를 입력한 경우, 모든 양식을 채우고 등록확인으로 넘어가기 전 페이지. 총 8장의 사진이 첨부되어있습니다.