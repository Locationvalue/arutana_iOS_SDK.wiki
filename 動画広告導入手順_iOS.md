# 動画広告

# はじめに

開発環境に Xcode を使用することを前提とします。

### 対応バージョン

iOS 14.0 以降

### 導入の流れ

1\. SDK をダウンロードします
<br>↓<br>
2\. 例を参考に広告表示の実装を行います

# 1.SDK をダウンロードする

iOS SDK Getting Started / バナー広告からご確認ください。

# 2. 広告表示を実装する

広告を配置する View を作成します。以下の例では下部中央を指定しています。<br>
AutoLayout の制約は、広告のサイズに合わせて設定してください。

img

1\. 広告を表示する View や ViewController 等のヘッダーファイル内で`Arutana/ArutanaInterstitial.h`をインポートします。<br>
2\. ArutanaInterstitial クラスのインスタンスを生成します。<br>
3\. delegate メソッドを実装します。<br>
4\. 最前面にある UIViewController を rootViewController にセットします。<br>
5\. 任意のタイミングで広告リクエスト`preload`を行います。<br>
6\. `ArutanaManagerViewControllerReceiveAd`にて広告取得に成功したら広告表示`show`を行います。<br>
7\. ViewController の dealloc で、インスタンスの破棄をします。<br>
delegate への nil セットを忘れないようご注意ください。

<br>

# 2. 広告表示を実装する

広告を配置する View を作成します。以下の例では下部中央を指定しています。<br>
AutoLayout の制約は、広告のサイズに合わせて設定してください。

img

1\. 広告を表示する View や ViewController 等で Arutana/ArutanaManagerViewController.h をインポートします。<br>
2\. 広告表示用の View(サンプルコードだと self.adView が該当します)を self.view に addSubView して追加 または StoryBoard にて追加していただき、広告リクエストをする前に配置させておきます。<br>
3\. ArutanaManagerViewController クラスのインスタンスを生成します。<br>
4\. 広告リクエストを行います。<br>
5\. viewDidAppear で広告のローテーション再開を行います。<br>
画面切り替えで本処理を走らせたくない場合はバックグラウンドからの復帰時に行ってください。<br>
6\. ViewController の dealloc で、インスタンスの破棄をします。<br>
delegate への nil セットを忘れないようご注意ください。<br>
7\. delegate メソッドを実装してください。<br>

## Code {.tabset}

### Swift

```
import UIKit
import Arutana

class MovieAdsSwiftViewController: UIViewController {

    private var interstitial: ArutanaInterstitial?

    override func viewDidLoad() {
        super.viewDidLoad()

        interstitial = ArutanaInterstitial()
        interstitial?.setLocationId("48549")    // 管理画面から払い出された広告枠ID
        interstitial?.setUserId("userid1234")      // ユーザーID（MC）
        interstitial?.delegate = self
        interstitial?.rootViewController = self
    }

    override func didReceiveMemoryWarning() {
        super.didReceiveMemoryWarning()
        // Dispose of any resources that can be recreated.
    }

    @IBAction func didTapPreloadButton(_ sender: Any) {
        // 広告リクエスト
        interstitial?.preload()
    }

    @IBAction func didTapShowButton(_ sender: Any) {
        // 広告表示
        interstitial?.show()
    }

    override func viewDidDisappear(_ animated: Bool) {
        super.viewDidDisappear(animated)
        // 広告非表示
        interstitial?.dismiss()
    }

}

extension MovieAdsSwiftViewController: ArutanaInterstitialDelegate {

    func arutanaManagerViewControllerReceiveAd(_ arutanaManagerViewController: ArutanaManagerViewController!) {
        print("Received an ad.")
    }

    func arutanaManagerViewControllerFailed(toReceiveAd arutanaManagerViewController: ArutanaManagerViewController!, code: kArutanaErrorCode) {
        print("Failed to receive an ad.")
        // エラー時のリトライは特段の理由がない限り必ず記述するようにしてください。
        switch code {
        case .arutanaErrorCodeNeedConnection, // ネットワーク不通
            .arutanaErrorCodeExceedLimit, // エラー多発
            .arutanaErrorCodeNoAd: // 広告レスポンスなし
            break
        default:
            arutanaManagerViewController.loadRequest()
        }
    }

    func arutanaManagerViewControllerDidTapAd(_ arutanaManagerViewController: ArutanaManagerViewController!) {
        print("Did tap ad.")
    }

    func arutanaInterstitialClose() {
        print("Closed interstitial ads")
    }

}
```

### Objective-C

```
#import "MovieAdsObjCViewController.h"
#import <Arutana/ArutanaMovie.h>

@interface MovieAdsObjCViewController () <ArutanaInterstitialDelegate>

@property (nonatomic) ArutanaInterstitial *interstitial;

@end

@implementation MovieAdsObjCViewController

- (void)viewDidLoad {
    [super viewDidLoad];

    self.interstitial = [[ArutanaInterstitial alloc] init];
    [self.interstitial setLocationId:@"48549"]; // 管理画面から払い出された広告枠ID
    [self.interstitial setUserId:@"userid1234"];     // ユーザーID（MC）
    self.interstitial.delegate = self;
    self.interstitial.rootViewController = self;
}

- (IBAction)didTapPreloadButton:(id)sender {
    // 広告リクエスト
    [self.interstitial preload];
}

- (IBAction)didTapShowButton:(id)sender {
    // 広告表示
    [self.interstitial show];
}

- (void)viewDidDisappear:(BOOL)animated {
    [super viewDidDisappear:animated];
    // 広告非表示
    [self.interstitial dismiss];
}

- (void)dealloc {
    self.interstitial.delegate = nil;
    self.interstitial = nil;
}

- (void)ArutanaManagerViewControllerReceiveAd:(ArutanaManagerViewController *)arutanaManagerViewController {
    NSLog(@"Received an ad.");
}

- (void)ArutanaManagerViewControllerFailedToReceiveAd:(ArutanaManagerViewController *)arutanaManagerViewController
                                             code:(kArutanaErrorCode)code {
    NSLog(@"Failed to receive an ad.");
    // エラー時のリトライは特段の理由がない限り必ず記述するようにしてください。
    switch (code) {
        case kArutanaErrorCodeNeedConnection:   // ネットワーク不通
        case kArutanaErrorCodeExceedLimit:      // エラー多発
        case kArutanaErrorCodeNoAd:             // 広告レスポンスなし
            break;
        default:
            [arutanaManagerViewController loadRequest];
            break;
    }
}

- (void)ArutanaManagerViewControllerDidTapAd:(ArutanaManagerViewController *)arutanaManagerViewController {
    NSLog(@"Did tap ad.");
}

- (void)ArutanaInterstitialClose {
    NSLog(@"Closed interstitial ads.");
}

@end
```

## {-}

#各メソッドの仕様やオプションについて
iOS リファレンスをご参照ください。

### Delegate について

### 広告受信

## Code {.tabset}

### Swift

```
func arutanaManagerViewControllerReceiveAd(_ arutanaManagerViewController: ArutanaManagerViewController!)
```

### Objective-C

```
- (void)ArutanaManagerViewControllerReceiveAd:(ArutanaManagerViewController *)arutanaManagerViewController
```

## {-}

広告のロードが成功したタイミングで呼び出されます。<br>
ローテーションによる広告取得成功の際にも呼び出されます。

### 広告受信失敗

## Code {.tabset}

### Swift

```
func arutanaManagerViewControllerFailed(toReceiveAd arutanaManagerViewController: ArutanaManagerViewController!, code: kArutanaErrorCode)
```

### Objective-C

```
- (void)ArutanaManagerViewControllerFailedToReceiveAd:(ArutanaManagerViewController *)arutanaManagerViewController code:(kArutanaErrorCode)code
```

## {-}

広告読込みが失敗した際に呼び出されます。

- kArutanaErrorCodeUnknown……不明なエラーが発生しました。
- kArutanaErrorCodeCommunicationError……アドサーバー間通信/連携しているアドネットワーク SDK との接続等でエラーが発生しました。
- kArutanaErrorCodeReceivedFiller……白板検知されました。
- kArutanaErrorCodeNoAd……接続先アドネットワークすべて広告在庫切れが返却されました。
- kArutanaErrorCodeNeedConnection……デバイスがネットワークに接続されていません。
- kArutanaErrorCodeExceedLimit……エラー回数が上限に達しました。
- kArutanaErrorCodeTemplateFailed……サイズ指定の誤りなどの要因により広告の形成に失敗しました。

### 広告タップ

## Code {.tabset}

### Swift

```
func arutanaManagerViewControllerDidTapAd(_ arutanaManagerViewController: ArutanaManagerViewController!)
```

### Objective-C

```
- (void)ArutanaManagerViewControllerDidTapAd:(ArutanaManagerViewController *)arutanaManagerViewController
```

## {-}

広告がタップされた際に呼び出されます。
（ブラウザやストア起動の成否は問いません）

### 広告表示終了

## Code {.tabset}

### Swift

```
func arutanaInterstitialClose()
```

### Objective-C

```
- (void)ArutanaInterstitialClose
```

## {-}

広告を閉じたタイミングで呼び出されます。<br>
アプリ内で複数の UIWindow インスタンスが解放されず残っている場合、このタイミングで表示を整理する必要があります。

### 審査完了前の稼働確認について

審査完了前に広告の掲載イメージをご確認頂く際は、以下の ID に置き換えご確認ください。<br>
この ID をセットしたままアプリをリリースしないようご注意ください。

| サイズ               | テスト ID |   配信広告 |
| :------------------- | :-------: | ---------: |
| インタースティシャル |   48549   | テスト広告 |
