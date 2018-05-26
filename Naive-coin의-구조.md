참고자료 : https://github.com/conradoqg/naivecoin

## 1 컴포넌트

HTTPServer : blockchain, operator, Node, Miner에 접근하기 위한 API 제공
(naviecoin/lib/httpServer)

Node : peer들 (naviecoin/lib/node)

Blockchain : 말그대로 blockchain
(naviecoin/lib/blockchain)

Operator : 지갑 관리해주는 컴포넌트
(naviecoin/lib/operator)

Miner : 새로운 block을 검증해주는 컴포넌트
(naviecoin/lib/miner)

## 2 code 분석

### 2.1 naivecoin 함수 호출
도입부분 : naivecoin/bin/naivecoin.js

naivecoin함수를 호출함, 다음과 같은 arguments를 넘김 (host, port, peer들, 로그레벨, 이름)

naivecoin(argv.host, argv.port, argv.peers, argv.logLevel, argv.name);

함수 내부는 naivecoin/lib/naivecoin.js 내에 존재 함. 해당함수 내에서 blockchin, operator, miner, node, httpServer를 생성 함.

### 2.2 naivecoin 함수 호출 이후

``` javascript
const a = 1;
```