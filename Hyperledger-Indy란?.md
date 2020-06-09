# Introduction
- 인디는 첫번째 신분(identity)에 포커싱한 블럭체인 프레임워크이다. 
- 신분을 위한 분산장부를 위하여 만들어짐
- 기본적으로 indy-sdk와 indy-node로 구성된다.

## 구성요소
 - ZKP(영지식증명)을 이용한 Verifiable Credential (증명가능한 신원)을 포함
 - 분산된 identifiers
 - Agents를 만드는 SDK
 - public 혹은 permissioned 분산장부를 만드는 구현체들이 포함되어있다.

## Indy-sdk
  
### 개요
**Indy Client(Agent라 불리운다)를 만들 수 있게 도움을 주는 SDK**
 - Agent와 Ledger간의 통신을 돕는 소프트웨어이다.
 - Rust로 C callable한 라이브러리(libindy 라 불린다)를 만들었다 따라서 굳이 모든 언어에 대응하지 않고 C lib을 부를 수 있으면 사용가능하다.(python,c#,JS 등)
 - 혹은 Wrapper가 있어서 조금더 쉽게 사용가능 ex) python, java, c#(.NET)
 - Aries로 분기가 되고있어 어떤 피쳐들은 Indy-sdk에 남은거고 어떤건 Aries로 , 어떤건 둘다 존재할것임.

### Indy Ledger Client ( stay in Indy)
인디 sdk의 중심에는 네트워크와 통신하는게 있는데 어떤 통신이든 4개의 프로세스를 거친다.
1. 앱이 보낼 데이터를 메시지로 준비 
2. 만약 보낼 메시지를 써야하는 작업이라면, 앱은 암호학적 함수를 이용하여 메시지에 목적에 맞는 사인을 한다. 이것은 레저에 쓸 권한에 대한 파악을 위한 것이며, 만약 쓸 권한이 없다면 다른 누군가가 대신 싸인을 해줄수 있는 권한이 있는 사람이 endorser고, 이 endorser가 대신 사인하게 한다.
3. 메시지가 레저로 보내진다.
4. 앱은 레저로부터 결과코드를 그리고 어떤 데이터를 받을떄까지 기다린다. 만약 쓰기가 성공이면 ledger에 순차적으로 쓰여지는 번호를 돌려받을 것이다. 이 번호는 즉시 agent에 쓰여져야한다. 그래야 나중에 다른 작업을 할 때 쓸수가 있다.

많은 트랜잭션은 VC를 교환하는데 사용되며, 또 많은 트랜잭션중 일부분은 렛저가 권한관리를 하는 내용들, verifier를 추가하거나 뺴거나 드등...(추후에 필요)
만약 agent가 레저로부터 특정 데이터를 가져오려면 primary key를 알거나 위 4 번에서 언급된 순차번호를 알아야한다.

재미있는점은 ledger에는 검색기능이 없다는것이다. 애초에 에이전트는 트랜잭션에 대해 알게 구성되어있기때문에 굳이 query기능이 필요없다. 물론 퍼블릭 렛저기 때문에 누구나 읽을 순 있다. 그래서 검색대신 순차로 읽어서 검색하면된다. [IndyScan](https://indyscan.io/home/sovmain) 등 이 이러한 검색을? 지원한다.

Indy-sdk가 Aries로 분기된다고 하여도 ledger interface는 indy-sdk에 남아있을것이다. Verifiable Data Registry(W3C 용어) 인터페이스는 Aries에서 만들어지는데 이것이 Indy Sdk Interface를 호출할것임. 이 VDR interface는 다른 블록체인과도 연결 될 수 있도록 할것임(표준을 추구하는듯)

### Indy Storage ( move to Aries )
인디sdk는 안전한 저장공간에 대한 내용을 포함한다. 보통 신원에 대한정보 - DIDs, private keys, VC, 등등 말이다. 불행히도 초기단계에는 wallet이란 이름으로 사용되었다. 따라서 digital_wallet이라는 상위개념하에 wallet이라는 개념으로 존재한다. Aries에서는 이부분이 Key Management Service(KMS)로 이름이 바뀌어 붙여졌다.
인디 스토리지는 pluggable API 로 구성되어 SQLite를 기본으로 쓰지만 British Columnbia(canada province 정부)에서는 postgreSQL로 만들었다.

인디 스토리지 내부에는 
 - 비밀들 - ledger entries와 VC가 있고
 - 비밀아닌거 - 나머지가 있다.

기본적으로 비밀들을 다룰때는 스토리지 내부에서 코드가 돌아가게 되어있고 비밀키들은 절대로 밖으로 나가지 않는다.

### Verifiable Credential Handling ( move to Aries)

인디 VC handling은 indy-sdk에 현재는 속해있다. 이 코드는 credential들을 발급하는것을 생성하고, verifier들에게 제시하는것을 생성하며, 이렇게 생성된 제시(제안)을 verify하는데 사용된다. 필요에 따라 이 코드는 만약 레저데이터가 이러한 과정에 필요하다면(생성,제시,확인) 레저 데이터를 받는 인터페이스를 사용 할 수 있다.   
아무튼 그런데말입니다. 이 기능이 Aries로 이동됩니다. 

### Wrappers
위에도 언급하였듯이 대부분의 indy-sdk는 Rust로 짜져있어 C-callable하다. 랩퍼는 특정언어에 붙어 보다 쉽게 Rust함수들을 사용할 수 있게 해주는것이다. 
아무튼 Aries로 이동되는 indy-sdk wrapper들도 aries로 이동.

### Tests
indy-sdk는 저장소 업데이트가 있으면 자동으로 테스트를 해주는데 장점은 테스트가 일단 작동하는 코드라 처음본사람한테 인디가 어떻게 돌아가는지 보여주기 쉽다.
그러니까 테스트케이스 공부해라

## Indy-node
** the blockchain/DLT component of Indy**
