# はじめに

開発環境に Xcode を使用することを前提とします。

# 対応バージョン

Xcode 14.0 以降
iOS 14.0 以降


# 導入手順

## 1.SDK をインストールする

[SDKインストール手順_iOS](SDKインストール手順_iOS)を参考に、プロジェクトにSDKを追加してください。

## 2. 広告表示を実装する

広告を配置する View を作成します。
AutoLayout の制約は、広告のサイズに合わせて設定してください。

1. 広告を表示する View や ViewController 等のヘッダーファイル内で`Arutana/ArutanaInterstitial.h`をインポートします。
2. ArutanaInterstitial クラスのインスタンスを生成します。
3. delegate メソッドを実装します。
4. 最前面にある UIViewController を rootViewController にセットします。
5. 任意のタイミングで広告リクエスト`preload`を行います。
6. `ArutanaManagerViewControllerReceiveAd`にて広告取得に成功したら広告表示`show`を行います。
7. ViewController の dealloc で、インスタンスの破棄をします。delegate への nil セットを忘れないようご注意ください。

# サンプルコード

### Swift

```
import UIKit
import Arutana

class ViewController: UIViewController {
    
    private var interstitial: ArutanaInterstitial?

    override func viewDidLoad() {
        super.viewDidLoad()
        // Do any additional setup after loading the view.
        self.interstitial = ArutanaInterstitial()
        self.interstitial?.setLocationID("広告枠ID");    // 管理画面から払い出された広告枠ID
        self.interstitial?.setUserId("ユーザーID")      // ユーザーID（
        self.interstitial?.delegate = self
        self.interstitial?.setEnableTestMode(true);
        self.interstitial?.rootViewController = self;
    }
    
    override func viewDidDisappear(_ animated: Bool) {
        super.viewDidDisappear(animated)
        // 広告非表示
        self.interstitial?.dismiss()
    }
    
    @IBAction func didTapPreloadButton(_ sender: Any) {
        print("didTapPreloadButton");
        // 広告リクエスト
        self.interstitial?.preload()
    }

    @IBAction func didTapShowButton(_ sender: Any) {
        print("didTapShowButton");
        // 広告表示
        _ = self.interstitial?.show()
    }

    @IBAction func tap(_ sender: Any) {
        print("tap");
    }
}

extension ViewController:ArutanaInterstitialDelegate {
    func arutanaInterstitialReceiveAd(arutanaInterstitial: Arutana.ArutanaInterstitial) {
        print("Received an ad.");
    }
    
    func arutanaInterstitialFailedToReceiveAd(arutanaInterstitial: Arutana.ArutanaInterstitial, code: kArutanaErrorCode) {
        print("Failed to receive an ad.");
        // エラー時のリトライは特段の理由がない限り必ず記述するようにしてください。
        switch code {
        case .arutanaErrorCodeNeedConnection,
                .arutanaErrorCodeExceedLimit,
                .arutanaErrorCodeNoAd:
            break;
        case .arutanaErrorCodeUnknown:
            break;
        case .arutanaErrorCodeCommunicationError:
            break;
        case .arutanaErrorCodeReceivedFiller:
            break;
        case .arutanaErrorCodeTemplateFailed:
            break;
        @unknown default:
            break;
        }
    }
    
    func arutanaInterstitialDidTapAd(arutanaInterstitial: Arutana.ArutanaInterstitial) {
        print("Did tap an ad.");
    }
    
    func arutanaInterstitialClose() {
        print("Closed interstitial ads");
    }
}

```

### Objective-C

```
#import "ViewController.h"
#import <Arutana/Arutana-Swift.h>
#import <Arutana/ArutanaConstants.h>

@interface ViewController () <ArutanaInterstitialDelegate>

@property (nonatomic) ArutanaInterstitial *interstitial;

@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    // Do any additional setup after loading the view.
    self.interstitial = [[ArutanaInterstitial alloc] init];
    [self.interstitial setLocationID:@"広告枠ID"]; // 管理画面から払い出された広告枠ID
    [self.interstitial setUserID:@"ユーザーID"];
    self.interstitial.delegate = self;
    [self.interstitial setEnableTestMode:YES];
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

- (void)arutanaInterstitialReceiveAdWithArutanaInterstitial:(ArutanaInterstitial * _Nonnull)arutanaInterstitial {
    NSLog(@"Received an ad.");
}
- (void)arutanaInterstitialFailedToReceiveAdWithArutanaInterstitial:(ArutanaInterstitial * _Nonnull)arutanaInterstitial code:(kArutanaErrorCode)code {
    NSLog(@"Failed to receive an ad.");
    // エラー時のリトライは特段の理由がない限り必ず記述するようにしてください。
    
    switch (code) {
        case kArutanaErrorCodeNeedConnection:// ネットワーク不通
        case kArutanaErrorCodeExceedLimit:// エラー多発
        case kArutanaErrorCodeNoAd:// 広告レスポンスなし
            //non
            break;
        case kArutanaErrorCodeUnknown:
        case kArutanaErrorCodeCommunicationError:
        case kArutanaErrorCodeReceivedFiller:
        case kArutanaErrorCodeTemplateFailed:
            //ArutanaManagerViewControllerは使わない？
//            [arutanaManagerViewController loadRequest];
            break;
    }
}
- (void)arutanaInterstitialDidTapAdWithArutanaInterstitial:(ArutanaInterstitial * _Nonnull)arutanaInterstitial {
    NSLog(@"Did tap an ad.");
}
- (void)arutanaInterstitialClose {
    NSLog(@"Closed interstitial ads.");
}
```