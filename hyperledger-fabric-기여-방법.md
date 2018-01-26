=>http://hyperledger-fabric.readthedocs.io/en/release/CONTRIBUTING.html 해당 내용 대충 정리

# 필요한 것들
시작하기 앞서 다음과 같은 솔루션들을 개발하고자 하는 플랫폼에 설치돼 있어야 한다. (해당 프로젝트를 구동시키기 위한 준비물들)
1. cURL 설치
2. Docker 설치
3. Go 컴파일러 설치
4. Node.js 런타임 및 NPM 설치


# Linux Foundation 계정 생성
해당 프로젝트의 모든 커뮤니티 및 툴(JIRA, WIKI 포함)에 접근하기 위해 해당 계정을 생성해야 한다.

1. [Linux Foundation ID website](https://identity.linuxfoundation.org/)로 이동
2. "I need to create a Linux Foundation ID"를 클릭
3. 폼(form)을 채움
4. 이메일 인증
5. 이메일로 온 메일 내 url 을 클릭하면 다음과 같은 메세지를 볼 수 있음
  "You have sucessfully validated your e-mail address."
6. Sign in을 통해 Gerrit 접속
7. Done. (해당 아이드로 Sign in)

# SSH를 이용하여 Gerrit 설정 (해당 작업이 필요한 이유는 Gerrit은 HTTPS통신을 하기 때문)
* ubuntu 기준
1. 아래 명령과 같이 ssh 키를 생성함.

`ssh-keygen -t rsa -C "John Doe john.doe@example.com"`

1. 해당 파일에 위에서 생성한 키값을 복사 붙여넣기 

`~/.ssh/id_rsa ~/.ssh/id_rsa.pub`

1. 그리고 다음 명령으로 공개키 적용
`ssh-add ~/.ssh/id_rsa`

2. 해당 프로젝트 gerrit에 접속

3. gerrit > 설정(setting)들어가서 ssh 키값 설정에 위에 생성한 키를 입력하고 저장

