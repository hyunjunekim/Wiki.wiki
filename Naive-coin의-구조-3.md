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