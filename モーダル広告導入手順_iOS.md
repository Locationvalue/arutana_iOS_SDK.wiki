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
        self.interstitial?.setUserId("ユーザーID")      // ユーザーID
        self.interstitial?.setEnableTestMode(true);
        self.interstitial?.delegate = self
        self.interstitial?.rootViewController = self;
        self.interstitial?.preload() // 広告表示を準備する
    }
    
    override func viewDidDisappear(_ animated: Bool) {
        super.viewDidDisappear(animated)
        self.interstitial?.dismiss() // 画面が閉じられた場合、広告を削除する
    }
}

extension ViewController:ArutanaInterstitialDelegate {
    func arutanaInterstitialReceiveAd(arutanaInterstitial: Arutana.ArutanaInterstitial) {
        print("表示する広告の準備が完了した際に呼ばれます。");
        _ = self.interstitial?.show() // 広告を表示
    }
    
    func arutanaInterstitialFailedToReceiveAd(arutanaInterstitial: Arutana.ArutanaInterstitial, code: kArutanaErrorCode) {
        print("表示する広告の準備が失敗した際に呼ばれます。");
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
        print("広告がタップされた際に呼ばれます。");
    }
    
    func arutanaInterstitialClose() {
        print("広告が閉じられた場合に呼ばれます。");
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
    self.interstitial = [[ArutanaInterstitial alloc] init];
    [self.interstitial setLocationID:@"広告枠ID"]; // 管理画面から払い出された広告枠ID
    [self.interstitial setUserID:@"ユーザーID"];
    [self.interstitial setEnableTestMode:YES];
    self.interstitial.delegate = self;
    self.interstitial.rootViewController = self;
    [self.interstitial preload]; // 広告の表示準備を開始
}

- (void)arutanaInterstitialReceiveAd:(ArutanaInterstitial * _Nonnull)arutanaInterstitial {
    NSLog(@"広告の表示準備が完了した際に呼ばれます。");
    [self.interstitial show];

}

- (void)arutanaInterstitialFailedToReceiveAd:(ArutanaInterstitial * _Nonnull)arutanaInterstitial code:(kArutanaErrorCode)code {(kArutanaErrorCode)code {
    NSLog(@"広告の表示準備に失敗した際に呼ばれます。");
    switch (code) {
        case kArutanaErrorCodeNeedConnection:// ネットワーク不通
        case kArutanaErrorCodeExceedLimit:// エラー多発
        case kArutanaErrorCodeNoAd:// 広告レスポンスなし
        case kArutanaErrorCodeUnknown:
        case kArutanaErrorCodeCommunicationError:
        case kArutanaErrorCodeReceivedFiller:
        case kArutanaErrorCodeTemplateFailed:
            break;
    }
}

- (void)arutanaInterstitialDidTapAd:(ArutanaInterstitial * _Nonnull)arutanaInterstitial {
    NSLog(@"広告がタップされた際に呼ばれます。");
}

- (void)arutanaInterstitialClose:(ArutanaInterstitial * _Nonnull)arutanaInterstitial {
    NSLog(@"広告が閉じられた場合に呼ばれます。");
}
```