- [アバターをアップロードしてみよう](#アバターをアップロードしてみよう)
  - [基本的な流れ](#基本的な流れ)
  - [アバタークリエイター各項目の説明](#アバタークリエイター各項目の説明)
    - [対称モード](#対称モード)
    - [ツールアンカーを表示](#ツールアンカーを表示)
    - [Volume Meterをセットアップ](#volume-meterをセットアップ)
    - [目をセットアップ](#目をセットアップ)
    - [''プロテクトアバター''](#プロテクトアバター)
    - [足を指定](#足を指定)
    - [腰を指定](#腰を指定)
    - [頭の前方向を揃える](#頭の前方向を揃える)
    - [頭の上方向を揃える](#頭の上方向を揃える)
    - [頭の右方向を揃える](#頭の右方向を揃える)
    - [頭の中心を揃える](#頭の中心を揃える)
    - [手の位置をあわせる](#手の位置をあわせる)
    - [ツールアンカーの位置を揃える](#ツールアンカーの位置を揃える)
  - [ボーン構成の注意点など](#ボーン構成の注意点など)
    - [ヒューマノイドボーンはボーンの名前で自動で割り当てられます。](#ヒューマノイドボーンはボーンの名前で自動で割り当てられます)
    - [インポート時に自動的に割り当てられるので、誤挿入をさけるためjawやLeft/Right Eyesなどのボーンを使用しなくてもつけておこう。](#インポート時に自動的に割り当てられるので誤挿入をさけるためjawやleftright-eyesなどのボーンを使用しなくてもつけておこう)
    - [まばたきには"blink", "wink", "eye close" + "left" / "right"が必要。](#まばたきにはblink-wink-eye-close--left--rightが必要)
  - [アバターのセーブの仕方](#アバターのセーブの仕方)
  - [他のアバターに着替えたいときには](#他のアバターに着替えたいときには)
  - [デフォルトアバターにするには](#デフォルトアバターにするには)
- [手っ取り早くアバターが欲しい](#手っ取り早くアバターが欲しい)
  - [ペンで書いたらくがきをアバターにする](#ペンで書いたらくがきをアバターにする)
  - [画像をアバターにする](#画像をアバターにする)
  - [アバター作成用ワールドへ行く](#アバター作成用ワールドへ行く)
  - [アバタークリエイターを使う](#アバタークリエイターを使う)
    - [軽量アバタークリエーターをつかう](#軽量アバタークリエーターをつかう)
    - [公開されているアバタークリエーター](#公開されているアバタークリエーター)
- [アバターTIPS](#アバターtips)
  - [インポートしたモデルが真っ白](#インポートしたモデルが真っ白)
  - [取り込んだアバターが変形してしまう](#取り込んだアバターが変形してしまう)
  - [アバターのサイズを変える](#アバターのサイズを変える)
  - [アバターのプロテクトをかけ忘れた。あとからかけられる？](#アバターのプロテクトをかけ忘れたあとからかけられる)
  - [アバターにプロテクトがかけられない](#アバターにプロテクトがかけられない)
- [頭・髪まわりトラブルシューティング](#頭髪まわりトラブルシューティング)
  - [アバターの髪やメッシュが邪魔で前が見えない](#アバターの髪やメッシュが邪魔で前が見えない)
  - [取り外しができる帽子をつける](#取り外しができる帽子をつける)
- [手・指まわりトラブルシューティング](#手指まわりトラブルシューティング)
  - [指を動かすには](#指を動かすには)
  - [自分が今、着ていないHumanoidアバターの指を動かす方法ってありますか？](#自分が今着ていないhumanoidアバターの指を動かす方法ってありますか)
  - [ツールシェルフが袖に埋まってしまってうまく使えません](#ツールシェルフが袖に埋まってしまってうまく使えません)
- [アバターの準備の他の方法について](#アバターの準備の他の方法について)
- [動画など](#動画など)


# アバターをアップロードしてみよう
## 基本的な流れ
基本の形式はFBXかBlenderファイル  
  
ダッシュメニュー > ファイルブラウザー >自分の出したいものが入っているフォルダからダブルクリックでモデル等をインポートできる。  
出てきた画面(モデルインポーター)で、3Dモデル > レギュラー/アバター > ヒューマノイドの身長に自動設定 > 高度な設定　を順番に選択する。
アニメ調のモデルの場合はマテリアルをXiexe Toonにしてインポートを押す。(この時点で真っ白でも、テクスチャは後から設定できる。下記)  
出した後、ホームのアバタークリエイターを押す（黄色い球と各パーツが合わさったものがでる）。  
HMDをアバターの大体の頭の位置に合わせた後、アバタークリエイターのパネルの"頭の前方向を揃える""頭の上方向を揃える""頭の右方向を揃える""頭の中心を揃える""手の位置をあわせる"を順番にクリック。  
大体の位置に合わせてくれるが、手の向きが違う場合は自分で掴んで合わせる。（手首の位置を合わせて、指先がアバターから少し出ているくらいがベスト）
作成を押すとアバター化できる。  
(販売アバターなどは他の人が着れないようにするために、プロテクトアバターのチェックが入っていることを確認しよう)  
  
また、NeosVRは基本的に"Humanoid:ヒューマノイド（人型）"のモデルをサポートしているため、それ以外だとアバター作成は可能だが、VRHMDの頭の部分にモデルが固定され、デフォルト設定の手のモデルが挿入される。  
  
## アバタークリエイター各項目の説明
  
### 対称モード
　左右を頭を中心とした対称にする。
　手はお互いに影響し合い、頭を動かすと右手は動かず頭を中心に左手が動き対称を取ろうとする。
　
### ツールアンカーを表示
　ツールを保持する位置を設定できるようにする。
　それぞれのオブジェクトは以下の位置を設定する。
- 円錐がTool Tipやポインターの接続点
- Menuはリングメニューの出る場所
- 玉はGroupの有効範囲
- 平行四辺形はツールホルダー([[ツールシェルフ]])
  
### Volume Meterをセットアップ
　Logixで声の音量を扱えるようにする。  
  
### 目をセットアップ
　VRchat互換性のあるまばたきやアイトラッキング可能なHMDを使用した際のシェイプキー等の設定が行われます。  
　瞬きに設定されるシェイプキーの名前は"blink", "wink", "eye close" + "left" / "right".です。  
  
### ''プロテクトアバター''
　アバターの保護。これにチェックを入れて生成したアバターは他人が使用したり構成するデータを保存することから保護される。  
  
### 足を指定
　足のボーンを設定できるようになる。
　チェックを入れない場合、自動で脚のボーンは設定される。
  
### 腰を指定
　Hipsのボーンを設定できるようになる。
　チェックを入れない場合、自動でHipsのボーンは設定される。

### 頭の前方向を揃える
　押すと今HMDの入った黄色い玉が接しているボーンとZの回転を一致させる。正面から見た際の傾きが無くなる。
  
### 頭の上方向を揃える
　押すと今HMDの入った黄色い玉が接しているボーンとYの回転を一致させる。真上から見た際の傾きが無くなる。
  
### 頭の右方向を揃える
　押すと今HMDの入った黄色い玉が接しているボーンとXの回転を一致させる。真横から見た際の傾きが無くなる。  
  
### 頭の中心を揃える
　押すと今HMDの入った黄色い玉が接しているボーンとXの座標を一致させる。正面から見た時の中心のずれが無くなる
　触れているボーンが無い場合、ワールドの原点にX座標が合う。
  
### 手の位置をあわせる
　押すと今HMDの入った黄色い玉が接しているボーンからHandsのボーンを推測し右手の座標を合わせる。
　しかし、違う向きになることが多い。
  
### ツールアンカーの位置を揃える
　押すとToolTipの接続点が指先と同じ向きを向く。
  
## ボーン構成の注意点など
### ヒューマノイドボーンはボーンの名前で自動で割り当てられます。
　日本語やタイプミス、別のボーンにキーワードが含まれるなど、うまく設定されないことがあります。Blenderでボーンの名前を変えましょう。
- NeosVRでのボーン命名規則  
  
Hips/Pelvis: hips, pelvis, root  
Spine: spine, chest  
Chest: spine, chest, ribcage  
Neck: neck  
Head: head  
  
Shoulder: shoulder, clavicle, collar, collarbone  
Upper Arm: upperarm, arm, bicep  
Lower Arm: forearm, lowerarm, elbow  
Hand: hand, wrist, palm  
  
Thumb: thumb  
Index: index  
Middle: middle  
Ring: ring  
Pinky: pinky, little  
  
Upper Leg: leg, upleg, thigh, upperleg, hip  
Lower Leg: leg, calf, knee, shin  
Foot: foot, ankle  
Toes: toe, ball, toebase, toes  
  
[公式Wiki Humanoid Rig Requirements for IK](https://wiki.neos.com/Humanoid_Rig_Requirements_for_IK)

### インポート時に自動的に割り当てられるので、誤挿入をさけるためjawやLeft/Right Eyesなどのボーンを使用しなくてもつけておこう。

※Eye Managerに関してはボーンの構成でHead直下にEyeボーンがあり、ウェイトがなくても存在すれば割り当て、ボーンの情報をアバターの目として登録する。続いてブレンドシェイプのまばたき（下記参照）に対応したものを探索したのち割り当てる模様。ウェイトがない場合当然視線が反映されないが、まばたきのみ必要なときなどに必要であろう。

左がeye boneをつけていないアバター、右がつけているもので、同一モデルである。
  

### まばたきには"blink", "wink", "eye close" + "left" / "right"が必要。
**日本語などのモーフを作成しないようにしよう。**


## アバターのセーブの仕方
出来上がったアバターは[[インベントリ]]に格納します。フォルダを専用に作っておくといいでしょう。
[[インベントリ]]を表示させます。アバターをグラブしながら、もう一方の手で、インベントリの緑色の"＋"アイコンを[[プライマリーアクション]]します。これで[[インベントリ]]に表示されていればセーブされています。
あるいは、現在、着ているアバターを保存したいのであれば、[[インベントリ]]の上の薄い青色の↓矢印アイコンを[[プライマリーアクション]]します。
セーブするときには[[装備]]したり、アバターに付けたオブジェクトごとセーブすることができます。アバターに関係するオブジェクトをもらったときにはセーブしておきましょう。

## 他のアバターに着替えたいときには
[[インベントリ]]からアバターを選んで上の雷アイコンを[[プライマリーアクション]]します。

## デフォルトアバターにするには
また現在、着ているアバターをデフォルトのアバターにしたいのであれば、[[インベントリ]]でアバターを選んでの上のハートアイコンを[[プライマリーアクション]]します。

# 手っ取り早くアバターが欲しい

以下の3つの方法を紹介できる。

## ペンで書いたらくがきをアバターにする
まずは[[GeometryLineBrushTip]]で適当に絵を描く。
一筆書きで書いた絵が一つのメッシュになる。とりあえず丸を三つ書いておけばいいだろう。
次にDevtooltipでInspectorをひらき、Strokeとあるものを選択。
つかんで頭にしたい部分にむかって落とすと親子状態になる。これを繰り返して頭＞左/右手の状態になるだろう。
その状態でAvatarCreatorを起動してセットアップすればアバターの完成である。
[＋]で保存しておこう

## 画像をアバターにする
File Browserから適当に画像をドロップしてAvatar Creatorを起動、位置をあわせてセットアップすればアバターができる。
[＋]で保存しておこう。

## アバター作成用ワールドへ行く
公開ワールドリンク集[[WorldLinks]]に公開されているアバターを導入できるワールドが紹介されている。そこのワールドで調整および導入ができる。


## アバタークリエイターを使う

### 軽量アバタークリエーターをつかう
オレンジさん、もふやんさんが開発した軽量アバタークリエーター"NeoRoid"をつかうと、その場で好きなアバターを作ることができます。
<blockquote class="twitter-tweet"><p lang="ja" dir="ltr">VR内で作ったアバターを共有できるシステムができました！🥳<br>（作者 <a href="https://twitter.com/rhenium_vrc?ref_src=twsrc%5Etfw">@rhenium_vrc</a> さん）<br><br>『NeoRoid Hub』ではかわいいNeoRoidに着替えたり、アップロードしたりできます😄<br><br>気軽にアバター生活を楽しみましょ～！👍<br>アクセスはこちら！👇<a href="https://t.co/OjcysiVCRW">https://t.co/OjcysiVCRW</a><a href="https://twitter.com/hashtag/NeosVR?src=hash&amp;ref_src=twsrc%5Etfw">#NeosVR</a> <a href="https://twitter.com/hashtag/NeoRoid?src=hash&amp;ref_src=twsrc%5Etfw">#NeoRoid</a> <a href="https://twitter.com/hashtag/%E8%BB%BD%E9%87%8F%E3%82%A2%E3%83%90%E3%82%BF%E3%83%BC?src=hash&amp;ref_src=twsrc%5Etfw">#軽量アバター</a> <a href="https://t.co/uBFfpLRjEL">pic.twitter.com/uBFfpLRjEL</a></p>&mdash; オレンジ (@mikan3134) <a href="https://twitter.com/mikan3134/status/1311244400089952256?ref_src=twsrc%5Etfw">September 30, 2020</a></blockquote> 

### 公開されているアバタークリエーター
<details><summary>格納</summary>
<blockquote class="twitter-tweet"><p lang="ja" dir="ltr"><a href="https://twitter.com/hashtag/NeosVR?src=hash&amp;ref_src=twsrc%5Etfw">#NeosVR</a> <a href="https://twitter.com/hashtag/%E3%83%8B%E3%82%A2%E3%83%8A?src=hash&amp;ref_src=twsrc%5Etfw">#ニアナ</a> <br><br>Build a 2a7s_2ero<br>公開しました＝ω＝<br><br>しげひろさん(<a href="https://twitter.com/gaku2_sigehiro?ref_src=twsrc%5Etfw">@gaku2_sigehiro</a>)の作成された3DモデルをNeosVR上で改変してそのままお迎え出来ます！<br>個性を持ったアバターを着る時代になったら嬉しいなω<br><br>▼ワールドURL▼<a href="https://t.co/tNU9j4ufsM">https://t.co/tNU9j4ufsM</a> <a href="https://t.co/EE1upM04ki">pic.twitter.com/EE1upM04ki</a></p>&mdash; フリック@はぐれプログラマー/仮想世界創造機構-VCM (@TewiEwi_no96) <a href="https://twitter.com/TewiEwi_no96/status/1266480400936824832?ref_src=twsrc%5Etfw">May 29, 2020</a></blockquote> 

<blockquote class="twitter-tweet"><p lang="ja" dir="ltr"><a href="https://twitter.com/hashtag/NeosVR?src=hash&amp;ref_src=twsrc%5Etfw">#NeosVR</a> <a href="https://twitter.com/hashtag/%E3%83%A8%E3%83%84%E3%83%AB?src=hash&amp;ref_src=twsrc%5Etfw">#ヨツル</a><br><br>Build a 2a-7-4/RRRR 公開しました＝ω＝<br><br>しげひろさん(<a href="https://twitter.com/gaku2_sigehiro?ref_src=twsrc%5Etfw">@gaku2_sigehiro</a>)の作成されたヨツルちゃんをNeosVR上で改変してそのままお迎え出来ますω<br><br>▼ワールドURL▼<a href="https://t.co/a96JvTu2c5">https://t.co/a96JvTu2c5</a> <a href="https://t.co/pLSzY7Rtr7">pic.twitter.com/pLSzY7Rtr7</a></p>&mdash; フリック@はぐれプログラマー/仮想世界創造機構-VCM (@TewiEwi_no96) <a href="https://twitter.com/TewiEwi_no96/status/1267799221001805824?ref_src=twsrc%5Etfw">June 2, 2020</a></blockquote> 

<blockquote class="twitter-tweet"><p lang="ja" dir="ltr"><a href="https://twitter.com/hashtag/NeosVR?src=hash&amp;ref_src=twsrc%5Etfw">#NeosVR</a> <a href="https://twitter.com/hashtag/%E3%82%AF%E3%83%BC%E3%83%AB%E3%82%AF?src=hash&amp;ref_src=twsrc%5Etfw">#クールク</a><br><br>Build a 2a-7-4/XXXX<br>公開しました＝ω＝<br><br>しげひろさん(<a href="https://twitter.com/gaku2_sigehiro?ref_src=twsrc%5Etfw">@gaku2_sigehiro</a>)の作成されたクールクちゃんをNeosVR上で改変してそのままお迎え出来ますω<br><br>▼ワールドURL▼<a href="https://t.co/a96JvTu2c5">https://t.co/a96JvTu2c5</a> <a href="https://t.co/FpGmGaTpJh">pic.twitter.com/FpGmGaTpJh</a></p>&mdash; フリック@はぐれプログラマー/仮想世界創造機構-VCM (@TewiEwi_no96) <a href="https://twitter.com/TewiEwi_no96/status/1268561282543697920?ref_src=twsrc%5Etfw">June 4, 2020</a></blockquote> 

</details>





# アバターTIPS
## インポートしたモデルが真っ白
VRMからFBXする場合
- UnityにFBXExporterを入れて変換する
- Blenderで変換する
出力の際にテクスチャを出力する、もしくはテクスチャを含むフォルダをNeos上にアップします（下記）

FBXの場合はファイルブラウザからそのままインポートします

アップロード～修正まで
- Neosに真っ白の状態のモデルをインポートする
- DevToolTipを取り出す
- ファイルブラウザからテクスチャをインポートします
- DevToolTipを持ち、アバターに向かってタッチパッド押し込み(スティック押し込み)しインスペクターを表示する。
- 「~fbx」と書かれているところまで左上の太い矢印を押し進み、Rootを探す(たいていの場合Rootがあり、下に～Proxyが並んでいる)その下にメッシュが格納されている。
- SkinnedMeshRenderer＞Material(list)があるので、上矢印を押し、マテリアルウィンドウを表示する。
- マテリアルウィンドウで必要な項目を埋め、適宜アルファなどを設定する。
- 必要なメッシュ分繰り返す

Blenderや編集ツールでの場合、出力画面のパス設定やそもそもテクスチャが紐づけされているのか見直す必要があります。

## 取り込んだアバターが変形してしまう
Blenderで作成したfbxをNoesVRにインポートしたときに、アバターの動きが変なことがあります。このPositionが(0,0,0)、Rotationが(0,0,0)、Scaleが(1,1,1)になっていないためかもしれません。これは「トランスフォームの適用」で解決することがあります。

次の2つを試すといいでしょう。

Ctrl+Aででる適用メニューにある「全トランスフォーム」を選択する。これでScaleの値を(1,1,1)にします。

  
fbxにexportするときに「！実験的機能！トランスフォーム適用」をチェックしておく。これでScaleの他にPosition、Rotationも(0,0,0)にされます。PositionとRotationは今回の場合ではあまり関係ないですが、別の問題が併発する可能性があるのでやっておいてもいいでしょう。

  
## アバターのサイズを変える
アバターの大きさを変えることができます。
[[コンテキストメニュー]]からスケーリング無効を有効化します。
両手で[[グラブ]]して、そのまま広げたり縮めたりすると、自分のアバターの大きさを変えることができます。
もとの大きさに戻りたいときには、[[コンテキストメニュー]]を出して、"リセットスケール"でできます。

## アバターのプロテクトをかけ忘れた。あとからかけられる？
アバターのインスペクターでFBXモデルであれば～FBXとある階層があるので、そこを選択し、Attach componentで
User>common avatarsystem>simple avatar protectionで再設定できます。
(NeosVR JP discord 2020/3/19 DDSさんの回答)

## アバターにプロテクトがかけられない
ログインしていないと下記のようにProtect Avatarが灰色になってプロテクトがかけられない状態になります。
  
(NeosVR JP discord 質問 2020/3/20)

# 頭・髪まわりトラブルシューティング

## アバターの髪やメッシュが邪魔で前が見えない

下記の図のようにHead Proxyの下に、NearClipという子スロットを作り、そこにAvatarRendarSettingsというコンポーネントを付け加えます。位置はUsers→Common Avatar System→AvatarRendarSettingsです。そして、NearClip:というアトリビュートにチェックを入れて0.075にします。これでニアクリッピングが変更されて、髪の毛の邪魔がなくなります。

設定が終わったらセーブして、着替え直しましょう。そうすると設定が反映されます。
  

## 取り外しができる帽子をつける

帽子の方にSnapperというコンポーネントを追加する。Transform->Interaction->Snapper
  

頭の方にSnapAreaとSnapという名前のスロットを作り、SnapにSnapTargetというコンポーネントを追加する。Transform->Interaction->SnapTarget

  
位置などを調整する。


# 手・指まわりトラブルシューティング

## 指を動かすには
下記にいいチュートリアルビデオがあります。
Manual avatar finger rig setup in Neos VR (with Valve Index controllers)
http://www.youtube.com/?v=xalOyb5XhbM

手にコンポーネントを追加して、適切なボーンを割り当てると動くようになります。
インスペクターを開いて、"Hand L"に"Attach Component"でコンポーネントを追加します。
Users>Common Avatar System>Fingers>HandPoser
このコンポーネントの"Root:"と"RotationDrive:"に適切な設定をします。
このコンポーネントの一番下には"Assign from rig"と"Initialize Hand"があるので、ボーンが適切に設定されていれば、これらを押して自動で設定することも可能です。
かなり複雑なので混乱しているときには、一度このコンポーネントを消して、もう一度再設定するのもいいかもしれません。

うまく指が動くようになると、[[グラブ]]で人差し指と親指でLを作ったり、親指を立てたりすることができるようになります。


## 自分が今、着ていないHumanoidアバターの指を動かす方法ってありますか？
Hand(Proxyではなく普通のboneの方)にFingerPoseみたいな名前のComponentが入っています。
そのComponentの中のFingerPoseSourceを今着てるアバターから、取り出して動かしたいアバターのFingerPoseに入れると指の動きが同期するようになります。
任意の指の形にした状態でそのComponentを切れば好きな形で固定できますよ！
(NeosVR JP discord 質問　2020/6/24　Aetorizさんの記事）

## ツールシェルフが袖に埋まってしまってうまく使えません
位置を調整しましょう。
図のスロット「Toolshelf Ancher」のプロパティ「Position:」を微調整します。Y軸で手首から離れる方向になり、X軸で腕の軸方向に移動できます。


# アバターの準備の他の方法について
他のVRも含めてアバターの準備方法について、[横断Wiki](https://preparate-avatar-introduction.memo.wiki/)を別に建てたので参考にして欲しい。
内容のモデル・ツールのリスト、制作の一連の流れ、ライセンス、司法関係などである。

# 動画など

【NoesVR】アバターセットアップ解説動画 - 黒鳥@ケモノモデラー
http://www.youtube.com/?v=kIskK-EfmIw


- [[Neos VRの初め方！&#128540; / オレンジ/mikan3134@mikan3134  
https://twitter.com/i/events/1218353072293855232  
  
  
Neos VR Tutorial: Avatars Pt.1,2 - ProbablePrime (英語)
&youtube(http://www.youtube.com/?v=EfFXUzW9OgY)
&youtube(https://www.youtube.com/?v=MVRgKqaKZGo)



参照
External Texture Convention for PBR
http://wiki.neosvr.com/subdom/wiki/index.php?title=3D_Model_Import
IK向きのHumanoidボーン
http://wiki.neosvr.com/subdom/wiki/index.php?title=Humanoid_Rig_Requirements_for_IK/ja
アバターシステム
http://wiki.neosvr.com/subdom/wiki/index.php?title=Avatar_System/ja