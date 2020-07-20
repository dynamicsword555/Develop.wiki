## 会員登録する

## git pushできるようにする

## 共同開発する

1. プロジェクトをCloneする

1. Forkする

1. リポジトリのコラボレーターに追加してもらう

1. Cloneしてきたファイルを修正してみる
```
git checkout ブランチの名前
```
ブランチの名前の例 : ` suzuki/init `

5. ファイル編集後pushしてみる

```
git add .
git commit -m "はじめのCommit" // <- 好きなコメント
git push // ->打つといい感じのコメントが出てくるのでコピーして打つ
git push --set-upstream origin ブランチの名前
```
6. プルリクエストを作成する

https://github.com/dynamicsword555/Develop/pulls

7. 承認されるのを待つ

おわり。おめでとうございます。
承認されれば本流にマージされるよ。

## 参考

### 共同開発

https://docs.github.com/ja/github/setting-up-and-managing-your-github-user-account/inviting-collaborators-to-a-personal-repository

