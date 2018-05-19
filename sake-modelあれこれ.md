## 概要
model側の作業（migration, db更新, rspec）のざっとした解説

## 作業
### 準備
githubとかesaのreadmeに従って環境をセットアップ
springをやっておくと便利
```
spring binstub --all

bin/spring server

bin/hogehoge が早くなる

bin/spring stop
```
###modelの新規作成  
### 1. migrationファイル、rspec用ファイルの作成  
以下のコマンドを実行
`bin/rails g model モデル名`   
すると、以下のファイルが自動作成される:
* migrationファイル：` db/migrate/YYYYMMDDHHMMSS_create_モデル名.rb`
* modelファイル： `app/models/モデル名.rb`
* rspecファイル： `spec/models/モデル名_spec.rb`
* factorygirlファイル： `spec/factories/モデル名.rb`

※モデル名を間違えたりしてgenerationを取り消したい時は…
`bin/rails d model モデル名`で生成した各種ファイルを削除できる

### 2. migrationファイルの記述
基本的にもうあるmigraionを参照でなんとかなる
モデル名test_modelで作成したとして、基本的な構造は、
```ruby:db/migrate/20160805140000_create_test_model.rb
class createTestModel < ActiveRecord::Migration
  def change
    create_table :test_model do |t|   
      t.型名 :カラム名(, オプション1, オプション2, ...)
      ・
      ・
      ・
    end 
  end
end
```
割と使うオプション：
`null: true(false)`
`unique: true(false)`
`default: デフォルト値`

※必要なものに、論理削除用の
`t.datetime :deleted_at`
を追加しておくこと

### 3. modelファイルの記述(validate)
model側でやりたい処理、relation、validateを書いていく
まずはvalidateを書いていく、他は後回し

* validateとは？  
フォームなどでユーザーからの入力値をDBに保存する前にその値が正しいものかモデル層で（システムとして許可している値か）を検証する仕組み  
参考：http://ruby-rails.hatenadiary.com/entry/20140724/1406145303  
* validateの記法  
`validates :カラム名, (オプション1, オプション2, ...)`  
* 主なvalidateオプション  
  * presence: true -> 指定した属性が空ではないことを検証  
    空ではないとは、値がnullじゃない+ホワイトスペースのみではないという意味
  * length: {うんぬん}-> 属性の長さを検証  
    うんぬんはmaximum, minimum, in, isがある

### 4.  migrate実行  
migrationを実行してテーブルを作成する
`bin/rake db:migrate`
dbのリセットも必要な場合は、
`bin/rake db:migrate:reset`

### 5. specの記述  
* specってなんだよ  
  作成したmodelとかcontrollerに対して色々な入力を想定して正常に動作するかテストする  
  実際の入力とかを想定してvalidationが十分か、ちゃんと効いているかを確認するんだ
  参考：http://qiita.com/jnchito/items/42193d066bd61c740612  
* rspecファイルの記述 
  例：  

    ```ruby:spec/models/user_spec.rb
    RSpec.describe User, type: :model do
      describe "when create" do [ユーザを作った時に]
        context "with vaild attributes" do [どんな時？：正常な属性で]
          it "created user" do  [処理：普通にユーザを作るとどうなる？]
            User.create(attributes_for(:user))
            expect(User.count).to eq 1
          end
        end
        context "with invaild attributes" do  [どんな時？：不正な属性で]
          it "name empty" do  [処理：:nameが空のユーザを作るとどうなる？]
            User.create(attributes_for(:empty_name_user)) 
            expect(User.count).to eq 0
          end
          it "name too long" do  [処理：:nameが長すぎるユーザを作るとどうなる？]
            User.create(attributes_for(:long_name_user))
            expect(User.count).to eq 0
          end
          it "email empty" do  [処理： :emailが空のユーザを作るとどうなる？]
            User.create(attributes_for(:empty_email_user))
            expect(User.count).to eq 0
          end
        end
        context "not uniqe attribute" do  [どんな時？：ユニークじゃない属性で]
          it "email" do  [処理：:emailがユニークじゃないユーザを作るとどうなる？]
            User.create(attributes_for(:same_email_user))
            expect(User.count).to eq 1
          end
        end
      end
    end
      ```
  *  `describe`、`context`、`it` でテストの単位に区切っていく  
  * `モデルクラス名.create(attributes_for(:レコード名))`でそのモデルのレコードの作成を試みる
      * factorygirlファイルで実際どんな値を属性に突っ込むかを定義、`:hogehoge`で指定
  * `expect(X).to eq Y`は「XがYと等しくなることを期待する」処理  
    もしXがYと等しくなければ、エラーと判断される  
    `expect(User.count).to eq 0` は、レコードの作成を試みた結果、レコードが__作成できない__ことを想定している  
    `expect(User.count).to eq 1` は、レコードの作成を試みた結果、レコードが無事__作成できる__ことを想定している

* factorygirlファイルの記述
  例：

    ```ruby:spec/factories/user.rb
    FactoryGirl.define do
      factory :user do
        id 1
        name "test_user"
        email "test@test.com"
        password "testpass"
        factory :other_user do
          id 2
          name "test_user2"
          email "test2@test.com"
          factory :same_email_user do
            email "test@test.com"
          end
        end
        factory :empty_name_user do
          name ""
        end
        factory :long_name_user do
          name "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
        end
        factory :empty_email_user do
          email ""
        end
      end
    end
    ```
    * テスト用にレコードの属性を定義する  
      実際にテスト時にどんな値を放り込むのかをざざっと書く  
      中身の基本構造：  

        ```
        factory レコード名 do
          属性名 値
          ・
          ・
          ・
        end
        ```

    * 階層関係になっていて、ネストされている部分は上位の層の定義を受け継ぐ  
      例えば、:empty_name_user, :long_name_user, :empty_email_userは全て:userで定義された属性を持つ（それを上書きしている）

### 5. specの実行  
記述したspecファイルを指定して実行
`bin/rspec spec/models/モデル名_spec.rb`

( ^o^) よっしゃ、これで完璧やろ
( ˘⊖˘) 。o(rspec動かして作業完了だな…)
|bin/rspec spec/models/user_spec.rb| ┗(☋｀ )┓三
( ◠‿◠ )☛ 
![スクリーンショット 2016-08-05 15.21.27.png (70.2 kB)](https://img.esa.io/uploads/production/attachments/4160/2016/08/05/13177/3b5ac3e6-2706-4d49-b7b9-058608ea7623.png)
▂▅▇█▓▒░(’ω’)░▒▓█▇▅▂うわあああああああ

期待通りじゃない（expectが満たされない）なら上記のようにfailureが出るので原因究明しましょう
期待通りの挙動ならfailureなしになる
![スクリーンショット 2016-08-05 15.17.55.png (25.3 kB)](https://img.esa.io/uploads/production/attachments/4160/2016/08/05/13177/927b34a7-2512-4bf9-9442-910d2ffb1e9d.png)

__注意__
railsにはdevelopment、production、testなど何種類かenvがある
実際動かしている時とかrails cはだいたいdevelopmentで動いてる（多分）
__rspecはtestの環境下で動く__
基本的に普通にdb:migrateとかするとどの環境にも反映されるはずだけど、__test環境にdbの変更が反映されない場合がある（わりと謎）__。それのせいで予期しないエラーでspecが失敗する可能性がある
その場合、`bin/rake db:migrate RAILS_ENV=test`で明示的にtest環境をmigrateして、dbの変更がちゃんと反映されるようにしよう

### 6. relationを組む  
必要modelが出揃ってきたら、model間のrelationを定義する
modelファイルに書き込む
* relationの記法  
  `relationの種類 対象model名`  
  例：`has_many :reviews`, `belongs_to :sake`  

どのmodelとrelationがあるのかは[DB定義書](https://docs.google.com/spreadsheets/d/1PTOppIs3YmGP2nTP6Bbhpi-jSWE7Z_Wj60_atxjlLzM/edit#gid=181821663)を参照
間違ってる可能性あるので一回確認してから組んでください
http://railsguides.jp/association_basics.html

### 7. relationのspecをする
やってないので教えて欲しい
