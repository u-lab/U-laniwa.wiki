# バージョン
## Laravel
U-laniwaでは最新のLaravel9を用いています。
大きな違いはないですが、ドキュメントなどを探す際はLaravel9のものを確認ください。


# SingleActionController
Laravel青本には1つのコントローラーで複数の処理が行われています。

例
```
class XXXController extends Controller
{
public function create(){}

public function update(){}
}
```

しかし、U-laniwaでは処理対象が膨大となる可能性や共同開発でのコンフリクトを防ぐため、1つの処理に対して1つのコントローラー(いわゆる SingleActionController)を用いています。
```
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


# 型チェック

PHPは動的型付け言語ですが、ミスを防ぐために関数の引数や戻り値に型を設けることが出来ます。

型関連の使い方に関しては「505_型と静的解析」をご覧ください


# Enumの導入
データベースの処理節約のために、Enumを用いています。
