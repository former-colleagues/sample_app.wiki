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
・heroku上にアプリを作成
```
heroku create アプリケーション名
Creating damp-fortress-5769... done, stack is cedar
http://アプリケーション名.herokuapp.com/ | git@heroku.com:アプリケーション名.git
Git remote heroku added
```
・gitからherokuにpushする
```
git push heroku master
```
・本番サーバーでdbのマイグレーションを行なう
```
heroku run rake db:migrate
```
・`heroku create`で作成されたアプリのドメイン（`http://アプリケーション名.herokuapp.com/`）にアクセスしてみる<br>
 →問題なく表示されて入ればデプロイ完了
## その他
### herokuでメールを送信できるようにする
・sendgridというherokuのアドオンを入れる
```
heroku addons:create sendgrid:starter
```
・configを編集する
(config/environments/production.rb)
```ruby
Rails.application.configure do
  .
  .
  .
  config.action_mailer.raise_delivery_errors = true
  config.action_mailer.delivery_method = :smtp
  host = '【ここにHerokuのサブドメインを入力】.herokuapp.com'
  config.action_mailer.default_url_options = { host: host }
  ActionMailer::Base.smtp_settings = {
    :address        => 'smtp.sendgrid.net',
    :port           => '587',
    :authentication => :plain,
    :user_name      => ENV['SENDGRID_USERNAME'],
    :password       => ENV['SENDGRID_PASSWORD'],
    :domain         => 'heroku.com',
    :enable_starttls_auto => true
  }
  .
  .
  .
end
```
・masterにpushしてherokuにデプロイする
```
git add -A
git commit -m "コミットコメント"
git push origin master
git checkout master
git push heroku master
```