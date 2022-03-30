OpenStack を構成していた Intel NUC を Vagrant でシンプルに管理したいと思い、Ubuntu20.04 のクリーンインストールから始めた。
OpenStack 開発をしていた時は良かったが、3台程度のマシンを OpenStack で管理するのは効率が悪くて辛すぎるので（バージョンアップ、障害調査など）。
その時の記録。

USBメモリからのUbuntu20.04インストール
-------------------------------------

Windows で RUFUS を使ってブータブル USB メモリを作ろうとしたが失敗したので、Ubuntu 20.04 Desktop で作った手順が以下の通り。

1. Ubuntu 20.04 LTS server の ISO イメージ(ubuntu-20.04.4-live-server-amd64.iso) をダウンロード
2. Startup Disk Creator をUbuntu 20.04 Desktop で起動
3. [公式の手順](https://ubuntu.com/tutorials/create-a-usb-stick-on-ubuntu#4-iso-and-usb-selection) で Startup Disk Creator を使ってブータブルUSBメモリを作成
4. NUC の BIOS 上で USB から起動するように変更
5. 手順 3. で作成したブータブル USB メモリを入れた状態で NUC を起動
6. 通常通り Ubuntu 20.40 Server を設定、インストール (できれば自動化したい）


VagrantによるKubernetesクラスタ構築
----------------------------------

Kubernetesクラスタデプロイメントツールである Kubespray には Vagrantfile が含まれているのでそれを利用する。

