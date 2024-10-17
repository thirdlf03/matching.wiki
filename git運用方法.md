## Branch  
main, develop, feature-〇〇のような3つのブランチを使う  


### mainブランチ  
基本的にここにコードをプッシュしたりはせずに、developをmainにマージしていく。   


### developブランチ  
ここも基本的には直接いじらず、ここからfeature-〇〇のようなブランチを作成して、feature-〇〇をdevelopにマージして変更していく。  
あんまり推奨はしないが、ブランチを作るまでもない作業であれば直接いじってもいい。  


### feature-〇〇  
developブランチから派生したブランチで、〇〇の部分には自分の作業内容をいれる。ここで作業をし、完了したらdevelopにpullreq送ってマージ。

## gitの使い方
開発の流れ  

`git switch develop`  
　　　　↓  
`git pull origin develop`  #変更取得  
　　　　↓  
`git switch -c feature-〇〇 ` #develop派生のブランチ作成  
　　　　↓   
`git add . `   
`git commit -m "メッセージ"`  
`git push origin feature-〇〇`  
　　　　↓   
完成したら、githubからpull request  

これを繰り返す

もし動かない時はこれを試してください  
`sail composer install`  
`sail npm install`  



[[開発環境セットアップ|開発環境セットアップ]]  
ここでgit cloneで環境を作っていると思います  

デフォルトだとmainなのでdevelopに変更  
`git switch develop`  

チーム開発だと複数の人がリポジトリを触るため、コードを書き始める前にリポジトリから最新の情報を取ってくる必要があります。
なので
`git pull origin develop`
を実行してください
もし、実行していない状態でpushしようとしたらエラーでると思います。

コード書いたあとに,git pullを実行するとconflictが起こる可能性があります。
もしなった時はslackで伝えてもらったら対応します

### Pushの時にパスワードが求められる時
tokenを入れてください
https://qiita.com/koji4104/items/e2bd9f98ffa5b1c4610d


