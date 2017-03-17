バナー広告を表示する
======


- AdpressoViewをアプリケーション内に追加してください。たとえば、以下のコードをViewControllerのloadViewメソッドの後ろに追加してください:

```
// == Adpreso additions start ==
_bannerAdView = [[AdpressoView alloc] initWithFrame:[self adViewFrame]];
_bannerAdView.publisherID = @"xxx";
[self.view addSubview:_bannerAdView];
// == Adpresso additions end ==
```

- @"xxx" には、Adpresso管理画面で発行されたpublisher IDを記入してください。 Adpresso Smartphone 管理画面

  - adViewFrame メソッドの例：

```
- (CGRect)adViewFrame {
  CGSize suggestedViewSize =
     AdpressoViewSize();
  BOOL adAtTop = YES;
  CGRect adViewFrame;

  if (adAtTop) {
    CGFloat top = 0;
    if (statusBar) {
      top = CGRectGetMaxY(statusBar.frame);
    }
    adViewFrame = CGRectMake(0, top, suggestedViewSize.width, suggestedViewSize.height);
  }
  else {
    adViewFrame = CGRectMake(0, self.view.bounds.size.height - suggestedViewSize.height,
        suggestedViewSize.width, suggestedViewSize.height);
  }

  return adViewFrame;
}
```
