# Delegate について

## 広告受信

SDK からの広告リクエストが成功したタイミングで呼び出されます。

### Swift

```
func arutanaManagerViewControllerReceiveAd(_ arutanaManagerViewController: ArutanaManagerViewController)
```

## Objective-C

```
- (void)ArutanaManagerViewControllerReceiveAd:(ArutanaManagerViewController *)arutanaManagerViewController
```


## 広告受信失敗

広告読込みが失敗した際に呼び出されます。

- kArutanaErrorCodeUnknown……不明なエラーが発生しました。
- kArutanaErrorCodeCommunicationError……アドサーバー間通信/連携しているアドネットワーク SDK との接続等でエラーが発生しました。
- kArutanaErrorCodeReceivedFiller……白板検知されました。
- kArutanaErrorCodeNoAd……接続先アドネットワークすべて広告在庫切れが返却されました。
- kArutanaErrorCodeNeedConnection……デバイスがネットワークに接続されていません。
- kArutanaErrorCodeExceedLimit……エラー回数が上限に達しました。
- kArutanaErrorCodeTemplateFailed……サイズ指定の誤りなどの要因により広告の形成に失敗しました。

### Swift

```
func arutanaManagerViewControllerFailed(toReceiveAd arutanaManagerViewController: ArutanaManagerViewController, code: kArutanaErrorCode)
```

### Objective-C

```
- (void)ArutanaManagerViewControllerFailedToReceiveAd:(ArutanaManagerViewController *)arutanaManagerViewController code:(kArutanaErrorCode)code
```

## 広告タップ

広告がタップされた際に呼び出されます。
（ブラウザやストア起動の成否は問いません）

### Swift

```
func arutanaManagerViewControllerDidTapAd(_ arutanaManagerViewController: ArutanaManagerViewController)
```

### Objective-C

```
- (void)ArutanaManagerViewControllerDidTapAd:(ArutanaManagerViewController *)arutanaManagerViewController
```

## 広告表示終了

広告を閉じたタイミングで呼び出されます。<br>
アプリ内で複数の UIWindow インスタンスが解放されず残っている場合、このタイミングで表示を整理する必要があります。

### Swift

```
func arutanaInterstitialClose()
```

### Objective-C

```
- (void)ArutanaInterstitialClose
```
