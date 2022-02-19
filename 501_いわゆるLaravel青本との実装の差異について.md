# バージョンによる差異
U-laniwaでは最新のLaravel9を用いています。  
Laravel青本ではLaravel7ベースです。

細かい部分は置いておいて直近で影響出るLaravel8~とLaravel7との違いはweb.phpのルーティングの書き方です。  
例えばLaravel青本に載っている
```php
Route::get('hello', 'HelloController@index');
```
はLaravel7までの書き方で、  
Laravel8からはweb.phpの冒頭で
```php
use App\Http\Controllers\HelloController;
```
と、このクラス使いますって伝えた上で、  
該当箇所は
```php
Route::get('hello', [HelloController::class,'index']);
```
と書くのが違いです。


他大きな違いはないですが、ドキュメントなどを探す際はLaravel9のものを確認ください。

# SingleActionController
Laravel青本には1つのコントローラーで複数の処理が行われています。

例
```php
class XXXController extends Controller
{
public function create(){}

public function update(){}
}
```

となっているのが教科書通りの書き方です。  
しかし、U-laniwaでは処理対象が膨大となる可能性や共同開発でのコンフリクトを防ぐため、1つの処理に対して1つのコントローラー(いわゆる SingleActionController)を用いています。
```php
class XXXController extends Controller
{
    public function __invoke()
    {
    //ここに処理を書く
    }
}
```
そのため、コントローラーの数が膨大です。  
基本的には機能ごとのディレクトリに分けていますが、それでも数が多いので命名規則を設けています。  
命名規則に関してはWikiの「504_Controllerの命名規則」をご覧ください

# Enumの導入
データベースの処理節約のために、Enumを用いています。

# PSR12の導入
いわゆるコーディング規約です。  
自動フォーマットで、いい感じにしてくれるので、あまり気にしなくて良いですが、クラスやメソッドや変数の名前をキャメルケースにするなどはお気をつけてください。

# Larastan(静的解析)と型チェックとPHPDoc

PHPは動的型付け言語ですが、ミスを防ぐために関数の引数や戻り値に型を設けることが出来ます。  
またコメントアウトを描くことも出来ます。  
そういったものは書かなくても動くのですが、コーディングする人により書いている所と書いていない所が混在するとレビューの手間やコンフリクトが生じます。  
そういったところ（ちゃんと型を書いたか？など）をチェックしてくれるのがLarastanです。

型関連の使い方に関しては「506_Larastan」をご覧ください


