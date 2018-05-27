##### 2.3.4.10 checkChain() 함수

``` javascript
// 입력으로 blockchain을 받는다.
// 해당 blockchain이 유효한지를 검사하는 함수
checkChain(blockchainToValidate) {
    // 해당 blockchain의 첫번째 block이 genesis block이 아니면 에러
    if (JSON.stringify(blockchainToValidate[0]) !== JSON.stringify(Block.genesis)) {
        console.error('Genesis block aren\'t the same');
        throw new BlockchainAssertionError('Genesis block aren\'t the same');
    }

    try {
        for (let i = 1; i < blockchainToValidate.length; i++) {
            // checkBlock 함수는 밑에서 설명하겠다.
            // 앞과 뒤의 block을 보고 검사하는 것이라고 생각하고 넘어가자.
            // 2.3.4.14 checkBlock() 함수
            this.checkBlock(blockchainToValidate[i], blockchainToValidate[i - 1]);
        }
    } catch (ex) {
        console.error('Invalid block sequence');
        throw new BlockchainAssertionError('Invalid block sequence', null, ex);
    }
    return true;
}
```

##### 2.3.4.11 replaceChain() 함수
``` javascript
// 입력으로 새로운 block chain을 받는다.
// 이 함수가 존재하는 이유는 새로운 peer와 기존 peer들간 동기화를 위해 있는 것으로 보여진다.
// 다른 모듈을 분석할 때 윤각이 나올 것으로 보여진다.
replaceChain(newBlockchain) {
    // 자신의 블록의 개수가 newBlockchain보다 많다면 skip한다. 
    if (newBlockchain.length <= this.blocks.length) {
        console.error('Blockchain shorter than the current blockchain');
        throw new BlockchainAssertionError
                  ('Blockchain shorter than the current blockchain');
    }

    // 해당 block chain이 유효한 것이지 확인한다.
    this.checkChain(newBlockchain);

    // 유효하다면 기존의 block chain내 있는 블록만 뺀 block들의 리스트를 만든다.
    let newBlocks = R.takeLast
                      (newBlockchain.length - this.blocks.length, newBlockchain);

    // 현재 block chain내에 없는 블록들을 chain내에 넣는다.
    R.forEach((block) => {
        this.addBlock(block, false);
    }, newBlocks);

    // 마지막으로 'blockchainReplaced'라는 이벤트를 발생시킨다.
    this.emitter.emit('blockchainReplaced', newBlocks);
}
```

##### 2.3.4.12 addBlock() 함수

``` javascript
// block chain에 block을 추가하는 기본적인 함수.
addBlock(newBlock, emit = true) {
    // 현재 시스템에 있는 마지막 블록에 해당 새로운 블록이 들어갈 수
    // 있는지 확인을 함.
    // 2.3.4.14 checkBlock() 함수
    if (this.checkBlock(newBlock, this.getLastBlock())) {
        // 해당 블록을 chain에 넣는다.
        this.blocks.push(newBlock);
        // db에 새로운 블록과 함께 데이터를 쓴다.
        this.blocksDb.write(this.blocks);

        // 새로운 블록에 있는 tansaction들과 아직 처리되지 않은 transaction들을
        // 비교하여, 있다면 제거한다.
        this.removeBlockTransactionsFromTransactions(newBlock);

        console.info(`Block added: ${newBlock.hash}`);
        console.debug(`Block added: ${JSON.stringify(newBlock)}`);
        // emit값이 true이면 'blockAdded' Event를 발생시킨다.
        if (emit) this.emitter.emit('blockAdded', newBlock);

        return newBlock;
    }
}
```

2.3.4.13 addTransaction() 함수

``` javascript
addTransaction(newTransaction, emit = true) {
    // 유효한 transaction인지를 확인한다.
    if (this.checkTransaction(newTransaction)) {
        // 아직 미처리된 transaction 버퍼에 넣는다.
        this.transactions.push(newTransaction);
        // db에 transaction을 저장한다.
        this.transactionsDb.write(this.transactions);

        console.info(`Transaction added: ${newTransaction.id}`);
        console.debug(`Transaction added: ${JSON.stringify(newTransaction)}`);
        // emit을 이용하여 'transactionAdded' event를 발생시킨다.
        if (emit) this.emitter.emit('transactionAdded', newTransaction);

        return newTransaction;
    }
}
```

2.3.4.14 checkBlock() 함수

``` javascript
// 해당 블록이 유효한지 확인하는 함수
checkBlock(newBlock, previousBlock) {
    const blockHash = newBlock.toHash();
    // 다음 블록인지 index로 확인
    if (previousBlock.index + 1 !== newBlock.index) {
        return false;
    } else if (previousBlock.hash !== newBlock.previousHash) {
        // 이전 해쉬 값이 맞는지 확인
        return false;
    } else if (blockHash !== newBlock.hash) { 
        // 잘 계산된 해쉬 값인지 확인
        return false;
    } else if (newBlock.getDifficulty() >= this.getDifficulty(newBlock.index)) { 
        // 난이도가 맞는지 확인
        return false;
    }

    // For each transaction in this block, check if it is valid
    // 새로운 블록의 transaction이 유효환지 확인
    R.forEach(this.checkTransaction.bind(this), newBlock.transactions);

    // 해당 불록 내 transaction의 input의 합
    let sumOfInputsAmount = R.sum(R.flatten(
    R.map(R.compose(R.map(
          R.prop('amount')), R.prop('inputs'), R.prop('data')), newBlock.transactions)))
          + MINING_REWARD;

    // 해당 블록 내 transaction의 output의 합
    let sumOfOutputsAmount = R.sum(R.flatten(R.map(
    R.compose(R.map(R.prop('amount')), R.prop('outputs'), R.prop('data')),
              newBlock.transactions)));

    // inputs 양 >= output 양 이면 통과
    let isInputsAmountGreaterOrEqualThanOutputsAmount =
        R.gte(sumOfInputsAmount, sumOfOutputsAmount);

    if (!isInputsAmountGreaterOrEqualThanOutputsAmount) {
        return false;
    }

    let transactionsByType = R.countBy(R.prop('type'), newBlock.transactions);
    // transaction의 Type이 fee이면 1보다 커야함. (현재 naive coin의 fee는 1코인임)
    if (transactionsByType.fee && transactionsByType.fee > 1) {
        return false;
    }

    // transaction의 type이 reward이면 1보다 커야함.
    if (transactionsByType.reward && transactionsByType.reward > 1) {
        return false;
    }
    // block 체크 완료
    return true;
}
```

2.3.4.15 checkTransaction() 함수

``` javascript
checkTransaction(transaction) {
        // Check the transaction
        transaction.check(transaction);

        // Verify if the transaction isn't already in the blockchain
        let isNotInBlockchain = R.all((block) => {
            return R.none(R.propEq('id', transaction.id), block.transactions);
        }, this.blocks);

        if (!isNotInBlockchain) {
            console.error(`Transaction '${transaction.id}' is already in the blockchain`);
            throw new TransactionAssertionError(`Transaction '${transaction.id}' is already in the blockchain`, transaction);
        }

        // Verify if all input transactions are unspent in the blockchain
        let isInputTransactionsUnspent = R.all(R.equals(false), R.flatten(R.map((txInput) => {
            return R.map(
                R.pipe(
                    R.prop('transactions'),
                    R.map(R.pipe(
                        R.path(['data', 'inputs']),
                        R.contains({ transaction: txInput.transaction, index: txInput.index })
                    ))
                ), this.blocks);
        }, transaction.data.inputs)));

        if (!isInputTransactionsUnspent) {
            console.error(`Not all inputs are unspent for transaction '${transaction.id}'`);
            throw new TransactionAssertionError(`Not all inputs are unspent for transaction '${transaction.id}'`, transaction.data.inputs);
        }

        return true;
}
```