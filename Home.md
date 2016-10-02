# MVC 모델을 익히기 위한 간단한 예제 helloMVC 입니다.

__M (Model)__

- Customer : 고객의 id, password, email, gender, name을 가지고 있습니다.

__V (View)__

- registerform : 고객 등록을 위해 고객의  id, password, email, gender, name을 입력 받고 그 값을 POST형식으로 DoRegister으로 넘겨줍니다.
- loginform : 등록된 고객 정보를 확인을 위한 id와 password값을 입력 받고 그 값을 POST형식으로 DoLogin으로 넘겨 줍니다.
- registerSuccess : 등록이 성공했을 때 등록 된 정보를 나타내 주는 화면입니다.
- loginFail : 로그인이 실패했을 때 로그인이 실패한 아이디를 나타내 주는 화면입니다.
- loginSuccess : 로그인이 성공했을 때 로그인 된 이름을 나타내 주는 화면입니다.

__C (Controller)__

- DoRegister : POST형식으로 받은 인자 값 으로 Customer객체를 하나 만들어 등록하고 registerSuccess 화면으로 넘어갑니다.
- DoLogin : POST형식으로 받은 인자 값 으로 등록 유무를 확인 한 후 (loginFail / loginSuccess) 화면으로 넘어갑니다.
- CustomerService : 싱글톤으로 만들어진 서비스 객체, 실제적인 고객등록 및 고객등록 유무 등을 확인합니다.

[바로 보러가실께요](https://github.com/gmlakd21c/helloMVC)



