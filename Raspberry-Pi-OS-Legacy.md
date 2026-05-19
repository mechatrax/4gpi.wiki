ここでは、4GPi 用の Legacy 版 OS イメージに関する技術資料等を公開しています。  

## 概要
OS には Raspberry Pi OS (Raspbian) Legacy を採用し、4GPi の動作に必要なツールをセットアップしています。  

* 4G/LTE のネットワークの管理に NetworkManager を使用しています  
使用する SIM に応じて[接続設定](../wiki/その他#接続設定)を行ってください。  

* ファイアウォールに ufw を使用しています  
標準で 4GPi の受信ポートをブロックしています。  

* 20240515 以降のリリースでは WiFi の地域設定を日本（JP）にしています  
屋外では 5GHz 帯の WiFi 使用には注意し、必要に応じて WiFi を無効化するなどの対策を行ってください。  

## ダウンロード
Legacy 版 OS のイメージファイルは次のリンク先からダウンロードできます。  
https://mechatrax.com/data/4gpi-legacy/

## リリースノート
詳細についてはリリースノートのリンク先を参照してください。  
[リリースノート](https://github.com/mechatrax/4gpi/blob/main/os-legacy/Readme.md)

## その他
* 20240607 以降のリリースでは、初期ログインユーザーが設定されていません  
Raspberry Pi OS と同様の手順でユーザーの追加を行ってください。  

* 20230512 以前のリリースでは、初回ログインに初期ログイン情報カードのユーザー名とパスワードを使用してください。  
次のリンクから直接ファイルをダウンロードできます。  
[初期ログイン情報カード](../raw/main/os/login.pdf)  

* ansible を使用して同等の環境を構築できます。  
詳細は次のリンク先を参照してください。  
https://github.com/mechatrax/ansible-mechatrax-playbook
