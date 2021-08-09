# 姫路IT系勉強会 インフラ環境更改

## 既存環境
* 全体構成
    * リポジトリは[histudy/infra](https://github.com/histudy/infra)
    * サーバ基盤としてさくらのクラウドを利用
        * ただしRedmineとしてはwateさんの個人サーバ
    * TerraFormによるリソース管理
        * TerraForm Cloudからプロビジョニングを実施
        * usacloudプラグインを利用してさくらのクラウドを利用
    * 管理対象
        * 公開用Webサーバ
            * 勉強会サイト(主に開催ログ掲載)
            * ベースはさくらのクラウドのアーカイブにある`Debian GNU/Linux 10`
            * CPU 1コア/Mem 1GB/Disk 20GB
        * DNSレコード(histudy.jp)
            * Webサーバ用 Aレコード
            * メールサーバ用 NS/MXレコード(さくらのメールサーバに向けてる)

* Webサーバ(基盤部分)
    * リポジトリは[histudy/server](https://github.com/histudy/server)
    * ホスト名:`histudy.jp`
    * Ansibleによる基盤管理
        * ホスト名の設定
        * 必要パッケージのインストール
            * nginx
            * ufw
        * ufwによるssh

* Webサーバ(公開コンテンツ)
    * リポジトリは[histudy/site](https://github.com/histudy/site)

---
## 新規環境
