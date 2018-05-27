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
// 입력으로 새로운 block chain을 받는다.
// 이 함수가 존재하는 이유는 새로운 peer와 기존 peer들간 동기화를 위해 있는 것으로 보여진다.
// 다른 모듈을 분석할 때 윤각이 나올 것으로 보여진다.
``` javascript
replaceChain(newBlockchain) {
    // It doesn't make sense to replace this blockchain by a smaller one
    if (newBlockchain.length <= this.blocks.length) {
        console.error('Blockchain shorter than the current blockchain');
        throw new BlockchainAssertionError('Blockchain shorter than the current blockchain');
    }

    // Verify if the new blockchain is correct
    this.checkChain(newBlockchain);

    // Get the blocks that diverges from our blockchain
    console.info('Received blockchain is valid. Replacing current blockchain with received blockchain');
    let newBlocks = R.takeLast(newBlockchain.length - this.blocks.length, newBlockchain);

    // Add each new block to the blockchain
    R.forEach((block) => {
        this.addBlock(block, false);
    }, newBlocks);

    this.emitter.emit('blockchainReplaced', newBlocks);
}
```