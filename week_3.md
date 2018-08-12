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
