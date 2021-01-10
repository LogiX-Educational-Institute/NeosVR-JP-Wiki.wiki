- [ファイルブラウザ](#ファイルブラウザ)
  - [インポートするファイルの権利について(重要)](#-インポートするファイルの権利について重要)
  - [ファイルブラウザの操作](#ファイルブラウザの操作)
  - [ファイルアイテム](#ファイルアイテム)
- [インポート](#インポート)
  - [対応しているファイル形式](#対応しているファイル形式)
    - [Unity](#unity)
  - [インポートする](#インポートする)
    - [ファイルブラウザからインポート](#ファイルブラウザからインポート)
    - [デスクトップからインポート](#デスクトップからインポート)
  - [インポーター](#インポーター)
    - [フォルダインポーター](#フォルダインポーター)
    - [モデルインポーター](#モデルインポーター)
    - [その他のインポーター](#その他のインポーター)
- [エクスポート](#エクスポート)
  - [対応しているファイル形式](#対応しているファイル形式-1)
  - [エクスポートする](#エクスポートする)
- [Tips](#tips)
  - [ファイルブラウザの操作ができない](#ファイルブラウザの操作ができない)
  - [インスペクターからエクスポート](#インスペクターからエクスポート)


# ファイルブラウザ
[[ダッシュメニュー]]のファイルブラウザを使用して自分のPC内のファイルを見ることができる。
PCからNeosVRへファイルをインポート(アップロード)したり、NeosVRからPCへファイルをエクスポート(ダウンロード)できる。   
  
## インポートするファイルの権利について(重要)
ファイルをインポートする時は、利用規約を確認しよう。  
購入したファイルなど、他の人が使用したり保存されると困るものをインポートするときは、ローカルや権限を適切に設定したセッションで操作すること。
  
他の人に保存されると困るものは"[[SimpleAvatarProtection]]"コンポーネントを設定すると、自分以外が保存することは出来なくなる。  
また、ライセンス情報を入力できる"[[License]]"コンポーネントもある。  
  
他の人が出したオブジェクト（アイテム）を保存したいときも、ひと声かけるようにすると、安心です。  
  
## ファイルブラウザの操作
ファイルブラウザではファイルを[[トリガー]]で選択し、フォルダを[[ダブルトリガー]]することで階層の移動ができる。  
  
- 右上のボタン

|||
|:---|:---|
|四角に右上斜め矢印|選択したファイル、フォルダをNeosVRへインポートする|
|ファイル|ファイルアイテムとして読み込む(下記)|
|＋|[[グラブ]]しているオブジェクトをエクスポートする。何も[[グラブ]]していない場合は新しくフォルダを作る|
|グルグル矢印|現在のファイル(ディレクトリ)を再読み込みする|
  
## ファイルアイテム
対応していないファイルも、ファイルアイテムとして取り込んで、他のユーザーと共有することができる。  
ファイルアイテムにしてトリガーを押すとインポート、エクスポート出来る。 インポートはNeosVRに対応した形式であれば、対応した形式としてインポート。  
エクスポートは自分のPCの ユーザーフォルダ > ドキュメント > Neos VR にファイルが保存される。  
  

# インポート
## 対応しているファイル形式
（多いのでおりたたみ）
  
<details>
<summary>3Dモデル</summary>
<br>Autodesk ( .fbx ) - FBX 2011, 2012 or 2013, それより新しい形式は動作しない。
<br>Collada ( .dae )
<br>glTF ( .gltf, .glb )
<br>Blender 3D ( .blend )
[[Blenderソフト>https://www.blender.org/]]をインストールしておくと、NeosVRがバックグラウンドでBlenderを使用してインポートするため、.blendファイルのサポートが向上する。
<br>3ds Max 3DS ( .3ds )
<br>3ds Max ASE ( .ase )
<br>Wavefront Object ( .obj )
<br>Industry Foundation Classes (IFC/Step) ( .ifc )
<br>XGL ( .xgl,.zgl )
<br>Stanford Polygon Library ( .ply )
<br>AutoCAD DXF ( .dxf )
<br>LightWave ( .lwo )
<br>LightWave Scene ( .lws )
<br>Modo ( .lxo )
<br>Stereolithography ( .stl )
<br>DirectX X ( .x )
<br>AC3D ( .ac )
<br>Milkshape 3D ( .ms3d )
<br>TrueSpace ( .cob,.scn )
<br>モーションキャプチャ形式
<br>Biovision BVH ( .bvh )
<br>CharacterStudio Motion ( .csm )
<br>グラフィックエンジン形式
<br>Ogre XML ( .xml )
<br>Irrlicht Mesh ( .irrmesh )
<br>Irrlicht Scene ( .irr )
<br>ゲームファイル形式
<br>Quake I ( .mdl )
<br>Quake II ( .md2 )
<br>Quake III Mesh ( .md3 )
<br>Quake III Map/BSP ( .pk3 )
<br>Return to Castle Wolfenstein ( .mdc )
<br>Doom 3 ( .md5#  )
<br>Valve Model ( .smd,.vta )
<br>Open Game Engine Exchange ( .ogex )
<br>Unreal ( .3d )
<br>その他の形式
<br>BlitzBasic 3D ( .b3d )
<br>Quick3D ( .q3d,.q3s )
<br>Neutral File Format ( .nff )
<br>Sense8 WorldToolKit ( .nff )
<br>Object File Format ( .off )
<br>PovRAY Raw ( .raw )
<br>Terragen Terrain ( .ter )
<br>3D GameStudio (3DGS) ( .mdl )
<br>3D GameStudio (3DGS) Terrain ( .hmp )
<br>Izware Nendo ( .ndo )
[[FreeCADソフト>https://www.freecadweb.org/]]をデフォルトのディレクトリにインストールしておけば、以下のCADファイルのインポートが可能になる
<br>STEP Files (ISO 10303-21) ( .stp, .step )
<br>Open CAD format ( .oca, .gcad )
<br>Abaqus (.inp )
<br>CAD data NBSIR 80-1978 ( .iges, .igs )
<br>BREP Files ( .brep, .brp )
<br>Inventor ( .iv )
</details>
  
  
<details>
<summary>アニメーション</summary>
<br>FBXにアニメーションを設定してインポートする
</details>
  
  
<details>
<summary>点群</summary>
<br>すべての3Dフォーマット（↑3Dモデル）
<br>LAZ/LAS LiDAR format ( .laz, .las )
<br>ASCII PTS ( .pts )
</details>


<details>
<summary>画像</summary>
<br>BMP files [読み書き]
<br>Dr. Halo CUT files [読み]
<br>DDS files [読み]
<br>EXR files [読み書き]
<br>Raw Fax G3 files [読み]
<br>GIF files [読み書き]
<br>HDR files [読み書き]
<br>ICO files [読み書き]
<br>IFF files [読み]
<br>JBIG files [読み書き]
<br>JNG files [読み書き]
<br>JPEG/JIF files [読み書き]
<br>JPEG-2000 File Format [読み書き]
<br>JPEG-2000 codestream [読み書き]
<br>JPEG-XR files [読み書き]
<br>KOALA files [読み]
<br>Kodak PhotoCD files [読み]
<br>MNG files [読み]
<br>PCX files [読み]
<br>PBM/PGM/PPM files [読み書き]
<br>PFM files [読み書き]
<br>PNG files [読み書き]
<br>Macintosh PICT files [読み]
<br>Photoshop PSD files [読み]
<br>RAW camera files [読み]
<br>Sun RAS files [読み]
<br>SGI files [読み]
<br>TARGA files [読み書き]
<br>TIFF files [読み書き]
<br>WBMP files [読み書き]
<br>WebP files [読み書き]
<br>XBM files [読み]
<br>XPM files [読み書き]
</details>
  
    
<details>
<summary>音声</summary>
<br>WAV
<br>FLAC
<br>OGG Vorbis
<br>MP3（VideoTextureProviderとして読み込まれるが、StaticAudioClipProviderでも使用可能）
<br>音声ファイルはNeosVR内で相互に変換できる
</details>
  
    
<details>
<summary>動画</summary>
<br>MP4（H.264）
<br>WebM（VP9）
後者を使用するほうが良いとのこと  
  
[NeosVR公式Discord(Enverexさん)](https://discord.com/channels/402159838827905024/439422161657135106/718133769369813093)
</details>
  
    
<details>
<summary>ストリーミング(配信)</summary>
<br>YouTube/YouTubeLive（** 動画URLをコピーし、Neos VRのウィンドウにペーストするだけで再生可能** ）
<br>Twitch
</details>

  
    
<details>
<summary>フォント</summary>
<br>TrueTypeフォント (.ttf)
</details>
  
    
<details>
<summary>テキスト</summary>
<br>text file（.txt）
</details>


### Unity
[[Patreon]]の支援者向けに、UnitySDKが提供されている。（詳しくは[[UnitySDK]]へ）

## インポートする
### ファイルブラウザからインポート
ファイルブラウザでインポートしたい物を選択して、[[ダブルトリガー]]するか、選択した状態で四角矢印を押すとインポートできる。
複数の物を読み込む時は、フォルダ内のものをまとめてインポートできる（バッチインポート）  
  
### デスクトップからインポート
デスクトップから、NeosVRのウィンドウへ直接ドラック&ドロップすることでもインポートできる。    
    
Alt+EnterでNeosVRのフルスクリーンとウィンドウの切り替えができる。  
    

## インポーター
インポートしようとする物によっては、形式を指定するためのインポーターパネルが表示される。  
  
### フォルダインポーター
フォルダを選択した時
 
- 個別インポート:フォルダ内のファイルを個別に指定してインポート
- バッチインポート:フォルダ内のファイルを形式を纏めて指定してインポート(対応していないファイルはファイルアイテムになる)
- Image slices as volumetric texture:ファイル内の画像を3Dテクスチャとしてインポート
- image slices as volumetric texture(grayscale):グレイスケールの3Dテクスチャとしてインポート
  
### モデルインポーター
  

基本的に大抵の3Dモデルをインポートするには、3Dモデル > レギュラー/アバター > 自動スケール(不明なスケール) と選択していけばよい。  
インポート時のマテリアル(シェーダー)を指定したい場合などは、高度な設定で調整してインポート実行する。  
  
  
### その他のインポーター
 
表示されている通りのものを選択すれば良いので、解説は省略する。
- Rawファイルを選択すれば、ファイルアイテムとしてインポートされる。
  
# エクスポート
## 対応しているファイル形式
基本的にはインポートした時のファイル形式でエクスポートされます。  
エクスポート時に指定できることもあります。(画像、3Dモデル)  
  
<details>
<summary>3Dモデル</summary>
<br>Collada digital asset exchange ( .dae )
<br>Wavefront OBJ ( .obj )
<br>Stanford Polygon Library (.ply)
<br>Autodesk FBX ( .fbx )
<br>Standard Triangulated Language (.stl)
<br>DirectX Model Format (.x)
<br>The GL Transmission Format (.gltf)
<br>ASSファイル (.assbin, .assxml)
</details>
  
3Dモデルのエクスポートでは、シェイプキーは含まれない。  
テクスチャが設定された3Dモデルでは、テクスチャは別ファイルとしてエクスポートされる。  
  
  
<details>
<summary>画像</summary>
<br>JPG
<br>PNG （アルファチャンネルを含む）
<br>OpenEXR Image (.EXR)
<br>LUT
</details>
  
音声  
- インポート時と同じフォーマットでエクスポートされる。  
動画  
- インポート時と同じフォーマットでエクスポートされる。  
フォント  
- TrueTypeフォント (.ttf)  
テキスト  
- text file（.txt）  
  
    
## エクスポートする
エクスポートしたいものを[[グラブ]]して、ファイルブラウザの[+]を押すと、エクスポートウィザードが表示されうる。
  
エクスポートウィザードでファイル名を入力できる。エクスポートするものによっては形式を指定できるので、指定した後に"export"を押す。  
容量の大きなものは、エクスポートに時間がかかることもある。  
  
- エクスポートできない時  
ドライブのルートにはエクスポートできない、ファイルを作ってその中にエクスポートしよう。  
また、権限の無い階層ではエクスポートできないので、別のフォルダにエクスポートをためそう。  
  
# Tips
## ファイルブラウザの操作ができない
ファイルの多いフォルダを開いたときなどファイルブラウザが壊れて操作できなくなることがある。  
その際はNeosVRを再起動するか、デスクトップからファイルをNeosVRのウインドウに直接ドラッグ&ドロップすることで、読み込んで下さい。  
  
## インスペクターからエクスポート
インスペクターのスロットをグラブすることでも、エクスポートは可能。  



