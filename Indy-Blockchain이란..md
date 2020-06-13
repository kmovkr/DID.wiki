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





