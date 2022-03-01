
Laravel Mixが利用できます。

Node環境をご用意の上、初回は
```
cd backend
npm install
```
で環境構築をしてください。


## ファイル
使用するファイルを変更する場合はwebpack.mix.jsを変更してください。  
public配下のcss、jsファイルはコンパイルで上書きされてしまいますので、直接記入しないようご注意願います。
## ホットリロード
```
npm run watch
```
にてホットリロードが使えます。  
プロキシによりlocalhost:213でなく、http://localhost:3000  
での閲覧となります。

※docker内にnode環境を用意しているのですが、うまく動作しないため非推奨です。(意味がない……)