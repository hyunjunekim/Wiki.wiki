참고자료 : https://github.com/lhartikk/naivechain
해당 자료는 총 200라인으로 구성돼있는 기본 자료임

# 1 사용한 라이브러리
위 URL에서 'main.js'를 보면 다음과 같은 라이브러리를 사용 함.

crypto-js : hash값을 sha256으로 암호화 하기 위해 사용

            사용된 값 : index, previousHash, timestamp, data

express : http 라이브러리로써 node들을 control하기 위해 사용한다.

ws : web socket 라이브러리로써 node들간 통신하기 위해 사용한다.

body-parser : json데이터를 parsing 하기 위해 사용한다.

# 2 Block의 구성

 1. index (첫번째 블록은 0)

 2. previousHash (이전 블록의 hash값)

 3. timestamp (블록인 만들어진 시간)

 4. data (어떤 데이터도 상관없음)

 5. 해당 블록의 hash (hash는 sha256 암호화 알고리즘을 사용함)

# 3 code 설명

 우선 코드는 main.js가 전부이면 'node' runtiem에 의해 동작한다.

 ## 1 connectToPeers 함수
 현재 열려있는 Peer(node)에 client로서 연결한다. 이때 websocket을 이용함다.
 Peer란 여기서 node를 의미하는 것으로 보여진다.

`

var connectToPeers = (newPeers) => {

    newPeers.forEach((peer) => {

        var ws = new WebSocket(peer);

        ws.on('open', () => initConnection(ws));

        ws.on('error', () => {

            console.log('connection failed')

        });

    });
};

`

각 피어(노드)간 통신을 위해 모든 소켓을 'open'한다.(각 노드들끼리 거미줄 처럼 연결 함.)

'initConnection'함수를 통해 각 노드들이 열어놓은 ws 서버에 접속하게 된다.

initConnection 함수는 Message Handler, Error Handler 그리고 최근 생성한 block의 정보를
받아오게 된다.

`var initMessageHandler = (ws) => {

    ws.on('message', (data) => {

        var message = JSON.parse(data);

        console.log('Received message' + JSON.stringify(message));

        switch (message.type) {

            case MessageType.QUERY_LATEST:

                write(ws, responseLatestMsg());

                break;

            case MessageType.QUERY_ALL:

                write(ws, responseChainMsg());

                break;

            case MessageType.RESPONSE_BLOCKCHAIN:

                handleBlockchainResponse(message);

                break;

        }

    });
};`

위 코드가 노드간 메세지를 핸들링 하는 코드이다. 단순히 메세지는 총 3가지이다.

메세지 : QUERY_LATEST

최근에 생성한 블록 데이터를 요청

메세지 : QUERY_ALL

모든 블록 데이터를 요청

메세지 : RESPONSE_BLOCKCHAIN

QUERY_LATEST 메세지에 의한 요청

## 2 initHttpServer 함수

다음함수는 함수이름대로 http서버를 여는 함수이다. 총 4가지의 http Method를 제공한다.

Get - /blocks : 현재 bloackchin들을 json으로 정보를 받아온다.

Post - /mainBlock : 메세지를 포함한 새로운 block을 생성한다.

Get - /peers : 현재 연결된 node들은 remote address, port 정보를 받아온다.

Post - /addPeer : 현재 block chain 망에 새로운 노드를 추가한다.

## 3. initP2PServer 함수

노드를간 통신을 위한 websocket 서버를 연다.
위의 connectToPeers 함수와의 차이점은 해당 함수는 'Server'로서의 역활이고
connectToPeers는 'Client'로서의 역할이다.

메세지처리나 에러처리는 'client'와 같다.

`
var initConnection = (ws) => {

    sockets.push(ws);

    initMessageHandler(ws);

    initErrorHandler(ws);

    write(ws, queryChainLengthMsg());

};
`

## 4. HTTP 함수들 분석(/blocks, /mainBlock, /peers, /addPeer)

위 총 4개함수를 이용해서 block chain망에서 데이터를 가져오고 쓸 수 있다.

글쓴이는 해당 함수를 분석하는 것이 본 코드의 핵심이라고 생각한다.

Get - /blocks

지금까지 생성한 block들의 정보를 가져옴. 해당 block의 정보는 'blockchain' 변수에 저장돼있음.

Post - /mainBlock : 새로운 블록을 생성을 요청하는 함수.

Step 1. 'generateNextBlock'함수를 통해 새로운 블록을 생성한다.
해당 함수에서 이전 블록의 hash값, 인덱스, 시간, 해당 block의 해쉬, 데이터를 이용하여
block을 생성한다.

Step 2. 'addBlock' : chain에 block을 추가하는 작업이다.

block을 추가하기 위한 작업으로 해당 블록이 추가해도 되는지 valid 체크를 한다.
해당 코드를 봤을 때 '합의' 개념은 미구현인 것으로 보여진다. 코드는 아래와 같다.

`var isValidNewBlock = (newBlock, previousBlock) => {

    if (previousBlock.index + 1 !== newBlock.index) {

        console.log('invalid index');

        return false;

    } else if (previousBlock.hash !== newBlock.previousHash) {

        console.log('invalid previoushash');

        return false;

    } else if (calculateHashForBlock(newBlock) !== newBlock.hash) {

        console.log(typeof (newBlock.hash) + ' ' + typeof calculateHashForBlock(newBlock));

        console.log('invalid hash: ' + calculateHashForBlock(newBlock) + ' ' + newBlock.hash);

        return false;

    }

    return true;

};`

위 코드와 같이 valid체크는 index, 이전 hash체크, 해당 hash 체크가 전부이다. 하지만 메이저 block체인들은 해당 부분을 함께 체크해서 각 노드(peer)간의 합의를 통해 새로운 블록을 생성하는 것으로 보여진다. 그렇기 때문에 너무 바보같은 방법으로 보여진다.


 

 

