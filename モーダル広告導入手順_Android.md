# はじめに

開発環境として Android Studio を利用し、インストール後の各種設定は準備されていることを前提にした手順となります。

# 導入手順

## 1.SDK をインストールする

[SDKインストール手順_iOS](SDKインストール手順_iOS)を参考に、プロジェクトにSDKを追加してください。

# 2. 広告表示を実装する

## Java

```
import io.dearone.arutana.interstitial.ArutanaInterstitial;
import io.dearone.arutana.interstitial.ArutanaInterstitialListener;
import io.dearone.arutana.sample.interstitial.databinding.ActivityMainBinding;

public class MainActivity extends AppCompatActivity implements ArutanaInterstitialListener {
    private static final String LOGTAG = "MainActivity";

    private ActivityMainBinding binding;
    private ArutanaInterstitial arutanaInterstitial = null;

    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        this.binding = ActivityMainBinding.inflate(getLayoutInflater());
        View view = this.binding.getRoot();
        view.setBackgroundColor(Color.GRAY);
        this.setContentView(view);

        this.arutanaInterstitial = new ArutanaInterstitial(this);


        this.arutanaInterstitial.setLocationId("広告枠ID"); // 管理画面から払い出された広告枠ID
        this.arutanaInterstitial.setUserId("ユーザーID"); // ユーザーID
        this.arutanaInterstitial.setEnableTestMode(true); // テストモードを有効化

        this.binding.btnPreload.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                // 広告リクエスト
                arutanaInterstitial.preload();
            }
        });

        this.binding.btnShow.setOnClickListener(new View.OnClickListener() {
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
        this.arutanaInterstitial.dismiss();
        super.onStop();
    }

    // ArutanaInterstitialListener

    @Override
    public void onCloseInterstitial() {
        Log.d(MainActivity.LOGTAG, "Did close interstitial ads.");
    }

    @Override
    public void onReceiveAd() {
        Log.d(MainActivity.LOGTAG, "Received an ad.");
        this.binding.btnShow.setEnabled(true);
    }

    @Override
    public void onFailedToReceiveAd(ArutanaErrorCode arutanaErrorCode) {
        Log.d(MainActivity.LOGTAG, "Failed to receive an ad.");
        // ネットワーク不通/エラー多発/広告レスポンスなし 以外はリトライしてください
        switch (arutanaErrorCode) {
            case EXCEED_LIMIT:      // エラー多発
            case NEED_CONNECTION:   // ネットワーク不通
            case NO_AD:             // 広告レスポンスなし
                break;
            default:
                if (this.arutanaInterstitial != null) {
                    this.arutanaInterstitial.preload();
                }
                break;
        }
    }

    @Override
    public void onClickAd() {
        Log.d(MainActivity.LOGTAG, "Did click ad.");
    }
}

```

