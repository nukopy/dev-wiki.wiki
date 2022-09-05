## ポートフォワーディング

### 概要

（参考：[IT 用語辞典 - ポートフォワーディング](https://e-words.jp/w/%E3%83%9D%E3%83%BC%E3%83%88%E3%83%95%E3%82%A9%E3%83%AF%E3%83%BC%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0.html)）

- ポートフォワーディング、ポート転送 port forwarding
  - IP ネットワーク上のある機器が、自らの IP アドレスの TCP や UDP の特定のポート番号への通信を、別のアドレスの特定のポートへ自動的に転送すること。また、ネットワーク機器などの持つそのような機能。

ポートフォワーディングを設定されたポートは、対応付けられた別のアドレス・ポートの窓口として機能し、**外部との間で送受信されるパケットはすべて自動的に転送される**。SSH の機能を用いて外部の機器との間で暗号化された通信経路を用意することを特に **SSH ポートフォワーディング**という。

ポートフォワーディングはインターネットと LAN（構内ネットワーク）の境界にあるルータやゲートウェイが、LAN 側のアドレスしか持たない内部のコンピュータの特定のポートへ外部から着信できるようにするために用いられることが多い。これにより、LAN側のコンピュータにサーバ機能を立ち上げて外部から接続することができるようになる。

### ローカルポートフォワーディング

ローカルのポートへの通信をリモートのポートへ転送する。
以下、local の 8081 番にアクセスすると、remote からアクセスできる target:80 に繋げる例。

![](https://camo.qiitausercontent.com/aac3762083687470fc4bd907db89ce547f387cd5/68747470733a2f2f71696974612d696d6167652d73746f72652e73332e616d617a6f6e6177732e636f6d2f302f31363736382f38666266633065362d326432652d306161312d383630382d3062353365373037366666302e706e67)

（[ssh ポートフォワーディング](https://qiita.com/mechamogera/items/b1bb9130273deb9426f5)より引用）

```sh
# localから実行
ssh -L 8081:target:80 remote
```

### リモートポートフォワーディング

リモートのポートへの通信をローカルからアクセス可能なマシンへのポートへ転送する。
以下、remote の 8081 番にアクセスすると local からアクセスできる target:80 に繋げる例。

![](https://qiita-user-contents.imgix.net/https%3A%2F%2Fqiita-image-store.s3.amazonaws.com%2F0%2F16768%2F9749d28d-13be-33bc-4d37-5d0a92cfcff5.png?ixlib=rb-4.0.0&auto=format&gif-q=60&q=75&w=1400&fit=max&s=6198a5d4caa12051c0e50016846bd163)

（[ssh ポートフォワーディング](https://qiita.com/mechamogera/items/b1bb9130273deb9426f5)より引用）

```sh
# localから実行
ssh -R 8081:target:80 remote
```

- Q. ローカルポートフォワーディングは踏み台サーバとかでよく見るけど、リモートポートフォワーディングってどこで使うの？
  - A. 通常ルータの外側からアクセス出来ないサーバでも、リモートポートフォワーディングによってアクセスが可能になります。
  - 参考：[ルータ内にアクセスする際に便利なリモートポートフォワーディング](https://pcvogel.sarakura.net/2015/07/02/31474)

![](https://pcvogel.sarakura.net/wp-content/uploads/2019/05/143575786257354577178.jpg)

### 職場のオンプレ Windows PC に接続する方法を考える

- 開発マシン <-- Google Chrome Remote Desktop --> Windows PC
  - メリット
    - 設定が超楽。互いのマシンに Google Chrome、Chrome Remote Desktop をインストールすればよいだけ。
  - デメリット
    - 開発するにはあまりにもつらい
- SSM Agent 使う方法

## 参考

- ポートフォワーディングで Windows PC へ RDP する
  - [【AWS】ポートフォワーディングを使って踏み台経由でRDPする【EC2】](https://yassanabc.com/2021/09/12/%E3%80%90aws%E3%80%91%E3%83%9D%E3%83%BC%E3%83%88%E3%83%95%E3%82%A9%E3%83%AF%E3%83%BC%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%A6%E8%B8%8F%E3%81%BF%E5%8F%B0%E7%B5%8C/)
    - VPC のパブリックサブネットに踏み台サーバを置く原始的な踏み台構成
  - [【AWS】超簡単にEC2インスタンスにRDPする方法【Fleet Manager】](https://yassanabc.com/2022/01/08/%e3%80%90aws%e3%80%91%e8%b6%85%e7%b0%a1%e5%8d%98%e3%81%abec2%e3%82%a4%e3%83%b3%e3%82%b9%e3%82%bf%e3%83%b3%e3%82%b9%e3%81%abrdp%e3%81%99%e3%82%8b%e6%96%b9%e6%b3%95%e3%80%90fleet-manager%e3%80%91/)
    - [AWS Systems Manager](https://docs.aws.amazon.com/ja_jp/systems-manager/latest/userguide/what-is-systems-manager.html)
- AWS Systems Manager 関連
  - [(2022/05) AWS Systems Manager が Session Manager を利用したリモートホストへのポートフォワーディングをサポート開始](https://aws.amazon.com/jp/about-aws/whats-new/2022/05/aws-systems-manager-support-port-forwarding-remote-hosts-using-session-manager/)
  - [(2022/05) AWS Systems Manager セッションマネージャーがリモートホストのポートフォワードに対応しました](https://dev.classmethod.jp/articles/aws-ssm-support-remote-host-port-forward/)
- その他
  - [Windows Server 2019 EC2 インスタンスで SSH サーバーを有効にする](https://dev.classmethod.jp/articles/configure-windows-server-2019-sshd/)
