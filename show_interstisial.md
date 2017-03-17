インタースティシャル広告を表示する
=======

- インタースティシャル広告とは、ビューコントローラーのビュー上で表示されるコンテンツ上で、一時的に表示される広告です。インタースティシャル広告は10秒後自動的に閉じます。

- インタースティシャル広告を表示するには、以下のようなコードを追加してください：

```
self.interstitialAd = [AdpressoInterstitialAd interstitialAdWithPublisherId:@"xxx"];
_interstitialAd.delegate = self;

[_interstitialAd show];
```

- @"xxx" には、Adpresso管理画面で発行されたpublisher IDを記入してください。

- インタースティシャル広告のキャンセルするには：

```
[_interstitialAd cancel];
```
- cancel メソッドを呼び出すことで、広告のリクエストを停止し、インタースティシャル広告を閉じることができます。

- AdpressoInterstitialAd デリゲートには、 AdpressoInterstitialAdDelegate プロトコルをサポートしている必要があります。このプロトコルのメソッドは、インタースティシャル広告が正しく出力されたかどうかをデリゲートに知らせる機能があります。
