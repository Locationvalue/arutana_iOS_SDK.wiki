# はじめに

開発環境に Xcode を使用することを前提とします。

# 対応バージョン

- Xcode 13.0 以降
- iOS 13.0 以降


# 導入手順

## 1.SDK をダウンロードする

### CocoaPods を使用する

1. 次の行をプロジェクトの Podfile に追加します。

```bash
pod 'Arutana', git: 'https://github.com/Locationvalue/arutana_iOS_SDK'
```

2. コンソールにて `pod install` を実行します。

### 手動でインストールする

1. [こちらのリンクよりSDKのファイルをダウンロードします](https://github.com/Locationvalue/arutana_iOS_SDK/raw/main/Arutana.xcframework.zip)。
2. ダウンロードした ZIP ファイルを解凍します。 `Arutana.xcframework` ディレクトリが存在することを確認します。
3. `Arutana.xcframework` ディレクトリを、XCodeのプロジェクトに追加します。XCodeのプロジェクトナビゲータの任意の場所にドラッグ&ドロップするか、右クリック > Add Files to ... を選択し、"Copy items if needed"にチェックがついていることを確認して、Finish を押します。
4. リンクした Arutana.xcframework の Embed を選択します。インストールする Arutana SDK により、設定値の指定が異なります。誤った指定をおこなっている場合、ケースによってはアプリ起動時にクラッシュが発生いたしますので、必ずご確認ください。
    1. Xcode のプロジェクト設定画面を開いてください
    2. 該当のアプリのターゲットを選択してください
    3. General タブを選択し、Frameworks, Libraries, and Embedded Content までスクロールしてください
    4. リンクしている Arutana.xcframework の Embed を Embed & Sign を選択し、ビルドをおこなってください