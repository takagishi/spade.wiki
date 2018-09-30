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


+ 残差ベース
