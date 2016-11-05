networkmanager-appletの通知に [Xfce Notification Daemon](http://goodies.xfce.org/projects/applications/xfce4-notifyd) を使っているが、この通知が結構長い時間表示されていて邪魔になることがある。
そこでこの通知の設定の変更方法を記す。

* [Arch Wiki - デスクトップ通知](https://wiki.archlinuxjp.org/index.php/%E3%83%87%E3%82%B9%E3%82%AF%E3%83%88%E3%83%83%E3%83%97%E9%80%9A%E7%9F%A5)

xfce4-notifyd-config コマンドを実行すると設定用のGUIが起動するので、そこで設定する。
デフォルトでは右上に10秒だったので、右下に5秒にしてみた。
他に設定方法(設定ファイルとか)はなさそう。

> ##### Configuration
> Run xfce4-notifyd-config to display the settings dialog. 
> There aren't any other tunables;
> if you do not see it in the settings dialog, it's not changeable.