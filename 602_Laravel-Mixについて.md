Laravel Mixが利用できます。

Node環境をご用意の上、初回は
```
cd backend
npm install
```
でインストールした後、  
```
npm run watch
```
にてホットリロードが使えます。  
プロキシによりlocalhost:213でなく、http://localhost:3000  
での閲覧となります。

※docker内にnode環境を用意しているのですが、うまく動作しないため非推奨です。(意味がない……)