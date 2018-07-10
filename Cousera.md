## 受講コンテンツ  
* [How to Win a Data Science Competition: Learn from Top Kagglers](https://www.coursera.org/learn/competitive-data-science)  
データサイエンスを駆使してコンペティションでどう戦うかを  
教えてくれるロシア国立研究大学経済高等学院の講義  
受講登録時に「7日間の無料トライアル」の案内が出るが、  
その下の「聴講コース」を選択する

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
  [VLC](https://www.videolan.org/index.ja.html)で可能です  
  動画ファイルと字幕ファイルを同名にしておくと自動的に表示されます  
  別名であっても字幕ファイルを選択する事で表示可能です  

* iPhone  
  [AVPlayer](https://itunes.apple.com/jp/app/avplayer-%E7%84%A1%E3%82%A8%E3%83%B3%E3%82%B3%E3%83%BC%E3%83%89-%E5%AD%97%E5%B9%95-%E5%86%8D%E7%94%9F%E9%80%9F%E5%BA%A6%E8%AA%BF%E7%AF%80/id395680819?mt=8)で
  mp4の再生と表示字幕が選択可能です  
  mp4と字幕ファイルのファイル名を同じにしてアプリ内にコピーしてください  
  アプリ内へのコピーはPCを使ってiTunes経由が楽です  
  
* Android  
  [VLC for Android](http://www.videolan.org)で可能です  
  アプリはPlayストアで検索してインストール  
  mac版と違い同名でも自動認識はしないので、字幕ファイルを指定する必要があります  
  字幕が文字化けする場合は、字幕のエンコード設定を字幕ファイルの文字コードにあわせることで解消します  


