# TOC
- [Metrics optimization](#metrics-optimization)
  - [学習目標](#学習目標)
  - [Motivation](#motivation)
  - [Regression metrics review I](#regression-metrics-review-i)
  - [Constants for MSE and MAE](#constants-for-mse-and-mae)
  - [Regression metrics review II](#regression-metrics-review-ii)
  - [A note about weighted median](#a-note-about-weighted-median)
  - [Classification metrics review](#classification-metrics-review)
  - [General approaches for metrics optimization](#general-approaches-for-metrics-optimization)
  - [Regression metrics optimization](#regression-metrics-optimization)
  - [Classification metrics optimization I](#classification-metrics-optimization-i)
  - [Classification metrics optimization II](#classification-metrics-optimization-ii)
  - ["Soft kappa" loss implementation](#soft-kappa-loss-implementation)
  - [Additional material and links](#additional-material-and-links)
- [Advanced Feature Engineering I](#advanced-feature-engineering-i)
  - [学習目標](#学習目標-1)
  - [Mean encodings](#mean-encodings)
- [Regularization](#regularization)
- [Extensions and generalizations](#extensions-and-generalizations)
***
# Metrics optimization
## 学習目標
- competitionにおける正しい指標の最適化方法の役割を説明する
- 新しい指標を分析する
- 一定のベースラインを作成する
- 最も重要な分類と回帰の指標を思い出す
- 特定の指標を最適化するために使用できるライブラリを説明する
## Motivation
指標(metrics)は、competitionにおける我々の提出物を評価するために使用される。

各competitionで評価の指標が異なるのはなぜか？  
⇒ アルゴリズムの平等性を測定する方法がたくさんあり、(competitionを主催している)それぞれの会社がそれぞれの問題に対して最も適切な方法を決定するため。  

たとえば、オンラインショップでウェブサイトの効果を最大限に引き出そうとしているとする。  
⇒ 何が効果的であるかを定式化する必要がある。また、有効性の測定方法を定義する必要がある。  
⇒ ウェブサイトが訪問された回数、またはこのウェブサイトを使用して何かが注文された回数とすることができる。  
⇒ (主催している)会社はどのような量が最も重要かを決定し、それを最適化しようとする。  

competitionでは、指標値は固定されており、モデルとcompetitorsはそれを使用してランク付けされる。  
⇒ リーダーボードのスコアを上げるには、より良い指標スコアを取得する必要がある。  
⇒ competitionの中で我々が基本的に気にする必要があるものは、より良い得点(指標スコア)を得る方法である。  
⇒ 指標値の仕組みとそれを効率的に最適化する方法を理解することは非常に重要である。  
(他の指標値ではなく)competitionで与えられた正にその指標値を最適化することが非常に重要である。  

[例1]  
下図の青と赤はそれぞれクラス0と1のオブジェクトを表している。  
線形分類器を使用して、ある指標M1とM2を最適化することを考える。  
⇒ 破線による分類の場合、M1スコアはすべての可能な超平面の中で最も高いが、M2スコアは低い。  
⇒ 実線による分類の場合、M2スコアは最も高いが、M1スコアは低い。  
⇒ competitionでM1スコアに基づいてランク付けされていることが分かったならば・・・  
⇒ M1スコアを最適化する必要があるため、この場合は破線による分類モデルの予測結果を提出する必要がある。  

![](https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_image001.png)

もう一度、ある指標を使用してモデルの得点を計算すると、その指標を最適化することで最良の結果が得られる。  
⇒ 一部の指標を効率的に最適化できない。つまり、最適な超平面を見つけるための簡単な方法は存在しない。  
⇒ competitionの指標とは異なるものを最適化するためにモデルを訓練する必要がある。  
⇒ competitionの指標を改善するために様々な経験則を適用する必要がある。  

指標について考慮が必要な別のケースがある。  
⇒ 訓練(学習)データ集合とテストデータ集合が異なる場合である。  
⇒ テストデータ集合の平均実績値が訓練データ集合と同じであるどうかを確認し、もし異なる場合は予測値を調整する必要がある。  
⇒ 訓練データ集合とテストデータ集合が異なるために適用する特定の指標値の最適化手法である。  
⇒ 一方で、改善された指標の検証(validation)データ集合がテストデータ集合の指標の改善につながらない場合もある。  
⇒ そのような場合は別の方法の可能性を考えるべきである。  

[例2]  
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_image004.png)

時系列データは予測が非常に難しい場合がある。  
⇒ 正しい検証をしたとしても、我々が持つ訓練データと将来の分布とは大きく異なる可能性があるため。  
⇒ また、訓練データが不十分なため、モデルがパターンを捉えることができない場合がある。  

私(先生)が参加した過去のcompetitionの1つでは、モデリング後にスコアを上げるためのいくつかのトリックを使う必要があった。  
⇒ そのcompetitionで使用されたある指標値を考察した結果、このトリックを使うことになった。その指標値は実際にはまれだが直感的である。  
⇒ トレンドが正しく予測できた場合、予測値と実績値の絶対差を誤差と設定され、トレンドが正しく予測できなかった場合、予測値と実績の絶対差の二乗を誤差と設定される。  
⇒ 上図の破線を上回る予測や逆に下回る予測がされた場合、トレンドが誤って予測される可能性がある。  
⇒ この指標値は予測値よりも予測されるトレンドについて多くのことを示している。  

時系列データがあったのだが予測される地平線(トレンド線)が間違っていて、モデルの予測は信頼できるものではなかった。  
⇒ この指標値を正確に最適化することはできなかった。  
⇒ すべての予測値を、実績値の最後(直近)の値に非常に小さい定数を足した値、あるいは非常に小さい定数を引いた値に設定する方がはるかに良いことに気づいた。  
⇒ このトリックにより、実際にはそのcompetitionの首位になることができた。  
⇒ 我々は探索的なデータ分析(EDA)と共に、指標値に対してある種の探索的な分析をすることを忘れてはならない。特に指標値が特殊(まれ)な場合には。  


## Regression metrics review I
まず、レッスンを通して使用する表記法を明記する。

<img src="https://latex.codecogs.com/gif.latex?N" />は学習データのサンプル数、<img src="https://latex.codecogs.com/gif.latex?y" />は実測値、<img src="https://latex.codecogs.com/gif.latex?\hat{y}" />はモデルの予測値とする。

<img src="https://latex.codecogs.com/gif.latex?\hat{y}_i" />と<img src="https://latex.codecogs.com/gif.latex?y_i" />は、それぞれ<img src="https://latex.codecogs.com/gif.latex?i" />番目のオブジェクトの予測値と実績値とする。

我々が最初に議論するのは、Mean Squared Error(MSE)である。
- 回帰の問題では最も一般的な指標。
- データサイエンスでは問題解決のための具体的な選択肢がない場合や、他の指標を知らない場合に使用。
- 基本的に予測値の平均二乗誤差を測定。

<img src="https://latex.codecogs.com/gif.latex?MSE=\frac{1}{N}\left\{(y_1-\hat{y}_1)^2&plus;(y_2-\hat{y}_2)^2&plus;\begin{align*}...\end{align*}&plus;(y_N-\hat{y}_N)^2\right\}=\frac{\sum&space;_{i=1}^{N}(y_i-\hat{y}_i)^2}{N}" /><br><br>

![](https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_image007.png)  
エラー曲線(MSEの曲線)は放物線のようになる。  
ここで、最も単純なベースラインモデル <img src="https://latex.codecogs.com/gif.latex?\hat{y}&space;=&space;\alpha"/> を考える。  
<img src="https://latex.codecogs.com/gif.latex?\alpha"/> は定数とし、常に一定値を予測するものとする。  
この時、最適な定数は何か？  
⇒ データ集合の平均二乗誤差(MSE)を最小にする定数は何か？  
⇒ その定数に関する総誤差の微分をゼロにした方程式から求める方法が簡単である。  
⇒ 最良の定数は平均値である。  

MSEに関連した指標として、RMSEとR_squaredという指標がある。
- RMSE: Root Mean Square Error
- <img src="https://latex.codecogs.com/gif.latex?RMSE&space;=&space;\sqrt{MSE}" />
- エラーのスケールを実測値のスケールと同じにするために平方根が使われる。
- R_squared:<br>
<img src="https://latex.codecogs.com/gif.latex?R_{squared}&space;=&space;1-\frac{MSE}{\frac{1}{N}\sum_{i=1}^{N}(y_i-\bar{y})^2}" /><br>
(<img src="https://latex.codecogs.com/gif.latex?\bar{y}" />は平均値)<br>
MSEが値0(つまり誤差がない最高性能のモデル)の場合、値1をとる。<br>
定数モデルで定数=平均値とした場合、値0をとる。<br>
理にかなった(reasonableな)予測モデルであれば、0～1の値をとる。(マイナス値になった場合は定数モデルより誤差の大きい性能の悪いモデル)<br>

RMSEとMSEの似ている点と異なる点は？
- 最小化の点で似ている。MSEが最小化出来ていればRMSEも最小化出来ており、その逆もまた然り。
- AのMSE > BのMSE ⇔ AのRMSE > BのRMSE。これは、平方根は非減少の関数(単調増加関数)だからである。<br><br>

我々が次に議論するのは、Mean Absolute Error(MAE)である。
- 実績値と予測値との間の差の絶対値の平均として計算される。
- MSEほどひどいエラーではないこと。
- MSEのように外れ値に敏感ではない。(外れ値の影響を受けにくい)
- MAEは金融で広く使用されている。10ドルの誤差を考えた場合、MAEは誤差5ドルの2倍だが、MSEは誤差5ドルの4倍悪い。<br><br>

![](https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_image011.png)  
MAEにはどのような定数が最適か？  
⇒ 中央値である。  
⇒ ここで、MAEはMSEよりも頑強であることが分かる。つまり、MAEは外れ値の影響を受けない。  
⇒ 実際、MSEの最適定数は約11であり、MAEの最適値は8である。値8は、はるかに良い予測のように見える。  

![](https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_image012.png)  
MAEについてのもう一つの重要なことは、予測に関する勾配である。  
⇒ グリッドの端はステップ関数であり、予測値が実績値よりも小さい場合は-1、大きい場合は+1をとる。  
⇒ 予測値が実績値に等しいとき、勾配を評価することができないので、予測が完全であるときに勾配が定義されない。  
⇒ 定義されないならば、正確にはMAEは微分可能ではない。(実際には、予測値が実績値を完全に測定した際の指標値である)  
⇒ 仮にそうだとしても、予測値が実績値に等しい場合はゼロを返し、それ以外の場合は勾配(1次導関数)を返せばよい。  
⇒ また、2次導関数は任意の点でゼロであり、点0では定義されていないことも分かっている。  

MAEはMSEよりも頑強であると述べた。  
⇒ 異常値にはそれほど敏感ではありません(影響を受けにくい)が、MAEを使用する方が常に良いことを意味するものではない。  
⇒ 外れ値は、通常、間違いや測定誤差などがあるが、同様に自然発生である可能性もある。  
⇒ 異常と見える値がまれにしか存在しえないという意味で正常であると考える場合、それを無視する指標を使用してはならない。  
⇒ この場合、MSEを使用するべきである。  
⇒ そうでなく、間違いによる本当の異常値であるならば、MAEを使うべきである。  


我々は最初に二乗誤差を議論し、それに対する最良の定数が平均実測値であることに気づいた。<br>
→ Root Mean Square Error、RMSE、およびR_squaredは、最適化の観点からMSEとよく似てる。<br>
→ Mean Absolute Error、およびMSEよりMAEの使用を好む人々がいることも説明した。<br>

## Constants for MSE and MAE
ここでは、  
- なぜ予測対象値の平均値がMSEを最小化するのか？<br>
- なぜ予測対象値の中央値がMAEを最小化するのか？<br>
について説明する。  

最初に記号を定義する。  
- データ集合; <img src="https://latex.codecogs.com/gif.latex?{(x_i,y_i)}_{i=1}^{N}" /><br>
- 特徴量 <img src="https://latex.codecogs.com/gif.latex?x_i" />、および相対する予測対象値 <img src="https://latex.codecogs.com/gif.latex?y_i" /> (いずれも実数値)<br>
- N次元ベクトル <img src="https://latex.codecogs.com/gif.latex?y" />, <img src="https://latex.codecogs.com/gif.latex?\hat{y}" />はそれぞれ予測対象の実績値と予測値(要するにN個ずつの実績値と予測値)<br>
とする。  

まず、MSEについて説明する。  
<img src="https://latex.codecogs.com/gif.latex?MSE(y,\hat{y})&space;=&space;\frac{1}{N}\sum_{i=1}^{N}(\hat{y}_i-y_i)^2" /><br>

ここで、すべての予測値が常に同じ値;定数<img src="https://latex.codecogs.com/gif.latex?\alpha" />の場合、つまり<img src="https://latex.codecogs.com/gif.latex?\hat{y}&space;=&space;\alpha" />とした場合に、MSEを最小化する定数<img src="https://latex.codecogs.com/gif.latex?\alpha" />の値は何か？ということを考える。すなわち、<br>

<img src="https://latex.codecogs.com/gif.latex?\min_{\alpha}f(\alpha)&space;=&space;\frac{1}{N}\sum_{i=1}^{N}(\alpha-y_i)^2" /><br>

以下、(微分可能な連続関数だとか、局所解だとか細かいことは抜きにして)ポイントだけ記載しますと・・・<br>
- <img src="https://latex.codecogs.com/gif.latex?f(\alpha)" />の1階微分が値0であるという方程式から<img src="https://latex.codecogs.com/gif.latex?\alpha" />が平均値であることを導くことができる。<br>
- 2階微分が正値であることから、<img src="https://latex.codecogs.com/gif.latex?\alpha" />が平均値の時に、<img src="https://latex.codecogs.com/gif.latex?f(\alpha)" />が最小値をとることが云える。<br>

次に、MAEについて説明する。  
ポイントだけ記載しますと・・・<br>
導き方はMSEの時と同様に、1階微分が値0であるという方程式を解くことで導くことができます。<br>
MSEの時と違う点は[sign関数(階段関数、ステップ関数)](https://en.wikipedia.org/wiki/Sign_function)を使うことです(1次関数の絶対値を1階微分するとsign関数になる、という性質を使う)。ここでは、<br>
<img src="https://latex.codecogs.com/gif.latex?g(\alpha)&space;=&space;\frac{1}{N}\sum_{i=1}^{N}sign(\alpha-y_i)" /><br>
を定義して、<img src="https://latex.codecogs.com/gif.latex?g(\alpha)&space;=&space;0" />を満たす<img src="https://latex.codecogs.com/gif.latex?\alpha" />は中央値であることを、下図の具体例を使って示しています。<br>
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_image025.png)
## Regression metrics review II
さらに3つの指標について議論する。
1. (R)MSPE<br>
- (Root)Mean Square Percentage Error<br>
- 重み付きのMSE<br>
- <img src="https://latex.codecogs.com/gif.latex?MSPE&space;=&space;\frac{100}{N}\sum_{i=1}^{N}(\frac{y_i-\hat{y}_i}{y_i})^2"/><br>
- (MSEがそうであったように)最良の定数は平均値である<br>

2. MAPE<br>
- Mean Absolute Percentage Error<br>
- 重み付きのMAE<br>
- <img src="https://latex.codecogs.com/gif.latex?MSPE&space;=&space;\frac{100}{N}\sum_{i=1}^{N}|\frac{y_i-\hat{y}_i}{y_i}|"/><br>
- (MAEがそうであったように)最良の定数は中央値である<br>

3. (R)MSLE<br>
- Root Mean Square Logarithmic Error<br>
- 対数空間上のMSE<br>
- MAEよりもよい指標だと考えられている  
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_image022.png)<br>


MSEやMAEは絶対値(誤差)  
⇒ MSPE, MAPE, MSLEは相対値(誤差)  
⇒ 絶対誤差が予測対象値(目的変数の値)で除算される  

MSEはデータ集合中の大きな値(ほぼ外れ値)の方へバイアスがかかる  
⇒ 対してMAEはそれほどバイアスがかからない  
⇒ MSPE, MAPEはより小さい予測対象値にバイアスがかかる  


## A note about weighted median

MAPEの議論の時に、(MAPEを最小化する)最適な定数モデルは[重み付き中央値](https://en.wikipedia.org/wiki/Weighted_median)であることを説明した。<br>
この重みは各データ(各<img src="https://latex.codecogs.com/gif.latex?i" />)に対して以下の式、<br>
<img src="https://latex.codecogs.com/gif.latex?w_i&space;=&space;\frac{\sum_{j=1}^{N}\frac{1}{x_j}}{x_i}" /><br>
で定義される。<br>

ここでは、この重み付き中央値の計算方法を、具体的なpythonコードを使って説明する。<br>
[※pythonコードへのリンク](https://hub.coursera-notebooks.org/user/xwwulwrekphbvlnfkioyik/notebooks/Reading%20materials/Metrics_video3_weighted_median.ipynb)(すぐ実行できるので、各自で体感してみましょう)

## Classification metrics review

<img src="https://latex.codecogs.com/gif.latex?N" />はデータのサンプル数、<img src="https://latex.codecogs.com/gif.latex?L" />はクラス数、<img src="https://latex.codecogs.com/gif.latex?y" />は実測値、<img src="https://latex.codecogs.com/gif.latex?\hat{y}" />はモデルの予測値とする。

* Soft labels (Soft predictions)
  * 分類器が出力するスコアそのもの。
  * サイズ<img src="https://latex.codecogs.com/gif.latex?L" />のベクトル。
* Hard labels (Hard predictions)
  * Soft labels内で最大値を取るクラス<img src="https://latex.codecogs.com/gif.latex?L" />のこと。
  * マルチクラス分類の場合…Soft labelsのargmax（最大値を取るクラス）で分類。
  * バイナリ分類の場合…Soft labelsをThreshold（閾値）で分類。

### Accuracy
  * Hard labelsを使ったメトリクス。
  * 正しく分類されたオブジェクトの割合のこと。
  * <img src="https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_cls_image01.jpg" width="250px">
  * Accuracyで最高精度となる場合の定数は？
    * 最も頻度の高いクラス。
    * Ex.猫と犬のデータが1:9の割合で存在する時、全てを犬と予測する場合。
  * 問題点
    * ベースラインの精度が非常に高くなり得ること。
      * 猫と犬のデータが1:9の割合で存在する時、全てを犬と予測した場合にAccuracyが0.9になる。
      * たとえAccuracyが99%を取ったとしても、その精度の解釈が難しい。
    * Soft labels(分類器が出力したスコアそのもの)を使わないため、予測における確信の度合い(confidence)が分からないこと。

### Logarithmic loss (Logloss)
* Soft labelsを使ったメトリクス。
* バイナリクラス分類の場合:
  * <img src="https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_cls_image02.jpg" width="400px">
  * <img src="https://latex.codecogs.com/gif.latex?\hat{y}" />は、オブジェクトがクラス1に属する確率であると仮定する。
* マルチクラス分類の場合:
  * <img src="https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_cls_image03.jpg" width="300px">
  * i番目の<img src="https://latex.codecogs.com/gif.latex?\hat{y}" />はサイズ<img src="https://latex.codecogs.com/gif.latex?L" />のベクトルであり、その合計は1になる。要素は各クラスに属する確率を示す。
  * 実用上では、LogLossの値は、0<=LogLoss<=1ではなく、0<LogLoss<1となるように定式化される。
  * <img src="https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_cls_image04.jpg" width="500px">
* LogLossは完全な間違いに大きいペナルティを与える。小さな間違いは許容するが、間違いが大きくなるになるにつれてペナルティが指数的に大きくなる特徴を持つ。
* Loglossで最高精度となる場合の定数は？
  * データセットに含むクラスの割合を示すベクトル。
  * Ex.猫と犬のデータが1:9の割合で存在する時、猫と犬を1:9の割合で予測する場合。

### Area Under Curve(AUC ROC)
  * バイナリ分類のみ使用可能な、Soft labelsの順序を使ったメトリクス。
  * 予測値の順序のみに依存する。
  * ２通りの解釈の仕方がある。
    * Area Under Curve（カーブの下のエリア面積）
      * <img src="https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_cls_image05.jpg" width="500px" >
    * Pairs ordering（ペアの順序）
      * <img src="https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_cls_image06.jpg" width="500px">
  * 最高精度となる場合の定数は？
    * ランダムな予測をした場合に、約0.5になる。（ベースラインが一定なのが特徴）

### Cohen's Kappa
* Cohen's Kappa の動機付け
  * Accuracyが1の時に1になり、Accuracyがベースラインと同じ時に0になるメトリクスを考える。Accuracyの正規化と言える。
  * <img src="https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_cls_image07.jpg" width="500px">

* Cohen's Kappa
  * 上記式の分母を少し変更したもの。
  * <img src="https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_cls_image08.jpg" width="550px">
  * pe…予測値の順序をシャッフルしたもので計算したAccuracyの平均値。
  * その他サイトの分かりやすい説明
    * 実測値と予測値の一致が偶然生じる確率を考慮し、それを除外して、さらに厳しく判断結果の信頼性を問うというものである。
    * https://goo.gl/nxL2NZ
  * 誤差(error)が0の時に1を取り、誤差がベースライン誤差と等しい時に0になるため、下記のようにも表現が可能。
  * <img src="https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_cls_image09.jpg" width="400px">
* Weighted Cohen's Kappa
  * 誤差(error)の計算時に、Error weighted matrixを用意し、Confusion matrixと要素同士で加重和を取る。
  * <img src="https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_cls_image10.jpg" width="500px">
  * 間違ってほしくない予測値と実測値の組み合わせに対して、エラーのウェイトを大きくできる。
  * 多くのケースではError weighted matrixは下記のシンプルな方法で表現される。
  * <img src="https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_cls_image11.jpg" width="500px">
* Quqdratic weighted kappa
  * Quqdratic weightsを使ったCohen's Kappaのこと。
  * Kaggleのいくつかのコンペで使われた。
  * Inter-rater agreement coefficientと表記されたりもする。

## General approaches for metrics optimization
### Lossとメトリックの違い 
- Optimization Loss
    - モデルが最適化する関数かつ、モデルを評価するために使用するもの。
- Target Metric
    - ソリューションを評価する方法。
-  例えば、LoglossはOptimization Lossとして、Accuracyスコアはモデルが最終的に評価される方法として広く使用される。 
 
### メトリクス最適化の一般的なアプローチ
1. 直接最適化可能なメトリック
    - MSE, Logloss

2. 学習の前処理と、別のメトリックの最適化
    - MSPE, MAPE, RMSLE
    - 学習セットを前処理して、最適化が容易なメトリックまたはロス関数を持つモデルを使用することができる。 
    - 例えば、MSPEメトリックをXGBoostで直接最適化することはできませんが、学習セットを再サンプリングして代わりにMSE損失を最適化することができます。

3. 別のメトリックの最適化、予測結果の後処理 
    - Accurcy, Kappa

4. カスタムLoss function
    - 実際にXGBoostのカスタム損失機能を定義するのはかなり簡単です。 
        - 我々は単一の関数を実装する必要があります。
            - 予測値と目標値をとる 
            - モデルの予測に関する損失関数の第1次および第2次微分を計算する 
        - もちろん、損失関数は十分に滑らかでなければならず、導関数を有するべきであり、 さもなければXGBoostはおかしな動きをするでしょう。

5. 別のメトリックの最適化、Early stoppingの使用
    - 検証データセットで目的のメトリックを監視します。
    - モデルが目的のメトリックに関してオーバーフィットするようになったらトレーニングを中止します。（モデルが本当に最適化しているメトリックに関してではない。）
    - もちろん、 いくつかのメトリックは簡単に評価することはできません。 
        - 例えば、測定基準が人間の査定者の意見に基づいている場合、 すべてのイテレーションで評価することはできません。このような指標については、Early stoppingは使用できません。ただ、コンペティションではこのような指標を見つけることはありません。 

## Regression metrics optimization

ここでは、回帰で用いる各指標とそれを最適化するツールについて説明する。結論だけ記載しますと・・・<br>
- MSEとMAEは、多くのパッケージでとても広く共通的に実装されている。<br>
- RMSPEとMAPEは、再サンプリングされたデータ集合かもしくは適切なサンプリング比率を使うことで、最適化することができる。<br>
- RMSLEの最適化は、対数空間上でMSEを最適化することで実現できる(MSEを対数スケールで最適化することと同義)。<br>

詳細はこちらのスライドで。。。<br>
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_image026.png)
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_image027.png)
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_image028.png)
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_image029.png)
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_image030.png)<br>


## Classification metrics optimization I
### LogLoss
- LogLossを使える手法
    - Tree-based
        - XGBoost, LightGBM
    - Linear models
        - Logistic Regression
        - SGDClassifier
        - Vowpal Wabbit
    - Neural nets
        - PyTorch, Keras, TF, etc...
    - RFでLoglossを使用しても精度が良くないが、予測値をキャリブレーションすることで改善する。

- 予測値のキャリブレーション
    - 予測値をキャリブレーションすることでLogLossが減少する
    - 分類器がloglossを直接最適化しない場合、 その予測はキャリブレーションされるべきである。 
        - 私たちの予測は一種の保守的なものであることが明らかです。 
        - 彼らは左側の2つの目標平均よりもはるかに大きく、 彼らが右側にすべきであるよりずっと低い。 
        - しかし、キャリブレーション後の分類器は、目標の移動平均と非常によく似ている。
        - <img src="https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_cls_image12.jpg" width="550px">
 
- キャリブレーションの種類
    - Platt scaling
        - 予測値にロジスティック回帰を適用する。
    - Isotanic regression
        - 予測値にIsotanic回帰を適用する。
    - Stacking
        - 予測値にXGBoost又はニューラルネットなど、任意の分類器に適合する。
        - Loglossを最適化する必要はなく、例えば、AUC等を使えばOK。（？） 
        - 私たちのモデルを予測する上位モデルをフィットさせることで、モデルが適切にキャリブレーションされる。そして、上位モデルはそのOptimization LossとしてLoglossを使う。つまり、間接的にその予測はキャリブレーションされる。

### Accuracy
- 任意のメトリックをフィットさせ、閾値を調整する！
- Accuracyには、それを直接最適化する簡単なレシピはありません。 
- 一般的には、バイナリタスクである場合、任意のメトリックにフィットさせ、バイナリしきい値を調整します。 
- マルチクラスタスクの場合は、任意のメトリックにフィットさせ、パラメータを調整し、(そのモデルが本当に最適化しているメトリックではなく）そのAccuracyによってモデルを比較する。これは、あなたがAccuracyを参照できるEarly stoppingやクロスバリデーションのようなものです。

- Accuracyを最適化することが難しいという直感を得るために、このプロットを見てみましょう。 
- <img src="https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_cls_image13.jpg" width="550px">
- 縦軸にLossを表示し、 横軸は決定境界までの符号付き距離を示し、例えば、 ハイパープレーンまたは線形モデルに変換することができます。クラスが正しく予測される場合、距離は正とみなされます。 そして、オブジェクトが決定境界の間違った位置にある場合は負です。 
- ここの青い線は0-1Lossを示し、 これはAccuracyスコアに相当するLossです。オブジェクトが誤って分類されている場合、すなわち、 オブジェクトは負の距離を持ち、それ以外は何も支払いません。 
- 問題は、このLossは予測に関して、ほぼすべての勾配がゼロであることです。そして、ほとんどの学習アルゴリズムは、モデルをフィットするためにゼロでない勾配を必要とします。そして、Lossが減少するような予測をどのように変更する必要があるかは明確ではありません。 
- そのため、代わりのLossを使います。それは、この0-1Lossの上限です。代わりのLossに完全に合致すれば、精度も完璧です。 0-1Lossとは異なり、それらは区別可能である。- 例えば、**ロジスティックLoss**（ロジスティック回帰で使用されている） 、および**ヒンジLoss**（SVMで使用されるLoss）。 
- ここで、テストオブジェクトのハードラベルを取得するには、通常、 Soft predictionの最大のスコアargmaxクラスを選ぶ。

- 閾値の調整方法
    - forループを使って実装された簡単なグリッドサーチで行うことができます。
    - つまり、基本的に十分に強力なモデルに合うということです。
    - モデルが最適化するヒンジやLoglossなどのLossが厳密に何かは問題ではない。
    - 我々のモデルの予測から望むのは、クラスを分離する良いしきい値の存在です。 
    - また、分類器が理想的に較正されている場合、 それは実際に事後確率を返す。そして、そのような分類子については、閾値0.5が最適です。しかし、そのような分類子はまれであり、閾値調整はしばしば役立ちます。

## Classification metrics optimization II
### Under Under Curve、 AUC
- AUCのLoss関数はほぼすべて位置での勾配ゼロを有するが、勾配に基づく方法でAUCを最適化するアルゴリズムが存在する。
- いくつかのモデルがこのアルゴリズムを実装しています。適切なパラメータを設定することで使用できます。
- もともと、分類タスクは通常、オブジェクトのレベルで解決されることを思い出してください。 しかし、私たちはそれぞれのオブジェクトごとに独立して行います。私たちのLossはポイントワイズです。 
- 各オブジェクトごとに個別に計算し、 総Lossを得るためにすべてのオブジェクトのLossを合計または平均します。
- さて、AUCは正しい方法で順序付けられるオブジェクトの対の確率です。。
- 理想的には、私たちは 緑色の物体が赤色の物体よりも大きいことを予測Y ^とする。
- そのため、単一のオブジェクトで作業するのではなく、オブジェクトのペアで作業する必要があります。
- ポイントワイズLossを使用する代わりに、ペアワイズLossを使用する必要があります。
- ペアワイズLossは予測とラベル必要とし、オブジェクトのペアについて計算し、それらのLossを計算する。
- 理想的には、順序が正しければLossはゼロになり、 順序が正しくない場合は0より大きくなります。
- しかし実際には、異なるLoss関数を使用することができる。
- たとえば、loglossを使用できます。
- このペアワイズLossの目標は常に1だと考えるでしょう。赤マイナス緑は1でなければなりません。 
- だから、2つではなく、loglossの対象が1つの項目しかないのです。
- 式のprob関数は次のように必要です。 予測の差が依然として0,1の範囲にあることを確認し、ここでは簡単にするために使っています。
- さて、基本的に、XGBoost、LightGBMには、我々が実装したPairwisedLossがあります。 
- 任意のニューラルネットライブラリに実装するのは簡単で 確かに、あなたはGitHubで実装を見つけることができます。
- 実際には、 ほとんどの人は後処理を無しで、最適化ロスとしてLoglossを使用します。 私は個人的にXGBoostが、ペアワイズLossで学んだものに匹敵するAUCスコアを与えるLoglossで学んだことを調査した。
- 
### (Quadratic weighted) Kappa

- 2つの最適化方法があります。 
- 1つは非常に一般的で非常に簡単ですが、 2番目は一般的ではなく、実装する必要があります。
- XGBoostまたはニューラルネットのカスタムLoss機能。 
- しかし、すでにXGBoost用に実装していますが、 読書資料の実装を見つけることができます。
1. 方法1

- 順序付けられた分類の問題であり、私たちのラベルは整数評価で見つけることができます。-
- 1から5と言う。 
- タスクは、私たちが出力できないような分類です。 
- たとえば4.5という答えになります。 
- しかし、とにかく、それを回帰問題として扱うことができます。
- そして、何らかの形で、 予測を後処理して整数定格に変換します。 
- そして、実際には二次重みはKappaを回帰とMSELossの何らかの形で似ています。 
- 私たちの予測がラベル間で価値を取ることを許すならば、 それは予測を緩和する。 
- しかし実際には、それはMSEとは異なります。 
- だから、リラックスしていれば、カッパは MSEを予測値に実際に依存する何らかの値で割ったものです。 
- そして、みんなの論理がそうであるように見えます、まあ、 分母にMSEがあり、 我々はそれを最適化することができ、 分母を気にしないでください。 
- まあ、それは正しい方法ではありませんが、 実際には有用であることが判明しました。 
- しかし、とにかく、MSEは整数の代わりにフラットな値を返します。 
- だから今、整数に変換する必要があります。 そして、簡単な方法はすべての予測を丸めることです。 
- しかし、しきい値を適用する際の丸めについて考えることができます。 
- 値が3.5より大きく4.5より小さい場合と同様に、出力3。 
- しかし、我々は自分自身に質問をすることができます、 なぜこれらの閾値を正確に使用するのでしょうか？それらを調整しましょう。 
- そしてまた、それは単なる簡単なことですが、 グリッド検索で簡単に行うことができます。 
- 要約すると、MSELossを 適切な閾値を見つけることができます。
- 最後に、 回帰への分類問題を緩和する方法を提案し、 しかしこれは、私たちが持っていた分母の一部を扱うのが難しいです。 
- 私はここに詳しくは触れませんが、 それははっきりと書かれており、紙を分かりやすくしています。 
- 私は本当にあなたがそれを読むことをお勧めします。 
- さらに、読解資料の中に失われた実装を見つけることができます。 
- あなたがその論文を読んでいない場合は、それを使用してください。 

## "Soft kappa" loss implementation
## Additional material and links

***

# Advanced Feature Engineering I
## 学習目標
- Regularize mean encodings
- Extend mean encodings
- Summarize the concept of mean encodings
## Mean encodings
### Concept of mean encoding
- このセクションでは「mean encoding」の概念を学びます。

target(目的変数)を使用して、特徴量を生成します。

以下の例を見てみます。

<img src="https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_mean-encoding001.png" width="550px">

「feature(カテゴリ変数)」として、いくつかの都市(Moscow、Tver、Klin)があります。

「feature(カテゴリ変数)」を数値にエンコードする必要があります。

通常、「Label encoding」を使用します。

都市を「Label encoding」して、数値化します。⇒「feature_label」

例)

Moscow：1

Tver：2

Klin：3

次に「mean encoding」を使用してみます。⇒「feature_mean」

ここでは、 「feature(カテゴリ変数)」 毎の確率を算出します。

例)

Moscow：5

Target(=1)の合計：2

2/5=0.4

ここでは「feature(カテゴリ変数)」 毎の確率を使用して、「mean encoding」しましたが、他にも方法(自然対数や、合計、差分など)があります。

<img src="https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_mean-encoding006.png" width="550px">

(補足)

- 「feature(カテゴリ変数)」…性別、職業、配偶者の有無など、一般に数や量で測れない変数。
- 「target(目的変数)」…予測したい変数
- 「Label encoding」…「feature(カテゴリ変数)」を数値化。
- 「mean encoding」…「target(目的変数)」の値に応じて、「feature(カテゴリ変数)」を数値に変換。


「Label encoding」と「mean encoding」の違いを見てみます。

<違い①>

class0とclass1でヒストグラムをプロットしてみます。

「Label encoding」はランダムに並んでおり、 「target(目的変数)」と相関関係はありません。

「mean encoding 」は、 class0とclass1を分類しやすくなる。

<img src="https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_mean-encoding002.png" width="550px">

<img src="https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_mean-encoding003.png" width="550px">


<違い②>

機械学習では決定木を用いることが多いが、「Label encoding」より「mean encoding」の方がより、より短い木で損失を少なくできます。

<img src="https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_mean-encoding004.png" width="550px">

このセクションではさらに、「mean encoding 」を構築する方法、検証方法、拡張機能を学びます。

target(目的変数)から新たに特徴量を生成することには無数の可能性があります。

モデルに大きな改善をもたらすこともあります。


次の例を見てみます。

<img src="https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_mean-encoding005.png" width="550px">

「Train」…学習データ

「Validation」…検証用データ

<学習データ>

作成したモデルでテストデータを見ると木の深さを深くしていくほど(7→9→11)、件数を増やしていくほど、より正しい値(1.00)に収束していきます。

<検証用データ>

作成したモデルで検証用データを見ると、木の深さ、件数に関らず、0.79付近に収束していきます。

⇒「mean encoding」を使用するとこういった事象を回避してくれます。

次の例を見てみます。

<img src="https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_mean-encoding007.png" width="550px">


学習データでは1.00に収束しており、完璧なモデルに見えるが、検証用データで試したところ、0.55に収束しています。

なぜ、こんな事象になっているか…。

<img src="https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_mean-encoding008.png" width="550px">


実際のデータを見てみると、学習データの「target(目的変数)」はすべて0なのに対し、検証用データの 「target(目的変数)」 はすべて1である。

これが原因で過学習(オーバーフィット)してしまっている。

過学習の回避のために、正則化を次のセクションで学びます。


# Regularization

「mean encoding」はそのまま、使用できないことが分かったので、このビデオではRegularization(正則化)について学びます。

正則化は以下の4つの方法があります。

１．交差検証

２．スムージング(平滑化)

３．ノイズを加える

４．Expanding mean

それぞれ説明していきます。

１．交差検証

データを4～5分割して、学習データと検証用データとして、評価します。

各回で測定した精度の平均をとります。

<img src="https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_mean-encoding009.png" width="550px">

LOO(Leave-One-Out)を使用する際は注意が必要です。

※一個抜き法

<img src="https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_mean-encoding010.png" width="550px">

例)

0番目の「feature_mean」は0番目を除いた「target(目的変数)」の平均となります。

これで、「target(目的変数)」の漏れを回避したようにみえますが、残念ながらこれだけでは真実ではありません。


２．スムージング(平滑化)

スムージング(平滑化)はそれ自身だけでは機能しませんが、他の正則化方法と組み合わせることができます。

例えば、交差検証と組み合わせたりできます。

<img src="https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_mean-encoding011.png" width="550px">

出現頻度が0にならないようにハイパーパラメータアルファを加算します。

アルファが0の場合、正則化は実施されず、無限に近づくと、globalmeanとなります。

アルファは正則化の量を制御します。


３．ノイズを加える

学習データにノイズを加えて、「endode」の品質を下げます。

この方法はかなり不安定で、動作させるのは難しいです。

主な問題は追加するノイズの量です。

ノイズが多すぎるとモデルの品質が悪化し、少なすぎると正則化がうまくいきません。


４．Expanding mean

「Expanding mean」を使用すると、「target(目的変数)」の漏れを最小限にすることはできます。

ハイパーパラメータの調整が不要です。


<まとめ>

- 「mean encodings」にはたくさんの正規化方法があります。

- 「target(目的変数)」の漏れをなくしてくれます。

- 交差検証もしくは「Expanding mean」が実用的です。

# Extensions and generalizations

ここでは「mean encoding」の拡張について学びます。

多対多の関係をもつドメインに対して、どのようにエンコードすれば良いでしょうか？

多対多の関係をもつドメインは非常に複雑で、「mean encoding」するための特別な方法が必要です。

以下の例を見てみます。

スマートフォンにインストールされているアプリに基づいたユーザーのバイナリ分類タスクについてです。。

各ユーザーは複数のアプリを持つことができます。多対多の関係となります。

<img src="https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_mean-encoding012.png" width="550px">

以下のように、各ユーザーとアプリケーションのペアの表に変換すると、「mean encoding」が可能となります。

<img src="https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_mean-encoding013.png" width="550px">


時系列の場合はどうでしょうか？

時系列のないデータセットでは、すべてのルールを使用して、統計を計算する必要がありますが、
時系列の場合は前日、前週などの平均を計算することができます。

以下の例を見てみます。

ユーザーがお金を使用しているカテゴリを予想します。

2日間、2人のユーザー、3つの支出カテゴリがあります。

例えば、ユーザーが前日に費やした総額などが使用できます。

1日目にユーザー101は$6、ユーザー102は$3使用しています。

これらの数値を使用して、2日目を予想できたりします。

<img src="https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_mean-encoding014.png" width="550px">



<img src="https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_mean-encoding015.png" width="550px">






<img src="https://github.com/takagishi/spade/blob/master/wiki/cousera/3week_mean-encoding016.png" width="550px">



最後に「mean encoding」のメリット、デメリットをまとめます。

<メリット>

- 「feature(カテゴリ変数)」をから新たな特徴量を生成することが可能です。

- 特徴エンジニアリングの強力な基盤です。

<デメリット>

- 「target(目的変数)」が漏れに注意が必要です。妥当性の検証と不規則化に注意が必要です。

- 特定のデータセットに対してのみ機能します。すべての競技会で使えるものではありません。



### Mean encoding implementations notebook
### Final project advice #3
- 先週(week_2)のアドバイスのようないくつかのラグベース(lag-based;前月値といった時間差の値)の特徴量を作成し、それらを勾配ブースティング系の決定木モデルに食わせると、かなり良い得点を得ることができる
- 商品アイテム/ショップのごとのラグの他に、総店舗数や商品販売総数(本質的には平均エンコード)の遅れた値(lagged values)を追加することができる。そのすべてが新しい情報となるだろう
