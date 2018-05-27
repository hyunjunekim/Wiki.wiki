#### 2.3.3 transactions (transactions.js)

``` javascript
const Transaction = require('./transaction');
const R = require('ramda');

class Transactions extends Array {
    static fromJson(data) {
        let transactions = new Transactions();
        R.forEach((transaction) => {
            transactions.push(Transaction.fromJson(transaction));
        }, data);
        return transactions;
    }
}

module.exports = Transactions;
```

fromJson 함수를 이용하여 json포멧을 기반으로 transactions 객체를 만든다.

#### 2.3.4 Blockchain (index.js)

코드양이 조금 있다. 함수단위로 쪼게서 보도록 하겠다. 해당 class는 blockchain으로써 operator, miner, node, httpServer에서 사용
된다.

##### 2.3.4.1 constructor(생성자)

``` javascript
// 생성자
constructor(dbName) {
        // 1. block들이 저장돼 있는 db를 읽는다.
        this.blocksDb = new Db('data/' + dbName + '/' +
                               BLOCKCHAIN_FILE, new Blocks());
        // 2. transaction 정보들이 저장돼 있는 db를 읽는다.
        this.transactionsDb = new Db('data/' + dbName + '/' +
                                     TRANSACTIONS_FILE, new Transactions());

        // db에 블록들의 있다면 정보를 얻어 온다.
        this.blocks = this.blocksDb.read(Blocks);
        // transaction들의 정보가 있다면 db에서 읽어 온다.
        this.transactions = this.transactionsDb.read(Transactions);

        // node에서 EventEmitter란 콜백과 비슷하다. 특정 이름이로 이벤트를 만들고
        // 해당 이벤트를 발생시킬 수 있는 도구이다.
        // web에서 'onload', 'onclick'같은게 대표적인 EventEmitter이다.
        this.emitter = new EventEmitter();
        // BlockChain을 초기화 함.
        this.init();
}
```
아래는 초기화 함수이다.
``` javascript
init() {
        // 만약 생성된 블록이 하나도 없다면(db에서 못가져 왔다면)
        // genesis block을 생성하고 db에 작성한다.
        if (this.blocks.length == 0) {
            console.info('Blockchain empty, adding genesis block');
            this.blocks.push(Block.genesis);
            this.blocksDb.write(this.blocks);
        }

        // Blockchain에 기록된 transaction들을 제거한다.
        // 그 이유는 필요없기 때문... transaction을 쌓아놓고 특정시간, 특정양이 쌓였을 때
        // block에 기록하는 작업을 한다. 그것을 mining이라고 할 수있다.
        // bitcoin의 경우 10분에 한번씩 transaction양에 상관없이 block 을 생성한다.
        console.info('Removing transactions that are in the blockchain');
        // 해당 부분은 밑에서 다시 설명하겠다.
        R.forEach(this.removeBlockTransactionsFromTransactions.bind(this),
                  this.blocks);
}
```
여기서 잠깐 JS문법을 잠깐 설명하겠다. (argument) => {} 이것은 function(argument) {} 와 유사하다.
깊게 들어가면 차이가 있지만 말이다.

``` javascript
removeBlockTransactionsFromTransactions(newBlock) {
        this.transactions = R.reject((transaction) => {
            return R.find(R.propEq('id', transaction.id), newBlock.transactions);
        }, this.transactions);
        this.transactionsDb.write(this.transactions);
}
```

##### 2.3.4.2 getAllBlocks() 함수
``` javascript
getAllBlocks() {
// chain 내 모든 블록들을 가져오는 함수
        return this.blocks;
}
```

##### 2.3.4.3 getBlockByIndex() 함수
``` javascript
// 해당 인덱스 번호의 block 정보를 가져옴.
getBlockByIndex(index) {
    // propEq = property equal
    return R.find(R.propEq('index', index), this.blocks);
}
```


##### 2.3.4.4 getBlockByHash() 함수
``` javascript
// hash값을 이용해요 해당 block정보를 chain에서 찾는다.
getBlockByHash(hash) {
   return R.find(R.propEq('hash', hash), this.blocks);
}
```

##### 2.3.4.5 getLastBlock() 함수
``` javascript
// array에서 마지막 불록을 가져온다.
return R.last(this.blocks);
```

##### 2.3.4.6 getDifficulty() 함수 * 중요 * (다른거 정리후 요약)
난이도 조절 : nonce 계산에 있어 중요한 값을 만든다.

``` javascript
getDifficulty(index) {
// 인덱스를 인자로 받으면 해당 인덱스의 난이도를 넘김
// 인덱스가 없으면 blocks 최대길이를 잡고 난이도를 계산
return Math.max(
    Math.floor( BASE_DIFFICULTY / 
      Math.pow(Math.floor(((index || this.blocks.length) + 1)
                   / EVERY_X_BLOCKS) + 1, POW_CURVE)), 0);
}
```
위 공식을 보도록 하자.

BASE_DIFFICULTY = 9007199254740991

>https://en.bitcoin.it/wiki/Difficulty

>https://github.com/hyunjunekim/Wiki/wiki/Difficulty

DIFFICULTY = BASE_DIFFICULTY / ((BLOCK_LENGTH + 1 / 5) ^ 5)

##### 2.3.4.7 getAllTransactions() 함수

``` javascript
getAllTransactions() {
    // blockchain에 처리가 안된 transaction들을 가지고 옴.
    return this.transactions;
}
```

##### 2.3.4.8 getTransactionById() 함수

``` javascript
getTransactionById(id) {
    // transacion의 id를 이용하여 transaction을 가져옴
    // id값을 random한 hash값이다.
    return R.find(R.propEq('id', id), this.transactions);
}
```

##### 2.3.4.9 getTransactionFromBlocks() 함수

``` javascript
getTransactionFromBlocks(transactionId) {
    // transaction id를 이용해서 block안에 있는 transaction을 찾아옴.
    return R.find(R.compose(R.find(R.propEq('id', transactionId)),
                                   R.prop('transactions')), this.blocks);
}
```
