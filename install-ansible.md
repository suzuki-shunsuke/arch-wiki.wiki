# Ansibleのインストール

ベースシステムをインストール後、ユーザを作成し、Ansibleをインストールし、環境構築をansibleで自動化出来るようにする

## ルートでの作業

* ネットワークマネージャの起動
* ユーザの作成
* パスワードの設定
* sudoのインストール
* sudo権限の付与

```
systemctl start NetworkManager.service
useradd -m shunsuke
passwd shunsuke
gpasswd -a shunsuke wheel
pacman -Syu
pacman -S sudo
visudo
```

終わったらログアウトして作成したユーザでログインし直す

## ユーザでの作業

* git, python2, pip2のインストール
* pip2のアップグレード
* ansibleのインストール
* Playbookリポジトリのクローン

```
sudo pacman -S git python2 python2-pip
sudo pip2 install --upgrade pip
sudo pip2 install ansible
git clone https://github.com/suzuki-shunsuke/ansible.arch ~/.ansible
```