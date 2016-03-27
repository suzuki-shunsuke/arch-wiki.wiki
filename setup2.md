# Setup 2 - Goに依存しないソフトウェア群のインストール

## フォント

```
$ yaourt -S otf-takao
```

## Playbook

* chromium
* 時刻を合わせる
* タイムゾーンを合わせる
* ロケールを合わせる
* dmenuのインストール
* fcitx-mozcのインストール
* フォントの設定
* gnome-keyring
* goのインストール
* hubのインストール
* libreoffice, gimp, feh, evinceのインストール
* nvm, pyenv, rbenv のインストール
* silver searcher, treeのインストール
* vimの設定
* tmuxのインストール
* dockerのインストール

```
$ ansible-playbook setup2.yml --ask-become-pass
```