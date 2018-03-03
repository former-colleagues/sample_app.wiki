## herokuでユーザー登録する
https://www.heroku.com/
・上記urlからherokuにユーザーを登録する。

## herokuのCLIをインストール
・herokuCLIがインストールされているか確認
```
heroku version
```
・インストールされていなかったら下記コマンドでインストール
```
# ubuntuの場合
wget -qO- https://cli-assets.heroku.com/install-ubuntu.sh | sh
```

## herokuにログイン
・下記コマンドでherokuにログインする
```
heroku login

# e-mailとpasswordをきかれるので、最初に登録したアカウントの情報を入力する
```

