# Larastan(静的解析)
U-laniwaではLarastanを導入しています。

これにより下記に続く型やPHPDocのチェックをコマンド1つで行えます。

```
dc exec app ./vendor/bin/phpstan analyse
```

## Level

**Level:8**での運用を予定しています。

※当初導入していなかっため、後にlevel=0から上げていきlevel=8までエラー無く使えるようになりました

また、Level9だと
```
  Cannot call method forceFill() on mixed.
```
などと言われてしまい。さすがにLevel9は断念しました。

設定はbackend/phpstan.neonにて記載しています。




## 厳格な型検査モードの指定構文

Controller,Model,Enumファイルに
```php
declare(strict_types=1)
```
を設定しています。
## 関数やメソッドを定義するときの型の書き方

```php
public function hoge(int $number):array
{
   $numberList=[$number,$number*2]
   return $numberList

}
```
の
```php
hoge(int $number):array
```
このように引数と返り値に型を指定してすることで型チェックができます。




## PHPDoc
```php
    public function __invoke()
    {
        return view('project.request.participation.index', []);
    }
```
と書くのが一般的ですが
```php
    /**
     * プロジェクト参加リクエストを表示するコントローラー
     *
     * @return View|Factory
     */
    public function __invoke(): View|Factory
    {
        return view('project.request.participation.index', []);
    }
```
と書くことでホバー時に見やすくなったり、静的解析で役立てることが出来ます。
```
//コメントアウト
```php
や
```php
/**
 * プロジェクト参加リクエストを表示するコントローラー
 */
```
との違いは@記号です。この指定により返り値や扱う値をコメントにて記載できます。

PHPでの実行時に影響を及ぼすわけではないですが、コーディング時の参照で見やすくなります。






