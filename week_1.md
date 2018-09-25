# TOC
- [Welcome to "How to win a data science competition"](#welcome-to-how-to-win-a-data-science-competition)
- [Competition mechanics](#competition-mechanics)
- [Recap of main ML algorithms](#recap-of-main-ml-algorithms)
- [Software/Hardware requirements](#softwarehardware-requirements)
- [Feature preprocessing and generation with respect to models](#feature-preprocessing-and-generation-with-respect-to-models)
  - [Overview](#overview)
  - [数値](#数値)
  - [序数](#序数)
  - [カテゴリ](#カテゴリ)
- [日時、座標特徴量](#日時座標特徴量)
  - [日時](#日時)
  - [座標](#座標)
- [欠損値の扱い](#欠損値の扱い)
- [Feature extraction from text and images](#feature-extraction-from-text-and-images)
  - [Bag of words](#bag-of-words)
  - [word2vec, CN](#word2vec-cn)
- [Final project](#final-project)
***
# Welcome to "How to win a data science competition"
```
・競技ルールを読みましょう  
・ほかのコンペもあるよkaggle、DKK、VizDoomなど  
```
# Competition mechanics
```
データに関する知識が重要
```
# Recap of main ML algorithms
```
・線形モデル・・・線形回帰・ロジスティック回帰・SVM
・ツリーベース・・・決定木(decision tree)
                  ランダムフォレスト(random forest)
                  勾配ブースト決定木(XGBoost、LightGBM)
・KNN・・・K近傍(教師なし分類)
・ニューラルネット
```
# Software/Hardware requirements
```
〇最小
　16GB RAM
　CPU4コア
〇推奨
　32GB RAM
　6コア
　クラウドならAWSのスポットインスタンスもあるよ
〇言語
　python
〇ライブラリ
　numpy, Pandas, Matplotlib, Jupyter notebooks、XGBoost, LightGBMなど
〇その他
　Vowpal Wabbit　大規模なデータセットがいけるらしい
〇Libfmとlibffm
  異なるタイプの最適化マシンを実装
　クリックスルー率(CTR)予測のような疎なデータによく使用される
〇Rgf (Regularized Greedy Forest)
　アンサンブルで使うことをお勧めする別のベースメソッドです。 
```
[[プログラミング課題_WEEK1]]
# Feature preprocessing and generation with respect to models
## Overview
- タイタニックのデータ
    - http://smrmkt.hatenablog.jp/entry/2013/01/04/192628
- データの特徴タイプ(feature)
    - 数字
    - カテゴリ
    - 日時
    - 座標(coordinate features)
- データのそれぞれ異なる特徴に対して注意する必要がある理由
    - 特徴を前処理(preprocessing)するため
      非線形の関係(x=pclass, y=target)を線形モデルに当てはめる方法  
      説明変数を分けて、それごとにモデルを作る。  
      ※pclass値ごとに1つ 線形モデルは、以前の場合よりはるかに良くフィットします。 　
      ![image.png](https://qiita-image-store.s3.amazonaws.com/0/177815/378cebc8-e909-2618-bf92-b38521fae609.png)  
      ※ランダムフォレストの場合は、上記を行う必要はない。　　
    - 特徴を生成(generation)するため
      来週の売り上げ予測をするには、データに週番号を示す特徴を加える必要がある。　　

## 数値
### Preprocessing（前処理）
- Non-tree-based models
    - scaling  
      ![image.png](https://qiita-image-store.s3.amazonaws.com/0/177815/d5b71636-7d2f-31f8-0cc8-6fe0ac56fe3b.png)
        - [MinMaxScaler](http://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.MinMaxScaler.html)
        - [StandardScaler](http://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.StandardScaler.html)
    - outlier(外れ値)  
      ![image.png](https://qiita-image-store.s3.amazonaws.com/0/177815/af6c7f02-4c88-6f56-b17f-710502b47e21.png)  
      99パーセンタイルなどを使って、一定の外れ値を除去すべき。  
      　(金融データでは winsorizationと呼ばれる)  
    - rank 
        - scipyで使える
        - 等しくなるように昇順値の間にスペースを入れる？
    - NNで特に使える前処理
        - logをとる
        - 平方根を取る
            - 特徴の平均値に近い大きすぎる値をドライブする
            - ゼロに近い値は、もう少し区別がつくようになる
    - その他の応用
        - 異なる方法で前処理されたデータのトレーニングモデルを混ぜる。
- Tree-based models
    - 特徴のスケールには依存しない。

### Feature generation（特徴量生成）
- データに関する事前知識があるとよい。
- EDA (Exploratory data analysis)を行ってから、生成するのもよい。
- 特徴量の生成例
    - 単位当たりの数値
    - 座標情報を基にした距離  
      ツリーモデルは掛け算や割り算に弱いし、こういった特徴を作っておけば、木もシンプルになる？
    - 価格情報の小数部のみを取り出した特徴  
      価格に対する人々の知覚の違い
- 想像力（創造力）(creativity)とデータの理解が、有効な特徴生成のカギ。
    
## 序数
- ordinal = ordinal category future (順序カテゴリ特徴量)  
  例えば、自動車免許のランク、教育のレベル（小中高大）などがある。
- 数値と順序カテゴリの違いについて注意する必要がある。  
  順序カテゴリはその間の差を算出することはできない。  
  (小学校と中学校の差分の定義は難しいという事)

## カテゴリ
### 概要
- カテゴリ特徴量をエンコードする最も簡単な方法は、ユニークな値(主に文字列？)を別の数値にマップすることです。？  
  （Label encoding）下記、２つの方法により、うまく動作する。
    - ツリーメソッドが特徴量を分割できるため。？？
    - ツリーメソッドがカテゴリ内の有用な値の大部分を抽出できるため。？？
    - 逆に、ツリーベースでないモデルは、通常、この機能を効果的に使用できません。
        - 線形、k-NN、NNを使う場合は、カテゴリ特徴量を別々に扱う必要があります。（カテゴリをフラグにするということ？）

### Label encoding
- 方法１：アルファベット順
    - S,C,Q → 2,1,3  
      [sklearn.preprocessing.LabelEncoder](http://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.LabelEncoder.html)
- 方法２：外観のソート順
    - S,C,Q→ 1,2,3  
      [pandas.factorize](http://pandas.pydata.org/pandas-docs/stable/generated/pandas.factorize.html)  
      データが意図をもってそのような順になっていた場合は、この方法は合理的である。

### Frequency encoding
- 各カテゴリの値 → 各カテゴリの出現頻度 にエンコード
    - S,C,Q→ 0.5,0.3,0.2
>      encoding = titanic.groupby('EMbarked').size()
>      encoding = encoding/len(titanic)
>      titanic['enc'] = titanic.Embarked.map(encoding)
- ツリーベースモデルでも、非ツリーベースのモデルでも、周波数エンコードが役立つ。
    - 非ツリーモデルの場合、カテゴリの頻度が目標値と相関する場合、線形モデルはこの依存性を利用する。
    - ツリーモデルの場合、分割数が少なくて済む。
- カテゴリごとの頻度が同じ場合は周波数エンコーディングは意味がなくなる
    - 下記方法で確認できる・・？  
      from scipy.stats import rankdata

### One-hot encoding
- 線形、k-nn、NNに効果的  
  ![image.png](https://qiita-image-store.s3.amazonaws.com/0/177815/aeb27808-cbc6-51ad-8660-a90fdd1ac5fc.png)  
  数値特徴が少なく、one-hotエンコーディングで何百ものバイナリ特徴量が使用される場合、  
  最初のもの(数値特徴)を効率的に使用するツリー・メソッドでは困難になる可能性がある。  
  より正確に言えば、ツリーメソッドは遅くなり、必ずしも結果にたどり着かなくなる。
    - 疎行列(sparce matrix)について知っておく必要があります。  
      非ゼロ要素のみを格納することができ、多くのメモリを節約できます。
    - ゼロ以外の値の数がすべての値の半分よりもはるかに小さい場合は、  
      疎な行列を使用すると意味があります。
    - スパース行列は、カテゴリ特徴量やテキストデータを扱う場合に便利です。
    - 一般的なライブラリのほとんどは、XGBoost、LightGBM、sklearnなど、  
      これらの疎な行列を直接操作することができます。
    - ツリーベースおよび非ツリーベースのモデルのカテゴリ機能を事前処理する  
      方法を理解した後、機能の生成を簡単に確認できます。
    - 特徴生成の最も有用な例の1つは、いくつかのカテゴリ特徴間の特徴相互作用である。
    - これは通常、木以外のモデル、すなわち線形モデル、kNNに有用です。
    -  たとえば、ターゲットがPclass特徴量と性別特徴量の両方に依存すると仮定します。
    -  これが当てはまる場合、線形モデルはこれらの2つの特徴量の可能な  
       すべての組み合わせについて予測を調整し、より良い結果を得ることができます。
    -  どうすればこれを実現できますか？この相互作用を追加するには、  
       列とワンホットエンコーディングの両方の文字列を単純に連結します。  
       ![image.png](https://qiita-image-store.s3.amazonaws.com/0/177815/d16dbebd-89f5-3a66-d0a9-f5a5d77ae8b4.png)  
    -  線形モデルはすべての相互作用に最適な係数を見つけて改善することができます。

### 要約
-  第1に、**序数**はカテゴリの特徴の特殊なケースですが、意味のある順序で値がソートされています。
-  第2に、**ラベルのエンコーディング**は、基本的にこのカテゴリの特徴のユニークな値を数字で置き換えます。
-  第3に、この用語における**周波数エンコーディング**は、固有の値をそれらの周波数にマッピングする。
-  第4に、**ツリーベースの方法**では、ラベル符号化および周波数符号化がしばしば使用される。
-  第5に、**one-hot・エンコーディング**は、非ツリー・ベースの方法にしばしば使用される。
-  最後に、ワンホットエンコーディングの組み合わせを心臓と心音の組み合わせをカテゴリの機能の組み合わせに適用することで、非ツリーベースのモデルは特徴間の相互作用を考慮して改善することができます。

# 日時、座標特徴量
## 日時
- 2つ?に分けられる
    - その瞬間（タイムスタンプ）  
      秒、分、時、日、月、年などの特徴を追加することができます。  
      ※データ内の反復パターンを取り込むのに便利  
    - 経過時間
        - 低独立性
            - 1970/1/1 0:00:00からの経過時間
        - 低依存性
            - 特定の出来事からの経過時間
    - 時間差
- 例
    - 曜日、年初からの日数、休日フラグ、祝日までの日数
    - 解約予測をする場合に、最終電話の日ー最終購入日＝日付差異 という新しい特徴量を追加できる。

## 座標
- ある建物から別の目的物への距離の算出ができる。
- 最も地価の高いグリッドとの距離
- クラスターの中心との距離
- エリア周辺のオブジェクトの集計統計（領域または極性として解釈できる）
- 決定木を使う場合は、座標自体を回転させると精度よく分割できる場合がある。  
  ![image.png](https://qiita-image-store.s3.amazonaws.com/0/177815/423438e4-b46f-1626-63a7-f95d4e282cd0.png)


# 欠損値の扱い
- 隠れNaNs
    - ヒストグラムを描く
    - 変な数字に置き換えられている場合を抽出できる。
- Fillna approaches
    - -999,-1,etc  
      全く関係のないカテゴリを追加して、置き換える。  
      ツリーメソッドにとっては良い。  
      →線形ネットワークの精度が落ちやすい。  
    - mean, median  
      平均や最頻値に置き換える。  
      ツリーメソッドだと、欠損値を持つオブジェクトを選択することは難しくなります。？  
    - Reconstruct value  
      isnullフラグをつける  
      これにより平均値または中央値を計算しながら、  
      ツリーやニューラルネットワークの問題を解決できます？  
      欠点は、データセット内の列の数が倍になること
    - 既知のデータの間の差の中間の値で補完することも可能？  
      欠損値を予測するモデルの訓練  
    - テストデータにあって、学習データに存在しないようなカテゴリがある場合は、  
      例えば学習データで頻度カテゴリを作成するなど、学習、テスト共通で使える項目を増やすのも手。
    - ![image.png](https://qiita-image-store.s3.amazonaws.com/0/177815/f36f682b-cc01-e3b5-5306-f9c09a799009.png)
- まとめ
    1. 状況に応じて、欠損値を埋めるための方法を選ぶ。
    1. -999や平均、中央値で置き換えるのがよく使われる。
    1. また欠けている値は既に主催者によって何かに置き換えられます。
       この場合、値のない行を正確に知りたい場合は、ヒストグラムをブラウズして調べることができます。
    1. バイナリ特徴量である、isnull項目が有益
       一般に、特徴量の有用性を低下させる可能性があるため、特徴量生成前に欠損値を置き換えることは避けてください。
    1. そして最終的に、Xgboostは数字を直接扱うことができず、時にはスコアをより良く変えることができます。

# Feature extraction from text and images
## Bag of words
- テキストや画像を使ったコンペの紹介
- テキストの特徴量抽出  
  ![image.png](https://qiita-image-store.s3.amazonaws.com/0/177815/a80f2a54-e90f-d1cd-31dd-ab8f4b4efad8.png)
    - bags of words  
      [sklearn.feature_extraction.text.CountVectorizer](http://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.CountVectorizer.html)  
        - TF（行内の合計が1になるように正規化）  
          ![image.png](https://qiita-image-store.s3.amazonaws.com/0/177815/15104f54-4d2d-e3a1-7ef2-4099f7341999.png)  
          ![image.png](https://qiita-image-store.s3.amazonaws.com/0/177815/64aeeefe-8ca6-8d89-c64a-4aa181efd315.png)  
        - IDF  
          ![image.png](https://qiita-image-store.s3.amazonaws.com/0/177815/93bda6d1-069a-92c9-900b-752b3024569b.png)  
          [sklearn.feature_extraction.text.TFidfVectorizer](http://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.TfidfVectorizer.html)  
          ![image.png](https://qiita-image-store.s3.amazonaws.com/0/177815/ce3a1db4-89ff-39ca-47b5-30d9e7a49e05.png)  
        - N-grams  
          ![image.png](https://qiita-image-store.s3.amazonaws.com/0/177815/9d237b1a-4f07-a5ab-a044-44aa66defc62.png)  
          [sklearn.feature_extraction.text.CountVectorizer:Ngram_range,analizer](http://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.CountVectorizer.html)
        - 小文字化  
          sklearn configulizer
        - レマティゼーション(同一意味を一つの表現にする)  
          democracy, democratic, and democratization -> democracy  
        - ステミング(同一文字を抜き出す)  
          democracy, democratic, and democratization -> democr  
        - ストップワード  
          前置詞のようにあまり意味のない単語  
          [sklearn.feature_extraction.text.CountVectorizer](http://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.CountVectorizer.html):max_df
          - 単語の閾値
- まとめ
    - テキスト前処理  
      小文字、ステミング、字形化を適用するか、ストップワードを削除することができます
    - 前処理の後、bag of wordsアプローチを使用  
        - 各行がテキストを表す行列を取得し、各列は固有の単語を表すことができます。
        -  Ngramsの語彙アプローチと、いくつかの連続した単語や文字のグループの新しい列を使用することもできます。
        -  最終的には、TFiDFを使用してこれらのメトリクスを後処理するときに役立ちます。
    - さて、次に、抽出された特徴量を基本データフレームに追加するか、  
      依存モデルを作成してトリッキーな特徴量を作成することができます。
   
## word2vec, CN
- word2vec
    - 単語を数百次元のベクトルとして表現する。
    - 学習に時間がかかる。ネットでモデルが存在するので使うとよい。  
      ![image.png](https://qiita-image-store.s3.amazonaws.com/0/177815/946cd7c1-9c1e-4300-79bd-1d294962b766.png)  
      ![image.png](https://qiita-image-store.s3.amazonaws.com/0/177815/c1966c31-4439-5b13-c013-07a65c3e39b8.png)  
      両方のアプローチを確認し、ベストを選択するようにした方が良い。
- BoW and w2v  
  ![image.png](https://qiita-image-store.s3.amazonaws.com/0/177815/cde5b4d0-c193-7a0c-6992-80d5c36fb4e2.png)  
- CNN
    - ファインチューニング
    - データ増強
        - 回転
- まとめ
    - 大きいベクトルとは何か？  
      ![image.png](https://qiita-image-store.s3.amazonaws.com/0/177815/9a61cea2-2cbc-e2e3-015b-9ce7228e5a90.png)  

# Final project
- 最終プロジェクトの概要
    - 600万の学習データセット
    - どの店のどのアイテムの売り上げを予測する。
    - チームで行うことをお勧めする。
    - ただし、チーム以外の人にコードを共有してはならない。（フォーラムなどで）
