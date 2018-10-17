## Ensembling Tips and Tricks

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

・アルゴリズムをより小さく、より浅く、より制約されるようにする。

    - 勾配ブースティングツリーやExtraTreesやニューラルネットは小さくする。   

    - 線形モデルについては、正則化を高くする。（正則化の係数を大きくする？）  

    - BrayCurtis距離でKNNを行う。  

    - クロスバリデーションにて最良な線形加重を見つける。

・特徴量エンジニアリングを行う。

    - モデルの予測間の差異を使う。

    - 全モデルの平均値や標準偏差等の統計量を出す。

    - 一般的な「特徴選択」の手法を使う。
      (参考) https://ja.wikipedia.org/wiki/特徴選択  

・うまくいくルール（経験則）

    - 基本的な考えとして、 1つのレイヤー内の7.5モデルごとに、次のレイヤーに1つのモデルを追加する。
    　　- 7個のモデルがある場合、 私たちは1つのメタモデルを持っています。
    　　- 15個のモデルがある場合、 私たちは2つのメタモデルを持つようになります。

・target leakageの考慮

    - ホールドアウト機構を使用していても、それでもleakageが発生する可能性があります。

    - 通常、テストデータセットがありますが、クロスバリデーションで次の(?)改善が見られ、テストデータの中
       にそれが見られない場合、あなたは立ち戻ってK-Foldsの数を減らす必要があります。（訳が難しい。。）
    - Normally, you have a test data set, and if you see in your cross-validation that
      you have a next improvement, that in your test data you don't see it, 
      then you need to go back and try to reduce the number of K-Folds.


![](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_Ensemble_Tips3.png)

スタッキングに使用できるソフトウェア

- StackNet (この人の研究成果)
- H2Oの"Stackedアンサンブル"
- Xcessic
- Python

StackNetについて

- 一般的な機械学習ツール（xgboost、lightgbm、H2Oなど）の多くをサポートしている。
- 回帰問題で分類器を実行できるという面白いこともできます。 逆のこともまた出来ます。
   - エイズを予測する代わりに、この人は50歳以上生きるか、生きないかを予測できる。
   - モデルに特定の領域にフォーカスさせるため、これはかなりうまくいく傾向があります。
   - メタモデルは この情報を利用してエイズの予測を改善する。

- Amazon主催のコンペの例(トップ10に入った例)

https://github.com/kaz-Anova/StackNet/tree/master/example

![](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_Ensemble_Tips4.png)

https://github.com/kaz-Anova/StackNet/blob/master/parameters/PARAMETERS.MD

StackNetのパラメータセクションでは、どのパラメータが最も重要かを示している。これは私の経験に基づいています。たとえば、xgboostではnum_roundが重要で、ηは重要です。

### 最後に伝えたいこと
***
- 実際にコンペに参加することが、最良の学びになる。
  - 実際の経験を通して自分のやり方を改善していくこと。
- 順応するには時間がかかる。
- 常に自分のコードを保存して、次に活かすこと。
- コラボレーションを求めること。
  - 自身の結果を改善するため。全ての人がさまざまな角度から問題を捉えているので、 異なる情報を抽出することができる。
- ヒントや最先端のソリューションを得るために、フォーラム、コード、カーネルをウォッチし続けること
- 本章で学んだこと
  - バギング
  - ブースティング
  - スタッキング
  - 多層スタッキング