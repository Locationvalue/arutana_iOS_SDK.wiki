# Android SDK Getting Started / バナー広告

# はじめに

開発環境として Android Studio を利用し、インストール後の各種設定は準備されていることを前提にした手順となります。

### 対応バージョン

Android 8.0 以降(API Level 26)

### 導入の流れ

1\. プロジェクトに SDK を追加します
<br>↓<br>
2\. AndroidManifest.xml を修正します
<br>↓<br>
3\. Google Play Services の設定を行います
<br>↓<br>
4\. 例を参考に広告表示の実装を行います
<br>↓<br>
5\. proguard の設定を行います

# 1. プロジェクトに SDK を追加する

### Gradle を使用する場合

プロジェクトレベルの build.gradle ファイルを開き、allprojects.repositories 配下に以下のステートメントを追加します。

```
allprojects {
    repositories {
        // 以下を追加
        maven { url 'https://MavenリポジトリのURL' }
    }
}
```

アプリレベルの build.gradle ファイルを開き、dependencies 配下に以下のステートメントを追加します。

```
dependencies {
    // 以下を追加
    implementation 'io.dearone.arutana:arutana:+'
}
```

### 手動でインストールする場合

#### ダウンロード

こちらからダウンロードしてください。
ダウンロード(opens new window)
(Downloads > `arutana-x.x.x.aar` )

#### プロジェクトに SDK を追加

1\. File > New > New Module > Import.JAR/.AAR Package を選択する

2\. ダウンロードした `arutana-x.x.x.aar` を選択する

3\. プロジェクトツールウィンドウ（Project ビュー）で、追加したモジュールを選択し、右クリック > `Open Module Settings` を選択する

4\. アプリモジュールを選択し、`Dependencies`タブから「+」ボタンを押し、`Module Dependency`を選択する

5\. `:arutana-x.x.x` を選択する
<br>

# 2. AndroidManifest.xml を修正する

ハードウェアアクセラレーションを有効にしてください。<br>
ハードウェアアクセラレーションを有効にするには、AndroidManifest.xml で”android:hardwareAccelerated“属性の値を true に設定します。 以下設定例です。

```
<application
  android:hardwareAccelerated="true">
    (省略)
</application>
```

<br>

# 3. 広告表示を実装する

広告を配置する View を作成します。以下の例では下部中央を指定しています。<br>
レイアウトサイズは広告のサイズに合わせて設定してください。

```
<FrameLayout
  android:layout_width="320dp"
  android:layout_height="50dp"
  android:layout_alignParentBottom="true"
  android:layout_centerHorizontal="true"
  android:id="@+id/ad_container">
</FrameLayout>
```

## Code {.tabset}

### Kotlin

```
import io.dearone.arutana.Arutana
import io.dearone.arutana.ArutanaConsts
import io.dearone.arutana.ArutanaListener

class MainActivity : AppCompatActivity() {
    companion object {
        private const val TAG = "ArutanaListener"
    }
    private var arutana: Arutana? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        // Arutanaのインスタンスを初期化
        initArutana()
        changeLogText("initArutana()")
    }

    override fun onResume() {
        super.onResume()
        // 広告表示/ローテーション再開
        arutana?.start()
    }

    override fun onPause() {
        super.onPause()
        // ローテーション停止
        arutana?.pause()
    }

    override fun onStop() {
        super.onStop()
        // ローテーション停止
        arutana?.pause()
    }

    override fun onDestroy() {
        super.onDestroy()
        // ローテーション停止
        arutana?.pause()
    }

    /*
    * Arutanaのインスタンスを初期化
    * */
    private fun initArutana() {
        arutana = Arutana(this).apply {
            locationId = "48547" // 管理画面から払い出された広告枠ID(PageID)
            userId = "userid1234" // ユーザーID（MC）
            adListener = AdListener()
            isEnableTestMode = true // リリース時には[必ず]falseにしてください
        }

        // Arutanaに対して、表示したい広告サイズを指定してください
        arutana?.setAdFrameSize(Arutana.AdFrameSize.SP)

        // 表示したい箇所にARTNをaddしてください
        ad_container.addView(arutana)
    }

    private fun changeLogText(text: String) {
        logtext.text = text
    }

    internal inner class AdListener : ArutanaListener() {
        override fun onReceiveAd() {
            Log.d(Companion.TAG, "Received an ad.")
            changeLogText("Received an ad.")
        }

        override fun onFailedToReceiveAd(code: ArutanaConsts.ArutanaErrorCode) {
            Log.d(Companion.TAG, "Failed to receive an ad:$code")
            changeLogText("Failed to receive an ad:$code")
            when (code) {
                ArutanaConsts.ArutanaErrorCode.EXCEED_LIMIT, ArutanaConsts.ArutanaErrorCode.NEED_CONNECTION, ArutanaConsts.ArutanaErrorCode.NO_AD -> {}
                else -> arutana?.start()
            }
        }

        override fun onClickAd() {
            Log.d(Companion.TAG, "Did click ad.")
            changeLogText("Did click ad.")
        }
    }

    private val func = Runnable { finish() }
}
```

### Java

```
import io.dearone.arutana.Arutana;
import io.dearone.arutana.ArutanaConsts;
import io.dearone.arutana.ArutanaListener;

public class MainActivity extends AppCompatActivity {

    private Arutana arutana;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        arutana = new Arutana(this);

        // 管理画面から払い出された広告枠ID
        arutana.setLocationId("48547");

        // ユーザーID（MC）
        arutana.setUserId("userid1234");

        /**
         * 枠サイズ
         * AdFrameSize.SP：320x50, AdFrameSize.Large:320x100,
         * AdFrameSize.Rect:300x250, AdFrameSize.Tablet:728x90,
         * AdFrameSize.Free:自由設定
         */
        arutana.setAdFrameSize(Arutana.AdFrameSize.SP);

        // Listenerの設定
        arutana.setAdListener(new AdListener());

        // 配置
        FrameLayout ad_container = (FrameLayout) findViewById(R.id.ad_container);
        ad_container.addView(arutana);
    }

    @Override
    protected void onResume() {
        super.onResume();
        if (ARTN != null) {
            // 広告表示/ローテーション再開
            arutana.start();
        }
    }

    @Override
    protected void onPause() {
        super.onPause();
        if (arutana != null) {
            // ローテーション停止
            arutana.pause();
        }
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        if (arutana != null) {
            // 広告を破棄する
            arutana.stop();
        }
    }

    class AdListener extends ArutanaListener {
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
                    if (arutana != null) {
                        arutana.start();
                    }
                    break;
            }
        }

        @Override
        public void onClickAd() {
            Log.d(TAG, "Did click ad.");
        }
    }
}
```

## {-}

### 各メソッドの仕様やオプションについて

Android リファレンスをご参照ください。

### Listener について

#### 広告受信

## Code {.tabset}

### Kotlin

```
override fun onFailedToReceiveAd(code: ArutanaConsts.ArutanaErrorCode)
```

### Java

```
public void onFailedToReceiveAd(ArutanaErrorCode code)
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

#### 広告タップ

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

# 5. proguard の設定をする

SDK を導入したアプリを難読化する際は以下の設定値を proguard の設定ファイルに追加してください。

```
-keep public class io.dearone.arutana.** { *; }
-keep public interface io.dearone.arutana.** { *; }
```

### 注意事項

#### 審査完了前の稼働確認について

審査完了前に広告の掲載イメージをご確認頂く際は、以下の ID に置き換えご確認ください。<br>
この ID をセットしたままアプリをリリースしないようご注意ください。

| サイズ  | テスト ID |   配信広告 |
| :------ | :-------: | ---------: |
| 320×50  |   48547   | テスト広告 |
| 320×100 |   48548   | テスト広告 |
| 300×250 |   48549   | テスト広告 |
| 728×90  |   48550   | テスト広告 |

#### #位置情報の扱いについて

詳しくはこちらを御覧ください。「位置情報の扱いについて」
