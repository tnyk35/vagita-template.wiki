# TODO
recipeでcakephp3のインストールをできるようにする

参考URL（公式）：http://book.cakephp.org/3.0/ja/quickstart.html

```
curl -s https://getcomposer.org/installer | php
php composer.phar create-project --prefer-dist cakephp/app
```

# 最初に
vagrantとvirtualboxをインストールしてください。

# vagrantの環境
- php 7.0.8
- apache 2.4.6
- mariaDB 5.5.47
- phpmyadmin 4.4.15

## mysql(mariaDB)の情報
id root
pw 1234

# 実行方法
下記実行でいけるはず。

```
local$ git clone 〜
local$ cd vagita-template
local$ vagrant up
local$ gem install itamae
local$ itamae ssh -h 192.168.35.10 -u vagrant server/recipe.rb
```

※注意※
ElCapitanの場合、rootlessだかで権限なくてインストールできないので下記で実行する必要あり。
```
sudo gem install -n /usr/local/bin　itamae
```