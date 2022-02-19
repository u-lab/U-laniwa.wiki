# Controller

LaravelのControllerを指します。  
すべてSingleActionControllerにしています。  
静的なページ(プライバシーポリシーなど)はControllerを介さず表示しています。

# ディレクトリ
機能ごとにディレクトリ分け


# コントローラー名

※アッパーキャメルケース  
{機能}+{対象}+{ファイルがあるディレクトリ名}+Controller.php

機能は
- Create(DBカラム生成処理)
- Update(DBカラム更新処理)
- Delete(DBカラム削除処理)
- Show(ページ表示処理)
- Do(それ以外の処理)

の5種類の命名規則を設けています。

例
```php
ShowUserOperationAdminController
```
だと
```
ページ表示＋UserOperationという場所の+Adminディレクトリにあるコントローラー
```
的な意味をはらんでいます。