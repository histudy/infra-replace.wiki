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
            * ufw
            * sudo
            * etckeeper
            * fail2ban
        * 攻撃対応
            * sshのポート開放
                * ufwでsshをallow
            * 管理ユーザのsudo管理
        * パッケージを最新版優先とする
            * backportsリポジトリの追加
            * デフォルトリリースをbackportsに設定
        * リソース監視対応
            * mackerelのインストール
                * リポジトリのAPTキー(GPG)を登録(Ansible apt_keyモジュール)
                * リポジトリの登録(Ansible apt_repository)
                * パッケージのインストール
                    * mackerel-agent
                    * mackerel-agent-plugins
                    * mackerel-check-plugins
                    * mkr
                * 監視サービスのAPI設定
                    * mackerel-agentのコンフィグを書き換え(Ansible lineinfileモジュール)
        * Webサーバの準備
            * nignxインストール(Ansible apt)
            * SSL向けDiffie-Hellmanキーの生成(Ansible openssl_dhparam)
            * nginx.confの生成(Ansible Templateモジュール)
            * バーチャルホストの設定(Ansible Templateモジュール)
            * バーチャルホストの有効化/無効化(Ansible Fileモジュール)
                * /etc/nginx/sites-enableのファイル生成/削除
            * ufwのポート開放
                * http/https(WWW Full)のallowルール追加
        * SSLの対応
            * 前提パッケージのインストール
                * dehydrated
                * lexicon
            * dehydrated設定ファイルの生成(Ansible Templateモジュール)
                * 全体設定(/etc/dehydrated/conf.d/local.sh)
                * 対象ドメイン設定(/etc/dehydrated/domains.txt)
                * フックスクリプト(/etc/dehydrated/hook.sh)
            * Let's Encryptアカウント登録(Ansible command:dehydrated --register)
        * サービス類の起動、自動起動設定(Ansible Systemd:enabled/started)
            * nginx
            * mackerel-agent
            * fail2ban
        * 管理ユーザ/グループの管理(group_vars/all.yml)
            * 管理ユーザグループの作成
            * 管理アカウントの作成、追加
            * 各アカウントの公開鍵登録
            * 各アカウントの管理者グループへの登録
        * Webサーバのドキュメントルートのアクセス権の設定
        * Vimのインストール

* Webサーバ(公開コンテンツ)
    * リポジトリは[histudy/site](https://github.com/histudy/site)

---
## 新規環境
