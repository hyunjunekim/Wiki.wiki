# Contracts 시작하기

이 튜토리얼은 local block chain에서 어떻게 스마트컨트렉트를 setup하는 지에 시연하고자 한다.

이 튜토리얼의 첫번째 부분은

* Private Blockching 시작
* 지갑 생성
* the bios contract를 구동
* 계정들(Accounts)을 생성

위와 같은 부분에 포커싱 하고자 한다.

두번째 부분은 개발자 분들의 개인 contract를 생성과 개발에 대한 내용이다.
* eosio.token contract
* 계약 교환(Exchange contract)
* Hello world contract

이 튜토리얼은 개발자 여러분 pc에 nodeos와 cleos가 설치돼 있다고 가정한다.

(설치 방법은 여기에 설명했다. : https://github.com/hyunjunekim/Wiki/wiki/How-to-run-EOS-which-is-about-a-blockchain-infrastructure)

# Starting a private Blockchin

개발자는 다음과 같은 방식으로 single-node blockchain을 생성할 수 있다.

``` bash
$ nodeos -e -p eosio --plugin eosio::chain_api_plugin --plugin eosio::history_api_plugin
```

해당 커맨드는 많은 flag들과 해당 튜토리얼에 필요한 어떤 선택적인 pluging들을 포함하고 있다.
적절히 구동됐다면 당신은 다음과 같이 매번 0.5초 마다 하나의 블럭이 생성되는것을 볼 수 있을 것이다.

``` log
...
3165501ms thread-0   producer_plugin.cpp:944       produce_block        ] Produced block 00000a4c898956e0... #2636 @ 2018-05-25T16:52:45.500 signed by eosio [trxs: 0, lib: 2635, confirmed: 0]
3166004ms thread-0   producer_plugin.cpp:944       produce_block        ] Produced block 00000a4d2d4a5893... #2637 @ 2018-05-25T16:52:46.000 signed by eosio [trxs: 0, lib: 2636, confirmed: 0]
```

이것은 너의 local blockchain이 살아있다는 의미이다.

arguments대한 보다 많은 정보를 얻고 싶으면 다음과 같이 해봐라

``` bash
$nodeos --help
```

# 지갑 생성(Creating a Wallet)

wallet은 blockchain에서 action들을 인증하기 위해 필수적인 private key들의 저장 공간이다. 이들 키는 너가 생성한 암호를 이용하여 암호화 된 것이다. 물로 disk에 저장돼있다. 이 암호는 보안 암호 메니저에 의해 관리/저장 된다.

``` log
$ cleos wallet create
Creating wallet: default
Save password to use in the future to unlock this wallet.
Without password imported keys will not be retrievable.
"PW5JuBXoXJ8JHiCTXfXcYuJabjF9f9UNNqHJjqDVY7igVffe3pXub"
```
