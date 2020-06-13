# 하이퍼레저 에리스란?
## 개요
 - indy-sdk 같은 소프트웨어로 Agents간(identity 교환을 하는주체들, ex 핸드폰, verifier의 서버, issuer의 서버 등)의 통신을 지원하는 라이브버리.
 - 2018년까지는 indy프로젝트 위에 인디 에이전트들간의 통신만 지원하는것을 만드려 했지만 Indy Agents Working Group이라는것이 생기면서 standard protocol을 만들었다. 2019년 미국 유타주에서 Connect-a-thon이 열릴 때 이러한 프로토콜에 대한 의논을 하였고 결국 Aries프로젝트로 진행되게 되었다.
 - 즉 Aries는 인디 뿐만이 아니라 다른 Agents간의 통신까지 지원하는 Agent building 툴킷이다.
 - Aries는 기본적으로 verifiable (digital) credentials을 만들고 전송하고 저장하는 내용을 담고있다.
 - 코어부분에는 agents간의 통신을 보안된 메시지앱처럼 정보교환을 하는 코드들이 담겨있다.
 - 즉 이렇게 표준화된 메시지 채널을 사용하기때문에 VC(verifiable credential)가 다른 렛저에 있더라도 교환 될 수 있다.
 - Ursa가 완벽히 분리된것과는 다르게 Aries는 Indy에서 부분부분 동일작동을 하는 코드가 남아있기도하고 분리되기도한다. 예를들어 저장같은경우는 Aries로 완벽히 이동하고 ledger interaction은 Indy에 남았지만 ,  둘다 있거나 어중간한경우도 꽤 있다. Aries agents는 애초에 indy agent를 기반으로 시작했고, 이제는 새로운 목표를 향해 진화하는중이다.

### All About Message Protocols

Aries에서 메시징은 몇개의 개념적 레이어로 정의됩니다. 제일 아랫부분에는 한 에이전트가 데이터 덩어리를 다른에이전트로 보내고 다른 에이전트는 받고 그것을 이해하는 것입니다. 그 다음 레이어에는 에이전트간의 통신을 하는겁니다. 메시지를교환하고 공통의 작업을 하는것. 메시지 프로토콜도 사람의 프로토콜과 다르지 않습니다. 예를들어 레스토랑에 밥먹으러가는것도 프로토콜입니다. 게스트와 레스토랑 직원이 시퀀스에 따라 이야길를 주고받는것과 같습니다. 인사를 하고 좌석을 안내받는다던가 등등 말입니다.

Aries는 이 두가지 레이어단계 모두에서 메시징을 지원합니다. 이후 DIDComm(DID communication)protocol 즉 envelops라는 에이전트간 주소를 설정하고 메시지를 보내는 것과 task를 완수하기 위하여 content protocol이라는 특정 데이터를 주고받는 내용에 대하여 다룰것이다. 이름에서 유추 가능하듯이 DIDComm의경우는 DIDs데이터(pub keys and service endpoint) 들을 이용한 보안방식으로 메시지와 주소를 각각 안전하게 사용한다. 


### Interoperability
Aries의 사실상 목적이라고 해도 과언이 아니다. Aries는 DID와 VC를 다루는데 , VC의 목적은 다른 implimentation들과도 통신이 되어야 하는것임. 물론 모든 구현방식이 다 살아남지는 못하겠지만 살아남는 몇몇의 구현체들과 서로 통신이 가능해야하고 Aries 아키텍쳐는 이러한 다른 구현체들이 Indy 혹은 다른 DID, VC들과 서로 엮일 수 있는 지에 대한 프로젝트이다. 그래서 오픈소스로 진행되며 여러 개발자들이 모일수록 유용하겠다.

### Portability
유용한 데이터들은 잃어버리기 싫다. 보관이 중요 Aries의 중요 부분은 storage 에 관한것인데, 이것은 data를 저장하고 이 데이터를 어떻게 export(내보낼) 할 것인지 그리고 어떻게 import 할 것인지(손실없이) 에 대한 내용이다. 