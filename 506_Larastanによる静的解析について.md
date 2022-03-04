# Larastan(静的解析)
U-laniwaではLarastanを導入しています。  
これにより下記に続く型やPHPDocのチェックをコマンド1つで行えます。

```
dc exec app ./vendor/bin/phpstan analyse
```

wikiの501より
>
>PHPは動的型付け言語ですが、ミスを防ぐために関数の引数や戻り値に型を設けることが出来ます。  
>またコメントアウトを描くことも出来ます。  
>そういったものは書かなくても動くのですが、コーディングする人により書いている所と書いていない所が混在するとレビューの手間やコンフリクトが生じます。  
>そういったところ（ちゃんと型を書いたか？など）をチェックしてくれるのがLarastanです。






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
```php
//コメントアウト
```
や
```php
/**
 * プロジェクト参加リクエストを表示するコントローラー
 */
```
との違いは@記号です。この指定により返り値などの扱う値をコメントにて記載できます。  
PHPでの実行時に影響を及ぼすわけではないですが、コーディング時の参照で見やすくなります。


# よくあるエラー


## Cannot access property
```
Cannot access property $code on App\Models\UserInviteCode|null.    
```

```php
$user_invite_code = UserInviteCode::where('code', $input['invite_code'],)->first();
```
↓  
Modelを呼び出していてる引数の上にPHPDocで何が帰ってくるか明記する
```php
/** @var UserInviteCode */
$user_invite_code = UserInviteCode::where('code', $input['invite_code'],)->first();
```
ただこれDB::で取り出したタイプには使えないこともある(テーブルjoinとかしたとき)  
このときは
```php
/**
* @var mixed $user
* @property int $id
* @property int $user_id
//以下略
*/
```
と明示する必要がある。


##  Access to an undefined property
そんなの知らないんだけどってこと(ツンデレ的な)  
```
Access to an undefined property App\Models\UserInfo::$uuFaculty.
```
```php
$userInfo->uuMajor = $uuMajor->name;
```
↓  
呼び出し元($userInfo)を定義している箇所PHPDocを正しく書く  
```php
 /** @var UserInfo */
$userInfos = UserInfo::with('user:id,name,profile_photo_path')->get([
    'id',
    'status',
    'grade',
    'u_u_major_id',
]);

```


## Property hoge is not writable.
```
Property App\Models\UserInfo::$uuMajor is not writable.
```
```php
 $userInfo->uuMajor = $uuMajor->name;
```
$usreInfoを正しくコメント定義していなかったので  
↓  
```php
/** @var UserInfo */
$userInfos = UserInfo::with('user:id,name,profile_photo_path')->get([
    'id',
    'status',
    'grade',
    'u_u_major_id',
]);
```

## If condition is always true.
```
If condition is always true.
```
進次郎構文ですよってこと。 
```php
/** @var  UUMajor */
$uuMajor =  UUMajor::find($userInfo->u_u_major_id);
if($uuMajor)
{
```
nullの可能性もあるのでifにしてるんだよってことを示すためにPHPDocを変更  
↓
```php
/** @var  UUMajor|null */
$uuMajor =  UUMajor::find($userInfo->u_u_major_id);
if($uuMajor)
{
```

## Cannot call method label() 
```
Cannot call method label() on App\Enums\Prefecture|null.
```
```php
$user->birth_area = $userBirthArea->prefecture_code->label() . $userBirthArea->municipality;
```
nullかもしれないのにメソッド呼ぶなよ！！ってことなので  
↓
```php
$user->birth_area = $userBirthArea->prefecture_code == null ?  "-" : $userBirthArea->prefecture_code->label()  . $userBirthArea->municipality;
```
きちんとnullのときの条件分岐をしてあげることでOK
## Parameter expects given
```
Parameter #1 $columns of method App\Models\Area::first() expects array<int|string, mixed>|string, Closure given.
```