## Peer to Peer 메시징

에리스 에이전트의 중요 기능중 하나는 피어투 피어 즉 P2P메시징이다. 에이전트간 메시지를 보내고 받고 하는 상호작용인데 이러한 상호작용은 간단하게는 단순한 텍스트 메시지를 주고받는 것부터 시작하여, 좀 더 복잡한 경우는 신원발급을 요청하거나 신원을 제출(presenting)하는 경우도 포함된다.

메시지의 교환과 보다 고차원적 트랜잭션을 성공시키기 위하여 메시지를 사용하는 것을 가능하게 하는것은 참여자가 이미 정해진 방식대로 상호작용하는것을 필요로 한다. 서로 상호 동의한 프로토콜에 의하여 통신하여야 한다. 메시징 프로토콜의 경우 사람의프로토콜과 크게 다르지 않다. 

Aries의 경우는 기본적으로 두가지 레벨의 메시지 프로토콜이 있다. 일단 두가지 모두 DID를 교환하기때문에 기본적으로 DIDComm이라 불리운다. 

저차원 메시징은 DIDComm envelop protocol이라 불리운다. 메시지가 교환되는방식인데 메시지의 내용관은 상관없이 무관하게 사용된다. envelop프로토콜은 우편서비스라고 생각하면쉽다. 편지를 쓰고 편지봉투에 넣는것처럼 편지봉투에 상대편주소를 적고 보내면 짜란 상대편한테 가게된다. 역시 우편서비스처럼 사용하는것은 간단하지만 그 내부는 복잡하게 돌아간다.

고차원 메시징은 DIDComm content protocol이라 불리운다. 몇백개의 프로토콜이 정의되어있어 앞뒤로 왔다 갔다하면서 특정한 목적을 이루기 위하여 메시지들이 교환된다. 가장 간단한 예시는 하나의 에이전트가 다른에이전트에게 텍스트메시지를 보내는것이다. ex) 안녕하세요? 같은 . 보다 복잡한 프로토콜은 indy 스타일의 신원을 발급하는것이다. 이 과정은 최소한 3개의 메시지가 오가야 한다. offer가 있고, 그다음에 request, issue가 이어진다. 이러한 메시지들의 세트들, 그리고 참여자의 역할들 추가로 약간의 확인과 에러처리등이 DIDComm content protocol을 정의한다.

DIDComm envelop protocol로 우리는 내용을 신경쓰지 않아도 되며, DIDComm content protocol로 반대로 메시지 도착여부는 신경쓰지 않으며 컨텐트를 어떻게 보내는지에 대해서만 신경쓴다. (즉 담당하는부분이 명확히 구별)


## Aries Messaging 
 앞으로 우리는 간단하게 두개의 Aries 에이전트간의 메시지 과정을 확인 할 것. 커넥션을 만들고 그 커넥션을 이용하여 VC를 issuer가 만들어서 holder에게 전하는 내용입니다. 일단 2개의 에이전트가 배포되어있다고 가정하고 시작하며, 각각은 서로를 모르는 상태입니다. 그 두 에이전트는 서로 연결하기를 원하는 상태이고. 한명은 기업이고 한명은 일반사용자 , 혹은 둘다 일반사용자 일 수도 있습니다.

## Establishing a connection

### Invitation

일단 에이전트들은 프로토콜 초기에 신뢰할만한 기존 통신방식이 없는 상태이기 때문에 그들은 Out of band(Non-DIDcomm) 메커니즘을 사용하여 처음으로 통신하여야한다. 가장 보편적인 방법은 한 에이전트가 다른에이전트에게 QR코드를 보여주는것이다. QR코드는 문자열 형태의 데이터로 변환된다. 물론 QR코드뿐만아니라, 이메일, 링크, 종이에 써서 등등 의 방법으로 전달 될 수 있다. 어떠한 방법이라도 Text를 상대편에게 보낼 수 있으면된다.

초대는 암호화 되지 않은 그냥 텍스트이며 json포맷으로 되어있다. 보낸사람의 Unique Identifier가 들어있으며 DIDDoc안에 있는 유사한 데이터가 있다(pub key 와 service endpoint) 이것이 초대자가 초대 받는 사람에데 Hey connect with me 라구 초대를 보내는것이다. 기본적으로 암호화를 하지않는 이유는 초대받는사람의 pub key를 모르니 암호화 할 수가 없다.

### The Connection Request

일단 초대가 도착하면 , 초대받은 사람은 초대장 안에 있는 공개키와 서비스엔드포인트를 이용하여 안전하게 암호화 된 메시지를 초대하는 사람에게 전달 할 수 있다. 그 과정은 다음과 같다: 만약 초대받은사람이 초대에 응하기를 원한다면, 초대받은사람은 해당 관계에 대한 새로운 DID와 DIDDoc을 만들고 이것을 connection-request content protocol메시지에 넣는다. 추가적으로 초대받은사람의 DID와 DIDDoc도 넣는다. DIDComm Envelop프로토콜로 메시지를 담아 초대한사람의 공개키를 암호화하여 서비스 엔드포인트로 보낸다.


### The Connection Response

서비스 엔드포인트에서 메시지를 수신하는 호출자는 초청인으로부터 메시지를 수신하고 이를 해독하여 연결 요청 메시지를 찾는다. 메시지의 초대 식별자는 호출자에게 이 메시지를 연결할 초대장을 알려준다. 또한 연결 레코드를 만들어 초청인의 DID 및 DIDDoc에 저장한다. 그런 다음 DID 및 DIDDOC를 생성하고 이를 연결 레코드에 저장한 후 데이터를 연결-응답 콘텐츠 프로토콜 메시지로 패키지한다. 그 메시지는 (DIDComm 봉투 프로토콜을 사용하여) 포장되어 초대받은 사람에게 보내진다.

### The Connection Established

초대받은사람이 연결 메시지를 받으면 초대한 사람의 agent의 DID와 DIDDoc을 연결 기록(connection record)에 저장한다. 그리고 연결이 성사된다.
이 두 에이전트는 보안상 안전하며 프라이빗한 End to End 암호화된 메시지 채널을 통하여 연결된다. 물론 이것이 큰 부분을 차지하지만 아직 각 에이전트들은 상대방해대해서 DID정도밖에 모르는 상황이다. 그래서 이 과정 뒤에 proof들이 교환된다.

물론 디테일을 꽤 생략했지만 이는 연결이 맺어지는 방법과 content protocol이 작동하는 방식을 보여준다.
 - 다른 역할을 가진 집단 ex) 초대한사람, 초대받는사람 등
 - 연속적인 메시지 타입들의 종류 ex) invitation, request, response
 - 메시지 타입에 있어야하는 데이터들 ex) DID, DIDDoc, ID
 - 메지시는 비동기적으로 전송되며, 그렇기 떄문에 메시지를 보내고 보낸사람은 response를 기다릴 필요가 없다. response는 새로운 메시지로 돌아온다. 그렇기때문에 http protocol과 다르다. (http 는 request-reponse쌍의 synchronous protocol)

이러한 DID exchange라고 불리는 프로토콜이 Aries Request for Change repository(RFC)에 문서화 되어있다. 왜냐하면 이러한 프로토콜의 기초덕분에 복잡한 Aries protocol을 만들 때 디테일들이 생략될 수 있다.

### 신원 발급 프로토콜 (Issue Credential Protocol)

개념을 보다 구체화하기 위하여 이슈 발급과정을 볼것이다. 디테일들은 뒤로하고 일단 기본적인 개요만 보자면
이 프로토콜에서는
 - 2개의 참여자가있다 - Issuer, Holder
 - 4개의 메시지 종류 (propose, offer, request,issue)
 - 4개의 상태(proposed, offered requested, issued)

처음엔 먼저 두개의 에이전트가 서로 연결을 맺는다 그리고 Indy 신원을 발급하기 위해서는 최소 3개의 스텝 프로토콜이 필요하다.

 -  issuer는 holder에게 offer메시지를 보낸다.
 - Holder는 response로 Issuer에게 Request 메시지를 보낸다.
 - Issuer는 holder에게 VC를 포함한 Issue메시지를 보낸다.

먼저 우리는 프로토콜이 다른(Indy말고 나머지들) VC도 지원하기를 바라기 떄문에 이 순서가 무조건적인것은 아니다. 어떤 VC의 구현체는 offer가 없을수도 있다. 따라서 Request와 Issue로만 끝날 수도 있다. 

propose메시지의 경우는 선택적인것인데 2가지 목적에서 사용 될 수 있다. 첫번째로 홀더는 propose메시지를 프로토콜을 시작하기 위한 메시지로사용할수있다. 단순히 offer를 기다리기보단 말이다. 게다가 propose메시지는 협상을 시작하기 위한 메시지로 사용 될 수도 있다. 만약 Issuer가 특정 타입의 신원에 대한 offer를 준다면, 홀더는 response를 Request로 하기보다는 다시 propose로 내가 원하는 credential은 이거야 라고 말 할 수 있다.

물론 상황이 잘 안풀릴 수도 있다. 어떠한 프로토콜도 실행하는데 문제가 생길수 있으며, problem report 메시지는 언제든 사용되어서 프로토콜에 문제가 있는경우 알려주도록 사용 될 수 있다.



## Envelop 프로토콜 실습

https://github.com/cloudcompass/ToIPLabs/blob/master/docs/LFS172x/aries-messages-lab.md


## 그외 프로토콜들

The [Hyperledger Aries RFCS codes repository](https://github.com/hyperledger/aries-rfcs) 는 DIDComm Protocol이 어떻게 이루어져야 하는지에 대한 세부사항을 적는곳인데 점점 크고있다. 이 레포지토리는 Aries를 처음 접하는 사람한테 좀 과할 수 있긴하다. 많은 프로토콜들이 제안되고 실제로 보여지고 받아들여지고 사용되며 그리고 폐기되기도 한다.
만약 당신이 protocol들에 대해 공부하고있다면 Aries에 어떤 protocol이 들어갔는지 보면 좋을것이다. 예를들어 [Aries 의 RFCs 지원 in Aries-cloudagent-python](https://github.com/hyperledger/aries-cloudagent-python/blob/master/SupportedRFCs.md) 같은 것.
