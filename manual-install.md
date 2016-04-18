# 手動によるインストール

Ansibleなどで自動化できない部分

* vimプラグインのインストール
* visudo
* AURパッケージのインストール
* fcitxの設定
* tmuxプラグインのインストール
* zshプラグインのインストール
* 音量チェック
* フォントサイズの調整(環境依存)
* 外部モニタ設定
* fzfのインストール
* ghqのインストール
* hubのインストール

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

## fzfのインストール

https://github.com/junegunn/fzf#using-git-recommended

installスクリプトを実行

## ghqのインストール

goに依存

```
$ go get github.com/motemen/ghq
```

## hubのインストール

https://github.com/github/hub#source