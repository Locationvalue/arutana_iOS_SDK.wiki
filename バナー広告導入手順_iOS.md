# はじめに

開発環境に Xcode を使用することを前提とします。

# 対応バージョン

Xcode 14.0 以降
iOS 14.0 以降


# 導入手順

## 1.SDK をインストールする

[SDKインストール手順_iOS](SDKインストール手順_iOS)を参考に、プロジェクトにSDKを追加してください。

## 2. 広告表示を実装する

広告を配置する View を作成します。以下の例では下部中央を指定しています。
AutoLayout の制約は、広告のサイズに合わせて設定してください。

1. 広告を表示する View や ViewController 等で Arutana/ArutanaBanner.h をインポートします。
1. ArutanaBanner クラスのインスタンスを生成します。
1. 広告表示用の View(サンプルコードだと self.adView が該当します)を self.view に addSubView して追加 または StoryBoard にて追加していただき、広告リクエストをする前に配置させておきます。
1. 広告リクエストを行います。
1. ViewController の dealloc で、インスタンスの破棄をします。delegate への nil セットを忘れないようご注意ください。
1. delegate メソッドを実装してください。

# サンプルコード

### Swift

```
//
//  ViewController.swift
//  ArutanaSample
//
//  Created by MacBookPro002 on 2024/05/16.
//

import UIKit
import Arutana

class ViewController: UIViewController {
    @IBOutlet weak var adView: UIView!
    private var banner:ArutanaBanner?;

    override func viewDidLoad() {
        super.viewDidLoad()
        // Do any additional setup after loading the view.
        self.adView.backgroundColor = .brown;
        self.banner = ArutanaBanner(locationID: "広告枠ID", adType: ArutanaAdType.sp);
        self.banner?.addAdContainerView(self.adView) // 広告Viewを配置するViewを指定
        self.banner?.delegate = self;
        self.banner?.setEnableTestMode(true);
        self.banner?.setUserId("ユーザーID");
        self.banner?.loadRequest(); // 広告リクエスト
    }


    override func didReceiveMemoryWarning() {
        super.didReceiveMemoryWarning()
        // Dispose of any resources that can be recreated.
    }

    override func viewDidAppear(_ animated: Bool) {
        super.viewDidAppear(animated)
        // 画面復帰時のローテーション再開
        self.banner?.resumeRefresh();
    }
    
    deinit {
        // インスタンスの破棄
        self.banner = nil;
    }
}

extension ViewController:ArutanaBannerDelegate {
    func arutanaBannerReceiveAd() {
        print("Received an ad.");
    }
    
    func arutanaBannerFailedToReceiveAd(code: kArutanaErrorCode) {
        print("Failed to receive an ad.")
        // エラー時のリトライは特段の理由がない限り必ず記述するようにしてください。
        switch code {
        case .arutanaErrorCodeCommunicationError,
                .arutanaErrorCodeExceedLimit,
                .arutanaErrorCodeNoAd:
            break;
        case .arutanaErrorCodeUnknown:
            break;
        case .arutanaErrorCodeReceivedFiller:
            break;
        case .arutanaErrorCodeNeedConnection:
            break;
        case .arutanaErrorCodeTemplateFailed:
            break;
        @unknown default:
            break;
        }
    }
    
    func arutanaBannerDidTapAd() {
        print("Did tap an ad.");
    }   
}
```

### Objective-C

```
#import "ViewController.h"
#import <Arutana/Arutana-Swift.h>
#import <Arutana/ArutanaConstants.h>

@interface ViewController () <ArutanaManagerViewControllerDelegate>

@property (weak, nonatomic) IBOutlet UIView *adView;
//@property (nonatomic) ArutanaManagerViewController *arutana;
@property (nonatomic) ArutanaBanner *banner;

@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    
    self.banner = [[ArutanaBanner alloc] initWithLocationID:@"広告枠ID" adType:ArutanaAdType_Sp];
    [self.banner addAdContainerView:self.adView]; // 広告Viewを配置するViewを指定
    self.banner.delegate = self;
    [self.banner setEnableTestMode:YES];
    [self.banner setUserId:"ユーザーID"];
    [self.banner loadRequest]; // 広告リクエスト
    
}

@end
```

# 注意事項

## バナー広告 View の配置位置について

`adOrigin` に広告 View を配置する際の親 View に対する相対位置を指定してください。
