# SecurityClearance周り

## 指定のユーザーの権限レベルを本入部に変更
```
php artisan sc:changeLevel {user_id} {user_role_id}
```
## 指定のユーザーを指定のユーザー権限レベルに変更
```
php artisan sc:changeLevel {user_id} {user_role_id}
```

# その他
## 招待コードが使えず表向きには作成できない創始者ユーザーを作成するコマンド
```
php artisan u-laniwa:makeSystemUser {user_name} {user_email} {user_password}
```
## Google Cloud Storageへバックアップを送りつけるコマンド
```
php artisan gcs:backup
```