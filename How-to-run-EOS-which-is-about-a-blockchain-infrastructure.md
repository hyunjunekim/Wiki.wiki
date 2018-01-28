# 1. boost 설치
EOS 프로젝트는 C++기반으로 구현돼있다.

http://www.boost.org/ 에서 1.64버전을 다운받아 설치해야 함.
그것을 unzip한 후, 해당 디렉토리로 들어가서

`sudo apt-get install python-dev libxml2-dev libxslt-dev`

`./bootstrap.sh`

위 명령으로 빌드를 수행 함.

`sudo ./b2 install`

다음 명령으로 설치.

# 2. git 설치

`sudo apt install git`

# 3. autoconf 설치

`sudo apt install autoconf`

# 4. libtool 설치

`sudo apt install libtool`

# 5. libsecp256k1 설치

`git clone https://github.com/cryptonomex/secp256k1-zkp.git`

`cd secp256k1-zkp`

`./autogen.sh`

`./configure`

`make`

`sudo make install`

# 6. cmake 설치

3.5.1이상 설치

`sudo apt install cmake`

* 만약 ubuntu 버전이 낮다면
`sudo apt-get purge cmake`

`wget https://cmake.org/files/v3.8/cmake-3.8.1.tar.gz`

`tar -xzvf cmake-3.8.1.tar.gz`

`./bootstrap`

`make -j4`

`sudo make install`

`cmake --version`

# 7.  OpenSSL 라이브러리 설치

`sudo apt install libssl-dev`

# 8. clang 설치
해당 프로젝트는 `clang` 컴파일러를 사용 함.
주의> 해당 작업은 조심해서 처리해야 함. ubuntu가 오작독 할 수 있음.

`sudo apt-add-repository "deb http://apt.llvm.org/trusty/ llvm-toolchain-trusty-4.0 main"`

`sudo apt-get update`

`apt-get install clang-4.0 lldb-4.0 lld-4.0 libclang-4.0-dev`

아래와 같이 컴파일러 설정

`export CC=/usr/bin/clang-4.0`

`export CXX=/usr/bin/clang++-4.0`

# 9. EOS 빌드

* gcc update : https://gist.github.com/beci/2a2091f282042ed20cda

`git clone https://github.com/eosio/eos --recursive`

`cd eos`

`cmake .`

`make`

* 테스트

`cd ./tests`

`./chain_test`

# 10. EOS 실행

`cd ./program/eosiod`

`./eosiod`

* 만약 빨간색으로 에러가 발생시

`cd ./program/eosiod/data-dir`

`vi config.ini`

위 설정 파일을 수정해야 한다.

주석(#) 처리를 제거한 후 다음과 같이 수정

`genesis-json /home/yourusername/eos/genesis.json`

그리고

`enable-stale-production = true`

해당 부분도 수정한다.

# 11. Ref.
https://steemit.com/eos/@deaddy/first-install-and-run-of-eos-on-a-blank-ubuntu-16
