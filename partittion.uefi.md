# UEFIでのパーティショニング

https://wiki.archlinuxjp.org/index.php/%E3%83%93%E3%82%AE%E3%83%8A%E3%83%BC%E3%82%BA%E3%82%AC%E3%82%A4%E3%83%89

```
$ parted /dev/sdx
(parted) mklabel gpt  # GPT パーティションテーブルを新しく作成
# 新しく EFI System Partition を作成
(parted) mkpart ESP fat32 1MiB 513MiB
(parted) set 1 boot on

# 残りのスペースを全て使用する単一のパーティションを作る
(parted) mkpart primary ext4 513MiB 100%

# UEFI パーティションを fat32 または vfat32 ファイルシステムでフォーマット
$ mkfs.vfat -F32 /dev/sda1
```