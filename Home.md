AdpressoSample_ios
======

Adpresso-iosサンプルアプリの実行方法
-------

requirement
------

* iOSバージョン 7.0 以上。
* Xcode バージョン 8.0 で検証しています。
* CocoaPod

サンプルアプリの実行方法
======

- このリポジトリをcloneしてください。
- CocoaPodの依存関係インストール

  ```
  $ pod install
  ```

- ワークスペースをXcodeで開きます。
- コード中のPublisherIDを管理画面より取得したものに置き換えてください。
  - BannerCodeViewController.m, BannerIBViewController.m, InterstitialViewController.m, TableViewController.mの各ファイルにコメントと共に記述があります。
- Xcodeで実行します
