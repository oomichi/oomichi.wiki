USBメモリからのUbuntu20.04インストール
-------------------------------------

OpenStack を構成していた Intel NUC を Vagrant でシンプルに管理したいと思い、Ubuntu20.04 のクリーンインストールから始めた。
OpenStack 開発をしていた時は良かったが、3台程度のマシンを OpenStack で管理するのは辛すぎるので。
その時の記録。

1. Ubuntu 20.04 LTS server の ISO イメージ(ubuntu-20.04.4-live-server-amd64.iso) をダウンロード
2. ブータブル USB メモリを Windows 上で作成するため、RUFUS(定番っぽい) をダウンロード・インストール
3. RUFUS でブータブル USB メモリを作成
4. NUC の BIOS 上で USB から起動するように変更
5. 3. で作成したブータブル USB メモリを入れた状態で NUC を起動
6. 通常通り Ubuntu 20.40 Server を設定、インストール (できれば自動化したい）

VagrantによるKubernetesクラスタ構築
----------------------------------

Kubernetesクラスタデプロイメントツールである Kubespray には Vagrantfile が含まれているのでそれを利用する。

