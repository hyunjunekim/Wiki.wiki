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
const HttpServer = require('./httpServer');
const Blockchain = require('./blockchain');
const Operator = require('./operator');
const Miner = require('./miner');
const Node = require('./node');

module.exports = function naivecoin(host, port, peers, logLevel, name) {
    host = process.env.HOST || host || 'localhost';
    port = process.env.PORT || process.env.HTTP_PORT || port || 3001;
    peers = (process.env.PEERS ? process.env.PEERS.split(',') : peers || []);
    peers = peers.map((peer) => { return { url: peer }; });
    logLevel = (process.env.LOG_LEVEL ? process.env.LOG_LEVEL : logLevel || 6);    
    name = process.env.NAME || name || '1';

    require('./util/consoleWrapper.js')(name, logLevel);

    console.info(`Starting node ${name}`);

    let blockchain = new Blockchain(name);
    let operator = new Operator(name, blockchain);
    let miner = new Miner(blockchain, logLevel);
    let node = new Node(host, port, peers, blockchain);
    let httpServer = new HttpServer(node, blockchain, operator, miner);

    httpServer.listen(host, port);
};
```

위에 코드와 같이 blockchain 을 생성하는 부분부터 보기로 하겠다.

```javascript
let blockchain = new Blockchain(name);
```

### 2.3 blockchain 코드 분석
