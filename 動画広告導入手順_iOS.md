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

1. 広告を表示する View や ViewController 等のヘッダーファイル内で`Arutana/ArutanaVIAdManager.h`をインポートします。
1. ArutanaVIAdManager クラスのインスタンスを生成します。
1. 広告表示用の View(サンプルコードだと self.adWrapperView が該当します)を self.view に addSubView して追加 または StoryBoard にて追加していただき、広告リクエストをする前に配置させておきます。
1. 広告リクエストを行います。
1. ViewController の dealloc で、インスタンスの破棄をします。delegate への nil セットを忘れないようご注意ください。
1. delegate メソッドを実装してください。

# サンプルコード

## Swift

```
import UIKit
import Arutana

class AdViewController: UIViewController {
    @IBOutlet private weak var adWrapperView: UIView!
    
    @IBOutlet weak var adView: UIView!
    private var movieAd:ArutanaMovieAd?;
    
    override func viewDidLoad() {
        super.viewDidLoad()
        // Do any additional setup after loading the view.
        self.movieAd = ArutanaMovieAd();
        self.movieAd?.setLocationID("48549");    // 管理画面から払い出された広告枠ID
        self.movieAd?.delegate = self
        self.movieAd?.setEnableTestMode(true);
        self.movieAd?.rootViewController = self;
        
        //
        
        self.movieAd?.preload();
    }
    
    override func viewDidDisappear(_ animated: Bool) {
        super.viewDidDisappear(animated)
        // 広告非表示
//        self.movieAd?.dismiss()
    }
    
    @IBAction func onClick(_ sender: Any) {
        // 広告リクエスト
        self.movieAd?.show();
    }
}
```

## Objective-C

```
#import "AdViewController.h"
#import <Arutana/Arutana-Swift.h>
#import <Arutana/ArutanaConstants.h>

@interface AdViewController () <ArutanaVIAdManagerDelegate>
@property (weak, nonatomic) IBOutlet UIView *adWrapperView;
@property (nonatomic) ArutanaVIAdManager *manager;
@end

@implementation AdViewController
- (void)viewDidLoad {
    [super viewDidLoad];
    // Do any additional setup after loading the view.
    self.manager = [[ArutanaVIAdManager alloc] initWithPubId:@"1" delegate:self];
    [self.manager setPreloadType:kArutanaVPreloadTypeAll];
    [self.manager load];
}

/*
 #pragma mark - Navigation
 
 // In a storyboard-based application, you will often want to do a little preparation before navigation
 - (void)prepareForSegue:(UIStoryboardSegue *)segue sender:(id)sender {
 // Get the new view controller using [segue destinationViewController].
 // Pass the selected object to the new view controller.
 }
 */
- (UIViewController * _Nonnull)viewControllerForPresentingModalView {
    return self;
}

- (void)onReadyToPlayAd {
    [self.manager showAdForViewWithView:self.adWrapperView];
}

- (void)onCloseAd {
    [self.manager removeAd];
}

@end
```