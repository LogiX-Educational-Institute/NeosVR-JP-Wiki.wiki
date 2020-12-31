- [表情設定](#表情設定)
  - [アバターにハンドサインから表情をつける](#アバターにハンドサインから表情をつける)
  - [まばたきの設定](#まばたきの設定)
- [TIPS](#tips)
  - [目の動きが大きすぎる](#目の動きが大きすぎる)
# 表情設定
## アバターにハンドサインから表情をつける
Techbookに[記事](https://logix-educational-institute.github.io/NeosVRJP-Techbook/examples/AvatarEmotion.html)があります。  
OculusとViveで行う場合の説明があります。

## まばたきの設定
アバターを読み込んだときに自動的に設定されているかもしれません。つまりシェイプキーがNeos側で認識できる命名になっていれば自動で入ります。まばたきには"blink", "wink", "eye close" + "left" / "right"が必要です。[根拠1](https://discord.com/channels/402159838827905024/469131434628612116/637457179489730609]][[根拠2>https://discordapp.com/channels/402159838827905024/655375765596274756/656944622035009556)

しかし、自動設定されているようで、別なシェイプキーが設定されていることもあります。
手動でやるときには以下のようにします。アバターのHeadの下あたりにEye Managerがあり、このスロットの中のEyeLinearDriverコンポーネントのEyesにあるOpenCloseTarget:にシェイプキーを登録します。

  
シェイプキーは、Bodyメッシュににbrink_leftやbrink_rightとしてあります。これをDevToolTipを装備して、グラブして、先ほどのOpenCloseTarget:にドロップします。
  
（別なやり方）アバターのHeadの下にEye Managerがあり、そこにLeftEyeClose:とRightEyeClose:があり、そこの値は定期的に0から1に変化します。声とも連動しているようです。この値を使います。Eye Managerの[[インタフェースノード]]を表示させます。具体的にはLogixTipをExtract: Interfaceにして、Eye managerを[[グラブ]]して[[セカンダリーアクション]]です。
  
これらをシェイプキーにつなぎます。具体的にはfaceとかの下にbrink_leftとかbrink_rightとかありますので、そこにつなぎます。LogiXTipをExtract Drive Node:にして、brink_leftを[[グラブ]]して[[セカンダリーアクション]]です。そしてこの矢印と先ほどの[[インタフェースノード]]を接続させます。
  
# TIPS
## 目の動きが大きすぎる
MaxSwingの値を小さくしましょう。

下の図のようにアバターのHead-> Eye Manager -> EyeRotationDriver の下にあります。
  