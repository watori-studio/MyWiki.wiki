PictCafe開発用メモ

■クライアント   
NuxtJs(フレームワーク)を利用する。
後述するResponderのサーバーにAPIリクエストしてツイッターのデータを取得する。

■サーバー   
Responder(Pythonn フレームワーク)を利用する(将来的にFastAPIに移行するかも)。
Tweepyというライブラリを利用してtwitterデータを取得し、必要なデータのみをクライアントにレスポンスする。
認証情報をクライアントからリクエストし、許可されたユーザのみレスポンスする。



使用するPasSサービス一覧
* Google DataStore
　→　ユーザのメディアツイートを保存する。ユーザの古いメディアやCloudVisionAPIで解析した(検討中)を格納する。

■ライブラリ   
クライアント   
 // 無限スクロール     
 yarn add vue-infinite-loading. 
 // 画像識別AIライブラリ.    
 yarn add nsfw     
 // vuexのstorage保存ライブラリ.  
 yarn add vuex-persistedstate    
 // firebase   
 yarn add firebase    
 // 環境変数管理ライブラリ.   
 yarn add @nuxtjs/dotenv      

サーバー
(Python version 3.9.7)

pip install XXXXX

* responder==2.0.7
* starlette==0.13
* httptools==0.1.1
* tweepy
* pandas
* python-dotenv
* requests
* numpy
* opencv-python



## URL
DataStore  
* https://console.cloud.google.com/datastore/entities;kind=media_tweets;ns=__$DEFAULT$__/query/kind?project=twitter-illust-image-api

タスク管理   
* 

