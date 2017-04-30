# 開発環境の準備
## Pythonのインストール
このプログラムはPythonで書かれていますので、まずPythonの実行環境を用意します。
Python公式サイト([https://www.python.org/](https://www.python.org/))より、Windows向けのインストーラーをダウンロードして実行します。

▼インストール時、"Add Python 3.6 to PATH" にチェックを入れて、パスを通しておきます。  
![](https://www.evernote.com/shard/s42/sh/71f4c61f-8da7-4c72-87ea-0d191fef75a3/6baec9fa6a73a6901b18e8815005c165/res/b53ca3f8-af80-472d-9a1e-e962bf458616/写真.png?resizeSmall&width=832)
## herokuのインストール
サーバーは有名なPaaS (Platform as a Service) の1つであるHerokuを利用しています。Herokuにはコマンドラインツールが用意されており、サーバーと同じ環境をローカルに再現することができますので、動作確認にはこのツールを使用します。
Heorku CLI のページ([https://devcenter.heroku.com/articles/heroku-cli](https://devcenter.heroku.com/articles/heroku-cli))から、Windows用インストーラーをダウンロードして実行します。

▼全てのコンポーネントにチェックを入れて、Heroku CLIと一緒にGitもインストールします。  
![](https://www.evernote.com/shard/s42/sh/71f4c61f-8da7-4c72-87ea-0d191fef75a3/6baec9fa6a73a6901b18e8815005c165/res/44a6b6ac-99e0-412c-a4db-43c1f78c34e9/写真.png?resizeSmall&width=832)

▼Gitのインストール画面で "Use Git from the Windows Command Prompt" にチェックを入れておくと、Windows PowerShell からもGitを使えます。  
![](https://www.evernote.com/shard/s42/sh/71f4c61f-8da7-4c72-87ea-0d191fef75a3/6baec9fa6a73a6901b18e8815005c165/res/31341b95-172f-4f22-9d29-683e8bc6ed33/写真.png?resizeSmall&width=832)

▼コミットはUnixスタイルにします。  
![](https://www.evernote.com/shard/s42/sh/71f4c61f-8da7-4c72-87ea-0d191fef75a3/6baec9fa6a73a6901b18e8815005c165/res/26b107d2-1bb5-4674-84f9-4ffbb71fb3b4/写真.png?resizeSmall&width=832)

Windows PowerShellを起動して次のようにコマンドを入力すると、正しくインストールされていることを確認できます。  
`python --version` => `Python 3.6.0`  
`git --version` => `git version 2.8.1.windows.1`  
`heroku --version` => `heroku-cli/5.6.4-b0cc983 (windows-amd64) go1.7.4`
## 依存バイナリのダウンロード
pythonにはpipという便利なパッケージマネージャで依存ライブラリを簡単にインストールできますが、numpy, scipyのWindows版バイナリがpipの参照先であるPyPIというサイトでホストされていません。そこで事前にバイナリをダウンロードして用意しておきます。
以下の2つをダウンロードフォルダに保存しておきます。  
▼numpy  
http://www.lfd.uci.edu/~gohlke/pythonlibs/#numpy  
▼scipy  
http://www.lfd.uci.edu/~gohlke/pythonlibs/#scipy
# ビルドと実行
以下の順にコマンドを実行すると、ローカルでサーバーアプリを実行できます。

▼仮想環境マネージャ(virtualenv)のインストール  
`pip install virtualenv`

▼コードを取得 (ホームディレクトリにダウンロードする場合。)  
`cd $HOME`  
`git clone https://github.com/1stop-st/jsonrpc-calculator.git`

▼スクリプトの実行ポリシーを変更します。デフォルトでは全てのスクリプトが実行できないようになっていますが、下記のコマンドによってローカルスクリプトは無条件で実行可能となり、インターネットからダウンロードされたスクリプトには署名が要求されるようになります。  
`Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`

▼ダウンロードして作成されたフォルダに移動し、仮想環境で作業できるようにします。(コマンドをCopy & Paste の実行でErrorが出る場合は、手入力で実行してください。)  
`cd jsonrpc-calculator`  
`virtualenv venv`  
`venv¥Scripts¥activate`

PowerShellの先頭に、(venv)と表示されればOKです。

▼依存パッケージをインストールします。$HOME¥Downloadsは、numpy, scipyのバイナリを保存したフォルダです。  
`pip install --find-links=$HOME¥Downloads -r requirements.txt`
> ▼上記を実施した結果下記のようなエラーが出た場合の対処
> ```
> required. Get it with "Microsoft Visual C++ Build Tools": http://landinghub.visualstudio.com/visual-cpp-build-tools
> ----------------------------------------
> Command "python setup.py egg_info" failed with error code 1 in C:\Users\nyx\AppData\Local\Temp
> ```    
> 1. Visual Studio 2015/2013 with Python Toolsのインストール  
> Visual Studio 2015/2013 with Python Toolsが必要なので以下からアクセスしダウンロードとインストールを実施する。  
> Source: http://www.microsoft.com/en-us/download/details.aspx?id=44266  
>> ▼上記をインストールできない場合はVisual C++ 2015 Build Toolsが必要なのでダウンロードとインストールを実施する。  
>> Visual C++ 2015 Build Toolsが安定版であるので推奨です。(2017/4/25現在)  
>> Source: http://landinghub.visualstudio.com/visual-cpp-build-tools  
> 2. numpy, scipyをライブラリに追加する。  
> 個別に追加する方法を記す。  
> `pip install $home\Downloads\scipy-0.19.0-cp36-cp36m-win_amd64.whl`  
> `pip install $home\Downloads\numpy-1.12.1+mkl-cp36-cp36m-win_amd64.whl`
>
> (rami2076)  
  
  
  
▼herokuをローカルで実行し、サーバー環境をエミュレートできます。  
`heroku local -f Procfile.windows`

エラーが出なければ、起動に成功しています。  
ここで通信を試すには、http://localhost:5000に、POSTリクエストを投げてみます。

ここではGUIのRESTクライアントをご紹介します。  
https://insomnia.rest/  
HTTPリクエストを投げるだけであれば、無料で利用できます。  
上記のサイトからダウンロードしてインストールします。

▼New Requestをクリックして新しいリクエストを作成します。  
![](https://www.evernote.com/shard/s42/sh/71f4c61f-8da7-4c72-87ea-0d191fef75a3/6baec9fa6a73a6901b18e8815005c165/res/57428f23-e10c-46c1-ab76-457c48151dd7/写真.png?resizeSmall&width=832)

▼JSONをPOSTする設定でCreateをクリックします。  
![](https://www.evernote.com/shard/s42/sh/71f4c61f-8da7-4c72-87ea-0d191fef75a3/6baec9fa6a73a6901b18e8815005c165/res/bd242279-4304-4e5b-90c7-ce4d022de34e/写真.png?resizeSmall&width=832)

▼ http://localhost:5000 に、下記のJSONをPOSTします。  
`{"jsonrpc":"2.0","id":"249teg25e","method":"frame.calculate","params":{"model":{"nodes":{"0":{"x":0,"y":0,"z":0},"1":{"x":0,"y":0,"z":1}},"lines":{"0":{"n1":"0","n2":"1","section":"0","material":"0"}},"boundaries":{"0":{"node":"0","x":true,"y":true,"z":true,"rx":true,"ry":true,"rz":true},"1":{"node":"1","x":true,"y":true,"z":0,"rx":true,"ry":true,"rz":true}},"sections":{"0":{"shape":"H","H":1,"B":1,"tw":0.1,"tf":0.1}},"materials":{"0":{"E":1,"G":1}},"nodeLoads":{"0":{"node":1,"x":0,"y":1,"z":1,"rx":0,"ry":0,"rz":-1}}}}}`

![](https://www.evernote.com/shard/s42/sh/71f4c61f-8da7-4c72-87ea-0d191fef75a3/6baec9fa6a73a6901b18e8815005c165/res/ff90d1ef-46db-410e-a3f2-bbbe70fc0dc9/写真.png?resizeSmall&width=832)

▼ ステータスが"200 OK"となり、{"jsonrpc": "2.0", "result": {"displacements": {"1": {"z": 1.0}}}, "id": "249teg25e"} と返ってくれば、通信成功です。  
![](https://www.evernote.com/shard/s42/sh/71f4c61f-8da7-4c72-87ea-0d191fef75a3/6baec9fa6a73a6901b18e8815005c165/res/357baf29-cea5-407a-a841-de8cba532096/写真.png?resizeSmall&width=832)

PowerShellのウィンドウでCtrl+Cを押すと、Herokuが停止します。

▼仮想環境を抜けます。  
`deactivate`

以上です。