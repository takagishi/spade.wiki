# Metrics optimization
## 学習目標
- competitionにおける正しい指標の最適化方法の役割を説明する
- 新しい指標を分析する
- 一定のベースラインを作成する
- 最も重要な分類と回帰の指標を思い出す
- 特定の指標を最適化するために使用できるライブラリを説明する
## Motivation
## Regression metrics review I
まず、レッスンを通して使用する表記法を明記する。

<img src="https://latex.codecogs.com/gif.latex?N" />は学習データのサンプル数、<img src="https://latex.codecogs.com/gif.latex?y" />は実測値、<img src="https://latex.codecogs.com/gif.latex?\hat{y}" />はモデルの予測値とする。

<img src="https://latex.codecogs.com/gif.latex?\hat{y}_i" />と<img src="https://latex.codecogs.com/gif.latex?y_i" />は、それぞれ<img src="https://latex.codecogs.com/gif.latex?i" />番目のオブジェクトの予測値と実績値とする。

我々が最初に議論するのは、Mean Squared Error(MSE)である。
- 回帰の問題では最も一般的な指標。
- データサイエンスでは問題解決のための具体的な選択肢がない場合や、他の指標を知らない場合に使用。
- 基本的に予測値の平均二乗誤差を測定。

<img src="https://latex.codecogs.com/gif.latex?MSE=\frac{1}{N}\left\{(y_1-\hat{y}_1)^2&plus;(y_2-\hat{y}_2)^2&plus;\begin{align*}...\end{align*}&plus;(y_N-\hat{y}_N)^2\right\}=\frac{\sum&space;_{i=1}^{N}(y_i-\hat{y}_i)^2}{N}" /><br><br>

MSEに関連した指標として、RMSEとR_squaredという指標がある。
- RMSE: Root Mean Square Error
- <img src="https://latex.codecogs.com/gif.latex?RMSE&space;=&space;\sqrt{MSE}" />
- エラーのスケールを実測値のスケールと同じにするために平方根が使われる。
- R_squared: 

RMSEとMSEの似ている点と異なる点は？
- 最小化の点で似ている。MSEが最小化出来ていればRMSEも最小化出来ており、その逆もまた然り。
- AのMSE > BのMSE ⇔ AのRMSE > BのRMSE。これは、平方根は非減少の関数(単調増加関数)だからである。<br><br>

我々が次に議論するのは、Mean Absolute Error(MAE)である。
- 実績値と予測値との間の差の絶対値の平均として計算される。
- MSEほどひどいエラーではないこと。
- MSEのように外れ値に敏感ではない。(外れ値の影響を受けにくい)
- MAEは金融で広く使用されている。10ドルの誤差を考えた場合、MAEは誤差5ドルの2倍だが、MSEは誤差5ドルの4倍悪い。<br><br>

我々は最初に二乗誤差を議論し、それに対する最良の定数が平均実測値であることに気づいた。<br>
→ Root Mean Square Error、RMSE、およびR_squaredは、最適化の観点からMSEとよく似てる。<br>
→ Mean Absolute Error、およびMSEよりMAEの使用を好む人々がいることも説明した。<br>

## Constants for MSE and MAE
## Regression metrics review II
## A note about weighted median
## Classification metrics review

<img src="https://latex.codecogs.com/gif.latex?N" />はデータのサンプル数、<img src="https://latex.codecogs.com/gif.latex?L" />はクラス数、<img src="https://latex.codecogs.com/gif.latex?y" />は実測値、<img src="https://latex.codecogs.com/gif.latex?\hat{y}" />はモデルの予測値とする。

* soft label (soft prediction)
  * モデルが出力するサイズ<img src="https://latex.codecogs.com/gif.latex?L" />のベクトルのこと。
* hard label (hard prediction)
  * soft label内で最大値をとるクラス<img src="https://latex.codecogs.com/gif.latex?L" />のこと。
  * マルチクラス分類の場合…soft labelのargmaxで分類。
  * バイナリ分類の場合…soft labelを閾値で分類。

### Accuracy
  * 正しく分類されたオブジェクトの割合のこと。
  * Accuracyで最高精度となる場合の定数は？
    * 最も頻度の高いクラス。
    * Ex.猫と犬のデータが1:9の割合で存在する時、全て犬と予測する場合。
  * 問題点
    * ベースラインの精度が非常に高くなり得ること。
      * 猫と犬のデータが1:9の割合で存在する時、全て犬と予測した場合にAccuracyが0.9になる 。
    * soft labelを使わないため、予測における確信の度合い(confidence)が分からないこと。

### Logarithmic loss (logloss)
* ・Binary:
  * <img src="https://latex.codecogs.com/gif.latex?\hat{y}" />は、オブジェクトがクラス1に属する確率であると仮定する。
* ・Multiclass:
  * i番目の<img src="https://latex.codecogs.com/gif.latex?\hat{y}" />はサイズ<img src="https://latex.codecogs.com/gif.latex?L" />のベクトルであり、その合計は1になる。要素は各クラスに属する確率を示す。
  * 実用上では、LogLossの値は、0<=LogLoss<=1ではなく、0<LogLoss<1となるように式が組まれる。
  * LogLossは完全な間違いに大きいペナルティを与える。小さな間違いは許容するが、間違いが大きくなるになるにつれてよりシビアになる。
* Logarithmic loss で最高精度となる場合の定数は？
  * データセットに含むクラスの割合と同じベクトル。
  * Ex.猫と犬のデータが1:9の割合で存在する時、猫と犬を1:9の割合で予測する場合。

### Area Under Curve(AUC ROC)
  * バイナリ分類のみ使用可
  * 予測値の順序のみに依存する
  * 2種類の解釈の仕方
    * Area Under Curve
      * 図
    * ペアの順序
      * 図
  * 最高精度となる場合の定数は？
    * ランダムな予測をした場合に、約0.5になる。（ベースラインが不変）

### Cohen's Kappa
* Cohen's Kappa の動機付け
  * Accuracyが1の時に1になり、Accuracyがベースラインの時に0になるメトリクスを考える。Accuracyの正規化と言える。
  * 式

* Cohen's Kappa
  * 上記式の分母を少し変更したもの。
  * 式
  * pe…予測値の順序をシャッフルしたもので計算したAccuracyの平均値。
  * その他サイトの分かりやすい説明
    * 実測値と予測値の一致が偶然生じる確率を考慮し、それを除外して、さらに厳しく判断結果の信頼性を問うというものである。
    * http://www.ipc.hokusei.ac.jp/~z00105/wiki_res/wiki.cgi?%A5%B3%A1%BC%A5%A8%A5%F3%A4%CE%A5%AB%A5%C3%A5%D1%A1%CA%B7%B8%BF%F4%A1%CB
  * 別の式
* weighted Cohen's Kappa
  * 式
  * Error weighted matrixを用意し、confusion matrixと要素同士で加重和を取る。
  * 間違ってほしくない予測値と実測値の組み合わせに対して、ウェイトを大きくできる。
  * 多くのケースではError weighted matrixはシンプルな方法で表現される。
  * 図
* quqdratic weighted kappaはKaggleのいくつかのコンペで使われた。
  * Inter-rater agreement coefficientと表記されたりする。
  * 

## General approaches for metrics optimization
## Regression metrics optimization
## Classification metrics optimization I
## Classification metrics optimization II
## "Soft kappa" loss implementation
## Additional material and links

***

# Advanced Feature Engineering
## 学習目標
- Regularize mean encodings
- Extend mean encodings
- Summarize the concept of mean encodings
## Mean encodings
### Concept of mean encoding
### Regularization
### Extensions and generalizations
### Mean encoding implementations notebook
### Final project advice #3
