## Intro

앱을 만드는 방법은 두가지가있다.
 - Agent Framework Model
 - Cloud Agent Model


## Agent Framework Model

Agent framework는 당신의 어플리케이션을 콘트롤러를 통해 만들 수 있게 해준다. Aries 에이전트가 콘트롤러에 라이브러리로써 포함되어있다. 콘트롤러는 해당 라이브러리를 이용해서 에이전트를 당신이 원하는 방향으로 사용 될 수 있게 해준다.
프레임워크를 이용하면 당신은 언어종속적이 된다. 2019년 가을기준으로 .NET , GoLang 이 있다. java와 javascript는 진행중이다.


## Cloud Agent Model(우리가 사용 할 것)

클라우드 에이전트 모델은 python으로 작성되어있고 콘트롤러(우리가 작성할 백엔드, 프론트엔드)와 분리가 되어있다. 콘트롤러와 클라우드에이전트는 http 통신을 이용한다. 컨트롤러는 이벤트가 발생하면 webhook notification을 agent로부터 받는다 그리고 만들어 놓은 http api를 통하여 해당 이벤트에 반응하게 된다. 이러한 방식을 통하면 컨트롤러는 일반적인 웹 앱과 비슷하게 구성 할 수 있다, 리퀘스트를 받고, http 리스폰스를 돌려주는 구조말이다. 물론 클라우드 에이전트가 파이썬으로 쓰여져있지만, 큰트롤러는 완벽히 분리되어있기 때문에 아무 언어나 사용해도 상관이없다. 

## 장단점
모바일이 아닌 앱을 만드는경우에는 cloud agent를 사용하면 기존 시스템과 통합이 쉽다. 다만 앱 자체로 구동되기를 원한다면  고민이 될 것이다.

만약 모바일에이전트를 만든다면 Aries framework 인 .NET and Xamarin이 가장 최선이다. python은 모바일에서 지원이 안되기 때문에 cloud agent model은 사용이어렵다.

-> Aries Developer 코스에서 더  깊이다룬다.


