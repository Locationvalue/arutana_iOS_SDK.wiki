# クラス: `ArutanaMovieAd`

## 概要
`ArutanaMovieAd`クラスは、動画広告の表示、管理、イベントのハンドリングを行うクラスです。動画広告の受信、表示、タップ、フルスクリーン表示、クローズなどのイベントをデリゲート経由で通知します。

## パッケージ
`Arutana`

## 継承関係
`NSObject`を継承し、`ArutanaAPIClientDelegate`および`SFSafariViewControllerDelegate`プロトコルを実装しています。

## コンストラクタ

### `public override init()`
- **説明**: `ArutanaMovieAd`クラスの新しいインスタンスを生成します。

## パブリックフィールド

### `@objc public var delegate: ArutanaMovieAdDelegate?`
- **説明**: `ArutanaMovieAdDelegate`プロトコルを実装したオブジェクトを設定することで、広告の受信、表示、タップなどのイベントを処理できます。

### `@objc public var rootViewController: UIViewController?`
- **説明**: 広告を表示するためのルートビューコントローラを設定します。

## パブリックメソッド

### `@objc(setLocationId:) public func setLocationId(_ locationId: String)`
- **説明**: 広告枠ID（location id）を設定します。
- **パラメータ**:
  - `locationId`: 広告枠ID

### `@objc(setUserId:) public func setUserId(_ userId: String?)`
- **説明**: ログイン中のユーザーID（user id）を設定します。
- **パラメータ**:
  - `userId`: 設定するユーザーID

### `@objc(setTopMargin:) public func setTopMargin(_ margin: Int)`
- **説明**: 広告表示時の上部マージンを設定します。設定されると、下部マージンはリセットされます。
- **パラメータ**:
  - `margin`: 上部マージンの値

### `@objc(setBottomMargin:) public func setBottomMargin(_ margin: Int)`
- **説明**: 広告表示時の下部マージンを設定します。設定されると、上部マージンはリセットされます。
- **パラメータ**:
  - `margin`: 下部マージンの値

### `@objc(setEnableTestMode:) public func setEnableTestMode(_ isTest: Bool)`
- **説明**: テストモードを有効または無効に設定します。
- **パラメータ**:
  - `isTest`: テストモードを有効にする場合は`true`、無効にする場合は`false`

### `@objc(setTextColor:) public func setTextColor(_ color: UIColor)`
- **説明**: 広告内テキストの色を設定します。
- **パラメータ**:
  - `color`: テキストカラー

### `@objc public func dismiss()`
- **説明**: 広告を非表示にします。非表示にした後、`delegate`を通じてクローズイベントを通知します。

### `@objc public func preload()`
- **説明**: 広告を事前にロードします。非同期タスクで広告リクエストを行います。

### `@objc public func show()`
- **説明**: 事前にロードされた広告を表示します。事前に広告がロードされていない場合は何も行いません。

## 内部クラス

なし

## デリゲートメソッド (プロトコル実装)

### `func arutanaAPIClientReceiveAd(ad: AdResponse.Placement.Ad)`
- **説明**: `ArutanaAPIClientDelegate`プロトコルのメソッドで、広告の受信が成功した際に呼び出されます。受信した広告の情報を設定し、`aratunaMovieReceiveAd`イベントを通知します。

### `func arutanaAPIClientFailedToReceiveAd(code: kArutanaErrorCode)`
- **説明**: `ArutanaAPIClientDelegate`プロトコルのメソッドで、広告の受信に失敗した際に呼び出されます。失敗時の処理を行い、`aratunaMovieFailedToReceiveAd`イベントを通知します。

### `public func safariViewControllerDidFinish(_ controller: SFSafariViewController)`
- **説明**: `SFSafariViewControllerDelegate`プロトコルのメソッドで、Safari View Controllerが閉じられた時に呼び出されます。

### `public func safariViewController(_ controller: SFSafariViewController, initialLoadDidRedirectTo URL: URL)`
- **説明**: Safari View Controllerがリダイレクトされた時に呼び出され、広告の非表示処理を行います。

## 関連プロトコル

### `FloatingVideoViewControllerDelegate`
- **説明**: 動画の開始、終了、クローズ、タップイベントを処理するために必要なメソッドを定義しています。このプロトコルを通じて広告の動作をより詳細に制御します。

### メソッド:
- `func startFullscreen()`
- `func endFullscreen()`
- `func closeAction()`
- `func linkAction()`
- `func videoEnd()`
- `func trackers(event: VideoTrackersEvent)`
