# APIのもろもろの説明
- [基礎](#基礎)
- [認証について](#認証について)
- [フォーマット](#フォーマット)
  - [ユーザ登録時のフォーマット](#ユーザ登録時のフォーマット)
  - [時刻表現](#時刻表現)
- [実装済みのAPI](#実装済みのapi)
  - 認証不要
      - [/api](#api)
      - [[POST] /api/signup](#post-apisignup)
      - [[POST] /api/login](#post-apilogin)
  - 要認証
    - User
      - [[GET] /api/user](#get-apiuser)
      - [[GET] /api/user/{nameId}](#get-apiusernameid)
      - [[GET] /api/user/find](#get-apiuserfind)
    - Book
      - [[POST] /api/book](#post-apibook)
      - [[GET] /api/book](#get-apibook)
      - [[GET] /api/book/{id}](#get-apibookid)
      - [[GET] /api/book/find](#get-apibookfind)
    - Test
      - [/api/test](#apitest)
      - [/api/users [TEST]](#apiusers-test)
      - [/api/books [TEST]](#apibooks-test)
  <br>

## 基礎
- データのやり取りはすべてJSONを使います
- APIには認証が必要なものもあります(ログインが必要)
  <br>

## 認証について
- JWTをを実装してます
### 使い方
1. ユーザ登録します: `/api/signup`
1. ログインします: `/api/login`
1. レスポンスヘッダーの`X-AUTH-TOKEN`にトークンがセットされます
    - ログイン失敗時は200以外のHttpコードが返ります
    - トークンはCookieとかに突っ込んどくと都合がいいと思います
1. リクエストヘッダの`X-AUTH-TOKEN`にトークンをセットして、使いたいAPIを叩きます

トークンには有効期限がある(今の所5時間)ので、認証が必要なAPIを叩いて403が返ってきたらログインし直してください
<br><br>

## フォーマット
### ユーザ登録時のフォーマット
- ユーザ登録するときにサーバ内部で以下の正規表現をかけています  
- マッチしないと400が返されます

| KEY      | 説明         | 正規表現 |
| -------- | ------------ | -------- |
| nameId   | ログイン用ID | `^\w{5,15}$` |
| name     | 表示名       | `^[0-9a-zA-Zぁ-んァ-ヶ一-龠々ー]{1,50}$` |
| password | パスワード   | `^.{6,}` |

### 時刻表現
- ISO 8601形式です
  - `yyyy-MM-ddTHH:mm:ss`
  - e.g. `2021-05-28T07:49:09`
<br>

## 実装済みのAPI

- 認証不要
    - [/api](#api)
    - [[POST] /api/signup](#post-apisignup)
    - [[POST] /api/login](#post-apilogin)
- 要認証
  - User
    - [[GET] /api/user](#get-apiuser)
    - [[GET] /api/user/{nameId}](#get-apiusernameid)
    - [[GET] /api/user/find](#get-apiuserfind)
  - Book
    - [[POST] /api/book](#post-apibook)
    - [[GET] /api/book](#get-apibook)
    - [[GET] /api/book/{id}](#get-apibookid)
    - [[GET] /api/book/find](#get-apibookfind)
  - Test
    - [/api/test](#apitest)
    - [/api/users [TEST]](#apiusers-test)
    - [/api/books [TEST]](#apibooks-test)

## /api
テスト用です  
サーバが生きてるかどうかの確認ができるくらいの用途  
常に`Hello`を返します  
(そのうち消す)  
<br>

## [POST] /api/signup
- ユーザ登録します
#### POST JSON
| KEY      | 説明       | 型 |
| -------- | ---------- | --- |
| nameId   | ログイン用ID | String |
| name     | 表示名     | String |
| password | パスワード | String |
#### RESPONSE JSON
- 無し
#### RESPONSE CODE
| CODE | 説明       |
| ---- | ---------- |
| 200  | OK |
| 400  | フォーマットが不正 |
| 409  | nameIdが重複している |  
<br>  

## [POST] /api/login
- ログインします
    - 成功時はレスポンスヘッダの`X-AUTH-TOKEN`にトークンがセットされています
#### POST JSON
| KEY      | 説明       | 型 |
| -------- | ---------- | --- |
| nameId   | ログイン用ID | String |
| password | パスワード | String |

#### RESPONSE JSON
- 無し
#### RESPONSE CODE
| CODE | 説明       |
| ---- | ---------- |
| 200  | OK |
| 400  | フォーマットが不正 |
| 401  | IDかパスワードが違う |
<br>



# User  

## [GET] /api/user
- パラメータが一致するユーザの情報を取得します  
  - パラメータはどちらか一方を指定してください  
  - 両方指定された場合は`nameid`が優先されます
#### GET PARAM
| KEY      | 説明       | 型 |
| -------- | ---------- | --- |
| nameid   | ログイン用ID | String |
| id | 内部ID |  Int |
#### RESPONSE JSON
| KEY       | 説明       | 型 |
| --------- | ---------- | --- |
| userId    | 内部ID | Int |
| nameId    | ログイン用ID | String |
| name      | 表示名 | String |
| createdAt | 作成日時 | 時刻:String |
| updatedAt | 更新日時 | 時刻:String |
#### RESPONSE CODE
| CODE | 説明       |
| ---- | ---------- |
| 200  | OK |
| 400  | フォーマットが不正 |
| 404  | 一致するユーザが無い |
<br>

## [GET] /api/user/{nameid}
- ログイン用IDでユーザを取得します  

| KEY      | 説明       | 型 |
| -------- | ---------- | --- |
| nameid   | ログイン用ID | String |

#### RESPONSE JSON
| KEY       | 説明       | 型 |
| --------- | ---------- | --- |
| userId    | 内部ID | Int |
| nameId    | ログイン用ID | String |
| name      | 表示名 | String |
| createdAt | 作成日時 | 時刻:String |
| updatedAt | 更新日時 | 時刻:String |
#### RESPONSE CODE
| CODE | 説明       |
| ---- | ---------- |
| 200  | OK |
| 400  | フォーマットが不正 |
| 404  | 一致するユーザが無い |
<br>

## [GET] /api/user/find
- 表示名でユーザを検索します  
  - 一部でも一致するとヒットになります
#### GET PARAM
| KEY      | 説明       | 型 |
| -------- | ---------- | --- |
| name   | 検索する表示名 | String | 
#### RESPONSE JSON
- 下記JSONの配列が返ります  

| KEY       | 説明       | 型 |
| --------- | ---------- | --- |
| userId    | 内部ID | Int |
| nameId    | ログイン用ID | String |
| name      | 表示名 | String |
| createdAt | 作成日時 | 時刻:String |
| updatedAt | 更新日時 | 時刻:String |
#### RESPONSE CODE
| CODE | 説明       |
| ---- | ---------- |
| 200  | OK |
| 400  | フォーマットが不正 |
| 404  | ヒット件数=0 |
<br>

# Book  
## [POST] /api/book
単語帳を新規登録します  
同一タイトルは許容されます(変えたほうがいい?)  
#### POST JSON
| KEY      | 説明       | 型 |
| -------- | ---------- | --- | 
| titile   | タイトル | String |
| public   | 公開する   | String |
#### RESPONSE JSON
- 無し
#### RESPONSE CODE
| CODE | 説明       |
| ---- | ---------- |
| 200  | OK |
| 400  | フォーマットが不正 |  
<br>

## [GET] /api/book
GETパラメータを指定しない場合、自ユーザの単語帳を取得します  
GETパラメータで指定したユーザの単語帳を取得します  
他ユーザを取得するとき、公開状態の単語帳のみ取得されます
#### GET PARAM
| KEY      | 説明       | 型 |
| -------- | ---------- | --- |
| userid   | ユーザID | String |
#### RESPONSE JSON
- 下記JSONの配列が返ります  

| KEY       | 説明       | 型 |
| --------- | ---------- | --- |
| bookId    | 内部ID | Int |
| userId    | 作成者ID | Int |
| title    | タイトル | String |
| public    | 公開状態 | Boolen |
| createdAt | 作成日時 | 時刻:String |
| updatedAt | 更新日時 | 時刻:String |
#### RESPONSE CODE
| CODE | 説明       |
| ---- | ---------- |
| 200  | OK |
| 400  | フォーマットが不正 |
| 404  | 存在しない |
<br>

## [GET] /api/book/{id}
指定した内部IDの単語帳を取得します  
| KEY      | 説明       | 型 |
| -------- | ---------- | --- |
| id   | 単語帳内部ID | Int |
#### RESPONSE JSON
| KEY       | 説明       | 型 |
| --------- | ---------- | --- |
| bookId    | 内部ID | Int |
| userId    | 作成者ID | Int |
| title    | タイトル | String |
| public    | 公開状態 | Boolen |
| createdAt | 作成日時 | 時刻:String |
| updatedAt | 更新日時 | 時刻:String |
#### RESPONSE CODE
| CODE | 説明       |
| ---- | ---------- |
| 200  | OK |
| 400  | フォーマットが不正 |
| 404  | 存在しない |
<br>

## [GET] /api/book/find
単語帳をタイトルで検索します
#### GET PARAM
| KEY      | 説明       | 型 |
| -------- | ---------- | --- |
| title   | 検索するタイトル | String |
#### RESPONSE JSON
- 下記JSONの配列が返ります  

| KEY       | 説明       | 型 |
| --------- | ---------- | --- |
| bookId    | 内部ID | Int |
| userId    | 作成者ID | Int |
| title    | タイトル | String |
| public    | 公開状態 | Boolen |
| createdAt | 作成日時 | 時刻:String |
| updatedAt | 更新日時 | 時刻:String |
#### RESPONSE CODE
| CODE | 説明       |
| ---- | ---------- |
| 200  | OK |
| 400  | フォーマットが不正 |
| 404  | 存在しない |
<br>


## /api/test
テスト用です  
認証が必要なので`X-AUTH-TOKEN`がセットできているとか,トークンが生きているとか確認できます  
認証できていれば`valid`を返します  
できていなければ403  
(そのうち消す)  
## /api/users [TEST]
テスト用です  
ユーザ一覧を取得します(最大300件)  
(そのうち消す)  
## /api/books [TEST]
テスト用です  
公開状態関わらず単語帳一覧を取得します(最大300件)  
(そのうち消す)  