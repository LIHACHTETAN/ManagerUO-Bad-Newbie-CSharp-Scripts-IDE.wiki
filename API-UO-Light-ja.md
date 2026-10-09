# UO.Light

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

クライアントの全体的な照明をローカルに設定します。

## 正確な構文

```text
UO.Light() -> Unit
UO.Light(value:Any) -> Unit
```

## パラメーター

- `value` — オプションの整数: 0..30、この範囲に制限されます。引数のない形式では 0 を使用します。これは読み取りではなく書き込みです。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- ExecuteLegacyManualAlias は Arg(0) を渡します。ここで、欠落している引数は 0 です。 SetLight は、Light.Overall と Light.RealOverall に byte の制限値を割り当てます。
- 他のプレイヤーの照明を変更せず、サーバーに要求しません。次のライティング サーバー パッケージで値を置き換えることができます。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteLegacyManualAlias

クライアントの全体的な照明をローカルに設定します。

ExecuteLegacyManualAlias は Arg(0) を渡します。ここで、欠落している引数は 0 です。 SetLight は、Light.Overall と Light.RealOverall に byte の制限値を割り当てます。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. SetLight

ExecuteLegacyManualAlias は Arg(0) を渡します。ここで、欠落している引数は 0 です。 SetLight は、Light.Overall と Light.RealOverall に byte の制限値を割り当てます。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `SetLight`.

他のプレイヤーの照明を変更せず、サーバーに要求しません。次のライティング サーバー パッケージで値を置き換えることができます。


## 使用例

### 直接電話

```vb
# 直接電話
#
# クライアントの全体的な照明をローカルに設定します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # クライアントの全体的な照明をローカルに設定します。

    # クライアントの全体的な照明をローカルに設定します。
    UO.Light()
End Sub
```

**パラメーターと実行の説明:**

- クライアントの全体的な照明をローカルに設定します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# クライアントの全体的な照明をローカルに設定します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ExecuteLegacyManualAlias は Arg(0) を渡します。ここで、欠落している引数は 0 です。 SetLight
    # Light.Overall および Light.RealOverall に制限値 byte を割り当てます。

    # ExecuteLegacyManualAlias は Arg(0) を渡します。ここで、欠落している引数は 0 です。 SetLight は、Light.Overall と Light.RealOverall に byte の制限値を割り当てます。
    UO.Light(15)
End Sub
```

**パラメーターと実行の説明:**

- ExecuteLegacyManualAlias は Arg(0) を渡します。ここで、欠落している引数は 0 です。 SetLight は、Light.Overall と Light.RealOverall に byte の制限値を割り当てます。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# クライアントの全体的な照明をローカルに設定します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 他のプレイヤーの照明を変更せず、サーバーに要求しません。次のサーバー
    # 照明パッケージは値を置き換えることができます。

    # 他のプレイヤーの照明を変更せず、サーバーに要求しません。次のライティング サーバー パッケージで値を置き換えることができます。
    UO.Light(99)
    UO.Print("Light clamped to 30")
End Sub
```

**パラメーターと実行の説明:**

- 他のプレイヤーの照明を変更せず、サーバーに要求しません。次のライティング サーバー パッケージで値を置き換えることができます。

---

[ru](API-UO-Light) · [en](API-UO-Light-en) · [uk](API-UO-Light-uk) · [de](API-UO-Light-de) · [fr](API-UO-Light-fr) · [it](API-UO-Light-it) · [es](API-UO-Light-es) · [zh-tw](API-UO-Light-zh-tw) · [ja](API-UO-Light-ja) · [ko](API-UO-Light-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
