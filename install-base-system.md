# ベースシステムのインストール

* [ビギナーズガイド](https://wiki.archlinuxjp.org/index.php/%E3%83%93%E3%82%AE%E3%83%8A%E3%83%BC%E3%82%BA%E3%82%AC%E3%82%A4%E3%83%89)
* [インストールガイド](https://wiki.archlinuxjp.org/index.php/%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%82%AC%E3%82%A4%E3%83%89)

---

* UEFIでブートしているかのテスト
* ネットワークの確認
* デバイスの確認
* パーティショニング
  * パーティションの作成
  * ファイルシステムの作成
  * スワップの有効化
* パーティションのマウント
* ミラーの更新
* ベースシステムのインストール
* fstabの作成
* chrootを使って新しいシステムに入る
* ブートローダのインストール・設定
* chroot環境を抜けて再起動

---

## UEFIでブートしているかのテスト

```
efivar -l
```

## ネットワークのテスト

```
ping -c 3 www.google.com
ping -c 3 8.8.8.8
```

## パーティショニング

```
lsblk  # どのドライブ(/dev/sda とか)にインストールするか確認
parted /dev/sda
```

### BIOS

#### パーティションテーブルの作成

```
(parted) mklabel msdos
```

#### パーティションの作成

```
(parted) mkpart primary ext4 1MiB 100%  # ディスク容量を全て使用する単一のプライマリパーティションを作成
(parted) set 1 boot on
```


BI

予め作成済みとする


### BIOS


### UEFI

```
parted /dev/sda  # パーティショニング
(parted) mklabel msdos  # MBR/msdos パーティションテーブルを新しく作成

mkfs.ext4 /dev/sda1  # ext4ファイルシステムの作成
mount /dev/sda1 /mnt  # マウント
vi /etc/pacman.d/mirrorlist  # ミラーリストの更新
pacstrap -i /mnt base base-devel  # ベースシステムのインストール
genfstab -U /mnt >> /mnt/etc/fstab  # fstab の生成
arch-chroot /mnt /bin/bash  # chroot を使って新しくインストールされたシステムに入る

pacman -S networkmanager  # 再起動後にネットワークに接続できるようにする
passwd  # rootのパスワードの設定
pacman -S intel-ucode  # マイクロコードのアップデートを有効化
pacman -S grub os-prober
grub-install /dev/sda  # ブートローダをインストール
grub-mkconfig -o /boot/grub/grub.cfg  # grub.cfgの作成
exit  # chrootを抜ける
reboot  # 再起動
```