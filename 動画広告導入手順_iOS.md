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
        self.movieAd = ArutanaMovieAd();
        self.movieAd?.setLocationID("48549");    // 管理画面から払い出された広告枠ID
        self.movieAd?.setEnableTestMode(true);
        self.movieAd?.delegate = self
        self.movieAd?.rootViewController = self;
        self.movieAd?.preload(); // 広告の表示準備を開始
    }
    
    override func viewDidDisappear(_ animated: Bool) {
        super.viewDidDisappear(animated)
        self.movieAd?.dismiss() // 画面が終了した際は広告を削除する
    }
 
}

// delegate
extension ViewController:ArutanaMovieAdDelegate {
    func arutanaMovieNonad() {
        print("表示する広告がない場合に呼ばれます。");
    }
    
    func arutanaMovieReceiveAd() {
        print("表示する広告の準備が完了した場合に呼ばれます。");
        _ = self.movieAd?.show(); // 広告を表示
    }
    
    func arutanaMovieShowAd() {
        print("広告の表示に成功した際に呼ばれます。");
    }
    
    func arutanaMovieDidTapAd() {
        print("広告がクリックされた際に呼ばれます。");
    }
    
    func arutanaMovieClose() {
        print("広告が閉じられた際に呼ばれます。");
    }
    
    func arutanaMovieStartFull() {
        print("動画広告の全画面表示が開始した際に呼ばれます。");
    }
    
    func arutanaMovieEndFull() {
        print("動画広告の全画面表示が終了した際に呼ばれます。");
    }
    
    func arutanaMovieFailedToReceiveAd(code: kArutanaErrorCode) {
        print("表示する広告の準備に失敗した際に呼ばれます。")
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
        
}

```

## Objective-C

```
//
//  ViewController.m
//  MovieAdsObjC
//
//  Created by ARUTANA.
//

#import "ViewController.h"
#import <Arutana/Arutana-Swift.h>
#import <Arutana/ArutanaConstants.h>

@interface ViewController () <ArutanaMovieAdDelegate>
@property (nonatomic) ArutanaMovieAd *movieAd;
@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    
    self.movieAd = [[ArutanaMovieAd alloc] init];
    [self.movieAd setLocationId:@"広告枠ID"];// 管理画面から払い出された広告枠ID
    [self.movieAd setUserId:@"ユーザーID"]; // ユーザーの会員ID
    [self.movieAd setEnableTestMode:YES];
    self.movieAd.delegate = self;
    self.movieAd.rootViewController = self;
    
    [self.movieAd preload]; // 広告の表示準備を開始
}

- (void)arutanaMovieNonad {
    NSLog(@"表示する広告がない場合に呼ばれます。");
}

- (void)arutanaMovieReceiveAd {
    NSLog(@"表示する広告の準備が完了した場合に呼ばれます。");
    [self.movieAd show]; // 広告を表示します
}

- (void)arutanaMovieShowAd {
    NSLog(@"広告が表示された場合に呼ばれます。");
}

- (void)arutanaMovieDidTapAd {
    NSLog(@"広告がタップされた場合に呼ばれます。");
}

- (void)arutanaMovieClose {
    NSLog(@"広告が閉じられた場合に呼ばれます。");
}

- (void)arutanaMovieStartFull {
    NSLog(@"動画広告の全画面表示が開始した場合に呼ばれます。");
}

- (void)arutanaMovieEndFull {
    NSLog(@"動画広告の全画面表示が終了した場合に呼ばれます。");
}

- (void)arutanaMovieFailedToReceiveAdWithCode:(kArutanaErrorCode)code {
    NSLog(@"表示する広告の準備に失敗した場合に呼ばれます。");
}

@end

```