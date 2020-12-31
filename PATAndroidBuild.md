- [NeosVR Android buildについて](#neosvr-android-buildについて)
- [Android buildを入手する](#android-buildを入手する)
- [機器へのインストール](#機器へのインストール)
  - [OculusQuest](#oculusquest)
# NeosVR Android buildについて
- Android版は現在ベータ版であり、Patreonの支援者（月額$12以上）に公開されている。
- OculusQuestやスマホなどAndroidデバイスに導入できる。
- PC版のフレンドと同じセッション（ワールド）に入るにはバージョンを合わせる必要がある。
- 現在はPC版がアップデートされた1日後くらいに、Android版にもアップデートが来て利用できるようになる。  
  
**あくまでベータ版であるので、Patreon支援者だから試してみようかな、くらいに考えておくのが良いでしょう。Android build目的に課金するのはおすすめできない。2020年12月現在は、安定性や動作の重さの関係から常用するには難がある。**  
  

# Android buildを入手する
Neos VRのPatreonで月額12ドル以上のプランを支援し、Discord連携をして#android-testersチャンネルに参加する。
"ピン留めされたメッセージ"を確認すると、コードを入手できる。
コードをSteamのベータタブに入力し、「android-preview - Includes APK builds」のベータを選択する。
  
NeosVRのアップデートが終了すると。NeosVRのフォルダ（C:\Program Files (x86)\Steam\steamapps\common\NeosVR）内に
Android Buildsフォルダが作成される。

・もし、Android Buildsフォルダ内に"NeosOculus.apk"が見つからない場合は、バージョンアップ後すぐで、まだAndroid版のbuildが終わってない可能性がある。
PC版のアップデート1日後くらいで追加される。

# 機器へのインストール
.apkファイルを利用したいAndroidデバイスへインストールする

OculusQuestにはNeosOculus.apkをインストールする
NeosClassroomOculus.apkは教育用、Neos.apkはQuest以外のAndroidデバイス向けビルドとなっている。

## OculusQuest
OculusQuest/OculusQuest2へアプリをインストールするには、Side Questを利用する方法が簡単です。
下記ページが詳しいので、参照して下さい。
[SideQuestを使ってOculusQuestにapkファイルをインストールしよう！](https://vracademy.jp/development/install_sidequest/)

C:\Program Files (x86)\Steam\steamapps\common\NeosVR\Android Builds 内の
"NeosOculus.apk"をインストールする。
