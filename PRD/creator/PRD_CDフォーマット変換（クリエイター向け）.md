# 概要 / Abstract
LotusCodes はある音楽フォーマットを別のフォーマットに変換する機能を有する。

# 背景 / Background
LotusCodes では複数のフォーマットの音楽ファイルを扱う。

# 製品原則 / Product Principals
 - ユーザーは、一つのファイル形式の楽曲をアップロードするだけで良い
 - ユーザーのアップロードした楽曲から、別のフォーマットに LotusCodes が変換する

# 対象ユーザ / Target Users
クリエイター

# ユースケース / Use-cases
TODO:

# 機能要求 / Feature Requirements
 - CD登録時の楽曲アップロードでは、以下のファイル形式をアップロードできる
   - WAV
   - AIFF

 - アップロード後、LotusCodes サーバー側で以下のファイル形式に変換し、それらのファイルもサーバーに保存しておく
  - mp3(320kbps)
  - ogg(Opus コーデック)
	- https://ja.wikipedia.org/wiki/Opus_(%E9%9F%B3%E5%A3%B0%E5%9C%A7%E7%B8%AE)
  - Apple Lossless Audio Codec(拡張子は .m4a .mov .alac のどれか)
	- https://ja.wikipedia.org/wiki/Apple_Lossless
  - AIFF
    - WAVでアップロードされた場合のみ

# そのほかの技術的要求 / Other Technical Requirements
変換処理に時間がかかる場合、キューなどの非同期処理を実装する。

# スコープ / Scope
## 開発対象としない機能
なし

# リリーススケジュールおよびマイルストーン / Release Schedules and Milestones
初回リリースでは実装しない。
