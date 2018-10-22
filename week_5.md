# TOC
- [Crowdflower Competition](#crowdflower-competition)
  - [Problem formulation](#problem-formulation)
  - [Data](#data)
  - [Metric](#metric)
  - [Solution](#solution)
  - [Conclusion](#conclusion)
- [Springleaf Marketing Response](#springleaf-marketing-response)
  - [Problem](#problem)
  - [0 level](#0-level)
  - [1 level](#1-level)
  - [2 level](#2-level)
  - [3 level](#3-level)
  - [Conclusion](#conclusion-1)
- [Microsoft Malware Classification Challenge](#microsoft-malware-classification-challenge)
  - [Problem description](#problem-description)
  - [Feature extraction](#feature-extraction)
  - [Feature processing and selection](#feature-processing-and-selection)
  - [Models](#models)
  - [Trick](#trick)
  - [Conclusion](#conclusion-2)

***
# Crowdflower Competition
Mikhail Trofimov, Stanislav Semenov, Domitry Altukhovでチームを組んで2位をとったコンペティションについて話す。

概要は以下の通り。
* コンペティションのテーマ
* データ
* 指標
* アプローチ
* 特徴とトリック
## Problem formulation
企画：CrowdFlower Company<br>
目的：電子商取引サイトの検索クエリと製品説明の関連性を測定<br>
課題：検索アルゴリズムの評価<br>
## Data
検索クエリに対して、アイテムの情報が結果として得られる。各結果ごとに1～4の評価を付ける。(1:アイテムが一致しない,...,4:検索クエリを十分に満たすもの)<br>
このコンペティションで扱うデータはこの
* 3つのテキストフィールド(クエリ、結果(タイトル)、製品情報)
* 評価の中央値
* 評価の分散

である。

![](https://github.com/takagishi/spade/blob/master/wiki/cousera/week5_cf1.PNG)

トレーニングデータは10,000サンプル、テストデータは20,000サンプルあった。

## Metric
二次重み付けカッパ(Quadratic weighted kappa)

2つの評価者の間の一致を測定する。<br>
通常、0:評価者がランダムな評価をして一致 ～ 1:評価者の評価が完全に一致という値をとる。<br>
しかし、ランダムに評価するものよりも一致しなかった場合、0未満の値をとる場合がある。

メトリックの計算方法を見ていきましょう。

まず、正規化されたNxN混同行列C(クラス分類の結果をまとめたもの)が必要。<br>
縦軸:failures、横軸:predicted failuresとして構成する？<br>
Nの値はここでは評価の数4となる。<br>
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/week5_cf2.PNG)

次に、NxNの期待行列E(評価結果と予測結果のヒストグラムかけ合わせたもの)が必要。<br>
1～4の評価に相関がないとの仮定の下計算される。<br>
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/week5_cf3.PNG)

また、要素の位置に基づいて重み付けされたNxNの重み行列Wが必要。<br>
この重み付け式はiとjの間の二乗距離をするため、二次重み付けカッパと呼ぶ。<br>
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/week5_cf4.PNG)

最後にカッパは1からWとCの加重和/WとEの加重和を引いたものとして計算できる。<br>
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/week5_cf5.PNG)

このカッパはclassification lossとregression lossと類似した性質を持っており、大きく外した予測が多いほどよりおおくのペナルティをうける。

## Solution
- Text feature
- Extending of queries
- Per-query models
- Sample weighting
- Bumper features
- Ensemble
- Kappa optimization
### Text feature
このコースで学んだテクニックを使っている。
- The number of matching words
- Cosine distance between TF-IDF representations
- Distance between the average word2vec vectors
- Levenshtein distance
私たちはsymbolic n-gramを利用することが有用であることをみつけた。<br>
1文字から5文字のsymbolic n-gramを使用することで300の組合せの特徴にたどり着いた。

### 3 important points about data
- クエリはとても短い
- ユニーククエリの数は261
- トレーニングとテストのクエリは同じ

### Extending of queries
各クエリについて関連性の最も高い(評価が4の)アイテムを取得する。<br>
関連アイテム頻出の単語top10を取ってくる。これを拡張クエリと呼ぶ。<br>

### Per-query models
トレーニングとテストのクエリのセット同じであることで、
クエリごとに対応するアイテムの関連性のみを予測するそれぞれのモデルを構築することができる。

これらは3 important points about dataの事実があることから利用可能。

### Sample weighting
最終的に261のモデルを用いた。<br>
評価の分散の中央値、評価の分散の分散に関して矛盾していないかをみる。<br>
分散が大きいならば、小さい重みを付けてあげる必要がある。<br>
クエリの回答に応じて項目の重みを割り当てることにする。<br>
具体的には下の通り。<br>
別の重み付け方法があったが、スコアの改善につながらなかったため、このシンプルな方法で進めることにした。

### Bumper features
クラス間に作為的に作成したバイナリデリミタを特徴として追加した?

### Ensemble
これらの特徴をアンサンブルで使用する。<br>
様々な特徴のサブセットにいくつかのモデルを構築した。<br>
それらのモデルを最終的に線形に混合してコンペティションに提出した。

![](https://github.com/takagishi/spade/blob/master/wiki/cousera/week5_cf6.PNG)

![](https://github.com/takagishi/spade/blob/master/wiki/cousera/week5_cf7.PNG)

### Kappa optimization
メトリックには、分類と回帰の両方の特性がある。
- タスクを回帰と見なす
- 実数値の予測をクラスに変換する方法が必要
- 各クラスの閾値を変え、最適なものを選択する

これによりスコアが大幅に向上した。

## Conclusion
コンペティションでは有効なアイデアを使用することが重要。
1. シンボリックnグラム
2. クエリの拡張
3. 閾値の最適化

これらのトリックが役立つといいね。

# Springleaf Marketing Response
SpringleafのコンペティションをEDAの有用な例として紹介する。<br>
私たちが3位を取ったコンペティションである。
## Problem 
バイナリ分類タスク<br>
トレーニングデータは145,000サンプル<br>
匿名の特徴は約2,000件<br>
これらはEDAの実施中に得られた洞察である。

![](https://github.com/takagishi/spade/blob/master/wiki/cousera/week5_sl1.PNG)

## 0 level
processed datasetとbasic datasetはEDAから導かれた洞察を利用して新しい特徴を生成した。<br>
スムージングなどを利用して全てのカテゴリをmean-encodingしたmean-encoded dataset<br>
mean-encodingしたデータセットを利用して最近傍法を用いたKNN dataset<br>
で構成される。

## 1 level
決定木モデルのいくつかの異なる勾配と、1つのニューラルネットによって表される。<br>
メインアイデアはメタフィーチャが多様でなければならないこと。<br>
各メタフィーチャは目標に関する新しい情報をもたらすと考えた。<br>
　→　モデルに異なるパラメータと異なるセットを使用<br>
ニューラルネットではスカラ、ランク、パワー変換を用いて前処理を行った<br>
　→　トレーニング結果を歪ませる大きな異常値の処理に役立った。

次のレベルの支援をするためにlevel0のモデル予測の差を計算した。<br>
　→　興味深いトリック<br>
最近傍点に基づく2つのデータセットを編集する。<br>
一つはlevel0から直接取得。<br>
mean-encodingしたデータセットはパワーで計算された。<br>
　→　これらの特徴がそのまま使用されることがなく、新たな情報を得ることができた。

## 2 level
このようにしてつくられた自家製モデルでトレーニングを行う。
第二レベルのモデルとして
- 勾配ブースト決定木
- ニューラルネットワーク
- ランダムフォレスト
- ロジスティック回帰<br>
の4つのモデルを使用した。

## 3 level
第二レベルのモデルの組合せで線形を取った。

## Conclusion
このように複雑さが必要なのはなぜか。<br>
　→　異なるモデルがデータの異なるパターンを利用しており、これらのパターンを1つの強力なモデルとして統合したかった。<br>
複雑ではあるが、コース終了後はこれを行う方法についての知識は十分にあるはずである。<br>
知識はあるので、練習することによりこのスキームを身につけることができるはずである。

# Microsoft Malware Classification Challenge
Microsoftマルウェア分類チャレンジ<br>
このコンペティションでは3位とった

概要は以下の通り。
* 問題の説明
* 特徴抽出
* 特徴の処理と選択
* モデル
* トリック

## Problem description
約500GBの悪質なソフトウェア実行ファイルが提供される。<br>
各実行ファイルは、2つの形式で表現されていた。

![](https://github.com/takagishi/spade/blob/master/wiki/cousera/week5_mm1.PNG)

1.HEXダンプ<br>
　…　バイトでファイルを表現<br>
2.インタラクティブ逆アセンブラ(IDA)<br>
　…　HEXダンプからアセンブリ言語へ変換したもの

タスクはマルウェアファイルを9つに分類する。<br>
既知のラベルを付けた約10,000のトレーニングセットと、特異なサイズのテストセットが提供された。<br>
評価指標はマルチクラスlog lossであった。<br>
最終的な精度は99.7%以上。

メタデータを調べると有益なことがあることを覚えておくとよい。<br>
結局、私たちのモデルに有益なメタデータは見つからなかった。

## Feature extraction
このコンペではローデータが与えられているため、自分たちで特徴抽出を行う必要あり。<br>
私たちが抽出した特徴を見ていく。

最初の2つ特徴はファイルサイズ、長さである。<br>
　→　88%の精度が得られた

次の特徴はbyte countsである。<br>
HEXダンプファイルのバイト数は257(256+特別なシンボル1つ)<br>
　→　99%の精度が得られた

次の特徴はシステムコールである。<br>
システムコールの数を数えた。<br>
　→　98%の精度が得られた

次の特徴はasm operatorsである。<br>
アセンブラコモン?(move,push,goalなど)の数を数えた。<br>
　→　98.5%の精度が得られた

次の特徴はセクション数である。<br>
アセンブリファイルの.textや.dataで始まる行数を数えた。<br>
　→　99%以上の精度が得られた。

これらすべてを組み込むことでエラー率を0.5%未満に抑えることができた。

経験からnグラムが良い特徴であるとわかった。<br>
4グラム～10グラムまでを抽出した。<br>
10グラムで作業するために特徴の選択を行った。(後述)<br>
その10グラムを用い、XGBoostでフィッティングすることで、トップ30に入ることができた。

![](https://github.com/takagishi/spade/blob/master/wiki/cousera/week5_mm2.PNG)

次の特徴はエントロピーである。<br>
スライディングウィンドウをシーケンス上で動かすことでエントロピーを計算した。<br>
データが暗号化されている場合はエントロピーが高く、データが構造化されている場合は低いことが予想される。<br>
マルウェアが通常の実行可能ファイルに入り、暗号化された形式で格納されているものを見つけることができそう。<br>
私たちは可変長のエントロピーシーケンスを得ることができたが、特徴として利用することができなかった。<br>
　→　平均と中央値のようなエントロピー分布の統計を取った。

また、20パーセンタイルと逆パーセンタイルを計算し、特徴として使用した。

## Feature processing and selection
私たちは20,000件の特徴が得られていたが、効率的に分類器に適合させることができない。<br>
　→　様々な選択、処理を試した

byte countを例にとると、257種類が存在するが、まだ冗長であろう。<br>
　→　非負行列分解NMF、主成分分析PCAを使用する。<br>
NMF,PCA共に特徴行列Xを2つの低次元行列の積に分解する。<br>
　→　特徴空間で少数の基底ベクトルを見つけることができる。<br>
　→　すべてのオブジェクトは基底ベクトルの線形結合で近似でき、近似係数を新たな特徴として扱うことができる。

NMFとPCAの違いについてはNMFは非負値しか扱えないが、データが非負であるときは良い結果が得られる点である。

ここでのトリックはデータをログ変換すること。<br>
　→　NMFはもともとMSEを用いている<br>
　→　RMSLEに変更している

4グラムの特徴を選択した。<br>
L1正則化、線形SVMを適用し、まれな特徴を削除した。<br>
その後ランダムフォレストで特徴量を閾値処理した。<br>
　→　131個の特徴まで減らせた

10グラムの特徴を選択した。<br>
まず、次元性を再利用するためにハッシュを使用した。<br>
次に、L1正規化SVMとランダムフォレストの大小に基づいて選択<br>
　→　約800この特徴まで減らせた

全ての特徴を使って、トレーニングセットの予測を行った。<br>
そこで予測確率でソートし、最もエラーが発生しやすいオブジェクトと他を区別する特徴を見つけようとした。<br>
エラーの起こりやすいオブジェクトにクラス1を、その他に暮らす0を割り当てる。<br>
新しいデータセットでモデルをフィットさせ最適なパフォーマンスになるよう特徴を選択する。

## Models
最初はランダムフォレストを使用していた。<br>
しかし、log lossのキャリブレーションが必要であることからXGBoostに切り替えた。<br>
チームが各々自分の特徴を抽出し、自分のパラメータで自分のモデルをトレーニングした。<br>
Baggingで多様なモデルを組み合わせた。

## Trick
1. 擬似ラベリング

トレーニングデータとテストデータを珍しい方法で使用した。
Cross validationに近いけど違う。<br>
モデルを特定の折り目でトレーニングする前に、この折り目とテストデータを連結できる？

2. クラスごとのミキシング

各クラスの係数を別々に結合した混合モデルを作成した。<br>
主流ではなかったが、このコンペのあとに2番目に人気になるほどだった。

## Conclusion
* 技術的に困難なものだった<br>
　- 非常に面白いものになった
* ローデータを与えられる<br>
　- 素晴らしい特徴を見つける
* トリック<br>
　- Extreme bagging<br>
　- 擬似ラベリング<br>
　- クラスごとのミキシング

