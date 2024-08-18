# はじめに

開発環境として Android Studio を利用し、インストール後の各種設定は準備されていることを前提にした手順となります。

# 対応バージョン

Android 8.0 以降(API Level 26)

# 導入の流れ

## 1. プロジェクトに SDK を追加する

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

[こちらからダウンロードしてください](arutana-x.x.x.aar)。

#### プロジェクトに SDK を追加

1. File > New > New Module > Import.JAR/.AAR Package を選択する
2. ダウンロードした `arutana-x.x.x.aar` を選択する
3. プロジェクトツールウィンドウ（Project ビュー）で、追加したモジュールを選択し、右クリック > `Open Module Settings` を選択する
4. アプリモジュールを選択し、`Dependencies`タブから「+」ボタンを押し、`Module Dependency`を選択する
5. `:arutana-x.x.x` を選択する

# 2. AndroidManifest.xml を修正する

ハードウェアアクセラレーションを有効にしてください。
ハードウェアアクセラレーションを有効にするには、AndroidManifest.xml で”android:hardwareAccelerated“属性の値を true に設定します。
以下設定例です。

```
<application
  android:hardwareAccelerated="true">
    (省略)
</application>
```

