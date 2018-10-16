## Ensembling Tips and Trics

![](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_Ensemble_Tips1.png)  
アルゴリズムの多様性

    - 多様性(diversity)を導入することが非常に重要
    - 勾配ブースティング木やニューラルネットは、出来るだけ近いパフォーマンスを出すような、
       深さが 1.深いもの、2.中間のもの、3.浅いものを作ると良い。
    - KNNは、それ単体では他のアルゴリズムよりパフォーマンスが低いが、メタモデリングにおいては有用。
    - データがそれほど大きくないなら、RBFのような非線形カーネルを持つサポートベクターマシンも有用。但し回帰問題はNG。

入力データの多様性

    - 入力データをわずかに変換させたものを同一のモデルに適用するだけでも、十分な多様性を生み出せる。
    - 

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