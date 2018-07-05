## 受講コンテンツ  
* [How to Win a Data Science Competition: Learn from Top Kagglers](https://www.coursera.org/learn/competitive-data-science)  
データサイエンスを駆使してコンペティションでどう戦うかを  
教えてくれるロシア国立研究大学経済高等学院の講義

    * [[week_1]]
    * [[week_2]]
    * [[week_3]]
    * [[week_4]]
    * [[week_5]]
    * [[week_6]]

## 英文字幕の日本語化
azureのtranslateAPIを利用して字幕英語を  
日本語化するスクリプトをリポジトリに置いてあります　　
  * 実行方法  
  `python translate.py -i XXXX.vtt`
  * 出力内容  
  同じ階層に「XXXX.srt」「XXXX.srt.style」が出力されます  
  srtが日本語化された字幕ファイル  
  styleがそのフォーマットファイル  
  同じ階層に置いて下さい  
  また英語字幕ファイルと動画はここから落とせます　　

![ダウンロード画面](https://github.com/takagishi/spade/blob/master/wiki/cousera/translate_1.png)　　 

## 再生環境
* windows  
  [media player classic](https://mpc-hc.org/)で  
  mp4の再生と表示字幕が選択可能です  
  字幕ファイルはgithub常に置いてあります  
  git clone出来る方はcloneして参照してください  
  git用の環境がまだ準備できていない方は  
  githubページからZIPをダウンロードして中にXXX.srtが入っています  
![ダウンロード画面](https://github.com/takagishi/spade/blob/master/wiki/cousera/clone1.png)  
  media player classicではツールバーのファイルか再生か表示のどこかで字幕ファイルを選択可能です

* mac  
未検証