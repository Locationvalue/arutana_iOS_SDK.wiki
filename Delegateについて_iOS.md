# Delegate について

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
