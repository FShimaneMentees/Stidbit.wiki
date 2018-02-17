## 概要
開発中に学んだ docker, Ruby, Rails, TypeScript 等について、
知っておくべき仕様や、良い実装方法、ハマったところとその対処方法などをまとめる。

※ 増えてきたら別画面にしてリンクを貼る

## Docker
### docker-compose up 実行時のよくあるエラー対処法
#### A server is already running
- 問題
  * 終了したはずのRails付属のサーバーが正常に終了していない。
  * server.pid に pid の情報が保持されたまま終了してしまっている。

- 対処法
  * ```docker-compose run --rm web bash```コマンドで、web コンテナに侵入する。
  * ```{project}/tmp/pids/server.pid```を削除する。
  * ```exit```で web コンテナから抜け出す。
  * ```docker-compose up```コマンドで立ち上げ直す。


## Rails
### 404 ページなどを開発環境で表示させる
- `ActiveRecord::RecordNotFound` などの例外が発生した時には、 Rails が 404 ページを表示してくれる (public/ 配下)
- ただし、開発環境では表示しないようになっているため、エラーページをチェックしたい場合は開発環境でのエラー表示の設定をいじることで確認できる。

```ruby:config/environments/development.rb
 # Show full error reports.
  config.consider_all_requests_local = false
```

- 何でもかんでも例外処理を書けば良いわけではなく、rail が既にうまくやってくれている場合があるということを考慮することが大切