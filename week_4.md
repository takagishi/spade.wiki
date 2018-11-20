# TOC
- [Hyperparameter Optimization(shimano)](#hyperparameter-optimizationshimano)
  - [学習目標](#学習目標)
  - [Hyperparameter tuning](#hyperparameter-tuning)
  - [Tips and tricks](#tips-and-tricks)
- [Advanced feature engineering II](#advanced-feature-engineering-ii)
  - [学習目標](#学習目標-1)
  - [Advanced features II](#advanced-features-ii)
  - [Advanced features II programming assignment](#advanced-features-ii-programming-assignment)
- [Ensembling](#ensembling)
  - [学習目標](#学習目標-2)
  - [Ensembling](#ensembling-1)

***
# Hyperparameter Optimization(shimano)
## 学習目標
- 主要なモデルについて最も重要なハイパーパラメータをリストアップする。それらの影響を説明する
- ハイパーパラメータチューニングの一般的なプロセスを理解する
- それらの重要性に従い、ハイパーパラメータを整理する

### What is Hyper-Parameter
ハイパーパラメーターとは、機械学習において、人間が調整しなければならないパラメーター

わかりづらいが、モデル作成時のパラメーターを最適化しようという話

（例）決定木（Decision Tree）でのモデル作成

max_depth、min_samples_leaf等がある。以下の例は「max_depth」

clf_dt = DecisionTreeClassifier(**max_depth=3**).fit(X,Y)

[（参考）決定木におけるハイパーパラメーターの調整（max_depth）](https://blog.amedama.jp/entry/2017/04/25/224406)

## Hyperparameter tuning

### Hyperparameter tuning I
How do we tune Hyperparameter

1. select the most influence parameters
2. UnderStand, how exactly they influence the training
3. Tune them ! (Manually / Automatically)

全てのパラメーターに対するチューニングは無理なので、影響あるパラメーターを選ぶ

ライブラリで自動チューニングできる（hyperopt、Scikit-optimize）

### Hyperparameter tuning II
Tree Based Model
[TreeBased Parameter](https://github.com/takagishi/spade/wiki/HyperParameter)

### How to find sufficient `n_estimators` in Random Forest

### Hyperparameter tuning III
**Neural Net**
* Number of neurons per layer
* Number of Layer
* Optimizer -SGD + momentum  -Adam / Adadelta / Adagrad
* BatchSize
* Learning Rate
* Regularization - L1 / L2 for weight
                 - Dropout / DropConnect
                 - Static DropConnect

![](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_NeuralNet001.png)

**Linear Model**
* Scikit-learn - SVC / SVR
- LogisticRegression / Linear Regression + regularizer
- SGD Classifier / SGD Regressor
* Regularization Parameter （C、alpha、lambda、・・・）
* Regularization Type L1 / L2 / L1 + L2

**Don't Spend much time**

### Additional material and links


## Tips and tricks
### Practical guide
**competitionに参加したいときは…**  
⇒ 目標を定義し、参加することで得られるものを見積もることが大事  
  
  
**興味深い問題についてもっと知りたい場合は…**  
⇒ フォーラムで幅広い議論をすることができる  
  
例えば、データサイエンスに興味がある場合は…  

![](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_Practicalguide001.png)  
医学への応用において、データサイエンスボウル2017で肺がんを予測することができる  
  
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_Practicalguide002.png)  
メルボルン大学の発作予測のcompetitionでは、長期のヒト脳波記録の発作を予測することができる  
  
  
**新しいソフトウェアツールを知りたい場合…**  
⇒ 必要なチュートリアルがcompetitionにある場合がある  
  
例えば、ニューラルネットワークライブラリを学習したいとする…  

![](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_Practicalguide003.png)  
ザ・ネイチャー・コンサーヴァンシー(the nature conservancy)が提供しているような画像を使ったcompetitionや、モニタリングのcompetition(?)を選ぶことができる  

![](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_Practicalguide004.png)  
ザ・プラネット(the planet)では、宇宙(写真)からアマゾン(流域)を理解することができる  
  
**メダルハンターになりたいなら…**  
⇒ 参加者が何回提出したかを確認すると良いかもしれない  
⇒ 誰かが100回を超える提出をしている場合、分かりやすい問題の明確な兆候である可能性があるか、または検証データではスコア良いが提出データのスコアは悪い、といった検証データでの難しさがあるやもしれない  
⇒ トップに提出回数が少ない人がいる場合は、通常、非自明なアプローチが必要であることを意味している。  
⇒ リーダーボードが主に1人の参加者しか持たないチームで構成されている場合は、良いチームを集めれば十分なチャンスがある。  
  
**参加したいcompetitionを選んだら…**  
⇒ 次のステップに移りましょう。 
- データを理解したらすぐに、試してみたいアイデアを書いてみてください。  
⇒ あなたがとるべきアプローチは何でしょう？  
- フォーラムを読んで興味深い投稿やトピックをハイライトしてみてください。  
⇒ 多くの情報を得られて、フォーラムで新しい人に会うことができます。  
⇒ フォーラムの議論に参加することを強くお勧めします。  
  
**最初のパイプラインの準備が整ったら…**  
⇒ いくつかのアイデアをロールダウンしてソリューションの改善を開始しましょう。  
⇒ アイデアを優先順位に並べ替えて…  
⇒ 最も重要で有望なアイデアが最初に実装されるべき。あるいはアイデアをトピックにまとめてもよいでしょう。  
⇒ 特徴量の生成や、検証、指標の最適化に関するアイデア、などなど。  
  
**アイデアをピックアップして実装したら…**  
⇒ 途中で洞察を得るようにしましょう。  
⇒ 例えば、(木が)深い勾配ブースト決定木モデルの試行について、アイデアがあります。  
⇒ 一意な値がたくさんあるカテゴリの特徴量があったとします。  
⇒ 平均エンコーディングがうまくいくだろうという結論を出すことができます。  
⇒ アイデアを試している間に、その試みを分析したり結論を導き出すことは、隠されたデータパターンやリークを明らかにする正しい工程へとつながっています。 
  
  
### KazAnova's competition pipeline, part 1
### KazAnova's competition pipeline, part 2
### How to use macros in Jupyter
### Additional materials and links
[Far0n's framework for Kaggle competitions "kaggletils"](https://github.com/Far0n/kaggletils)  
  
[28 Jupyter Notebook tips, tricks and shortcuts](https://www.dataquest.io/blog/jupyter-notebook-tips-tricks-shortcuts/)


***


# Advanced feature engineering II
## 学習目標
- 特徴抽出のためのmatrix factorization technique(直訳だと行列分解？次元削減のことらしい)のテクニックを理解する
- tSNEに基づいて特徴量を作成する
- 特徴量の交互作用(interaction)の概念を説明する
- 統計量や最近傍に基づいて新しい特徴量を作成する

## Advanced features II
### Statistics and distance based features
Featured engineeringとは、rowデータから価値のある特徴量を生成して、モデルの精度を向上させる手法を指す。

**Useful features**

CTR(Click Through Rate) データセットを例にしてみる。

Ad_positionにラベルを付けて分類することができるが、featured engineeringを適用する。

ポイントは、「最もAd_priceが安い広告が注目されるのではないか」と推測すること。

![](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_AdvancedFeatures001.png)

広告ごとにすべてのユーザーとページに最低価格と最高価格を追加。

最低価格の広告の位置も使用することで、次のような特徴量を追加できる。

![](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_AdvancedFeatures002.png)

**Neighbors**

CTRのように、有益な特徴量を集め、グループ化することは難しい。
そこで、次の例では近傍分析を行う。

[（参考）k近傍法](https://dev.classmethod.jp/machine-learning/2017ad_20171218_knn/)

（例）ある物件のレンタル価格を予測する場合
* 500m、1000m、1500m圏内の住宅の数、平均価格、広さ
* 近隣の学校、スーパーマーケット、駐車場の数
* 地下鉄の駅やジムのような、最も関心のある対象物までの距離も有用であり得る

**KNN features in Springleaf**

Springleafで用いた方法の紹介。
* Mean encode all the variables
* For every point, find 2000 nearest neighbors using Bray-Curtis metric
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_AdvancedFeatures005.png)

* Calculate various features from those 2000 neighbors
* Mean target of nearest 5,10,15,500, 2000 neighbors
  * Mean distance to 10 closest neighbors
  *  Mean distance to 10 closest neighbors with target 1
  *  Mean distance to 10 closest neighbors with target 0



### Matrix factorizations
* Matrix Factorization は次元削減（dimensionality reduction）や特徴抽出（feature extraction）において一般的な方法
* categorical features から　real-valued　への変換に適応可能
* Many of tricks trick suitable for linear models can be useful for MF

[（参考）Matrix factorizationsとは](https://qiita.com/ysekky/items/c81ff24da0390a74fc6c)

Note
* 一部の列に対してのみ適用可能
* Good for ensembles
* 損失の大きい変換

**What is Matrix Factorization?**

次のようなユーザーアイテム行列（図一番右）を分解することによって、次元削減することができる。
* 行：ユーザー
* 列：アイテム
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_AdvancedFeatures003.png)

**Example of feature fusion**

* vanilla BOW: bag of words　のこと
* BOW(bigrams): ２単語以上を１つのまとまりとして扱う手法（Bag of Bigrams とも呼ばれる）

行列最適化手法でそれぞれの特徴量を連結

![](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_AdvancedFeatures004.png)

**Implementation**

sklearnでさまざまなMF手法を利用できる。

* SVD and PCA
  * Matrix Factorizationにおいてスタンダードな手法
* TruncatedSVD
  * sparse matricesで使用
* Non-negative Matrix Factorization (NMF)
  * すべての潜在因子が非負であることを保証する
  * counts-like dataに適している

### Feature Interactions

特徴量の相互作用について、以下の３つを学習する。

*  We looked at ways to build an interaction of categorical attributes
*  Extended this approach to real-valued features
*  Learn how to extract features via decision trees

**Example of interactions（カテゴリカル変数）**

2種類の方法が挙げられる。
1. f1とf2のテキスト値をOneHotで連結し、その結果を新しいカテゴリカル特徴量f_joinとして使用すること
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_AdvancedFeatures006.png)
2. まず、f1とf2それぞれOneHotを適用する。 次に、f1でエンコードされたメトリックの各列にf2でエンコードされたメトリックの各列を掛けて、新しいメトリックを作成する。
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_AdvancedFeatures007.png)
It was nothing that both methods results in practically the same new feature representations... 

**Example of interactions（実数値）**

f1とf2をかけることもFeature Interactionsと言える。
その他符号（+,-,×,÷）も同様に扱う。
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_AdvancedFeatures008.png)

**Extract features from DT**

決定木の各葉をバイナリ変数に置き換える。
単一のツリーではなく、それらのアンサンブルを使用する場合（ランダムフォレストなど）に適用可能。
高次の相互作用を抽出するための強力な方法である。
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_AdvancedFeatures009.png)

### t-SNE

非線形モデルの次元削減方法について取り扱う。

* tSNEは視覚化のための優れたツール
* 出力結果を特徴量として使用できる
* 結果の解釈に要注意
* Try different perplexities（異なるパラメータ値を試してね）

**Manifold learning methods**

（すごく難しい内容）

Manifold learning（多様体学習）は、非線形データの次元削減アプローチ。
ビデオでは、各データ間の距離がほぼ保たれるように、高次元空間から小次元空間にデータを射影する方法と言っていた。

[（参考）sklearn--Manifold learning](http://scikit-learn.org/stable/modules/manifold.html)

**Example: tSNE on MNIST**

MNIST(手書き数字データセット)を可視化した際の分布を示す。

* 左図：tSNEによる可視化
* 中央図：MNISTのデータ分布
* 右図：ランダムデータ

![](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_AdvancedFeatures010.png)

tSNEによる隣接クラスタは、視覚的に類似した数字に対応している。
「5」のクラスタは「3」と隣接していて、「6」と「8」の位置を調整している。

tSNEはいつでも役立つ魔法のようなものではなく、パラメータの選択に依存する。

**Interactive Example**

下記リンクでは、tSNEの結果を理解し解釈する方法に関する記事が掲載されている。
[How to Use t-SNE Effectively](https://distill.pub/2016/misread-tsne/)

**Practical Notes**

* 結果はハイパーパラメータ（perplexity）に大きく依存する
  * Good practice is to use several projections with　different perplexities (5-100)
* 確率的性質を持つため、同一データ、同一パラメータでも結果は異なる場合がある
  * 訓練データとテストデータを一緒に射影する必要あり
* 特徴量が多いと実行時間がかかる
  * 射影前に次元削減するのが一般的（500→100に減らすなど）
* tSNEはsklearnライブラリにある
* But personally I prefer you use stand-alone implementation python package tsne due to its’ faster speed.


### Additional Materials and Links

**Matrix Factorization:**

* [Overview of Matrix Decomposition methods (sklearn)](http://scikit-learn.org/stable/modules/decomposition.html)

**t-SNE:**
* [Multicore t-SNE implementation](https://github.com/DmitryUlyanov/Multicore-TSNE)
* [Comparison of Manifold Learning methods (sklearn)](http://scikit-learn.org/stable/auto_examples/manifold/plot_compare_methods.html)
* [How to Use t-SNE Effectively (distill.pub blog)](https://distill.pub/2016/misread-tsne/)
* [tSNE homepage (Laurens van der Maaten)](https://lvdmaaten.github.io/tsne/)
* [Example: tSNE with different perplexities (sklearn)](http://scikit-learn.org/stable/auto_examples/manifold/plot_t_sne_perplexity.html#sphx-glr-auto-examples-manifold-plot-t-sne-perplexity-py)

**Interactions:**
* [Facebook Research's paper about extracting categorical features from trees](https://research.fb.com/publications/practical-lessons-from-predicting-clicks-on-ads-at-facebook/)
* [Example: Feature transformations with ensembles of trees (sklearn)
](http://scikit-learn.org/stable/auto_examples/ensemble/plot_feature_transformation.html)

## Advanced features II programming assignment
### [KNN features implementation](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_KNNfeatures/compute_KNN_features.ipynb)
**Springleaf:**

金融会社、顧客に個人ローンや自動車ローンといった融資をしている。
今回は、ダイレクトメールを顧客に送信するか予測する。

**[データセット:](https://www.kaggle.com/c/springleaf-marketing-response)**

* 訓練データ：145k×１９９４
* テストデータ：145k×１９９３
* [データセットの詳細](https://www.kaggleusercontent.com/kf/59410/eyJhbGciOiJkaXIiLCJlbmMiOiJBMTI4Q0JDLUhTMjU2In0..nJRrudKdbcQY3IXxS0sG9g.j9LjgkhJ8cUwyVB1KyhU3M_6-W8Ac7v64klXKQul36p-l4YCcrL5NdHut4uCmPyiT34xgK3VcxeQP6ph6-vDaPk0a4JX_twzRFPO-TfTq44TXj9lhtsXgG6eK5zRUzwu-F-sAppJftrZLaZzmaOfKw.Ts1g0iTWAA_ItJUUmxfdDA/output.html)

ヒストグラムやラベルの割合、各列の相関が示されている
***


# Ensembling
## 学習目標
- 各アンサンブル手法を比較する
- アンサンブル(モデル)の検証スキームをリストアップする
- 検証スキームを比較する
- 実践的な課題でアンサンブルを上手く(Successfullyに)実装する

## Ensembling
### [[Introduction into ensemble methods|intro_bagging_boosting]]
### [[Bagging|intro_bagging_boosting]]
### [[Boosting|intro_bagging_boosting]]
### [[Stacking | Stacking_StackNet]]
### [[StackNet | Stacking_StackNet]]
### [[Ensembling Tips and Tricks | Ensembling_Tips_and_Tricks]]
### Validation schemes for 2-nd level models
### Ensembling implementation notebook
### Additional materials and links
### Final project advice #4
これまでのアドバイスをうまく利用できたなら、week_4からの新しい知識を組み込んで前に進む時だ。  
できることはいくつかある：
1. モデルのハイパーパラメータを注意深く調整してみよう。モデルにとってより良いパラメータセットがあるかもしれない。かといって、あまりにも多くの時間を費やしてはいけない
2. アンサンブルを試してみよう。programming assignment notebookにある線形モデルや勾配ブースティング決定木の簡単な平均化から始めよう。そしてスタッキングの使用を試してみよう
3. 新しい特徴量を探そう！ データには、テキストの説明、商品アイテムのカテゴリ、季節的な傾向など、多くの有益な情報がある
