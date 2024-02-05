Here's a translation of the main points of your text into Japanese:

# Canvas Zoom

[stable-diffusion-webui](https://github.com/AUTOMATIC1111/stable-diffusion-webui)の拡張機能で、Inpaint、Sketch、Inpaint Sketchにズームインする機能を追加します。

**この拡張機能はwebuiバージョン[1.1](https://github.com/AUTOMATIC1111/stable-diffusion-webui/releases/tag/v1.1.0)、[1.2](https://github.com/AUTOMATIC1111/stable-diffusion-webui/releases/tag/v1.2.0)、[1.3](https://github.com/AUTOMATIC1111/stable-diffusion-webui/releases/tag/v1.3.0)に対応しています。**

**この拡張機能はwebuiバージョン[1.4](https://github.com/AUTOMATIC1111/stable-diffusion-webui/releases/tag/v1.4.0)、[1.5](https://github.com/AUTOMATIC1111/stable-diffusion-webui/releases/tag/v1.5.0)、[1.6](https://github.com/AUTOMATIC1111/stable-diffusion-webui/releases/tag/v1.6.0)および組み込みのcanvas-zoom-and-pan拡張機能と完全に互換性があります。しかし、組み込みを無効にすることをお勧めします。**

Canvas Zoomは、**ControlNet**、**Regional Prompter**、**Latent Couple(Two Shot)**、**Inpaint Anything**などの人気のある拡張機能との統合をサポートしています。 詳細は[こちら](https://github.com/richrobber2/canvas-zoom/discussions/42#discussioncomment-6102485)をご覧ください。

## 重要な注意

**2023年3月25日より前のWebuiバージョンはサポートされていません**

**拡張機能が動作しない場合は、トラブルシューティングページhttps://github.com/richrobber2/canvas-zoom/wiki/Troubleshootingを確認してください**

**この拡張機能の機能については、[canvas-zoom-showcase](https://github.com/richrobber2/canvas-zoom/wiki/Functionality)で確認できます。**

# EN

設定から好きなようにホットキーを編集できます。

Canvas zoomは、1.1より下のバージョンのためのgradio 3.31または3.23の修正版で動作します。詳細はdistフォルダ内で読むことができます。

ホットキーは画像エリア内でのみ機能します。

## デフォルトのホットキー:

### 重要なホットキー: ズーム (Shift+wheel)、キャンバスの移動 (F)、フルスクリーン (S)、ズームのリセット (R)。

**Shift + wheel** - キャンバスをズーム

**Ctr + wheel** - ブラシサイズを変更

**Ctr-Z** - 最後のアクションを元に戻す

**F (押し続ける)** - キャンバスを移動

**S** - フルスクリーンモード、画面に合わせてキャンバスをズームイン。

**R** - ズームをリセット。

**Q** - 色パネルを開く/閉じる

**T** - マウスの直上に色パネルを開く。

**H** - ブラシの色でキャンバス全体を塗りつぶす（SketchおよびInpaint Sketchで機能）

**A** - ドロッパーを切り替える（SketchおよびInpaint Sketchで機能）

**O** - すべての要素を重ね合わせて戻す

**C** - マスクの透明度モードを切り替える（Inpaintでのみ機能）

**[** - ブラシサイズを増やす

**]** - ブラシサイズを減らす

透明度モードでは、塗りつぶしはできますが、期待した効果にはなりません。このモードは、マスクが画像にどのようにフィットするかを確認するのに便利です。

### 追加のホットキー

**Shift + wheel (押し続ける)** - キャンバスを移動

**Shift + "+" または Shift + "-"** - キャンバスをスケール（テンキーも機能）

## 機能

1. 色バーを好きな場所に固定できます。これを行うには、マウスを置きたい場所にポイントして"T"を押し、その後"Q"を押すたびに色バーがこの場所で開きます。右隅のボタンをクリックすると、パネルがリセットされ、通常どおりに機能します。

2. ウィンドウに収まりきらないほど幅広い画像をズームインすると、"S"を押すとスクロールバーなしで全画面幅に拡大されます。

3. ブラシの境界がより見やすくなるように、ブラシに白いアウトラインを追加できます。設定でオンにできます。

4. Inpaintでマスクの色を選択でき、すべての線の色がマスクの色に変わります。

5. img2imgのすべて

のタブで、幅と高さのスライダーの隣に新しいボタン"📏"が追加されました。このボタンをクリックすると、1クリックで画像の実際の幅と高さを取得できます。webui 1.3以降ではネイティブソリューションが利用可能になったため削除されました。

6. ControlNetを使用している場合、設定で拡張機能との統合を有効にできます。有効にした後、ページをリロードしてください。

7. Inpaintでのマスクのデフォルトの色を選択できます。設定でマスクの色を変更できます。

8. 設定で不要なツールチップや機能をオフにできます。

9. ブラシの最大サイズと、それを変更する%を調整できます。

## 既知のバグ:

1. ホットキーをキャンセルしたときに白い画像が表示される場合は、キャンセルホットキーをもう一度押すと画像が戻ります。

2. これは私のバグではありません。webui automatic1111に関連する問題です。ボタンを介してSketchまたはInpaint Sketchに画像を送信すると、ホットキーとボタンの両方で最後のアクションを元に戻す機能が壊れます。この問題を避けるには、画像を直接、ドラッグアンドドロップまたはコピー＆ペーストを介して読み込むことができます。**この問題は最新のアップデートで解決されましたが、ホットキー(Ctr+Z)でのみ機能します。**

3. これは私のバグではありません。webui automatic1111に関連する問題です。Sketch、Inpaint、Inpaint Sketchで何かを描いてから別のタブに切り替えると、戻ってきて何かを描くと、元に戻す機能が前の2つのアクション、切り替え前と切り替え後の最後のアクションを元に戻します。

4. これは私のバグではありません。webui automatic1111に関連する問題です。ブラウザのスケールが100%より多かったり少なかったりすると、ボタンを介して画像をSketchやInpaint Sketchに送信すると、壊れます。ブラウザとwindowsのスケールを100%に変更すると問題は解決します。

5. これは私のバグではありません。webui automatic1111に関連する問題です。Inpaintで画像を閉じずに何らかの方法で再度Inpaintに転送すると、マスクが残ります。**この問題は最新のアップデートで解決されました。**

## クレジット

この拡張機能をサポートしてくれたすべての人、このプロジェクトのアイデアをくれたすべての人に感謝します。

特に、私([daswer123](https://github.com/daswer123))が大きく発展させることができた[richrobber2](https://github.com/richrobber2)のアイデアに特別な感謝をします。

また、開発の初期段階でプロジェクトをサポートしてくれた人気モデルの作者、DeliberateとReliberate、ニックネーム[XpucT](https://www.youtube.com/@XpucT)の人にも別途感謝します。

サポートのために[Ai Diffusion](https://discord.gg/xpuct)コミュニティにも感謝します。