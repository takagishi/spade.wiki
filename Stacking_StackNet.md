# TOC
- [Stacking（積み重ね）](#stacking積み重ね)
- [StackNet（多層メタモデルネットワークの加重ランク平均）](#stacknet多層メタモデルネットワークの加重ランク平均)
***
### Stacking（積み重ね）
ホールドアウトでたくさんのモデルを予測して、  
その予測で訓練するために異なる（メタ）モデルを使うこと。（！？）  

+ 超概念図  
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_Stacking1.png)
  
+ スタッキングの手順（参考サイト）  
http://segafreder.hatenablog.com/entry/2016/05/24/235822  

+ things to be mindful of（気をつけること）（半分意味不明）  
  +  With time sensitive data - respect time（時間に敏感なデータの場合 - 時間を大事に。。）  
  +  Diversity as important as performance（パフォーマンスと同じくらい重要な多様性）  
  +  Diversity may come from :（多様性は。。）  
   Different algorithms（異なるアルゴリズム）  
   Different input features（異なる入力機能）  
  +  Performance plateauing after N models（N個のモデルの後のパフォーマンスの不安定化）  
  +  Meta model is normally modest（メタモデルは通常適度である）  

### StackNet（多層メタモデルネットワークの加重ランク平均）
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_StackNet1.png)
+ What is StackNet  
  +  複数レベルのニューラルネットワークアーキテクチャで複数のモデルを結合するためにStackingを利用する、スケーラブルなメタモデリング方法論。  
  +  Stackingを重ねて作るピラミッドのようなアキーテクチャのモデル。  
（よく分からん！！）  

+ 超概念図  
![](https://github.com/takagishi/spade/blob/master/wiki/cousera/4week_StackNet2.png)

+ why would this be of any use（なぜStackNetを使うか？）
  + 複雑さが増すが精度の向上が見込める

+ 批判もあります
  + 100％の得点に近いこれらのコンテストは、長年にわたって存在していた古い技術で構成された大規模で醜いアンサンブルを奨励します。  
  + 事実上商業的価値はなく、学問的価値もない。  

+ 講師の反論
  + ？？（理解できませんでした。。）
  + マシンが高性能化していてアンサンブルに耐えられる
  + 小規模アンサンブルはいまだに役に立つ！

+ StackNet をニューラルネットワークとして表現することができます