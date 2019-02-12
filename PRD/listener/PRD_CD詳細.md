# 概要 / Abstract
必須
# 背景 / Background
必須
# 製品原則 / Product Principals
必須
# 対象ユーザ / Target Users
リスナー

# ユースケース / Use-cases
必須
TODO:

# 機能要求 / Feature Requirements
 - 表示する項目一覧
  - CDのジャケット
  - タイトル
  - アーティスト情報
参考画像
![](LotusCodes/wiki/images/1.png)

 - リスナーができる操作一覧
   - 楽曲データのダウンロード(PCのみ)
	- 楽曲のファイル形式を指定して zip で一括で曲をダウンロードできる
    - 楽曲のファイル形式は、 [PRD_CDフォーマット変換（クリエイター向け）](PRD_CDフォーマット変換（クリエイター向け）) を参照
    - DLする曲のタグ情報に、サークルの入力した曲の情報が埋め込まれる。
	  - 曲名
	  - アーティスト名
	  - アルバム名
	  - ジャンル
	  - 発行年
	  - トラックナンバー／総トラック数

# そのほかの技術的要求 / Other Technical Requirements
 - PC/スマートフォンから利用できる。

# スコープ / Scope
## 開発対象としない機能
なし

# リリーススケジュールおよびマイルストーン / Release Schedules and Milestones
初回リリースで実装する。
楽曲データのダウンロード機能は、初回リリースでなくても構わない。
