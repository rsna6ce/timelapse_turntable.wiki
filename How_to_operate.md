# 操作方法

## 電源投入/電源断
* ACアダプタを接続する<br>
<img width="640" alt="image" src="https://github.com/user-attachments/assets/2a8915b3-7955-45e6-b460-aa2a7cbfdf17" /><br>
* 本体に電源がないので、コンセントスイッチを利用する<br>
<img width="640"  alt="image" src="https://github.com/user-attachments/assets/9528eb8e-4168-4a1c-9d33-7b07364e0b28" /><br>
* 電源投入するとラズパイが起動し、内部アプリの準備が整ったらメロディが鳴る
* 使用後、電源断する場合は、コンセントスイッチを切る<br>（ラズパイのシャットダウン処理不要）
## ブラウザアクセス
* 短縮URL [raspi3bp.local](http://raspi3bp.local) へブラウザでアクセス
* ブラウザの画面が表示される<br>
<img width="640" alt="image" src="https://github.com/user-attachments/assets/8c13c772-1e42-4d19-9f4b-fa1566613dda" /><br>

* 運転パラメータ
    * Angle (deg) : 片道の角度(プラス角度:右回転, マイナス角度:左回転)
    * Time (HH:MM) : 片道の移動時間 時:分
    * Move Count : 片道の移動回数 (例:2回＝1往復)
    * Mute : ミュート、メロディをならさない<br>（運転中は運転開始時のMute設定が有効、途中で変えても反映されない）
    * ※回転方向はターンテーブルを上から見た時の回転方向
* 運転操作
    * Start : 運転パラメータで、運転開始する
    * Stop : 運転停止、運転終了時間前に中断する場合に使う<br>（ボタンを押さない場合は運転終了時間になったら自動的に停止する）
* 表示
    * Start : 運転開始時刻
    * Finish : 運転終了予定時刻
    * Progress (angle) : 角度の進捗（片道）移動中の角度
    * Progress (count) : 回数進捗（片道）移動が済んだ分の回数
    * Status: STOPPED/RUNNING 停止中か運転中か
* Position adjust（クリックして開く)
    * Manual move (手動操作)
        * `<<` : 右回転（高速）
        * `<` : 右回転（低速）
        * `>>` : 左回転（高速）
        * `>` : 左回転（低速）
        * ※裏技：ボタンを押してからドラッグしてボタンの外側で離すと回転が継続する。<br>もう一度ボタンを押すと止まる。
