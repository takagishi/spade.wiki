## Ensembling Tips and Trics

![](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_Ensemble_Tips1.png)  
多様性(diversity)を導入することが非常に重要  

・多様性を出すためのアルゴリズム

    - 勾配ブースティング木やニューラルネットは、出来るだけ近いパフォーマンスを出すような、深さが 
       1.深いもの、2.中間のもの、3.浅いものを作ると良い。出力結果は互いに異なる方が望ましい。

    - KNNは、それ単体では他のアルゴリズムよりパフォーマンスが低いが、アンサンブルにおいてはかなり有用。

    - データがそれほど大きくないなら、RBFのような非線形カーネルを持つサポートベクターマシンも有用。
       ただし、回帰問題では上手くいかない。

・多様性を出すための入力データの変換

    - 入力データをわずかに変換させたものを同一のモデルに適用するだけでも、十分な多様性を生み出せる。

    - Categorical特徴量：各種エンコーディング手法（One-hot、ラベル、ターゲット）

    - Numerical特徴量：外れ値、ビニング、derivative、パーセンタイル、スケーリング
      - ※derivative（導関数）… 変数をスムージングする方法。

    - 相互作用：列同士の相互作用(*/+-)、groupby、教師無し学習(k-means、SVM、PCA)
 
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_Ensemble_Tips2.png)

![](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_Ensemble_Tips3.png)

![](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_Ensemble_Tips4.png)


### 最後に伝えたいこと
- 実際にコンペに参加することが、最良の学びになる。
  - 実際の経験を通して自分のやり方を改善していくこと。
- 順応するには時間がかかる。
- 常に自分のコードを保存して、次に活かすこと。
- コレボレーションを求めること。
  - 自身の結果を改善するため。全ての人がさまざまな角度から問題を捉えているので、 異なる情報を抽出することができる。
- ヒントや最先端のソリューションを得るために、フォーラム、コード、カーネルをウォッチし続けること
- 本章で学んだこと
  - バギング
  - ブースティング
  - スタッキング
  - 多層スタッキング