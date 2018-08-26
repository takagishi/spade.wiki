# Hyperparameter Optimization
## 学習目標
- 主要なモデルについて最も重要なハイパーパラメータをリストアップする。それらの影響を説明する
- ハイパーパラメータチューニングの一般的なプロセスを理解する
- それらの重要性に従い、ハイパーパラメータを整理する

## Hyperparameter tuning
### Hyperparameter tuning I
### Hyperparameter tuning II
### How to find sufficient `n_estimators` in Random Forest
### Hyperparameter tuning III
### Additional material and links


## Tips and tricks
### Practical guide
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
### Matrix factorizations
### Feature Interactions
### t-SNE
### Additional Materials and Links


## Advanced features II programming assignment
### KNN features implementation


***


# Ensembling
## 学習目標
- 各アンサンブル手法を比較する
- アンサンブル(モデル)の検証スキームをリストアップする
- 検証スキームを比較する
- 実践的な課題でアンサンブルを上手く(Successfullyに)実装する

## Ensembling
### Introduction into ensemble methods
### Bagging
### Boosting
### Stacking
### StackNet
### Ensembling Tips and Tricks
### Validation schemes for 2-nd level models
### Ensembling implementation notebook
### Additional materials and links
### Final project advice #4
これまでのアドバイスをうまく利用できたなら、week_4からの新しい知識を組み込んで前に進む時だ。  
できることはいくつかある：
1. モデルのハイパーパラメータを注意深く調整してみよう。モデルにとってより良いパラメータセットがあるかもしれない。かといって、あまりにも多くの時間を費やしてはいけない
2. アンサンブルを試してみよう。programming assignment notebookにある線形モデルや勾配ブースティング決定木の簡単な平均化から始めよう。そしてスタッキングの使用を試してみよう
3. 新しい特徴量を探そう！ データには、テキストの説明、商品アイテムのカテゴリ、季節的な傾向など、多くの有益な情報がある
