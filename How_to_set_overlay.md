# オーバーレイファイルシステムを解除する方法（GUI編）

オーバーレイファイルシステムを解除してWifi設定を行う方法として、RaspberrypiOSデスクトップのGUIを使う方法を紹介します。Windowsパソコンからリモートデスクトップで接続するか、Raspberrypi本体にHDMIディスプレイとマウス、キーボードを接続して操作します。

* リモートデスクトップで接続する場合<br>
Windowsキーを押して、検索窓にリモートと入力、候補からリモートデスクトップをクリックして起動する。<br>
raspi3bp.localで接続する。<br>
<img width="800" alt="image" src="https://github.com/user-attachments/assets/38bb3590-94f5-484d-9d96-27b40338299b" /><br><br>

* ラズパイの認証画面になったら、user:pi, pass:pi でOKログインする。<br>
<img width="800"  alt="image" src="https://github.com/user-attachments/assets/6b819525-1904-40ba-a8b1-d62379dea52e" /><br><br>

---

※ここから下は、RaspberrypiOSデスクトップ画面の操作です。リモートデスクトップ接続の場合と、HDMIディスプレイを接続した場合と、どちらも同じ画面で操作方法は共通です。

* 左上のラズパイアイコン > Reference > Raspberry Pi Configuration を順にクリック<br>
<img width="800" alt="image" src="https://github.com/user-attachments/assets/261195d3-8aaf-4cbc-9a66-416ec8e0a226" /><br><br>

* Performance > Configure を順にクリック<br>
<img width="800"  alt="image" src="https://github.com/user-attachments/assets/048934ee-14b9-4c92-bd20-835c18ac6536" /><br><br>

* Use OverlayをOFF > OK > OK を順にクリック<br>
<img width="800"  alt="image" src="https://github.com/user-attachments/assets/55f1c1be-31a1-4d8f-9e30-bf4098982714" /><br><br>

* 再起動確認のメッセージ > OKをクリック<br>
<img width="800" alt="image" src="https://github.com/user-attachments/assets/1870b0b7-6f91-478a-aa2e-e6b5864cc658" /><br><br>

* 再起動後、前回と同様の手順でコンフィグレーション画面を表示 > Write-protect Boot Partition をOFF > OK > OK > また再起動OK
<img width="800"  alt="image" src="https://github.com/user-attachments/assets/f9adef01-a5ad-4f9f-9d46-d0c6d04b39a4" /><br><br>

* 再起動後、右上のWifi接続アイコンから新しい接続先設定を行う<br>
**リモートデスクトップ接続の場合、Wifi接続を反映したときに、リモートデスクトップ接続が切れます。新しいWifiルーター経由でリモートデスクトップ再接続してください**<br>
<img width="800" alt="image" src="https://github.com/user-attachments/assets/570e9135-ef35-4a98-b004-7ef5c4855ab7" /><br><br>

* 再びオーバーレイファイルシステムをONにして保護します。<br>
ラズパイのコンフィグのUse OverlayをON > Write-protect Boot Partition をON > OK > OK <br>
<img width="800"  alt="image" src="https://github.com/user-attachments/assets/6ccf8445-186e-4526-b36f-feeab8c30fb0" /><br><br>

* 再起動確認されるので、OK
<img width="800" alt="image" src="https://github.com/user-attachments/assets/2b70054c-2167-43b7-bb00-e593f677f2c1" /><br><br>
