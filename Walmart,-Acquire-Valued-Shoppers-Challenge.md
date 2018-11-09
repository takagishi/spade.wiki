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
- 「買収された買い物客の挑戦」(the Acquired Valued Shoppers Challenge)
- 製品のリストと顧客のリストを持っているあなた(販売員)に対して、それらの情報からどの顧客が販売ロイヤルティなどを高めるかをお勧め(recommend)すること。

## 2. Problem to solve
※ 我々が解決しようとした実際の問題は何だったか？  
- 310,000人の買い物客がいて、ほぼ均等に分かれているとする。
- 私は学習データとテストデータを持っているとする。
- オファーを受けた時点からのすべての取引データがあり、これは約3億5,000万件の取引であった。
- このチャレンジに関わるすべての顧客のすべての取引の1年間で、37種類のオファーがあった
- ここでオファーと言うのは、クーポンである。クーポンは買い物客に送られて、「このアイテムを購入すれば、割引を得ることができますよ！」というたぐいのクーポンである。
- したがって、そのクーポンは特定のアイテムのことをお勧めすることになる。
- 我々には割引が何であるか正確には分からない。たぶん、 "あなたは無料で別のアイテムを購入することができます！"みたいな。。。
- だから、別のプロモーションかもしれないが、原則として、このアイテムを購入するためのインセンティブの一種と考えるべき。
- 製品の概念は実際にはこの課題には存在しなかった(記載がなかった)が、推測はできた。
- 少なくとも、存在していたブランド、カテゴリー、および会社のユニークな組み合わせが製品を形成する可能性があると言える。

※ 我々が解決しようとしている実際の問題についてもう少し詳しく説明しましょう。  
- あなたがタイムラインを持っていると想像してみて。過去1年前から1年間です。
- 過去に、顧客は店を訪問し、特定の商品を購入し、退店して、別の日に戻って来て、別の訪問をして、より多くの商品を購入する。- それからある時点で、顧客であるあなたは上記したようなクーポンのターゲットに設定されている。
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/5week_image_tn_101.png)
- この顧客のすべてのトランザクション履歴はそこで停止する。
- これまでは、これまでのすべてのことを1年間知ってた。あなたが知っている唯一の事は、顧客が本当にそのクーポンを引き換えたかどうかを知っていること。
- 結果、その顧客はオファー(クーポン)の商品を買った。
- また、その学習データの場合にのみ、そのアイテムを再び購入したかどうかを示す特別なフラグも用意されている。
- 通常、クーポンで誰かを狙うと割引が得られるが、実際にはそれほど利益を上げることはできない。代わりに顧客との長期的な関係を築くことを目指している。(リピーターになってもらいたい)
- 我々がテスト(検証)していたのはAUC(Area Under the Curve：AUCは0から1までの値をとり、値が1に近いほど判別能が高いことを示す。判別能がランダムであるとき、AUC = 0.5となる)。

## 3. "Challenges" of this challenge
- データセットがかなり大きかった、挑戦的だった。3.5億件の取引。
- 当時、狂った資源(crazy resources)しか持っていなかった。貧弱なPC環境しかなかった。実際には32ビットのWindowsと4ギガバイトのRAMしか搭載していないラップトップでのみ作業していた。
- 非力なマシンで巨大サイズのクライアントファイルに対処しなければならないことが挑戦的。
- 特徴量のアイデア持ち得ていなかった。我々が知っていたのは、この顧客には、前に述べたこれらの3つの要素、カテゴリ、ブランド、会社、そしてこの勧告が他に何もなされていない時期で一致したこのオファーが与えられただけだった。
- トランザクション履歴から特徴量を生成する必要があったが、どの特徴量が最も上手くいくかについて明確な答えはなかった。
- テスト環境(テストデータ)が非常に不規則であったという事実がある。
- 学習データとテストデータが異なる顧客を持つ環境として不規則なものを定義することが可能。
- 次のグラフの見ると、ほとんどのオファーはテストでのみ表示されるか、学習データ内には最小限のオーバーラップで表示されているのが分かる。
- 学習データにはなくてテストデータにはあるオファーが存在するから、基本的に柔らかい(soft)製品でモデルを作る必要がある。⇒ それはちょっと難しい。
- これらの製品が以前に提供されたことがないので、モデルがどう振る舞うかを分からない。
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/5week_image_tn_102.png)  
  
※ 依然として重要なのは、、、  
- この課題が買収に重点を置いていたこと。だから顧客と提供される製品の間にあまり履歴はない。
- 食料・雑貨の販売は原則として顧客が既に好きで過去に何度も買ったものに基づいているため、これは不規則であると思う。
- 我々はコールドスタートの問題として、多くの履歴を持っていないこれらのタイプの買収問題に言及してきた。その直接のリンクを持っていないなら、はるかに困難で挑戦的である。
- この商品を本当に気に入っているかどうかを、確認できる過去の履歴がない、または、購入履歴そのものがあまりないから。
  
※ 最後の難しさは、、、  
- 学習データで買うべきオファーの傾向を実際に見ても、結果は全く異なっているということ。
- shortenされた性向(趣味・趣向)でオファーを行い、いくつかのオファーが再び買うことに成功したことを見ることができる。(これははるかに少なくoffer_2のようなもの)
- 20％のものもあれば、約5％のオファーがあったりもする。つまり、すべてのことをコンテキストに入れれば、異なる顧客、異なるオファー、異なるバイヤー、異なる期間を持つことになるが、原則として、顧客やオファーの製品に関する多くの情報はなく、学習データのオファーは実際にはかなり異なっている。(標準パターンを得るのは本当に難しい)
- だからこそ、すべてのことが解決するのが難しい、あるいは不規則な環境になってしまった。
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/5week_image_tn_103.png)  
  
## 4. Handling Big data...
※ 大きなデータはどのように処理したか？
- 我々はインデックスを作成した。  
** データが顧客と時間により既にshortedされていたことを見ていたので、  
** だから、トランザクションの大きなデータファイルには触れずに(pass through)、新しい顧客に遭遇するたびに新しいファイルを作成した。  
** 顧客ごとに異なるトランザクションを含んだファイルを作成。  
** 特定の顧客のために特徴量を生成する必要がある場合は、このファイルにアクセスして必要なすべての特徴量を作成するだけ。  
** これは非常に拡張性が高い(スケーラブル)  
- 並行して行うスレッドを作成した。  
** 多くの顧客に並行してアクセス可能にした。同様にすべてのカテゴリ、ブランド、会社についても並行処理を可能にした。  
** 情報にアクセスするたび、適切なカテゴリ、適切なブランド、適切な顧客にアクセスするだけで、望んだ情報を得ることができ、大きなチャンク(データの塊)をすばやく処理できることが可能になった。  
  
## 5. Handling irregularity
※ この不規則性をどのように処理するか？ ⇒ 最も重要なことだと思うよ。  
- この課題はこれが勝敗を分けるポイント。


  
## 6. Strategies for recommenders
## 7. Content-based
## 8. Collaborative Filtering
## 9. Combination

![](https://github.com/takagishi/spade/blob/master/wiki/cousera/5week_image_tn_104.png)  
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/5week_image_tn_105.png)  
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/5week_image_tn_106.png)  
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/5week_image_tn_107.png)  
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/5week_image_tn_108.png)  
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/5week_image_tn_109.png)  
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/5week_image_tn_110.png)  
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/5week_image_tn_111.png)  
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/5week_image_tn_112.png)  
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/5week_image_tn_113.png)  

# Additional material and links

今興味のあるcompetitionのsolutionをフォーラムの中で見つけることができる。 ここでは、あなたに役立つsolutionのコレクションへのリンクを掲載する。

- [Kaggle Past Solutions](http://ndres.me/kaggle-past-solutions/)
- [How to use Kaggle / Help and Documentation](https://www.kaggle.com/wiki/PastSolutions)
- [Kaggle Competition Past Solutions](http://www.chioka.in/kaggle-competition-solutions/)
- [github.com/ShuaiW/kaggle-classification](https://github.com/ShuaiW/kaggle-classification/)