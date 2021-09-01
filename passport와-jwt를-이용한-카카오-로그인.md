# passport와 jwt를 이용한 카카오 로그인

passport 모듈은 정말 많은 strategy가 있다. 다만 그 모든 strategy가 전부 질 좋은 코드로 보이지는 않는다.
현재 local 로그인을 jwt로 도입한 우리 프로젝트에서의 문제는, passport 모듈은 기본적으로 session을 기반으로 동작한다는 것이다.
jwt를 cookie로 넘겨주는 방식과 passport의 session을 비활성화 시킨 후 연결시켜야했다.
그래서 passport-jwt strategy를 사용해야 할까 생각했지만 우리의 인증 방식이 비교적 단순해서 그렇게 하지 않았다.

done 함수는 우리 원하는 값을 넘겨주면 그것이 session에 자동적으로 등록되는 함수다.
하지만 session 옵션을 꺼두게 되면 done 함수는 더 이상 그렇게 동작하지 않는다.

passport의 session 옵션을 false로 두고, done으로 받은 유저 정보는 약속된 다음 라우터에 req로 넘겨준다.

MVC 아키텍처로 코드를 분리하는 것에 확실한 이점이 느껴진다.
리팩토링 과정에서 카카오 로그인에 대한 controller를 만들고 userRouter에 연결시켰다.

`userRouter.get('/kakao/login', kakao.loginPage);`
로그인 페이지는 카카오에서 제공합니다.
`userRouter.get('/kakao/login/callback', kakao.callback, kakao.loginSuccess);`
카카오 개발자 페이지에 등록한 콜백주소에 passport에서 제공하는 함수를 session 옵션을 false로 설정하고 등록해줍니다.

loginSuccess라우터에서 jwt 토큰을 발급합니다.




