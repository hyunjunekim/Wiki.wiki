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