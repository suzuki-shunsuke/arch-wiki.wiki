# 手動によるインストール

Ansibleなどで自動化できない部分

* vimプラグインのインストール
* visudo
* AURパッケージのインストール
* fcitxの設定
* tmuxプラグインのインストール
* zshプラグインのインストール

## vim, zshプラグインのインストール 

vim, zsh起動時に自動インストール

## tmuxプラグインのインストール

tmuxを起動し `prefix + Shift + I`

## パスワード無しでサスペンドやリブート、シャットダウンを出来るようにする

```
$ sudo visudo
```

```
shunsuke ALL = NOPASSWD: /usr/sbin/shutdown
shunsuke ALL = NOPASSWD: /usr/bin/systemctl
```