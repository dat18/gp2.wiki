- `brew update`ができるか確認。`dupes`のエラーが出たら、以下を実行
  - `brew untap Homebrew/homebrew-dupes`
  - `brew update`
  - bigdicimalは警告のみで影響はないので無視してよい。
  - 参考： https://qiita.com/ponsuke0531/items/10daf4a3afc7f612f191
- rbenvを使って、ruby2.6.5をグローバルに設定
  - https://qiita.com/nishina555/items/63ebd4a508a09c481150 を開く
  - `rbenv versions`を実行してrubyの2.6.5がグローバルになっていることと、rbenvにパスを通しているかを確認
- gemを更新
  - http://vdeep.net/rubyonrails-gem-update
  - `gem update bundler`までやる
- railsのインストール
  - `gem install rails --no-document`
  - 参考： http://guides.railsgirls.com/install#setup-for-os-x
- railsの動作確認
  - 上記の続き

```
rails new myapp
cd myapp
rails server
```
  - [http://localhost:3000](http://localhost:3000)にアクセスすると、Railsのサンプルページが開く

以上。


# 参考
- herokuで使えるRubyのバージョンは、 https://devcenter.heroku.com/articles/ruby-support#ruby-versions に記載。現在は、**2.6.5, Rubygems: 3.0.3 **
- https://qiita.com/vintersnow/items/fca0be79cdc28bd2f5e4

