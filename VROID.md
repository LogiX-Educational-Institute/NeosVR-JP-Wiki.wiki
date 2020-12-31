- [VRoidについて](#vroidについて)
  - [VRoidで作成したVRMアバターをNeosVRで使う](#vroidで作成したvrmアバターをneosvrで使う)
  - [VRoidで作成したVRMアバターをNeosVRに持ち込んだ時目や服のテクスチャがおかしい場合の修正方法](#vroidで作成したvrmアバターをneosvrに持ち込んだ時目や服のテクスチャがおかしい場合の修正方法)
  - [VRoidStudio製VRMをNeosVRに持っていくまで (霽月(せいげつ)≒たらちゃんの記事)](#vroidstudio製vrmをneosvrに持っていくまで-霽月せいげつたらちゃんの記事)
  - [VRMファイルが小さければ導入できる](#vrmファイルが小さければ導入できる)
  - [NeosVRにおけるVRMの直接の読み込みの実装について](#neosvrにおけるvrmの直接の読み込みの実装について)
  
# VRoidについて
## VRoidで作成したVRMアバターをNeosVRで使う
のうむ(@tpmpt206)さんからの情報
https://twitter.com/tpmpt206/status/1258348741616001024

準備
・VRoid StudioからVRM出力したファイル
・Blender(2.80)にCats Blender Pluginをインポート
・Blender(2.80)にVRM IMPORTERをインポート

※Blenderへのインポートについては以下のリンク先参照
【Blender初心者向け】Cats Blender PluginをつかってVRoidモデルを軽量化する
https://qiita.com/nyu___nS/items/abfd8c8edcb866b4c2d9

用意するVRMモデルについて
Vroid stadio最新バージョンを使用し、アバター出力時に添付のようにマテリアル数の削減「強」によりマテリアル数をを4以下にして出力する必要があります！
（髪の毛パーツとテクスチャ多いアバターは厳しいかも…）

手順(Blender)
①Cats Blender PluginでImportModelからVRMファイルをインポート
②Fix Modelの横のレンチからKeep Upper Chestにチェックを入れてFix 
③Export Model からFBXを出力

手順(Neos VR)
④ダッシュメニュー→ファイルブラウザーから
　出力したFBXモデルをダブルトリガー
⑤3Dモデル→レギュラー/アバター→ヒューマノイドの身長に自動設定→高度な設定でマテリアルをXiexe Toonに変更して下にスクロール後インポート
⑥ダッシュメニューのホーム→アバタークリエイターを選択し，出力されたヘッドセットとグローブをグラブしながらモデルに合わせる
　※表示画面にある6つの～の位置を合わせるを押すとある程度そろえてくれる
　※回転は直接つかんで，回転させる
⑦アバタークリエイターに目を設定が入っていると白目になるので外す
　※他の人にコピーされたくない場合はプロテクトアバターにチェックを入れる
⑧作成を押すとアバターの完成．トリガーを当てるとアバターを着れます
⑨アバターを装着した状態でダッシュメニューのインベントリーを開き青色下矢印のダウンロードマークを押して保存
　※「&#9825;」を押しておくと起動・ワールド移動時にデフォルトで選択アバターを装備できる


## VRoidで作成したVRMアバターをNeosVRに持ち込んだ時目や服のテクスチャがおかしい場合の修正方法
[こちら](https://github.com/Melnus/NeosVR-JPN_Wiki/wiki/zzz_Avatar_Base#%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88%E3%81%97%E3%81%9F%E3%83%A2%E3%83%87%E3%83%AB%E3%81%8C%E7%9C%9F%E3%81%A3%E7%99%BD)
  
[動画での説明](https://twitter.com/mikan3134/status/1238430644570447877)
    
VRMでの出力マテリアルは削減「強」にして2つに絞るのがおすすめです  
  ※マテリアル数が多いとどこにはりつけるかを探すのがとても大変  
  
【補足】  
髪の毛がないときは  
VRoid Studioで髪の毛だけのOBJエクスポートをして  
以下のオレンジさんの動画を参考にNeos VR内でアバターとくっつけると良いです  
https://twitter.com/mikan3134/status/1243746396752080897  
  
フリック(@TewiEwi_no96)さんからの情報  
https://twitter.com/TewiEwi_no96/status/1258596240314392576  
VRoidモデル限定ですが、アバタークリエイト時、BodyのDirectVisemeDriverのRRにエクストラアイのシェープキーが自動で割り当てられるので消すといいと思います！  
消さないと、うの発音で右目がぴくぴくします～　  
  
オレンジ(@mikan3134)さんからの情報  
https://twitter.com/mikan3134/status/1258581057378455552  
すばらしいまとめです！口を開けて目が笑っている笑顔  
白目になるのは実は正常で、Headの中にあるEyeManagerについているEyeRotationDriverから瞳の振り幅（MaxSwing）を小さくすれば大丈夫です。  
カメラ目線やユーザー目線の割合を設定できたり、瞳の動きにめちゃくちゃこだわって作られてるのでぜひ試してみてください！  
  
## VRoidStudio製VRMをNeosVRに持っていくまで (霽月(せいげつ)≒たらちゃんの記事)

https://note.com/seigetsu_vr/n/n783671bdf262

## VRMファイルが小さければ導入できる

小さ目のvrmファイルであれば、拡張子をglbに変更するだけで、Neosにドラッグ&ドロップするだけで持ってこれて、Avatar Creatorでちょこっと設定するだけでアバター化できました。
大きいvrmファイルだと、コンバート中にNeosごと引っ張られて落ちてしまいました。

今のところはこんな感じです。
■glbに拡張子を変えてNeosに持ってきたvrmファイルのアバター化のOK/NG
OK・・・ 1719KB
OK・・・ 4534KB
NG・・・21732KB
NG・・・87600KB

(discord #豆知識 努瓦(nuwaa)さんの投稿 2020/08/05）

## NeosVRにおけるVRMの直接の読み込みの実装について
これは計画中ですが、現在はオブジェクトID/ライセンスシステムを待っています。

以前Discordで議論されたように、VRMの一部にはアバターの使用方法や配布方法に関するライセンス情報があります。現在のところ、その情報はインポート中に失われてしまい、問題になる可能性があるので、それまでは統合する予定はありません。

https://github.com/Frooxius/NeosPublic/issues/863　からの訳

(discord #wiki Melnusさんの投稿 2020/08/10)
