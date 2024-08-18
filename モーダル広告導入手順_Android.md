# Android SDK インタースティシャル広告

# はじめに

開発環境として Android Studio を利用し、インストール後の各種設定は準備されていることを前提にした手順となります。

### 対応バージョン

Android 8.0 以降(API Level 26)

### 導入の流れ

1\. SDK をダウンロードします
<br>↓<br>
2\. プロジェクトに SDK を追加します
<br>↓<br>
3\. AndroidManifest.xml の設定を行います
<br>↓<br>
4\. Google Play Services の設定を行います
<br>↓<br>
5\. 例を参考に広告表示の実装を行います
<br>↓<br>
6\. proguard の設定を行います
<br>

# 1. SDK をダウンロードする ~ 2. AndroidManifest.xml を修正する

Android SDK Getting Started / バナー広告からご確認ください。

# 3. 広告表示を実装する

## Code {.tabset}

### Kotlin

```
import io.dearone.arutana.ArutanaConsts
import io.dearone.arutana.interstitial.ArutanaInterstitial
import io.dearone.arutana.interstitial.ArutanaInterstitialListener

class MainActivity : AppCompatActivity() {
    companion object {
        private const val TAG = "ArutanaInterstitialListener"
    }
    private var arutanaInterstitial: ArutanaInterstitial? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        arutanaInterstitial = ArutanaInterstitial(this)

        // 管理画面から払い出された広告枠ID
        arutanaInterstitial?.setLocationId("48549")

        // ユーザーID（MC）
        arutanaInterstitial?.setUserId("userid1234")

        // Listenerの設定
        arutanaInterstitial?.setAdListener(AdListener())

        initButton()
    }

    override fun onResume() {
        super.onResume()
    }

    override fun onPause() {
        super.onPause()
    }

    override fun onStop() {
        // 広告非表示
        arutanaInterstitial?.dismiss()
        super.onStop()
    }

    override fun onDestroy() {
        super.onDestroy()
    }

    private fun initButton() {
        loadButton.isEnabled = true
        showButton.isEnabled = false

        loadButton.setOnClickListener(View.OnClickListener
        {
            // 広告リクエスト
            arutanaInterstitial?.preload()
            showButton.isEnabled = false
        })

        showButton.setOnClickListener(View.OnClickListener
        {
            // 広告表示
            arutanaInterstitial?.show()
            showButton.isEnabled = false
        })
    }

    internal inner class AdListener : ArutanaInterstitialListener() {
        override fun onReceiveAd() {
            Log.d(Companion.TAG, "Received an ad.")
            showButton.isEnabled = true
        }

        override fun onFailedToReceiveAd(code: ArutanaConsts.ArutanaErrorCode) {
            Log.d(Companion.TAG, "Failed to receive an ad:$code")
            when (code) {
                // ネットワーク不通/エラー多発/広告レスポンスなし 以外はリトライしてください
                ArutanaConsts.ArutanaErrorCode.EXCEED_LIMIT, ArutanaConsts.ArutanaErrorCode.NEED_CONNECTION, ArutanaConsts.ArutanaErrorCode.NO_AD -> {}
                else -> arutanaInterstitial?.preload()
            }
        }

        override fun onClickAd() {
            Log.d(Companion.TAG, "Did click ad.")
        }

        override fun onCloseInterstitial() {
            Log.d(Companion.TAG, "Did close interstitial ads.")
        }

    }

    private val func = Runnable {
        arutanaInterstitial?.dismiss()
        finish()
    }
}
```

### Java

```
import io.dearone.arutana.ArutanaConsts;
import io.dearone.arutana.interstitial.ArutanaInterstitial;
import io.dearone.arutana.interstitial.ArutanaInterstitialListener;

public class MainActivity extends AppCompatActivity {

    private ArutanaInterstitial arutanaInterstitial = null;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        arutanaInterstitial = new ArutanaInterstitial(this);

        // 管理画面から払い出された広告枠ID
        arutanaInterstitial.setLocationId("48549");

        // ユーザーID（MC）
        arutanaInterstitial.setUserId("userid1234")

        // Listenerの設定
        arutanaInterstitial.setAdListener(new AdListener());

        findViewById(R.id.btn_preload).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                // 広告リクエスト
                arutanaInterstitial.preload();
            }
        });

        findViewById(R.id.btn_show).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                // 広告表示
                arutanaInterstitial.show();
            }
        });
    }

    @Override
    protected void onStop() {
        // 広告非表示
        arutanaInterstitial.dismiss();
        super.onStop();
    }

    class AdListener extends ArutanaInterstitialListener {
        private static final String TAG = "ArutanaListener";

        @Override
        public void onReceiveAd() {
            Log.d(TAG, "Received an ad.");
        }

        @Override
        public void onFailedToReceiveAd(ArutanaConsts.ArutanaErrorCode code) {
            Log.d(TAG, "Failed to receive an ad.");
            // ネットワーク不通/エラー多発/広告レスポンスなし 以外はリトライしてください
            switch (code) {
                case EXCEED_LIMIT:      // エラー多発
                case NEED_CONNECTION:   // ネットワーク不通
                case NO_AD:             // 広告レスポンスなし
                    break;
                default:
                    if (arutanaInterstitial != null) {
                        arutanaInterstitial.preload();
                    }
                    break;
            }
        }

        @Override
        public void onClickAd() {
            Log.d(TAG, "Did click ad.");
        }

        @Override
        public void onCloseInterstitial() {
            Log.d(TAG, "Did close interstitial ads.");
        }
    }
}
```

## {-}

### 各メソッドの仕様やオプションについて

Android リファレンスをご参照ください。

### Listener について

### 広告受信

## Code {.tabset}

### Kotlin

```
override fun onReceiveAd()
```

### Java

```
public void onReceiveAd()
```

## {-}

SDK からの広告リクエストが成功したタイミングで呼び出されます。<br>
また、ローテーションによる広告取得成功の際にも呼び出されます。

### 広告受信失敗

## Code {.tabset}

### Kotlin

```
override fun onFailedToReceiveAd(code: ARTNConsts.ARTNErrorCode)
```

### Java

```
public void onFailedToReceiveAd(ARTNErrorCode code)
```

## {-}

SDK からの広告リクエストが失敗した場合に呼び出されます。

エラーコードは下記の通りです。

- UNKNOWN……不明なエラーが発生しました。
- COMMUNICATION_ERROR……アドサーバー間通信/連携しているアドネットワーク SDK との接続等でエラーが発生しました。
- RECEIVED_FILLER……白板検知されました。
- NO_AD……接続先アドネットワークすべて広告在庫切れが返却されました。
- NEED_CONNECTION……デバイスがネットワークに接続されていません。
- EXCEED_LIMIT……エラー回数が上限に達しました。
- TEMPLATE_FAILED……サイズ指定の誤りなどの要因により広告の形成に失敗しました。

### 広告タップ

## Code {.tabset}

### Kotlin

```
override fun onClickAd()
```

### Java

```
public void onClickAd()
```

## {-}

広告がタップされた際に呼び出されます。<br>
（ブラウザやストア起動の成否は問いません）

### 広告表示終了

## Code {.tabset}

### Kotlin

```
override fun onCloseInterstitial()
```

### Java

```
public void onCloseInterstitial()
```

## {-}

広告を閉じたタイミングで呼び出されます。

# 4. proguard の設定をする

Android SDK Getting Started / バナー広告からご確認ください。

### 審査完了前の稼働確認について

審査完了前に広告の掲載イメージをご確認頂く際は、以下の ID に置き換えご確認ください。<br>
この ID をセットしたままアプリをリリースしないようご注意ください。

| サイズ               | テスト ID |   配信広告 |
| :------------------- | :-------: | ---------: |
| インタースティシャル |   48549   | テスト広告 |
