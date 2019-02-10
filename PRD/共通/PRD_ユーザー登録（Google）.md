# 概要 / Abstract
既存のGoogleアカウントを用いて、LotusCodes に登録する機能。

# 背景 / Background
LotusCodes ではユーザーに紐づく情報を管理するため、ユーザーログイン機能を実装する。

# 製品原則 / Product Principals
 - ログインは、Twitterアカウント/Googleアカウント/メールアドレスとパスワード入力、で行うことができる。
 - 炎上防止のため、Google の権限はなるべく絞る。

# 対象ユーザ / Target Users
リスナー／クリエイター

# ユースケース / Use-cases
 - Google アカウントを持っているユーザーが LotusCodes に登録する。

# 機能要求 / Feature Requirements
 - Googleにログイン状態で「登録」ボタンを押下すると、登録する。
 - Googleにログイン状態でない場合、Googleのログイン画面に遷移する。
 - ユーザー登録後、利用規約ページに遷移する
 - ユーザー登録後、そのユーザーはログイン状態になる。

# そのほかの技術的要求 / Other Technical Requirements
 - PC/スマートフォンから利用できる。
 - Google の OAuth 機能を利用する。
 - ブラウザのセッションには、Google の Consumer Key, Consumer Secret Key は保存せず、DBに保存する。
 - Google ログインのたびに DB に保存した Consumer Key や Consumer Secret Key を更新する。
   - Google 側のアプリケーション削除によって、Consumer Key や Consumer Secret Key は変更されるため
 - Google の権限は、Read のみを利用する。
 - ゆくゆく、ユーザーアカウントに メールアドレス・パスワード／Twitterアカウントを紐づけて、そちらでもログインできる想定で実装する。

# スコープ / Scope
## 開発対象としない機能
なし

# リリーススケジュールおよびマイルストーン / Release Schedules and Milestones
 - 初回リリースでは実装しない。
