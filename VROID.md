- [VRoidアバターをNeosVRへ持っていく](#vroidアバターをneosvrへ持っていく)
  - [VRoidでアバターをエクスポートする](#vroidでアバターをエクスポートする)
  - [準備](#準備)
    - [Blenderをインストールする](#blenderをインストールする)
    - [VRM IMPORTERをインストールする](#vrm-importerをインストールする)
    - [Cats Blender Pluginをインストールする](#cats-blender-pluginをインストールする)
  - [VRMをBlenderにインポートする](#vrmをblenderにインポートする)
  - [モデル修正](#モデル修正)
  - [モデルをFBXで出力する](#モデルをfbxで出力する)
  - [Neos VRへFBXをインポートする](#neos-vrへfbxをインポートする)
  - [調整する](#調整する)
    - [マテリアルの設定](#マテリアルの設定)
    - [目の動きを調整する](#目の動きを調整する)
    - [リップシンクを調整する](#リップシンクを調整する)
- [その他VRMについて](#その他vrmについて)
  - [VRMファイルが小さければ導入できる](#vrmファイルが小さければ導入できる)
  - [NeosVRにおけるVRMの直接の読み込みの実装について](#neosvrにおけるvrmの直接の読み込みの実装について)


# VRoidアバターをNeosVRへ持っていく
**注意**：UnityからFBX Exporterで出力したモデルは、そのままではNeosVRに読み込むと壊れます。VRMをBlenderで読み込み、変換したほうが無難でしょう。
## VRoidでアバターをエクスポートする
マテリアル数を削減しておくと、後の設定が楽になります。
   
## 準備
### Blenderをインストールする
[Blender公式](https://www.blender.org/download/)(ver2.91.0執筆時)
言語を日本語にするといいです。開いた時に表示されているBox, Camera, Lightは削除しておきましょう。
  
### VRM IMPORTERをインストールする
次のページからダウンロードします。  
[VRM_IMPORTER_for_Blender](https://github.com/saturday06/VRM_IMPORTER_for_Blender)
   
Blenderを開いて、左上の 編集＞プリファレンス＞アドオン＞インストール
で先程ダンロードしたVRM_IMPORTERのZIPファイルを選択して、アドオンをインストールします。  
上のタブのテスト中を選択すると、VRM_IMPORTERが出てくるのでチェックを付けてこのウィンドウは閉じます。
   
### Cats Blender Pluginをインストールする
次のページからダウンロードします。
[Cats Blender Plugin](https://github.com/GiveMeAllYourCats/cats-blender-plugin)
　  
Blenderを開いて、左上の 編集＞プリファレンス＞アドオン＞インストール
で先程ダンロードしたCats Blender PluginのZIPファイルを選択して、アドオンをインストールします。  
上のタブのコミュニティを選択すると、Cats Blender Pluginが出てくるのでチェックを付けてこのウィンドウは閉じます。
　  
## VRMをBlenderにインポートする
Blender画面左上の"<"ボタンを押します。  
出てきたメニューから、CATSタブを選択して、モデルのインポートを押します。
　  
VRMファイルを選択して、インポートします。  
暫く待つとモデルがインポートされます。  
インストールすると、VRMがあるフォルダに画像フォルダが生成されます。
  
## モデル修正
モデルがインポートできたら、CATSのメニューから"モデル修正"を押します。
少し待つと、画像がモデルに適応され、ボーンも最適化されます。
  
## モデルをFBXで出力する
CATSのメニューから"モデルのエクスポート"を押します。  
保存したいフォルダを開いて、"FBXをエクスポート"を押します。
  
## Neos VRへFBXをインポートする
[アバター作成](https://github.com/LogiX-Educational-Institute/NeosVR-JP-Wiki/wiki/AvatarCreation)ページの[モデルのインポート](https://github.com/LogiX-Educational-Institute/NeosVR-JP-Wiki/wiki/AvatarCreation#%E3%83%A2%E3%83%87%E3%83%AB%E3%81%AE%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88)にある手順でFBXをインポートします。
  
## 調整する
### マテリアルの設定
VRoidの場合、顔のマテリアルについてはBlendModeを"Cutout"にして、AlphaClipを0.5程度に調整します。
  
  
### 目の動きを調整する
VRoidアバターは標準では目の動きが大きすぎで白目になってしまうので、動きの大きさを調整します。
参照[アバターの目の動きが大きい](https://github.com/LogiX-Educational-Institute/NeosVR-JP-Wiki/wiki/AvatarCreation#%E3%82%A2%E3%83%90%E3%82%BF%E3%83%BC%E3%81%AE%E7%9B%AE%E3%81%AE%E5%8B%95%E3%81%8D%E3%81%8C%E5%A4%A7%E3%81%8D%E3%81%84)

### リップシンクを調整する
VRoidアバターは、顔のメッシュのDirectVisemeDriverのRRにまばたきのシェープキーが自動で割り当てられてしまうので、
RRの右側の(〇/)を押して、割当を外します。
 

リップシンクのシェイプキーを[[グラブ]]して、DirectVisemeDriverのaa, E, ih, oh, ou の項目で離して設定しましょう。
参照[リップシンクの設定](https://github.com/LogiX-Educational-Institute/NeosVR-JP-Wiki/wiki/AvatarCreation#%E3%83%AA%E3%83%83%E3%83%97%E3%82%B7%E3%83%B3%E3%82%AF%E3%81%AE%E8%A8%AD%E5%AE%9A)

# その他VRMについて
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
