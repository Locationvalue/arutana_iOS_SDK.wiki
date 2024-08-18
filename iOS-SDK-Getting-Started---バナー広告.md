# はじめに

開発環境に Xcode を使用することを前提とします。

# 対応バージョン

Xcode 14.0 以降
iOS 14.0 以降


# 導入手順

## 1.SDK をダウンロードする

### CocoaPods を使用する

1. 次の行をプロジェクトの Podfile に追加します。

   pod 'Arutana'

2. コンソールにて `pod install` を実行します。

### 手動でインストールする

1. [こちらのリンクよりSDKのファイルをダウンロードします](Arutana.xcframework.zip)。
2. ダウンロードした ZIP ファイルを解凍します。 `Arutana.xcframework` ディレクトリが存在することを確認します。
3. `Arutana.xcframework` ディレクトリを、XCodeのプロジェクトに追加します。XCodeのプロジェクトナビゲータの任意の場所にドラッグ&ドロップするか、右クリック > Add Files to ... を選択し、"Copy items if needed"にチェックがついていることを確認して、Finish を押します。
4. リンクした Arutana.xcframework の Embed を選択します。インストールする Arutana SDK により、設定値の指定が異なります。誤った指定をおこなっている場合、ケースによってはアプリ起動時にクラッシュが発生いたしますので、必ずご確認ください。

    1. Xcode のプロジェクト設定画面を開いてください
    2. 該当のアプリのターゲットを選択してください
    3. General タブを選択し、Frameworks, Libraries, and Embedded Content までスクロールしてください
    4. リンクしている Arutana.xcframework の Embed を Embed & Sign を選択し、ビルドをおこなってください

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

class BannerAdsSwiftViewController: UIViewController {

    @IBOutlet weak var adView: UIView!
    private var arutana: ArutanaManagerViewController?

    override func viewDidLoad() {
        super.viewDidLoad()

        /*
         locationID:  管理画面から払い出された広告枠ID
         adType:      枠サイズ。広告サイズは本リリース前に確定します。現時点では未定です。
                      adType_Banner：320x50,
         rootViewController: 広告を配置するViewController
         */
        arutana = ArutanaManagerViewController(locationID: "48547", adType: .adType_Banner, rootViewController: self)
        arutana?.addAdContainerView(self.adView) // 広告Viewを配置するViewを指定
        arutana?.setUserId("userid1234") // ユーザーID（MC）
        arutana?.delegate = self
        arutana?.loadRequest() // 広告リクエスト
    }

    override func viewDidAppear(_ animated: Bool) {
        super.viewDidAppear(animated)
        // 画面復帰時のローテーション再開
        arutana?.resumeRefresh()
    }

    deinit {
        // インスタンスの破棄
        arutana = nil
    }
}

extension BannerAdsSwiftViewController: ArutanaManagerViewControllerDelegate {

    func arutanaManagerViewControllerReceiveAd(_ arutanaManagerViewController: ArutanaManagerViewController) {
        print("Received an ad.")
    }

    func arutanaManagerViewControllerFailed(toReceiveAd arutanaManagerViewController: ArutanaManagerViewController, code: kArutanaErrorCode) {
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

    func arutanaManagerViewControllerDidTapAd(_ arutanaManagerViewController: ArutanaManagerViewController) {
        print("Did tap ad.")
    }
}
```

### Objective-C

```
#import "BannerAdsObjCViewController.h"
#import <Arutana/ArutanaManagerViewController.h>

@interface BannerAdsObjCViewController () <ArutanaManagerViewControllerDelegate>

@property (weak, nonatomic) IBOutlet UIView *adView;
@property (nonatomic) ArutanaManagerViewController *arutana;

@end

@implementation BannerAdsObjCViewController

- (void)viewDidLoad {
    [super viewDidLoad];

    /*
     locationID:  管理画面から払い出された広告枠ID
     adType:      枠サイズ
                  kArutana_AdType_Banner：320x50
     rootViewController: 広告を配置するViewController
     */
    self.arutana = [[ArutanaManagerViewController alloc] initWithLocationID:@"48547"
                                                                     adType:kArutana_AdType_Banner
                                                         rootViewController:self];
    [self.arutana addAdContainerView:self.adView]; // 広告Viewを配置するViewを指定
    [self.arutana setUserId:@"userid1234"];     // ユーザーID（MC）
    self.arutana.delegate = self;
    [self.arutana loadRequest]; // 広告リクエスト
}

- (void)viewDidAppear:(BOOL)animated {
    [super viewDidAppear:animated];
    // 画面復帰時のローテーション再開
    [self.arutana resumeRefresh];
}

- (void)dealloc {
    // インスタンスの破棄
    self.arutana.delegate = nil;
    self.arutana = nil;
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

- (void)ArutanaManagerViewControllerDidTapAd:(ArutanaManagerViewController *)arutanaManagerViewController{
    NSLog(@"Did tap ad.");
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
func arutanaManagerViewControllerReceiveAd(_ arutanaManagerViewController: ArutanaManagerViewController)
```

### Objective-C

```
- (void)ArutanaManagerViewControllerReceiveAd:(ArutanaManagerViewController *)arutanaManagerViewController
```

## {-}

SDK からの広告リクエストが成功したタイミングで呼び出されます。<br>
また、ローテーションによる広告取得成功の際にも呼び出されます。

### 広告受信失敗

## Code {.tabset}

### Swift

```
func arutanaManagerViewControllerFailed(toReceiveAd arutanaManagerViewController: ArutanaManagerViewController, code: kArutanaErrorCode)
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
func arutanaManagerViewControllerDidTapAd(_ arutanaManagerViewController: ArutanaManagerViewController)
```

### Objective-C

```
- (void)ArutanaManagerViewControllerDidTapAd:(ArutanaManagerViewController *)arutanaManagerViewController
```

## {-}

広告がタップされた際に呼び出されます。
（ブラウザやストア起動の成否は問いません）

### 注意事項

#### バナー広告 View の配置位置について

`adOrigin`に広告 View を配置する際の親 View に対する相対位置を指定してください。

#### フリーサイズについて

`adtype`に`kArutana_AdType_Free`を指定し、`adSize`に表示サイズを指定してください。

#### 広告の拡大縮小について

`adtype`に`kArutana_AdType_Free`を指定し、`adSize`に表示サイズを指定してください。<br>
`adScale`に拡大倍率を指定してください。<br>
以下は 300x250 を 1.2 倍に指定した場合の例です。

## Code {.tabset}

### Swift

```
arutana = ArutanaManagerViewController(locationID: "xxxxx", adType: .adType_Free, rootViewController: self)
arutana?.addAdContainerView(self.adView)
arutana?.adSize = CGSize(width: 360, height: 300)
arutana?.adScale = 1.2
```

### Objective-C

```
self.arutana = [[ArutanaManagerViewController alloc] initWithLocationID:@"xxxxx"
                                                                 adType:kArutana_AdType_Free
                                                     rootViewController:self];
[self.arutana addAdContainerView:self.adView];
self.arutana.adSize = CGSizeMake(360, 300);
self.arutana.adScale = 1.2;
```

## {-}

### 審査完了前の稼働確認について

本リリース時に更新します。
