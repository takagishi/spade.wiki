## 学習目標
- 主要な視覚化ツールを説明する
- データに関する仮説を生成する
- データを調べてゴールデンフィーチャーを見つける
- さまざまなプロットやその他のデータ視覚化の調査と分析

***

## Exploratory data analysis
### Exploratory data analysis(探索的データ分析)
データの理解と探求はよいモデルを作るために最も大事
EDAがもたらすこと
1. データのより良い理解
1. データに対する直感を立てられる
1. 仮説を立てられる
1. 洞察を得られる

最初のモデルからスタッキングなどの複雑なモデルにしないほうが良い  
EDAの主要なツールは視覚化  
視覚化によりアイデアを取得し、仮説を視覚化して確認することが可能  
データを探索することで魔法のような特徴量が見つかることもある(データリーク)
  
### Building intuition about the data(データについての直観の構築)
1. ドメインナレッジの獲得  
目的を理解することが最も重要(深入りする必要なし)
ある程度はトピックをググって理解する
1. データが直感的であるかの確認  
200歳を超える年齢の例(手動訂正するかデータを正として理由を考える)  
その洞察から特徴生成につながったりする  
1. データ生成方法の理解  
データ生成方法が分かっている場合、適切な検証スキームを構築可能  
学習データの一部をテストデータとして利用することは出来ない  
適切な検証が出来ない場合、ローカル検証が上手くいっているのに  
順位が上がらないという事も発生する  

### Exploring anonymized data(匿名化されたデータの調査)
+ 匿名化データとは何か  
　ex.テキストデータにおける単語のハッシュ化、特徴量の匿名化  
　時に企業は機密情報を匿名化し非開示としたがる  
+ 匿名化データに何が出来るのか  
  1. デコードを試みる  
  1. 本来の意味を推測する  
  1. 特徴量間の関連を考える  
  1. カテゴリ変数か数値変数かは分かる  

  匿名データの場合、モデルのベースラインの構築は迅速に可能(とりあえずRFなど)  
  繰り返し同じ値が並んでいる場合などスケーリングパラメータを推測可能  
  NULL値の数やデータ分布をみることも時には重要  
  元のデータを推測することが役に立たないことも大いにありえる  

### Visualizations(視覚化)
#### 個々の特徴量探索  
+ ヒストグラム  
  実際のデータを見ていないので、場合によっては誤解を招く(同じ値の繰り返しなど)  
  ０に山があったとしても対数をとると分布明確になるかもしれない  
  plt.hist(x)  
+ 散布図  
  データが適切にシャッフルされていることを確認可能  
  plt.plot(x, '.')  
+ 統計  
  pandasの機能で確認すると楽(個数・平均・標準偏差・最小・最大・パーセンタイル)  
  df.describe() 
  x.mean()  
  x.var()  
  x.value_counts()  
  x.isnull()  
#### 特徴量同士の関係を探索する  
+ 2特徴量間の関係  
　+ 散布図  
　　分類問題の場合、ラベルごとにカラー表示が便利  
　　回帰問題の場合はヒートマップのライトカラーリングまたはポイントサイズで視覚化  
　　学習データとテストデータの分布も確認可能  
　　特徴量が少なければ一括確認 scatter_matrix(df)  
　+ 相関プロット  
　　特徴量の類似性確認  
    複数の散布図とヒストグラムを図形に結合  
　  df.corr()  
　  plt.matshow(...)  
+ 特徴量のグループ  
  + 散布図行列とクラスタリング  
    相関メトリックスの列と行の並び替えで特徴量がグループ化される(?)  
  + プロット（指標 対 特徴統計）  
    特徴量のグループ化把握に平均のプロットは約に立つかもしれない(?)  
    df.mean().plot(style='.')  

### Dataset cleaning and other things to check(データセットのクリーニンやその他チェック)
#### データセットクリーニング
+ 定数を持つ特徴量  
  traintest.nunique(axis=1) == 1  
  学習データだけ定数の特徴量や全体を通して定数の特徴量  
  →削除すべき(重みがテストデータ時だけに働く不安定さ)  
+ 重複した特徴量  
  新しい情報をモデルに与えられないし、学習を遅くする  
  traintest.T.drop_duplicates()  
  完全に一致している特徴量だけでなく、カテゴリ変数でもラベル化すれば同じになることがある  
  その様な場合はfactorizeすれば分かる  
> for f in categorical_feats:  
>    traintest[f] = traintest[f].factorize()  
> traintest.T.drop_duplicates()  
#### その他チェック  
+ 重複した行  
  何故重複した行が存在したかを考える    
  →これもデータ理解の一環  
+ データセットがシャッフルされているかどうか  
  時系列データの場合、最後だけ異なる場合、  
　そのような特徴量からモデルは賢くならないでしょう  

### 追加コンテンツ
#### 視覚化ツール
+ [Seaborn](https://seaborn.pydata.org/)
+ [Plotly](https://plot.ly/python/)
+ [Bokeh](https://github.com/bokeh/bokeh)
+ [ggplot](http://ggplot.yhathq.com/)
+ [Graph visualization with NetworkX](https://networkx.github.io/)
#### その他
+ [Biclustering algorithms for sorting corrplots](http://scikit-learn.org/stable/auto_examples/bicluster/plot_spectral_biclustering.html)

### EDA example
かつでkaggleで開催されたコンペティションを通して事例をみる  
DMの応答予測  
#### Springleaf competition EDA I
+ DataFrameのshapeと実際の値を確認
+ IDフィールドが学習用・研修用で重複しないように見える  
それぞれランダムにサンプリングしたように見える
+ Nanの数を列および行で確認する
+ 1種類しか値を持たない特徴量を削除
+ Nan値を保管して同じ内容の列を削除
+ クリーニング後のデータは書き出しておくと後が楽
#### Springleaf competition EDA II
+ ユニーク数を列単位に数える  
→histで確認
+ 隣り合っている列で同じ値を持つものがある
+ 特徴量の大きさを比べてたマトリックスを書いてみると  
累積情報を持つという特徴量の存在が予想される  
→累積値から単月情報を表す特徴量が作り出せる
+ 特定の数字列では定数で除算することで特徴量を作成できる可能性がある
+ カテゴリ変数を詳しく見ると地理情報が入力されているのが見えた
+ 日付型に注目してみると何かのイベントのようにみえた  
→発生したイベントの間隔に注目した特徴量を生成すると有用であった
#### Numerai competition EDA
データが毎週変更されるのが特徴的なコンペティションでした  
→実際には新しいデータではなく若干のノイズを加えられた過去のデータであった  
　近傍計算をすると毎回同じ値であった
***

## Validation(検証)
### Validation and overfitting(検証と過学習)
### Validation strategies(検証戦略)
### Data splitting strategies(データ分割戦略)
### Problems occurring during validation(検証時の問題)
### 追加コンテンツ

***

## Data leakages（データリーク）
### Basic data leaks（基本的なデータリーク）
+ データリークとは何か
予期せぬデータの混入によって、予測が非現実的な精度をだす。  
+ どんなデータリークがあるか  
  未来データ  
  メタデータ(更新日や画像の解像度)  
  ID  
  行順  

### Leaderboard probing and examples of rare data leaks（リーダーボードの探索と稀有なデータリークの例）  
+ リーダーボード探索とは何か  
  1. 行を少しずつ変えながら投稿し、そのスコアの変動から回答を導く  
  1.     
### Expedia challenge（Expediaチャレンジ）
### Data leakages（データリーク）
### 追加コンテンツ
+ [Perfect score script by Oleg Trott](https://www.kaggle.com/olegtrott/the-perfect-score-script)  リーダーボードの検証に使用
+ [Page about data leakages on Kaggle](https://www.kaggle.com/docs/competitions#leakage)
### Final project advice