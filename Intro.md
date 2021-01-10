
- [NeosVRとは](#neosvrとは)
- [必要なもの](#必要なもの)
- [NeosVRの入手とアカウント作成](#neosvrの入手とアカウント作成)
- [初回起動時](#初回起動時)
  - [チュートリアルが終わったら](#チュートリアルが終わったら)
  - [さらにくわしく！](#さらにくわしく)
- [諸注意](#諸注意)
  - [子供と一緒にVRをしてもいいの？（年齢制限について）](#子供と一緒にvrをしてもいいの年齢制限について)
- [Tips](#tips)
  - [NeosVRの画面がフルスクリーンです。小さくできませんか？](#neosvrの画面がフルスクリーンです小さくできませんか)
  - [過去に登録したがパスワードを忘れた/ログインできない](#過去に登録したがパスワードを忘れたログインできない)
  - [ローカルデータベースが破損した場合](#ローカルデータベースが破損した場合)
  - [キャッシュファイルの場所](#キャッシュファイルの場所)
  - [ログファイルの場所](#ログファイルの場所)
- [バージョンについて](#バージョンについて)

# NeosVRとは
NeosVRはとても自由度の高いメタバース（仮想世界）です！
ユーザーが作成したアイテム、3Dモデルや画像をその場で共有できます。
フレンドと共同でワールドやアイテムの作成ができることも大きな魅力です。
VR内でプログラミング（LogiX）もできます。
基本的なUIは日本語化されており、遊びやすくなっています。

[NeosVRの紹介記事や動画](https://neosvrjp.memo.wiki/d/SNS%c5%f9#content_5)

# 必要なもの
NeosVRのプレイにはある程度のスペックのPCとVR機器が必要です。
OculusQuestユーザーは、OculusLinkかVirtualDesktopを利用することになります。
（現在[Android Build](https://github.com/LogiX-Educational-Institute/NeosVR-JP-Wiki/wiki/PATAndroidBuild)はベータ版であり、[[Patreon]]ユーザーにのみ公開されています。）
デスクトップモードでも入れますが、多くの操作はVRに最適化されており、一部機能は利用できない場合があります。

動作が重い時期もありましたが、アップデートによって最適化が進み、徐々にスペックの低いPCでも遊びやくすなっています。
2020年12月現在は1つのセッションに20～30ユーザーが集まるようなイベントも開かれています。
[+]
<details>
<summary>システム要件</summary>
<br>最低:
<br>64 ビットプロセッサとオペレーティングシステムが必要です
<br>OS: Windows 8.1
<br>プロセッサー: Intel Core i5-4590 AMD FX 8350 (equivalent or better)
<br>メモリー: 4 GB RAM
<br>グラフィック: NVIDIA GTX 970 AMD Radeon R9 290 (equivalent or better)
<br>DirectX: Version 11
<br>ネットワーク: ブロードバンドインターネット接続
<br>ストレージ: 1 GB 利用可能
<br>追記事項: Requirements vary depending on content. In on-screen mode they can be lower.
<br>
<br>推奨:
<br>64 ビットプロセッサとオペレーティングシステムが必要です
<br>OS: Windows 10
<br>メモリー: 8 GB RAM
<br>グラフィック: NVIDIA GTX 1060 AMD RX 570 (equivalent or better)
<br>DirectX: Version 11
<br>ネットワーク: ブロードバンドインターネット接続
<br>ストレージ: 10 GB 利用可能
</details>

[引用元](https://store.steampowered.com/app/740250/Neos_VR/)
  

# NeosVRの入手とアカウント作成
NeosVRはSteamから無料で入手できます。  
[SteamのNeosVRのページ](https://store.steampowered.com/app/740250/Neos_VR/)
  
・アカウント作成  
フレンド登録や、アバターをセットアップするにはアカウントが必要です。  
公式サイトから登録するか、NeosVR内からも登録できます。  
[公式サイトのRegisterから登録できます](https://account.neosvr.com/)  
（一定時間内にアカウントを作れる数が決まっており、制限にかかる可能性があります。その場合は、しばらく待ってから再登録を試すか、NeosVR内から登録して下さい。）
  
# 初回起動時
初めてNeosVRを起動すると、最低限の設定とチュートリアルが始まります。
  
起動時の画面、"始めましょう！"をクリックする  
  
言語選択の画面、日本語が選択されているのを確認し、"次へ"をクリック。（以下の設定は、後からも変更可能です）  
  

音声入力デバイスの設定画面、左側から使用したいデバイスを選択する。
右側の"マイクのテスト"をクリックするとインジゲーターとループバックでマイクが使えているか確認できる。  
"次へ"をクリック。
  

移動方法などの設定画面、  
・ターンの方向:VRゲームになれている方は"スムーズ"、酔いやすい方は"スナップ"を選択。  
・プライマリーコントローラ:左右どちらのコントローラーで回転の操作を行うかです。基本的には"右"を選択して下さい。  
・身長:自分自身の身長を入力して下さい。（フルボディトラッキングなどではこの値が参照されます。）  
  
Neosアカウントの作成、登録画面  
アカウントを作成していない方は、"アカウント作成"をクリック。
すでにアカウントを持っている方は、"アカウントを持っています"をクリック。
  
ログイン画面、"記録する:"にチェックを入れておけば、次回起動時からパスワードの入力が不要になる。
  
ログインすると自分のホームワールドに移動した後に、チュートリアル開始の案内が出てくる。
公式のチュートリアルワールドを、他の人が入ってこられるように（パブリックで）開くか、他の人が入ってこられないように（プライベートで）開くか、選択する。
（自分の好みで選択して下さい。）
  
公式のチュートリアルワールド（メタバーストレーニングセンター）に移動し、基本的な操作のチュートリアルが行われる。
どんなことができるか、一通り確認してみましょう。
  

## チュートリアルが終わったら
NeosVRの日本人コミュニティで作成した、チュートリアルワールドがあるので行ってみましょう。  
[[ダッシュメニュー]]を開き下のタブからワールド(Worlds)を選択し、左側のタブからチュートリアルを選択する。  
"JP チュートリアルワールド"があるので選択して、"参加"か"セッションスタート"をクリックする。  
  
## さらにくわしく！
「JP skill share world 3」
Tooltipについてや表情のつけ方などさらに詳しい説明がこのワールドにある。
  
その他配布物や遊べる公開ワールドリンク集があるので行ってみよう
  
# 諸注意
## 子供と一緒にVRをしてもいいの？（年齢制限について）
アカウント作成時に表示されるプライバシーポリシーは[こちら](http://wiki.neosvr.com/index.php?title=NeosVR_Wiki:Privacy_policy#Children.27s_Privacy)
[プライバシーポリシー日本語訳](https://github.com/LogiX-Educational-Institute/NeosVR-JP-Wiki/wiki/zzz_Privacy_policy_JP)  
  
NeosVRは教育分野も視野にいれているコンテンツのため、ある程度年齢の若い層がVRを触れることもあるでしょう。
使用する際の判断をする上で重要なことなので、医学的根拠とガイドラインを提示しておきます。
  
"VRモードの対象年齢は【7歳以上】です。6歳以下のお子様がゲームをプレイする場合は、VRモードの使用をお控えください。"  
https://www.nintendo.co.jp/support/switch/vr/notice/index.html  
  
"6歳以下のお子様は、長時間3D映像を見続けると目の成長に悪い影響を与える可能性がありますので、2D表示に切り替えてご使用ください。"  
https://www.nintendo.co.jp/hardware/3dsseries/features/3d.html  
  
"本製品はおもちゃではなく、13歳未満の子どもは使用してはいけません。ヘッドセットは子どものサイズに合っておらずサイズが合わないと不快感や健康上の悪影響につながる可能性があり、また小さい子どもは視覚の発達する重要な時期でもあるからです。..."(Oculus Quest日本語版"健康及び安全"より出典)  
https://www.oculus.com/legal/health-and-safety-warnings/?locale=ja_JP  
  
7歳未満は利用禁止、13歳未満は保護者同意と責任の下利用  
https://lva.or.jp/#regulations  
https://lva.or.jp/pdf/guidelines.pdf  
  
- 資料:03 HMDガイドライン 大阪大学大学院　不二門 尚 氏  
http://www.youtube.com/?v=8wtgCiJ2nKk  
  
  
# Tips
## NeosVRの画面がフルスクリーンです。小さくできませんか？
Alt+Enterでフルスクリーンとウィンドウの切り替えができます。
  
下記の様にして、ウィンドウモードの解像度も変えられます。画面を小さくするとFPSを上げることができるかも知れません。  
Steamのライブラリ>NeosVRを右クリック>起動オプションで設定
- -screen-fullscreen 0 -NeosVRをウインドウモードで起動
- -screen-fullscreen 1 -NeosVRをフルスクリーンで起動
- -screen-width -横の解像度を設定
- -screen-height -縦の解像度を設定。  
  
例  
「-screen-fullscreen 0 -screen-width 1280 -screen-height 720」で1280x720のウィンドウで起動できる。
  
## 過去に登録したがパスワードを忘れた/ログインできない
  
[[ダッシュメニュー]]ホームの左上の"ログイン/登録"をクリック、
  
"パスワードを忘れてしまった"をクリック
  
登録したメールアドレスを入力して"リカバリーコード送信"をクリック
   
すると、リカバリーコードが書かれたメールが送られてくるので、リカバリーコードを入力し、新しく設定したいパスワードを2回入力して、"新しいパスワード"をクリック
  
 
## ローカルデータベースが破損した場合
NeosVRをプレイ中、同期できなくなったり動作がおかしくなってしまうことがあるかもしれない。
Neosでこの破損が通知され、再起動を求められます。 再起動後も、Neosにまだ問題があるか、開始を拒否された場合、データベースを完全にクリアする必要があります。
  
その他にも、起動中に"sync fail see log file"のようなエラーが表示されて、ネームプレートがSteamのログイン名になってしまうような、動作がおかしくなることがあるかもしれない。そのときには下記を行って、若干の初期化をすると解消されるかもしれない。きちんと起動されないと、ログインが不完全で、自分の作ったアバターを利用することもできなくなる。
  
"C:\Users\<username>\AppData\LocalLow\Solirax"にアクセスしてNeosVR > NeosVR_Backupにリネーム。  
  
再起動するとダウンロードしなおせる。
それでもうまくいかない場合は、チームに連絡しよう。（公式Discordに連絡先などがある。）
  
原典（英語）  
http://wiki.neosvr.com/subdom/wiki/index.php?title=Frequently_Asked_Questions  
原典（日本語訳）  
http://wiki.neosvr.com/subdom/wiki/index.php?title=Frequently_Asked_Questions/ja   
  
## キャッシュファイルの場所
C:\Users\ [UserName]\AppData\LocalLow\Solirax\NeosVR\Assets  
C:\Users\ [UserName]\AppData\Local\Temp\Solirax\NeosVR  
(NeosVR JP discord 豆知識・テク 2020/3/18 orangeさん記事)  
  
## ログファイルの場所
Program Files (x86)\Steam\steamapps\common\NeosVR\Logs  
(NeosVR JP discord 豆知識・テク 2020/3/18 orangeさん記事)  

# バージョンについて
NeosVRに入っても誰にも会えない場合、自分のNeosVRのバージョンが最新かどうか確認しましょう。
バージョンが異なると、NeosVRで合うことはできません。
[[ダッシュメニュー]]のホームの右下に現在起動中のNeosVRのバージョンが確認できます。
最新のNeosVRのバージョンは[NeosVR公式Discord](https://discord.gg/NeosVR)の#neos-updatesチャンネルから確認することができます。

