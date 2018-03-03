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
・ssh-keyを設置する
```
heroku keys:add
Found an SSH public key at /home/vagrant/.ssh/id_rsa.pub
? Would you like to upload it to Heroku? Yes
Uploading /home/vagrant/.ssh/id_rsa.pub SSH key... done

# 途中にHerokuにもアップロードするかの確認が入るので`Yes`と答える
```

