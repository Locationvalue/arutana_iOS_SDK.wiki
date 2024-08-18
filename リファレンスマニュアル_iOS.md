# ArutanaManagerViewController

UIViewController<br>
└ ArutanaManagerViewController

### Properties

#### locationid

```
@property (nonatomic, strong) NSString *locationid
```

広告枠 ID を取得・設定します。

#### userid

```
@property (nonatomic, strong) NSString *userid
```

ユーザー ID（MC）を設定します。

#### delegate

```
@property (nonatomic, assign) id delegate
```

デリゲートのインスタンスを取得・設定します。

#### rootViewController

```
@property (nonatomic, assign) UIViewController *rootViewController
```

画面上の一番基底となる ViewController を取得・設定します。

#### adType

```
@property (nonatomic, assign, setter=setAdType:) ARTNAdType adType;
```

広告種別を指定します。

#### adSize

```
@property (nonatomic, assign, setter=setAdSize:) CGSize adSize;
```

広告サイズを指定します。

#### adOrigin

```
@property (nonatomic, assign, setter=setAdOrigin:) CGPoint adOrigin;
```

広告の表示位置を設定します。

#### adScale

```
@property (nonatomic, assign, setter=setAdScale:) float adScale;
```

広告の拡大縮小比率を設定します。
adScale は loadRequest よりも先に設定してください。
例：横 320× 縦 50 の広告を 2.0 倍に拡大する場合

```
self.arutana = [[ArutanaManagerViewController alloc] initWithLocationID:@"xxxxxx"
                                                                 adType:kArutana_AdType_Free
                                                     rootViewController:self];
[self.arutana addAdContainerView:self.adView];
self.arutana.adSize = CGSizeMake(600, 100);
self.arutana.adScale = 2.0;
```

### Methods

#### initWithLocationID:adType:rootViewController:

```
- (instancetype)initWithLocationID:(NSString *)locationID adType:(ArutanaAdType)adType rootViewController:(nullable UIViewController *)rootViewController;
```

イニシャライザ

#### Parameters

- locationID

広告枠 ID

- adType

広告種別

- rootViewController

広告を配置する ViewController

#### Return

ARTNManagerViewController のインスタンス

#### setFrame:

```
- (void)setFrame:(CGRect)rect
```

広告のサイズを設定します。

#### Parameters

- rect

広告サイズ

#### setEnableTestMode:

```
- (void)setEnableTestMode:(BOOL)isTest
```

テストモードを有効にします。<br>
テストモードのままリリースしないようご注意ください。<br>
配信する広告によっては収益発生のない場合があります。<br>

#### Parameters

- isTest

有効の場合は YES

#### addAdContainerView:

```
- (void)addAdContainerView:(nonnull UIView *)adContainerView;
```

広告 View を設置する View を設定します。

#### Parameters

- adContainerView
  バナー広告の場合はここで渡した View の上に広告 View が配置されます。
  ネイティブ広告の場合は HTML テンプレートを使用したネイティブ広告を表示するための View を指定します。

#### loadRequest

```
- (void)loadRequest
```

広告のロードを開始します。

#### pauseRefresh

```
- (void)pauseRefresh
```

広告のローテーションを停止します。

#### resumeRefresh

```
- (void)resumeRefresh
```

広告をリロードしてローテーションを再開します。

#### resumeRefreshTimer

```
- (void)resumeRefreshTimer;
```

広告のローテーションを再開します。

#### setAutomaticallyRemoveOnReload:

```
- (void)setAutomaticallyRemoveOnReload:(UIView *)view
```

ローテーション時に自動的に削除する View を指定します。

#### Parameters

- view

ネイティブ広告を配置している View

# ArutanaManagerViewControllerDelegate

### Method

#### ArutanaManagerViewControllerReceiveAd:

```
- (void)ArutanaManagerViewControllerReceiveAd:(ArutanaManagerViewController *)arutanaManagerViewController;
```

広告の取得が成功した場合に呼び出されます。

#### Parameters

- arutanaManagerViewController

ArutanaManagerViewController のインスタンス

#### ArutanaManagerViewControllerFailedToReceiveAd:code

```
- (void)ArutanaManagerViewControllerFailedToReceiveAd:(ArutanaManagerViewController *)arutanaManagerViewController
                                                 code:(kArutanaErrorCode)code;
```

広告の取得が失敗した場合に呼び出されます。

#### Parameters

- arutanaManagerViewController

ArutanaManagerViewController のインスタンス

- code

エラーコード

#### ArutanaManagerViewControllerDidTapAd:

```
- (void)ArutanaManagerViewControllerDidTapAd:(ArutanaManagerViewController *)arutanaManagerViewController;
```

広告タップ時に呼び出されます。
バナー広告、インタースティシャル広告のみ対応します。

#### Parameters

- arutanaManagerViewController

ArutanaManagerViewController のインスタンス

# ArutanaInterstitial

NSObject<br>
└ ArutanaInterstitial

### Properties

#### delegate

```
@property (nonatomic, assign) id delegate
```

デリゲートのインスタンスを取得・設定します。

#### rootViewController

```
@property (nonatomic, assign, setter=setRootViewController:) UIViewController *rootViewController
```

画面上の一番基底となる ViewController を取得・設定します。

### Methods

#### setLocationId:

```
- (void)setLocationId:(NSString *)locationId
```

広告枠 ID を設定します。

#### Parameters

- locationId

広告枠 ID

#### setTextColor:

```
- (void)setTextColor:(UIColor *)color
```

ボタンテキスト色を設定します。

#### Parameters

- color

ボタンテキスト色

#### setLocationId:

```
- (void)setWitdh:(double *)width
```

広告幅を設定します。

#### Parameters

- width

広告幅

#### setLocationId:

```
- (void)setOffsetY:(NSString *)y
```

広告表示位置を設定します。

#### Parameters

- y

広告表示位置

#### setSpan:

```
- (void)setSpan:(int)span
```

広告のリロード間隔を設定します。

#### Parameters

- span

表示回数

たとえば`span`に"2"を指定した場合、3 回に 1 回広告のロードが行われます。

#### setSpan:isPercentage:

```
- (void)setSpan:(int)span isPercentage:(BOOL)isPercentage
```

広告のリロード間隔を設定します。

#### Parameters

- span

表示確率

- isPercentage

パーセンテージで span を指定する場合は YES

たとえば`span` : "50"、`isPercentage` : "YES"を指定した場合、50%の確率で広告のロードが行われます。

#### setPreventAccidentClick:

```
- (void)setPreventAccidentClick:(BOOL)preventAccidentClick
```

誤タップの防止のための、確認アラートを表示します。

#### setEnableTestMode:

```
- (void)setEnableTestMode:(BOOL)isTest
```

テストモードを有効にします。
テストモードのままリリースしないようご注意ください。
配信する広告によっては収益発生のない場合があります。

#### Parameters

- isTest

有効の場合は YES

#### preload

```
- (void)preload
```

広告のロードを開始します。
広告のロードを先行して行う場合は preload を呼び、その後に show を呼んでください。
広告のロード完了時には delegate の ArutanaManagerViewControllerReceiveAd が通知されます。

#### show

```
- (BOOL)show
```

広告の表示を行います。

#### Return

表示が行われた場合は YES、行われなかった場合は NO を返します。
※ 広告のロードに失敗しても広告枠が表示されれば YES となります。

#### dismiss

```
- (void)dismiss
```

viewWillDisappear や dealloc 等、広告をキャンセルすべきタイミングで呼び出してください。

# ArutanaInterstitialDelegate

ArutanaManagerViewControllerDelegate<br>
└ ArutanaInterstitialDelegate

### Methods

#### ArutanaInterstitialClose

```
- (void)ArutanaInterstitialClose
```

インタースティシャル広告を閉じた際に呼び出されます。

# ArutanaAdType

広告サイズ

- ArutanaAdType_Sp……320x50
- ArutanaAdType_Large……320×100
- ArutanaAdType_Rect……300×200
- ArutanaAdType_Tablet……728x90
- ArutanaAdType_Free……フリーサイズ

# kArutanaErrorCode

エラーコード

- kArutanaErrorCode_Unknown……不明なエラーが発生しました。
- kArutanaErrorCode_CommunicationError……アドサーバー間通信/連携しているアドネットワーク SDK との接続等でエラーが発生しました。
- kArutanaErrorCode_ReceivedFiller……白板検知されました。
- kArutanaErrorCode_NoAd……接続先アドネットワークすべて広告在庫切れが返却されました。
- kArutanaErrorCode_NeedConnection……デバイスがネットワークに接続されていません。
- kArutanaErrorCode_ExceedLimit……エラー回数が上限に達しました。
- kArutanaErrorCode_TemplateFailed……サイズ指定の誤りなどの要因により広告の形成に失敗しました。
