# 準備
Macの場合、heroku CLIを下記URLからインストールすれば準備完了です。  
https://devcenter.heroku.com/articles/heroku-cli

念のため、python と git がインストールされているか確認します。  
ターミナルを起動して、以下のようにコマンドを入力します。  
`python --version` => `Python 2.7.10`  
`git --version` => `git version 2.10.1 (Apple Git-78)`

と返ってくればOKです。
#ビルドと実行
以下の順にコマンドを実行すると、ローカルでサーバーアプリを実行できます。

▼Pythonのパッケージマネージャ(pip)のインストール  
`sudo easy_install pip`

▼仮想環境マネージャ(virtualenv)のインストール  
`sudo pip install virtualenv`

▼コードを取得 (ホームディレクトリにダウンロードする場合。"~"はホームディレクトリの意味。スペースを含むパスにcloneしないでください。pipはスペースを含むパスにライブラリをインストールしてくれません!)  
`cd ~`  
`git clone https://github.com/1stop-st/jsonrpc-calculator.git`

▼ダウンロードして作成されたフォルダに移動し、仮想環境で作業できるようにします。  
`cd jsonrpc-calculator`  
`virtualenv venv`  
`source venv/bin/activate`

ターミナルの先頭に、(venv)と表示されればOKです。

▼依存パッケージをインストールします。  
`pip install -r requirements.txt`

▼herokuをローカルで実行し、サーバー環境をエミュレートできます。  
`heroku local`

エラーが出なければ、起動に成功しています。  
ここで通信を試すには、curlでPOSTリクエストを投げてみます。

新しくターミナルを起動して、  
▼localhostのポート5000にJSONリクエストをPOSTします。  
`curl -g http://localhost:5000 -d '{"jsonrpc":"2.0","id":"249teg25e","method":"frame.calculate","params":{"model":{"nodes":{"0":{"x":0,"y":0,"z":0},"1":{"x":0,"y":0,"z":1}},"lines":{"0":{"n1":"0","n2":"1","section":"0","material":"0"}},"boundaries":{"0":{"node":"0","x":true,"y":true,"z":true,"rx":true,"ry":true,"rz":true},"1":{"node":"1","x":true,"y":true,"z":0,"rx":true,"ry":true,"rz":true}},"sections":{"0":{"shape":"H","H":1,"B":1,"tw":0.1,"tf":0.1}},"materials":{"0":{"E":1,"G":1}},"nodeLoads":{"0":{"node":1,"x":0,"y":1,"z":1,"rx":0,"ry":0,"rz":-1}}}}}'`  
=>
`{"jsonrpc": "2.0", "result": {"displacements": {"1": {"z": 1.0}}}, "id": "249teg25e"}`  
と返ってくれば、通信成功です。

元のターミナルウィンドウに戻り、Ctrl+Cを押すと、Herokuが終了します。

▼仮想環境を抜けます。  
`deactivate`

もう少し視覚的にJSONをPOSTしたいときは、curlコマンドの代わりに、下記のchrome拡張機能を使うこともできます。  
https://advancedrestclient.com/

▼こんな感じ。  
![](https://www.evernote.com/shard/s42/sh/bbfbbaff-7249-45af-a84e-da509687d718/6f8a878469a209d3a6c6aede62b72ae8/res/8b5e6f63-2cd9-47ce-ac30-35f547cd9981/写真.png?resizeSmall&width=832)  
![](https://www.evernote.com/shard/s42/sh/bbfbbaff-7249-45af-a84e-da509687d718/6f8a878469a209d3a6c6aede62b72ae8/res/179b631f-687f-412c-9cc6-66599d338b6a/写真.png?resizeSmall&width=832)  
![](https://www.evernote.com/shard/s42/sh/bbfbbaff-7249-45af-a84e-da509687d718/6f8a878469a209d3a6c6aede62b72ae8/res/04ff5d69-7cba-4740-8c5b-1be05efba49f/写真.png?resizeSmall&width=832)  
![](https://www.evernote.com/shard/s42/sh/bbfbbaff-7249-45af-a84e-da509687d718/6f8a878469a209d3a6c6aede62b72ae8/res/c7d1f18a-dd50-4c53-8c09-a382d8b7112a/写真.png?resizeSmall&width=832)

以上です。