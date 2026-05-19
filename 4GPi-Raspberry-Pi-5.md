## 概要
Raspberry Pi 5 上での 4GPi の動作状況をまとめています。  
社内で継続的に動作検証を行っており、安定して動作することを確認しています。  
なお、一部ご使用にあたっての注意点があります。詳細は以下をご覧ください。  

## ハードウェア

### 電源投入時の挙動
> [!IMPORTANT]
> 4GPi ver.2 では解消されています  

4GPi 同梱の [DC ジャック変換ハーネス](https://store.mechatrax.com/product.php?id=40&_gl=1*c6kliv*_gcl_au*NjI5NTY1MTQuMTc0MTkwNTQ1MA..)と AC アダプタなどの DC プラグを接続して電源投入した際、Raspberry Pi 5 が自動的に起動しない場合があります。  
これは、DC ジャックとプラグの接触時に瞬間的な電圧変動が生じ、Raspberry Pi 5 に搭載された PMIC の保護機能が作動するためと考えられます。  

このような場合は、Raspberry Pi 5 の電源ボタン（PSW）を押して起動してください。  
![Raspberry Pi 5 の電源ボタン](https://mechatrax.com/uploads/IMG_6624-1.jpg)

また、起動時に電源ボタンの押下を待つように設定することも可能です。  
設定方法については、[Raspberry Pi 公式ドキュメント](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#WAIT_FOR_POWER_BUTTON)をご覧ください。　　

### 使用時の注意点
定格出力は 5V / 3A です。  

## ソフトウェア

ソフトウェアに起因する問題は確認されていません。  

### 動作確認済み環境

[Raspberry Pi OS Lite](https://www.raspberrypi.com/software/operating-systems/)  
> Release date: Apr 21st 2026  
System: 32-bit / 64-bit  
Kernel version: 6.12  
Debian version: 13 (trixie)  

## 他製品の動作確認状況

slee-Pi 3 は[こちら](https://github.com/mechatrax/slee-pi3/wiki/Raspberry-Pi-5)  

ADPi Pro は[こちら](https://github.com/mechatrax/adpipro/wiki/Raspberry-Pi-5)  
