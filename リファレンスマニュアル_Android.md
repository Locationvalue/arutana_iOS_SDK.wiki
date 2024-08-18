# Arutana

FrameLayout<br>
└ Arutana

### Constructors

#### Arutana(Context ct)

```
public Arutana(Context ct)
```

コンストラクタ

#### Parameters

- ct

広告を表示する画面の Activity

### Methods

#### getLocationId()

```
public String getLocationId()
```

広告枠 ID を取得します。

#### setLocationId()

```
public void setLocationId(String locationId)
```

広告枠 ID を設定します。

#### setUserId()

```
public void setUserId(String userId)
```

ユーザー ID（MC） を設定します。

#### Parameters

- userId

ユーザー ID（MC）

#### isEnableTestMode()

```
public boolean isEnableTestMode()
```

テストモードかどうかを取得します。

#### Return

テストモードの状態

#### setEnableTestMode(boolean enableTestMode)

```
public void setEnableTestMode(boolean enableTestMode)
```

テストモードを有効にします。
テストモードのままリリースしないようご注意ください。
配信する広告によっては収益発生のない場合があります。

#### Parameters

- enableTestMode

有効にする場合は true

#### getAdListener()

```
public ArutanaListener getAdListener()
```

Listener を取得します。

#### Return

ArutanaListener

#### setAdListener(ArutanaListener listener)

```
public void setAdListener(ArutanaListener listener)
```

Listener を設定します。

#### Parameters

- listener

ArutanaListener

#### setAdBackGroundColor(int color)

```
public void setAdBackGroundColor(int color)
```

背景色を指定します。

#### Parameters

- color

Color クラスの定数

#### setPreLoad(boolean preLoad)

```
public void setPreLoad(boolean preLoad)
```

広告のプレロードを設定すると、広告の切り替えのタイミングより前にロードしておくことで、<br>
瞬時に広告の切り替えが行われるようにします。

#### Parameters

- preLoad

有効にする場合は true

#### setAdFrameSize(AdFrameSize adFrameSize)

```
public void setAdFrameSize(AdFrameSize adFrameSize)
```

広告のサイズを指定します。

#### Parameters

- adFrameSize

広告枠サイズ

AdFrameSize の定数(SP/TABLET/LARGE/RECT)のいずれかを指定頂けます。<br>
管理画面で設定した広告枠の設定に合わせてご選択ください。

```
arutana.setAdFrameSize(AdFrameSize.SP);
```

FREE を指定することで上記以外のサイズにすることも可能です。
その場合はサイズ指定(横幅,縦幅)が必要となります。

```
arutana.setAdFrameSize(AdFrameSize.FREE.setSize(57, 57));
```

個数指定アイコンの場合のサイズは下記の通りです。

テキストあり：横幅 80 × 個数 ／ 縦幅 80
テキストなし：横幅 57 × 個数 ／ 縦幅 57

#### setAdScale(double scale)

```
public void setAdScale(double scale)
```

広告の表示倍率を指定します。

#### Parameters

- scale

表示倍率

adFrameSize とセットでご使用ください。
adFrameSize は表示領域、adScale は広告自体のサイズの指定となります。

例：横 320× 縦 50 の広告を 2.0 倍に拡大

```
arutana.setAdFrameSize(AdFrameSize.FREE.setSize(640, 100));
arutana.setAdScale(2.0);
```

#### setReloadWithVisibilityChanged(boolean reloadWithVisibilityChanged)

```
public void setReloadWithVisibilityChanged(boolean reloadWithVisibilityChanged)
```

アプリ画面が切り替わるタイミングで stop()と start()を自動で行うかどうかを指定します。

#### Parameters

- reloadWithVisibilityChanged

自動:true 手動:false

これを false にした場合は適切なタイミング（通常は onResume/onPause）での`start()`/`pause()`の呼び出しが必須となります。
また、Arutana インスタンス生成時も`start()`の呼び出しが必要になります。

#### start()

```
public void start()
```

広告のロードを開始します。

#### stop()

```
public void stop()
```

各動作中の処理を停止します。
インスタンス、または Activity が破棄されるタイミングで必ず呼び出してください。

#### pause()

```
public void pause()
```

広告のローテーションを停止します。

#### resumeRefreshTimer()

```
public void resumeRefreshTimer()
```

広告のローテーションを再開します。

<br>
<br>

# ArutanaListener

### Constructors

#### ArutanaListener()

```
public ArutanaListener()
```

コンストラクタ

### Methods

#### onReceiveAd()

```
abstract public void onReceiveAd()
```

広告の取得が成功した場合に呼び出されます。

#### onFailedToReceiveAd(ArutanaErrorCode code)

```
public void onFailedToReceiveAd(ArutanaErrorCode code)
```

広告の取得が失敗した場合に呼び出されます。

#### Parameters

- code

エラーコード

#### onClickAd()

```
public void onClickAd()
```

広告タップ時に呼び出されます。

# ArutanaInterstitial

View<br>
└ ArutanaInterstitial

### Constructors

#### ArutanaInterstitial(Context ct)

```
public ArutanaInterstitial(Context ct)
```

コンストラクタ

#### Parameters

- ct

広告を表示する画面の Activity

### Methods

##### setLocationId(String locationId)

```
public void setLocationId(String locationId)
```

広告枠 ID を設定します。

#### Parameters

- locationId

広告枠 ID

#### setActivity(Context ct)

```
public void setActivity(Context ct)
```

広告を表示する画面の Activity を設定します。

#### Parameters

- ct

広告を表示する画面の Activity

#### setAdListener(ArutanaInterstitialListener listener)

```
public void setAdListener(ArutanaInterstitialListener listener)
```

Listener を設定します。

#### Parameters

- listener

ArutanaInterstitialListener

#### setSpan(int span)

```
public void setSpan(int span)
```

広告のリロード間隔を設定します。

#### Parameters

- span

表示回数

たとえば`span`に"2"を指定した場合、3 回に 1 回広告のロードが行われます。

#### setSpan(int span, boolean isPercentage)

```
public void setSpan(int span, boolean isPercentage)
```

広告のリロード間隔を設定します。

#### Parameters

- span

表示確率

- isPercentage

パーセンテージで`span`を指定する場合は true

たとえば span : "50"、isPercentage : "YES"を指定した場合、50%の確率で広告のロードが行われます。

#### setEnableTestMode(boolean enableTestMode)

```
public void setEnableTestMode(boolean enableTestMode)
```

テストモードを有効にします。
テストモードのままリリースしないようご注意ください。
配信する広告によっては収益発生のない場合があります。

#### Parameters

- enableTestMode

有効の場合は true

#### preload()

```
public void preload()
```

広告のロードを開始します。

#### show()

```
public boolean show()
```

広告の表示を行います。

#### Return

表示が行われた場合は true、行われなかった場合は false を返します

#### dismiss()

```
public void dismiss()
```

広告表示をキャンセルします。

# ArutanaInterstitialListener

ArutanaListener<br>
└ ArutanaInterstitialListener

### Methods

#### onCloseInterstitial

```
abstract public void onCloseInterstitial()
```

インタースティシャル広告を閉じた際に呼び出されます。

# AdFrameSize

広告サイズ

- SP (320×50)
- TABLET (728×90)
- LARGE (320×100)
- RECT (300×250)
- FREE

### Methods

#### getWidth()

```
public int getWidth()
```

幅を取得します。

- Return
  幅

#### getHeight()

```
public int getHeight()
```

高さを取得します。

#### Return

高さ

#### setSize(int width, int height)

```
public AdFrameSize setSize(int width, int height)
```

広告サイズを設定します。FREE の場合のみ有効です。

#### Parameters

- width

幅

- height

高さ

#### Return

AdFrameSize

# ARTNErrorCode

エラーコード

- UNKNOWN……不明なエラーが発生しました。
- COMMUNICATION_ERROR……アドサーバー間通信/連携しているアドネットワーク SDK との接続等でエラーが発生しました。
- RECEIVED_FILLER……白板検知されました。
- NO_AD……接続先アドネットワークすべて広告在庫切れが返却されました。
- NEED_CONNECTION……デバイスがネットワークに接続されていません。
- EXCEED_LIMIT……エラー回数が上限に達しました。
- TEMPLATE_FAILED……サイズ指定の誤りなどの要因により広告の形成に失敗しました。
