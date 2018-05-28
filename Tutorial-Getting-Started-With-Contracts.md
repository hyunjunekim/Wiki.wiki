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
