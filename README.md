# PoseBranch｜世界姿勢を残して親階層を選ぶ

[配布ZIPをダウンロード](./PoseBranch-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


English（配布ZIP内: `README.en.md`） · 階層比較PDF（配布ZIP内: `examples/lantern-result/review.pdf`） · 全親候補の検査（配布ZIP内: `examples/lantern-result/review.html`） · 方式と検証（配布ZIP内: `METHODS.md`） · [MIT](LICENSE)

3D小物を非等方スケール（軸ごとに異なる縮尺）の親から別の親へ付け替えると、世界姿勢を保つための局所行列にせん断が必要になる場合があります。glTFの局所変形はせん断を表せません。PoseBranchは、作者が指定した世界姿勢サンプルごとに局所行列を調べ、**正スケールTRSで表せる親候補だけで、循環しない共通の階層を選び、元の親からの変更数を最少化**します。

## 合成見本

ZIPを展開してPDFまたはHTMLを開いてください。ランタンの元親rigは、1秒・2秒の局所軸内積が非ゼロで不適合。flagは局所的には適合しますが、flagの親をlampのままにすると循環します。lampの親だけをlevelへ変更すると全3サンプルを維持できます。許可候補では3合法階層、1循環。最少変更数1。

- ランタン glTF（配布ZIP内: `examples/lantern-result/poses.gltf`） / Blender保存例（配布ZIP内: `examples/lantern-result/poses.blend`）
- リボン glTF（配布ZIP内: `examples/ribbon-result/poses.gltf`） / 比較票（配布ZIP内: `examples/ribbon-result/review.html`）: 世界行列にせん断があっても親に対する局所行列がTRSなら許可。元親を保持。
- 固定親により不可（配布ZIP内: `examples/locked-result/review.html`）、すべて循環（配布ZIP内: `examples/cycle-result/review.html`）: 修正glTFを出さない。
- 精度保留例（配布ZIP内: `examples/precision-result/review.html`）: 有理数上で可能でもfloat32換算後の世界行列最大誤差が1e−4を超過。glTFは出力しない。

## 自分の姿勢で

Python 3.10+ 標準ライブラリのみ。出力先は新規フォルダ。

```sh
python3 pose_branch.py examples/lantern.json my_review
```

JSONをコピーして変更します。既存の.blend/glTFを直接解析・編集する機能ではありません。
- nodes: 1～10個、ユニークな小文字id、original_parent（元の親。nullはシーン直下）。元の階層に循環は不可。
- options: 各ノード1～4候補、parentと非負整数cost。固定親は1候補のみ。候補の組合せ総数は20万以下。
- samples: 1～8サンプル、秒0から60の整数秒、昇順。worldは各ノードの世界アフィン行列3行×4列、glTF座標系（Y-up）。末行[0,0,0,1]は省略。整数または有理数文字列（例 "3/5"）、絶対値と分母1000以下。基底が特異な行列は不可。

最適化順は (1) 元の親から変更する数、(2) 指定費用合計、(3) ID順の親名辞書順。親候補ごとの局所軸内積、行列式、違反時刻をJSON・HTMLで確認できます。合法結果から**代替マーカー形状**とSTEPキーのglTFを出力し、Blenderで確認できます。元のメッシュ・連続モーションを移し替えるものではありません。終了コード0=glTFあり、2=不可能、3=精度保留、1=入力/処理エラー。

## 検証と範囲

独立NumPy行列・Kahn循環オラクル280ケース、11,939候補割当（84成功・196不成立、局所合法の循環1,326）。4試験。Blender 4.3.2実glTF読み込み、ネイティブ保存・再オープンした2例のキー時刻において、合計1,008世界行列成分・756マーカー座標成分を照合。最大誤差9.54e−7。PDFは実描画。

正スケール・非特異な局所TRSに限定（負スケール、反転、近似せん断、スキニング、拘束、連続時刻、カメラや衝突は対象外）。float32検査はこの出力モデルの計算であり全エンジンの保証ではありません。特定の物理設計・性能・市場需要は主張しません。
