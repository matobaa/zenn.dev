---
title: "Apple Container のカーネルを置き換える"
emoji: "⛵"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["kubernetes", "k8s", "kubeadm", "ebpf", "calico", "cilium", "kiac", "applecontainer"]
published: true
---

既定値では　Kata Container のカーネルを使いますが、これを入れ替えます。

∵ 勉強用に xt_socket カーネルモジュールを使えるVMが欲しいため。


既定値

https://github.com/kata-containers/kata-containers/releases/download/3.28.0/kata-static-3.28.0-arm64.tar.zst
```
cat /proc/version
Linux version 6.18.15 (@40fb4c1548ae) (gcc (Ubuntu 11.4.0-1ubuntu1~22.04.3) 11.4.0, GNU ld (GNU Binutils for Ubuntu) 2.38) #1 SMP Tue Mar 17 01:36:53 UTC 2026
```

入れ替え先

https://kubesimplify.com/products/kiac
https://github.com/saiyam1814/kiac/releases?page=2#release-kernel-v6.12.28-full

```
cat /proc/version
Linux version 6.12.28-kiac-full (root@8c79b311311e) (gcc (Ubuntu 13.3.0-6ubuntu2~24.04.1) 13.3.0, GNU ld (GNU Binutils for Ubuntu) 2.42) #1 SMP Mon Jul  6 11:29:58 UTC 2026
```


## 入れ替え方法

```bash
# 入手
curl -L -O https://github.com/saiyam1814/kiac/releases/download/kernel-v6.12.28-full/kiac-kernel-6.12.28-full

# 設定
container system kernel set --binary ./kiac-kernel-6.12.28-full

# 確認
ls -l  ~/Library/Application\ Support/com.apple.container/kernels
container run --rm ubuntu cat /proc/version
```


## 追記: Cilium IPSec を使えるカーネルを用意する

2026-09-24 時点の 6.12.28-kiac-full では、
Cilium の [Requirements for IPsec](https://docs.cilium.io/en/stable/operations/system_requirements/?utm_source=gemini#requirements-for-ipsec) がいくつか有効になっていません。

そこで、それらを有効にしたカーネルを組み立てます:

1. http://github.com/saiyam1814/kiac をフォークする
1. kernel/config-full に、[Requirements for IPsec](https://docs.cilium.io/en/stable/operations/system_requirements/?utm_source=gemini#requirements-for-ipsec) に記載のCONFIGを追記する
1. Github Actions で kernel-build ワークフローを実行する
1. 生成物を Upload kernel build ジョブの Artifact download URL から取り出し、前述した手順で設定する。


## 追記: appArmor を使えるカーネルを用意する

```
# zgrep -iE 'lsm' /proc/config.gz
CONFIG_LSM="yama,loadpin,safesetid,integrity"
```

これでは AppArmorを使えません。使えるようにしましょう。kernel/config-full に以下の3行を追加します:
```
CONFIG_SECURITY=y
CONFIG_SECURITY_APPARMOR=y
CONFIG_DEFAULT_SECURITY_APPARMOR=y
# CONFIG_LSM may not overwrite
```

起動後、
`mount -t securityfs securityfs /sys/kernel/security`
を実行することで、appArmorを利用できます。


## 確認方法

```
# zgrep -iE 'xfrm' /proc/config.gz
```

これで Cilium の Transparent Encryption の実験もできました。

これで AppArmor の実験もできました。
