# TOC
  - [Introduction into ensemble methods](#introduction-into-ensemble-methods)
  - [Bagging](#bagging)
    - [baggingをコントロールするパラメータ](#baggingをコントロールするパラメータ)
    - [baggingの事例](#baggingの事例)

***
## Introduction into ensemble methods
アンサンブルとは異なる機械学習の手法を組み合わせて  
よりより予測を得る手法のこと  
様々な手法がある
+ 平均値  
```diff
  年齢を予測するモデルを考えてみよう
  同じ制度(R2乗値を持った)2つのモデル存在している　　
  左のモデルは50歳以下で誤差が小さく(予測◎)、50歳越えは誤差が大きい(予測×)
  右のモデルは50歳以下で誤差が大きく(予測×)、50歳越えは誤差が小さい(予測◎)
+  単純にいいとこ取りをするならば平均化 
```  
![単純平均化1](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_ensemble_intro1.png)
![単純平均化2](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_ensemble_intro2.png)

+ 加重平均
```diff
  でももっと良くなるのかもしれないので試してみる加重平均を取ってみる
　下記例ではモデル１を70％・モデル2を30％の重みづけ
```
![加重平均](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_ensemble_intro3.png)
+ 条件付き平均値 
```diff
  単体のモデルを見るとより上手くFITしているように見える(特定の50歳以下や50歳越え)　
  だから50歳以下の場合はモデル１を50歳越えの場合はモデル2を採用する
+　※どの部分によりFITしているかを知っている必要があるけど・・・
```
![条件付き平均値](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_ensemble_intro4.png)
下記のこれらは次回以降  

+ bagging
+ boosting
+ stacking
+ stacknet

## Bagging
```diff
+ BAGGINGとは、正解率を上げるために同じモデルの異なるバージョンの平均を取ることである
成功事例でいうとRandomForestが上げられる

何故Baggingが必要かというと機械学習のエラーは2つの要因がある
- 1. Biasによるエラー(High bias (+Low variance) →未学習(under fitting))
- 2. Varianceによるエラー(High Variance (+ Low bias)→過学習(over fitting)）
```

成功事例でいうとRandomForestが上げられる
何故Baggingが必要かというと機械学習のエラーは2つの要因がある
1. Biasによるエラー(High bias (+Low variance) →未学習(under fitting))
1. Varianceによるエラー(High Variance (+ Low bias)→過学習(over fitting)）
![bias_variance1](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_ensemble_bagging1.jpg)
![bias_variance2](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_ensemble_bagging2.PNG)
![underfitting](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_ensemble_bagging3.PNG)
実際は車を購入した若い人を事例に上げている  
一般的には若い人は高級車を購入しないという事でモデルは購入しないと予測した  
あまりに一般的で予測出来ていないという事が発生  

![overfitting](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_ensemble_bagging4.PNG)
茶色い目をして緑の家にするんでいる、名前がJohnという人物が高級車を購入していた  
たとえこのようなデータを使用してモデルが「このような人物が高級車を購入する」と予測しても意味がない  
同じデータが発生するのか？！

### baggingをコントロールするパラメータ
+ seedを変更する
+ 行サンプリング　or bootstrapping  
※ここでいうbootstrapとはトレーニングデータからランダムデータセットを作成する方法
+ シャッフル  
順序を変えることで異なるモデルであるとみなす
+ 列サンプリング
+ モデル固有パラメータ
+ モデルの数自体(通常10個以上)
+ (オプション)並列性

### baggingの事例
+ BaggingClassifier
+ BaggingRegressor  
sckikit-learnの事例を見る
![scikit-learn_bagging](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_ensemble_bagging5.PNG)

## Boosting 
```diff
+ Boostingとは、各モデルが構築した結果の加重平均の一形態であり
+ 前のモデルのパフォーマンスを順次考慮する方法である、
```
![boosting](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_ensemble_boosting2.PNG)

### 主要なBoostingのタイプ
+ 重みづけベース  
![weight_base_example](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_ensemble_boosting2.PNG)
ある特徴(x0～x3)をもってyを予測するモデルを考える  
予測結果はpredであるが実際の答えyとの誤差(abs.error)が発生する  
rownum5 は非常に誤差が大きく(予測があまり良くない)、rownum6は誤差が小さい(モデルが良く予測出来ている)  
ここで右端の重みを考える。(実際には重みは色々な算出方法があるが)ここでは、１＋abs.errorを重みとした  
![weight_base_example](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_ensemble_boosting3.PNG)
ここから何をするかというと、Weightを加えて同じ特徴(x0～x3)をもってyを予測するモデルを考える事が出来る   
その際、Weightが大きいほど誤差に寄与していることを注意することが出来る

  + 重みづけベースBoostingパラメータ
    + 学習率
    ![weight_learning_rate](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_ensemble_boosting4.PNG)
特定のモデルを100％信頼することはないけれど、加重平均の一形態として少しずつ信用する  
    + estimators(予測器の数)
一般的には学習率と反対の関係がある  
通常決まった数から始めて検証を行う  
例えばestimator:100で最適な学習率を見つける、ここで0.1と仮定する  
そしてestimator:200(2倍)にして学習率0.05(1/2)を使用する  
続いて(関係は直線的ではないかもしれないが)計測をする  
    + インプットモデル  
様々なモデルを受け入れることが出来るがWeightを受け入れられる必要がある  
    + その他のboosting type  
    ![other_boosting_type](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_ensemble_boosting5.PNG)

+ 残差ベース
画像・動画分類以外のコンペティションで
アルゴリズムが重要とされるものでよい成績を残している  
![residual_base_example1](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_ensemble_boosting6.PNG)
今回はエラーの絶対値ではなく、エラーの方向まで考える  
![residual_base_example2](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_ensemble_boosting7.PNG)
1回目で出たエラーをYとして新たに予測を考える  
そしてnew_predとold_predを合算して予測値とする  
するとエラーが小さくなる  

  + 残差ベースBoostingパラメータ  
    + 学習率
先ほどと同じですが一つのモデルに頼らないという意味＋
2番目以降のモデルをどれだけ寄与させるかを調整するパラメータです  
    + estimators(予測器の数)  
学習率との関係は「重みづけベース」と同じ
    + Row(sub)sampling  
    + Column(sub)sampling  
このboostingタイプでは非常に効くことが知られている
    + インプットモデル  
希望するものを使用可能(決定木が良いらしいが)  
    + その他のboosting type  
      + Fully gradient based
      + Dart
Dropoutを持ち決定木自体をランダムに排除する
効果としては正則化として機能する  
※Dropout＝DeepLearningである学習の際にニューラルの結合を切断し  
　様々な予測器をあるように見せる手法  

  + 残差ベース人気の実装
    + Xgboost
    + Lightgbm  
2つとも多くの損失関数をサポートしている  
    + H2O's GBM
カテゴリ変数を処理可能な点が面白い  
モデリングプロセスを細かく制御可能なパラメータ  
    + Catboost
強力なパラメータの初期セットを持つのが特徴  
チューニング時間を短縮することが可能となる  
    + Sklearn's GBM  
Scikit-learnの任意のモデルをベースとして置くことが可能
