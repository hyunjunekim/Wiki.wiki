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
block chain 코드는 ./lib/blockchain 폴더안에 존재한다.
여러가지 폴더가 존재하며 'block'과 'transaction'이 가장 중요한 단위로 보여진다.

첫번째로 block.js를 살펴보도록 하겠다.
#### 2.3.1 block
``` javascript
{ // Block
    "index": 0, // (first block: 0)
    "previousHash": "0", // (hash of previous block, first block is 0) (64 bytes)
    "timestamp": 1465154705, // number of seconds since January 1, 1970
    "nonce": 0, // nonce used to identify the proof-of-work step.
    "transactions": [ // list of transactions inside the block
        { // transaction 0
            "id": "63ec3ac02f...8d5ebc6dba", // random id (64 bytes)
            "hash": "563b8aa350...3eecfbd26b", // hash taken from the contents of the transaction: sha256 (id + data) (64 bytes)
            "type": "regular", // transaction type (regular, fee, reward)
            "data": {
                "inputs": [], // list of input transactions
                "outputs": [] // list of output transactions
            }
        }
    ],
    "hash": "c4e0b8df46...199754d1ed" // hash taken from the contents of the block: sha256 (index + previousHash + timestamp + nonce + transactions) (64 bytes)
}
```
naive coin은 위와같은 'block'의 형태를 가지고 있다.
위의 주석을 보면 대충 어떤 구조인지는 파악이 가능하다.

``` javascript
class Block {
    toHash() {
        // INFO: There are different implementations of the hash algorithm, for example: https://en.bitcoin.it/wiki/Hashcash
        return CryptoUtil.hash(this.index + this.previousHash +
               this.timestamp + JSON.stringify(this.transactions) +
               this.nonce);
    }

    getDifficulty() {
        // 14 is the maximum precision length supported by javascript
        return parseInt(this.hash.substring(0, 14), 16);
    }

    static get genesis() {
        // The genesis block is fixed
        return Block.fromJson(Config.genesisBlock);
    }

    static fromJson(data) {
        let block = new Block();
        R.forEachObjIndexed((value, key) => {
            if (key == 'transactions' && value) {
                block[key] = Transactions.fromJson(value);
            } else {
                block[key] = value;
            }
        }, data);

        block.hash = block.toHash();
        return block;
    }

}

module.exports = Block;
```

위의 코드를 함수 레벨에서 분석하고자 한다. 위 코드는 block의 class이다.

toHash() : index, previousHash, timestamp, transactions, nonce 다음과 같은 5개의 정보를 이용하여 해당 블록의 hash를 만든다.
물로 hash값을 만들 때, sha256알고리즘을 이용하여 만든다.

getDifficulty() : 해당 블록의 난이도를 가져오는 함수

genesis() : 최초의 블록의 정보를 가져오는 함수. 해당 정보는 config.js에 존재함.

fromJson() : 블록을 생성하는 함수. json format을 이용하여 block 객체를 생성함.

#### 2.3.2 blocks

다음으로 blocks.js를 분석하고자 한다.

``` javascript
const Block = require('./block');
const R = require('ramda');

class Blocks extends Array {
    static fromJson(data) {
        let blocks = new Blocks();
        R.forEach((block) => { blocks.push(Block.fromJson(block)); }, data);
        return blocks;
    }
}

module.exports = Blocks;
```
Blocks는 Array를 상속받은 객체이다.

fromJson() : 해당 함수를 이용하여 blocks를 생선한다.


#### 2.3.3 transaction (transaction.js)

transaction 구조는 아래와 같다. 해당 정보는 block의 transactions 값으로 저장되게 된다.
``` javascript
{ // Transaction
    "id": "84286bba8d...7477efdae1", // random id (64 bytes)
    "hash": "f697d4ae63...c1e85f0ac3",
    // hash taken from the contents of the transaction: sha256 (id + data) (64 bytes)
    "type": "regular", // transaction type (regular, fee, reward)
    "data": {
        "inputs": [ // Transaction inputs
            {
                "transaction": "9e765ad30c...e908b32f0c",
                // transaction hash taken from a previous unspent transaction output (64 bytes)
                "index": "0",
                // index of the transaction taken from a previous unspent transaction output
                "amount": 5000000000,
                // amount of satoshis
                "address": "dda3ce5aa5...b409bf3fdc",
                // from address (64 bytes)
                "signature": "27d911cac0...6486adbf05"
                // transaction input hash: sha256 (transaction + index + amount + address) signed
                // with owner address's secret key (128 bytes)
            }
        ],
        "outputs": [ // Transaction outputs
            {
                "amount": 10000, // amount of satoshis
                "address": "4f8293356d...b53e8c5b25" // to address (64 bytes)
            },
            {
                "amount": 4999989999, // amount of satoshis
                "address": "dda3ce5aa5...b409bf3fdc" // change address (64 bytes)
            }
        ]
    }
}
```

id : 임의의 값이 들어가게 된다.

hash : sha256(id + type + data)

type : regular, fee 그리고 reward로 구선된다.

data : input과 output데이터 2가지로 나누어 진다.

코드를 보면 총 3가지 함수가 존재한다. toHash, check 그리고 fromJson이다.

``` javascript
toHash() {
        return CryptoUtil.hash(this.id + this.type + JSON.stringify(this.data));
}
```

toHash() : 위에 언급한 것과 같이 id + type + data를 이용하여 hash값을 생성한다.

``` javascript
    check() {
        // Check if the transaction hash is correct
        let isTransactionHashValid = this.hash == this.toHash();

        if (!isTransactionHashValid) {
            // error
        }

        // Check if the signature of all input transactions are correct
        // (transaction data is signed by the public key of the address)
        R.map((txInput) => {
            let txInputHash = CryptoUtil.hash({
                transaction: txInput.transaction,
                index: txInput.index,
                address: txInput.address
            });
            let isValidSignature =
                CryptoEdDSAUtil.verifySignature(txInput.address, txInput.signature, txInputHash);

            if (!isValidSignature) {
                // error
            }
        }, this.data.inputs);


        if (this.type == 'regular') {
            // Check if the sum of input transactions are greater than output transactions,
            // it needs to leave some room for the transaction fee
            let sumOfInputsAmount =
                R.sum(R.map(R.prop('amount'), this.data.inputs));
            let sumOfOutputsAmount =
                R.sum(R.map(R.prop('amount'), this.data.outputs));

            let isInputsAmountGreaterOrEqualThanOutputsAmount =
                R.gte(sumOfInputsAmount, sumOfOutputsAmount);

            if (!isInputsAmountGreaterOrEqualThanOutputsAmount) {
                // error
            }

            // 1 because the fee is 1 satoshi per transaction
            let isEnoughFee = (sumOfInputsAmount - sumOfOutputsAmount) >= Config.FEE_PER_TRANSACTION;

            if (!isEnoughFee) {
                // error
            }
        }

        return true;
    }
```

check() : 약간 복잡한 함수이다. 라인 by 라인으로 살펴보도록 하겠다.

``` javascript
        let isTransactionHashValid = this.hash == this.toHash();

        if (!isTransactionHashValid) {
            // error
        }
```
위 코드는 해당 transaction의 hash값이 일치하는지 확인 함.

``` javascript
        R.map((txInput) => {
            let txInputHash = CryptoUtil.hash({
                transaction: txInput.transaction,
                index: txInput.index,
                address: txInput.address
            });
            let isValidSignature =
                CryptoEdDSAUtil.verifySignature(txInput.address, txInput.signature, txInputHash);

            if (!isValidSignature) {
                // error
            }
        }, this.data.inputs);
```
위 코드는 input에 있는 값을의 signature가 유효한지 확인함.
signature가 유효한지 확인하는 함수는 'verifysignature'함수 이다.

``` javascript
    static verifySignature(publicKey, signature, messageHash) {
        // 1. public key(지갑의 address)를 16진수로 변환
        let key = ec.keyFromPublic(publicKey, 'hex');
        // 2. public key를 조합하여 signature와 messageHash값이 유효한지 확인함.
        // 3. public key를 가지고 signature의 암호를 풀었을 때 messageHash값과 동일한지
        // check 한다.
        let verified = key.verify(messageHash, signature);
        console.debug(`Verified: ${verified}`);
        return verified;
    }
```
publickey : 지갑의 address

signature : public key( sha256(transaction + index + address) )

messageHash : sha256 (transaction + index + address)

``` javascript
        if (this.type == 'regular') {
            // Check if the sum of input transactions are greater than output transactions,
            // it needs to leave some room for the transaction fee
            let sumOfInputsAmount =
                R.sum(R.map(R.prop('amount'), this.data.inputs));
            let sumOfOutputsAmount =
                R.sum(R.map(R.prop('amount'), this.data.outputs));

            let isInputsAmountGreaterOrEqualThanOutputsAmount =
                R.gte(sumOfInputsAmount, sumOfOutputsAmount);

            if (!isInputsAmountGreaterOrEqualThanOutputsAmount) {
                // error
            }

            // 1 because the fee is 1 satoshi per transaction
            let isEnoughFee = (sumOfInputsAmount - sumOfOutputsAmount) >= Config.FEE_PER_TRANSACTION;

            if (!isEnoughFee) {
                // error
            }
        }
```
해당 transaction의 코인의 양이 유효한지 확인한다. 해당 fee들은 node(채굴자)들이 나누어 갖는다.

``` javascript
        if (this.type == 'regular') {
            // Check if the sum of input transactions are greater than output transactions,
            // it needs to leave some room for the transaction fee
            // Input 코인수를 합함
            let sumOfInputsAmount =
                R.sum(R.map(R.prop('amount'), this.data.inputs));
            // Ouput 코인수를 합함
            let sumOfOutputsAmount =
                R.sum(R.map(R.prop('amount'), this.data.outputs));

            let isInputsAmountGreaterOrEqualThanOutputsAmount =
                R.gte(sumOfInputsAmount, sumOfOutputsAmount);
            // Input >= out 양이 아니라면 에러 발생
            if (!isInputsAmountGreaterOrEqualThanOutputsAmount) {
                // error
            }

            // 1 because the fee is 1 satoshi per transaction
            // Input양과 Ouput양의 차가 수수료보다 작다면 에러 발생
            let isEnoughFee = (sumOfInputsAmount - sumOfOutputsAmount) >= Config.FEE_PER_TRANSACTION;

            if (!isEnoughFee) {
                // error
            }
        }
```
주석에 설명해 놓겠다.

마지막으로 transaction을 생성하는 함수이다. 해당 함수는 json을 입력받아 transanction 객체를 만든다.
``` javascript
    static fromJson(data) {
        let transaction = new Transaction();
        R.forEachObjIndexed((value, key) => { transaction[key] = value; }, data);
        transaction.hash = transaction.toHash();
        return transaction;
    }
```
Naive coin의 구조 - 2에서 계속
#### 2.3.3 transactions (transactions.js)

