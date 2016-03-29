# BIOS でのパーティショニング

## パーティションテーブルの作成

```
(parted) mklabel msdos
```

## パーティションの作成

```
(parted) mkpart primary ext4 1MiB 100%  # ディスク容量を全て使用する単一のプライマリパーティションを作成
(parted) set 1 boot on
```