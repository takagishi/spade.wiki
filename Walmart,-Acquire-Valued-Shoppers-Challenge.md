# TOC
- [Walmart: Trip Type Classification](#walmart-trip-type-classification)
- [Acquire Valued Shoppers Challenge, part 1-2](#acquire-valued-shoppers-challenge-part-1-2)
- [Additional material and links](#additional-material-and-links)

***

# Walmart: Trip Type Classification
## 1. Problem statement
- 数年前にKaggleで開催されたウォルマートの旅行タイプ分類の挑戦
- 2週間で自分の行きつけのウォルマートに行った人のデータについて、それらを38種類の旅行タイプまたはクラスに分類する問題。

## 2. Data format
データの特徴量は以下の通り。  
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/5week_image_tn_001.png)
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/5week_image_tn_002.png)
- 旅行タイプ(TripType) ： 予測・分類のターゲット。
- 訪問番号(VisitNumber) ： 1回のショッピング旅行で1人の顧客が行った購入を統合するID。例えば、訪問番号7を行った顧客は、このデータフレームの第2および第3行に位置する2つのアイテムを購入している。
- 曜日？(Weekday) : 訪問の曜日？平日を表す
- UPC(Upc) : 購入したアイテムの実際のID
- スキャンカウント(ScanCount) : スキャン数は購入したアイテムの実際な数。マイナス1は購入ではなくリターン(返品？)を表すことに注意。
- 部署の説明(DepartmentDescription) : 項目の幅広いカテゴリ。68個の一意の値を持つ。
- FinelineNumber : アイテムのより洗練されたカテゴリ？。約5000個のユニークな値を持つ。

※学習データには約647,000の行と95,000の訪問がある。  
※同一の訪問番号を持つすべての行が同じ旅行タイプであることに注意。  
※重要なのは、学習データの各行ではなく、訪問番号の旅行タイプを予測する必要があること。  
  ⇒ これらの特徴量が何を表しているのかを理解した後、各訪問番号に対して1つの予測を行う必要がある。  

[例] 訪問番号8のデータを見てみましょう。  
- カテゴリペイントとアクセサリで多くの購入が行われていることが分かる。
- トリップタイプ番号26が、そのカテゴリでのほとんどの購入での訪問である可能性があることを意味している。

## 3. Models
モデルの選択に入る前にデータをもう一度見て、可能性を評価してみましょう。  
  
- リストの各項目の旅行タイプを予測するか、別の方法を選択する必要があるか？
- もちろんどちらも可能ではあるが、最初の(元の)データセットでは各行の旅行タイプを予測することになるので、同じ訪問に属するアイテム間の重要なやりとりは見逃すことになる。
- 例えば、その品目の半数以上が塗料やアクセサリーからのものである場合、旅行タイプは26の番号を持っている。
- しかし、これらの項目間の相互作用を考慮しなければ、予測することは非常に困難。
- 訪問のすべての購入を統合し、各行が完全な訪問を表すデータセットを作成する第2の(後者の)選択肢の方がより合理的。
  
※データ形式を希望の形式に変更する最も簡単な方法  
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/5week_image_tn_003.png)
- 例えば、特徴量「部署の説明(DepartmentDescription)」の処理
- 訪問番号でデータフレームをグループ化し、各DepartmentDescriptionが訪問に何回存在するかを計算
- 列ごとに最後のグループを展開して、各DepartmentDescription値に固有の列を取得
- これは我々が望むフォーマットになっていて、各行は訪問を表し、各列はその訪問で説明された特徴(内容と回数)です。
- このグループ化の方法はDepartmentDescription以外にも使うことができる
- 訪問の項目は、実際にはテキスト内の単語と非常に似ていて、単語の登場回数をカウントしていることと同じであり、tf-idf変換などのテキストで動作するアイデアを適用できる
  
データを希望したフォーマットで処理した後、モデルの選択に移る。  
- 我々がすでに議論したことに基づいて、線形モデルと決定木ベースモデルのスコアの重要な違いをここで予想するべきかどうかを推測できるか？これについて少し考えてみて。
- 例えば、線形モデルがツリーベースモデルと比較して実行される理由はある？⇒⇒⇒ YES、あるよ！
- 繰り返すが、我々はここで項目間の相互作用を考慮しようと話している。

![](https://github.com/takagishi/spade/blob/master/wiki/cousera/5week_image_tn_004.png)
- ニューラルネットワークのツリーベースのモデルは、このような理由から、他のモデルの品質と比較してかなりの優位性を持っている。
- しかし、ここでも線形モデルとTNN(? kNNの誤りか？)を使って便利なメソッドの特徴を生み出すことは可能だよ。
  
モデルのアイデアについては本講座の他のビデオでほとんどカバーされているので、ここでの議論ではこれ以上の詳細については触れないことにする。(代わりに特徴量の生成についてこの後少し触れる)


## 4. Feature engineering
- 1回の訪問で購入したアイテム間のやりとりを除いて、特徴量間のやりとりを試みることが可能。
- ここでの興味深い予期しない結果 :  1つのFinelineNumberが複数のDepartmentDescriptionに属している可能性があることです。つまり、FinelineNumberは考えているような詳細なDepartmentDescriptionではない。。。
- この相互作用を使用して、このモデルをさらに改善することが可能。
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/5week_image_tn_005.png)
- もう1つの興味深い特徴量生成のアイデアは、データの時間構造に関連している。
- このプロットを見ると、行番号を基準にした曜日機能の変化を表している。
- データはここで時間順に並べられている模様。
- データは31日で構成されているように見え、さらに学習／テストの分割は時間ベースにはなっていなかった。
- したがって、データセットの日番号、1日の訪問数、1日の訪問総数などの特徴量を導出することが可能。
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/5week_image_tn_006.png)
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/5week_image_tn_007.png)
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/5week_image_tn_008.png)
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/5week_image_tn_009.png)

# Acquire Valued Shoppers Challenge, part 1-2
## 1. Background
## 2. Problem to solve
## 3. "Challenges" of this challenge
## 4. Handling Big data...
## 5. Handling irregularity
## 6. Strategies for recommenders
## 7. Content-based
## 8. Collaborative Filtering
## 9. Combination

# Additional material and links

今興味のあるcompetitionのsolutionをフォーラムの中で見つけることができる。 ここでは、あなたに役立つsolutionのコレクションへのリンクを掲載する。

- [Kaggle Past Solutions](http://ndres.me/kaggle-past-solutions/)
- [How to use Kaggle / Help and Documentation](https://www.kaggle.com/wiki/PastSolutions)
- [Kaggle Competition Past Solutions](http://www.chioka.in/kaggle-competition-solutions/)
- [github.com/ShuaiW/kaggle-classification](https://github.com/ShuaiW/kaggle-classification/)