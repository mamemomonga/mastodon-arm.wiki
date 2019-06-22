# AWS EC2 ARMインスタンスでのビルド例

* 事前にパッチ適用を行う
* AWS us-west-2(オレゴン)でEC2 Ubuntu a1.medium でインスタンス起動

作業

	$ ssh ubuntu@xxx.xxx.xxx.xxx
	$ sudo bash << 'EOS'
	export DEBIAN_FRONTEND=noninteractive
	apt update
	apt -y upgrade
	apt install -y git
	curl https://get.docker.com/ | sh
	usermod -a -G docker $SUDO_USER
	poweroff
	EOS

起動が完了したらログイン GitHubに接続するためAgentForwardを使う

	$ ssh -A ubuntu@xxx.xxx.xxx.xxx
	$ docker login

	$ git clone git@github.com:mamemomonga/mastodon-arm.git
	$ cd mastodon-arm
	$ git branch
	arm64-v2.9.2

	$ sudo poweroff

インスタンスタイプをa1.medium(0.0255USD/時間)から、a1.4xlarge(0.408USD/時間)に変更して起動する

	$ ssh ubuntu@xxx.xxx.xxx.xxx

	$ bash << 'EOS'
	cd mastodon-arm
	docker build -t mamemomonga/mastodon-arm:arm64-v2.9.2 .
	docker push mamemomonga/mastodon-arm:arm64-v2.9.2 
	sudo poweroff
	EOS

インスタンスをTerminateして終了