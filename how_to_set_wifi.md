# WiFi設定変更手順 (SSH経由)

Raspberry Pi 3B+（Raspberry Pi OS Bullseye 32bit）で、オーバーレイファイルシステムが有効な状態から  
SSH経由でWiFi設定を変更する方法を説明します。以下のステップを順に実行してください。

※オーバーレイファイルシステムは、電源をバチバチ切っても大丈夫なようにRaspberryPiのSDカードを保護する機能です。

## 必要なもの
- SSH接続が可能な環境（例: `pi@raspi3bp.local`）
- WiFi接続のためのSSIDとパスワード

## 手順

### 1. SSHでRaspberry Piに接続
ターミナルから以下のコマンドでRaspberry PiにSSH接続します。

```bash
ssh pi@raspi3bp.local
```

デフォルトのパスワード（`pi`など）を入力してログインします。

### 2. オーバーレイファイルシステムを無効化
オーバーレイファイルシステムが有効な場合、ファイルシステムは読み取り専用です。設定変更のため、一時的に無効化します。

```bash
sudo overlayroot-chroot
```

これにより、実際のルートファイルシステムにアクセス可能になります。

### 3. WiFi設定文字列を生成
WiFi設定を `/etc/wpa_supplicant/wpa_supplicant.conf` に追加します。以下のコマンドでSSIDとパスワードを含む設定文字列を生成します。

```bash
wpa_passphrase "YOUR_SSID" "YOUR_PASSWORD" | sudo tee -a /etc/wpa_supplicant/wpa_supplicant.conf
```

- `YOUR_SSID`: 接続するWiFiのSSID
- `YOUR_PASSWORD`: WiFiのパスワード

**例**:
```bash
wpa_passphrase "MyWiFi" "MySecurePass123" | sudo tee -a /etc/wpa_supplicant/wpa_supplicant.conf
```

これにより、以下のような設定が `/etc/wpa_supplicant/wpa_supplicant.conf` に追記されます：

```text
network={
    ssid="MyWiFi"
    psk=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
}
```

**注意**: 既存の設定ファイルに同じSSIDが存在する場合は、重複を避けるため手動で確認・編集してください。
```
sudo nano /etc/wpa_supplicant/wpa_supplicant.conf
```

### 4. WiFi設定を適用
設定を反映するため、WiFiサービスを再起動します。

```bash
sudo systemctl restart wpa_supplicant
```

接続状態を確認するには、以下を実行します：

```bash
iwconfig wlan0
```

`wlan0` の出力に接続中のSSIDが表示されれば成功です。

### 5. オーバーレイファイルシステムを有効化
設定変更が完了したら、オーバーレイファイルシステムを再有効化します。`overlayroot-chroot` 環境を終了します。

```bash
exit
```

その後、システムを再起動してオーバーレイファイルシステムを有効化します。

```bash
sudo reboot
```

### 6. 接続確認
再起動後、再度SSHで接続し、WiFi接続が正しく機能していることを確認します。

```bash
ssh pi@raspi3bp.local
```

## 注意事項
- オーバーレイファイルシステムを無効化せずに設定を変更すると、再起動後に変更が失われます。
- WiFiの暗号化方式が特殊な場合は、`wpa_supplicant.conf` に追加の設定（例: `key_mgmt`）が必要な場合があります。

## トラブルシューティング
- **WiFiに接続できない場合**:
  - `sudo cat /etc/wpa_supplicant/wpa_supplicant.conf` で設定内容を確認。
  - `sudo journalctl -u wpa_supplicant` でエラーログを確認。
- **SSH接続ができない場合**:
  - Raspberry Piにモニターとマウス、キーボードを接続し、ローカルで直接WiFi設定を確認してください。

以上で、WiFi設定の変更は完了です。