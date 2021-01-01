- [Brushes (ペン)](#brushes-ペン)
- [使い方](#使い方)
  - [色の変え方](#色の変え方)
  - [保存する](#保存する)
- [筆談する時](#筆談する時)
# Brushes (ペン)
NeosVRには空中にメッシュを描ける様々なペン(BrushTip)が存在する。  
  
インベントリー＞Essential Tools＞Brushes　に沢山の種類のBrushTipが入っている。  
  
|名前|機能|書かれるオブジェクト|
|:---|:---|:---|
|BillboardBrushTip|ビルボード(どこから見ても正面を向く)メッシュを描く|Points(PiontMesh on Points)|
|BoxBrushTip|複数のボックスを描く|Boxes(BoxArrayMesh on Boxes)|
|ConvexHullBrushTip|ConvexHull(凸多面体)を描く|Convex Hull Stroke(ConvexHullMesh)|
|GeometryLineBrushTip|線を描く、要は普通のペン|Stroke(MultiLineMesh on Stroke)|
|QuadBrushTip|クアッドメッシュ（例:草や葉）を描く|Points(QuadArrayMesh on Points)|  
  
# 使い方
BurushTipは装備して、[[トリガー]]([[プライマリーアクション]])で空中に描ける。  
  
描いたものは[[グラブ]]したり[[スケール]]することができる。  
描いたメッシュはワールドのRoot直下に配置される。  
  
BrushTipの周りにギザギザの円があるものは、それを[[グラブ]]して回すことで、ペン先の大きさを変更できる。  
  
- 間違えて描いた時は、[[グラブ]]して破棄したり、[[コンテキストメニュー]]から"戻す"を押せばよい。  
  
## 色の変え方
Brushによっては、[[コンテキストメニュー]]を開き、"Change Color"で色を変更できる。  
（カラーバネルはBrushを持っていない方の手で操作する。）  
  

また、BrushTipの先端を[[マテリアルオーブ]]に当てることで、そのマテリアルに変更できる。  
インベントリー＞Essential Tools＞Brushes に"material pallete"があり、複数のマテリアルを使いかえたい時に便利に使用できる。
  
## 保存する
描いた物を保存したり、移動させたい時は。  
[[GlueTip]]を使用して、[[グルー]]したり、[[ベイク]]するとよい。  
すると、ひとまとめにして[[グラブ]]できるようになる。  
  
# 筆談する時
インベントリー＞Essential Tools＞Brushes内に筆談用のペンが存在する。
GeometryLineBrushTipという名前で細長い形のTipがある。
  
通常のBrushTipと同様に使用できるが、描いたものはBrushTip以下の[[スロット]]に配置され、このBrushTipを破棄することで、描いたものも破棄される。  
  
右手の[[プライマリー]]と[[セカンダリー]]、左手の[[セカンダリー]]を同時押しすることで、描いたものは削除される。  
  