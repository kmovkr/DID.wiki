## Indy Blockchain

### 개요
통상 블록체인이라하면, 체인이 어떻게 사용되는지가 더 중요(ex. contract 등) 하지만 Indy의 경우는 블록체인보다는 Agents간의 상호작용이 더 중요하다. 인디 블록체인은 ToIP(Trust over Internet Protocol)를 가능케 해주는것이지 실제로 앱을 만들때는 agents에 더 집중하게된다. Agents간의 관계라던지 그 agents들이 갖는 entity들에 대한 권한이라던지 말이다.
블록체인은 이러한 과정 뒤에 숨겨져있다. 실제로 잘 보여지던 그렇지 않던 인디 블록체인의 기능에 대해서는 한번 짚어볼 필요가 있다.

인디 블록체인도 다른 블록체인 구현체들과 같이 Immutable하다 즉슨 한번 쓴것은 다시 되돌릴 수 없다는 것이다. 다만 인디는 신원에 대해서만 집중하기때문에 asset 거래에 대해서는 지원하지 않는다. 역시나 smart contract도 마찬가지다. 해당 기능들이 모두 빠진 ledger이다. 클라이언트 앱의 경우에는 ledger에 transaction을 쓸때 권한이 필요하다. 내 DIDDoc은 나만 업데이트 가능해야하지 않겠나?


### Indy의 타입

블록체인은 크게 3개로 분류할 수 있다.

| |Permissionless|Permissioned|
|---|---|---|
|**Public**|Bitcoin,Ethereum|Hyperledger Indy|
|**Private**|N/A|Hyperledger Fabric, Corda|

인디는 위 표에서 볼 수 있듯이 누구나 볼 수 있지만 쓰는 권한이 제한된 체인이다. Steward라 불리우는 쓸 수 있는 권한이 있는사람들만 validation 과정에 참가 할 수 있다. 물론 인디가 public하게 구현되긴 하였지만 private하게도 당연히 쓸 수 있다.

인디가 Public이면서 생기는 제약이 꽤크다 .어떠한 데이터가 인디 위에 올라 갈 수 있을지 심각하게 고민해야한다. public data만 올라가야하고 암호화가 된다고 하더라도 다른 public하지 않은 데이터는 올라가면 안된다. 암호화를 하면 올려도 될것같은데 왜 안되는가? 비밀키를 가진 사람만 데이터를 볼 수 있음에도 불구하고 인디에 public이외의 데이터를 못올리는이유는 암호학의 발전때문이다. 인디는 몇 세대간 지속되게 개발되었는데 암호학이 발달하여 만약 나중에 풀수 있게 된다면 문제가 되지않겠는가? 그래서 indy에는 private데이터는 올리지 않는다. 

### Consensus(합의)는 어떻게 도출되는가?

모든 블럭체인에는 다음 블럭을 체인에 더하기 위하여 합의 알고리즘이 필요하다. 인디는 Plenum이라는 구현체를 사용하는데 이는 BFT알고리즘을 사용한 것이다. BFT알고리즘은 많은 노드들이 상태 불능에서도 합의에 이를 수 있게 하는 알고리즘이다.
특별히 인디의 경우 f nodes out of 3f+1 만 확보되어도 정상적으로 작동 할 수 있다. Plenum 구현체의 퍼포먼스는 다른 BFT기반 알고리즘 구현체보다 노드상태이상으로 인한 상황에서 덜 감소한다. 인디의 합의 알고리즘의 바탕에는 안전하고 견고한 메시지 시스템이 있다(multi signature schema를 포함한) , Plenum알고리즘 구현은 충분히 분리해서 쓸만하여 Hyperledger Indy에서 분리되어 관리되고, 타 블럭체인에서도 사용된다.

인디는 stewards의 성장에도 기여했다. 노드로 구성된 허용된 네트워크는 검증 프로세스에 참여한다. 인디는 public이기 때문에 특정 위치에서 여러개의 접근 가능한 노드가 있을것이다. 검증 프로세스의 경우 장애에 대응 할 수 있도록 충분히 견고하여야한다. 다만 너무 많은수의 steward는 성능저하를 일으 킬 수 있다. 25개의 노드가 가장 최적이라 보여진다. 100s transactions p/s 수준으로 가져갈 수 있다.

만약 Steward수가 너무많으면 어떻게하는가? 그렇다면 Validator Node와 Viewer(reader)노드로 나누면된다. 

### Sovrin 재단
global 비영리 재단으로 Indy를 만들었으며 실제로 코드를 노드에 돌리고있다. Sovrin재단의 목적을 이해하기 위해선 DNS시스템이라 생각하면 쉽다.
Sovrin 은 BLT로 구성되는데 샌드위치말고.. 비지니스 법률 기술 파트로 구성되어있다.
비지니스는 sovrin governance framekwork, 법률은 legl aggrements signed by sovrin network participants, 기술은 underlying software of sovrin network(indy)

법률과 기술은 신뢰 할 수 있는 네트워크를 구성하려면 당연하다. 그런데 비지니즈에서 governance는 무엇인가?

### Sovrin 거버넌스 프레임워크
Governance Framework(GF or trust frameworks) 는 디지털 신원사회에서는 꽤 흔하다. 보통 실행 규칙 , 운영정책 등으로 표현된며 어떻게 여러 부문의 시스템들이 공통적인 transaction의 방식으로 다른 부문의 시스템과 연결하는지 정의 되어 있으며 이것을 어떻게 지속적이고 예측가능한 방법으로 실행하는지에 대한 내용이다.
예를들어 신용카드 네트워크가있다. 

거버넌스 프레임워크는 조직이 비지니스 그리고/또는 기술적 과정이 다른  조직에 의하여 수행되기를 기대하는 것이다. 많은 사례에서 볼 수 있듯이 trust framework는 일단 작동한다는점과 그리고 확장 할 수 있다는점이다. 크레딧카드 시스템, 전자 지불시스템 등... 이러한 모든것들은 연관이있는 세부사항과 규칙 그리고 동의등에 의존한다.

신원 거버넌스 프레임워크는 조직간 신원을 다루거나, 인증하거나, 권한을 줄때의 상호작용 방식을 정의한다. Sovrin거버넌스 프레임워크의 경우 Sovrin 네트워크 내부의 룰을 정의하는데 Sovrin내에서는 예를들어 Steward는 어떻게 운영되어야하는가 - endorses, transaction authors, readers 등등. Sovrin은 일반적인 내용들을 정의해서 다른 분야에서도 기반으로 쓰일 수 있도록 하였다. 어떤 Credential schema를 사용할건지, 신원을 발급할 때 어떤 프로세스를 신원 발급자가 거쳐야 하는지 등등 말이다. 어떻게 신원이 발급되는지를 알아야 그 신원을 믿을 수 있게된다.


