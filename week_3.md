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
