# X環境の構築

ベースシステムをインストール後にDMとWMをインストールし、X環境で作業できるようにする

* ミラーの更新
* システムの全てのパッケージのアップデート
* wget, git, vimのインストール
* X.orgのインストール
* LightDMのインストール
* Openboxのインストール及び設定
  * tint2のインストール及び設定
  * fcitxのインストール
  * networkmanager-appletのインストール
* urxvtのインストール
* タッチパッドドライバのインストール
* alsa-utilsのインストール(これがないと音出ない)

```
$ ansible-playbook setup1.yml --ask-become-pass
```