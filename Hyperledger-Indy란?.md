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

### Indy Ledger Client
  - 인디 sdk의 중심에는 네트워크와 통신하는게 있는데 어떤 통신이든 4개의 프로세스를 거친다.
1. 앱이 보낼 데이터를 메시지로 준비 
2. 만약 보낼 메시지를 써야하는 작업이라면, 앱은 암호학적 함수를 이용하여 메시지에 목적에 맞는 사인을 한다. 이것은 레저에 쓸 권한에 대한 파악을 위한 것이며, 만약 쓸 권한이 없다면 다른 누군가가 대신 싸인을 해줄수 있는 권한이 있는 사람이 endorser고, 이 endorser가 대신 사인하게 한다.
## Indy-node
** the blockchain/DLT component of Indy**
