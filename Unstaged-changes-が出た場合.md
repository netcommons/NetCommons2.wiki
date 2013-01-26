リポジトリをいろいろやってると、Unstaged changes というエラーでSync がエラーになるケースがあった。

その際は以下のコマンドでステージした内容を取り消して、再度Sync したらOK でした。

$ git reset  
$ git checkout [filename]
