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

### 2.3.4 Blockchain (index.js)
