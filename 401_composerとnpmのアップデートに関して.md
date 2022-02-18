# 実施方法

## ローカル
※サーバー側でupdateコマンドを走らせないこと！！！

```
composer update
npm update
```

## サーバー
```
COMPOSER_MEMORY_LIMIT=-1 $(which composer) install
sudo npm ci
```