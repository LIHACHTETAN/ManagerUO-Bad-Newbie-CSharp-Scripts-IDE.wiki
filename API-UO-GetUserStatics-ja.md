# UO.GetUserStatics

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

state.UserStaticsと読みます。

## 正確な構文

```text
UO.GetUserStatics() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Array 行 [id、serializedText]、id でソート。各id - Integer、serializedText - String;空の辞書は空の配列を返します。

## 動作

- state.UserStaticsを読み取ります。幾何学的表記は "graphic|x|y|z|hue|map" として保存されます。古い AddUserStatic テキスト エントリの形式は異なる場合があります。これらはローカル ユーザー エントリであり、すべての静的マップではありません。
- 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。
- 通常のクライアント host では、この状態データは manager.GetPersistentState から取得し、同じ世界・プロファイルのスクリプト、チャット、マクロで共有します。単一スクリプト専用ではありません。別プロセスや明示的に独立した InjectionRuntimeState は別状態です。プロファイルの読み込み・消去で置き換わり、保存した serial は現在の世界で確認が必要です。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. GetUserStatics

state.UserStaticsと読みます。

Array 行 [id、serializedText]、id でソート。各id - Integer、serializedText - String;空の辞書は空の配列を返します。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetUserStatics`.

現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。


## 使用例

### 直接電話

```vb
# 直接電話
#
# state.UserStaticsと読みます。
#
# Array 行 [id、serializedText]、id でソート。各id～Integer、serializedText～
# String;空の辞書は空の配列を返します。

Sub Main()
    # state.UserStaticsと読みます。

    # state.UserStaticsと読みます。
    Dim records = UO.GetUserStatics()
    UO.Print(UO.GetArrayLength(records))
End Sub
```

**パラメーターと実行の説明:**

- state.UserStaticsと読みます。

### 明示的なオプション

```vb
# 明示的なオプション
#
# state.UserStaticsと読みます。
#
# Array 行 [id、serializedText]、id でソート。各id～Integer、serializedText～
# String;空の辞書は空の配列を返します。

Sub Main()
    # state.UserStaticsを読み取ります。幾何学的表記は "graphic|x|y|z|hue|map" として保存されます。古い
    # AddUserStatic テキスト エントリの形式は異なる場合があります。これらはローカル ユーザーです
    # すべての静的マップではなく、レコードです。

    # state.UserStaticsを読み取ります。幾何学的表記は "graphic|x|y|z|hue|map" として保存されます。古い AddUserStatic テキスト エントリの形式は異なる場合があります。これらはローカル ユーザー エントリであり、すべての静的マップではありません。
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        UO.Print(records[0][0])
        UO.Print(records[0][1])
    End If
End Sub
```

**パラメーターと実行の説明:**

- state.UserStaticsを読み取ります。幾何学的表記は "graphic|x|y|z|hue|map" として保存されます。古い AddUserStatic テキスト エントリの形式は異なる場合があります。これらはローカル ユーザー エントリであり、すべての静的マップではありません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# state.UserStaticsと読みます。
#
# Array 行 [id、serializedText]、id でソート。各id～Integer、serializedText～
# String;空の辞書は空の配列を返します。

Sub Main()
    # 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。別々の
    # 測定値ではさまざまな状態がわかります。

    # 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。
    Dim before = UO.GetUserStatics()
    UO.Wait(500)
    Dim after = UO.GetUserStatics()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**パラメーターと実行の説明:**

- 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

---

[ru](API-UO-GetUserStatics) · [en](API-UO-GetUserStatics-en) · [uk](API-UO-GetUserStatics-uk) · [de](API-UO-GetUserStatics-de) · [fr](API-UO-GetUserStatics-fr) · [it](API-UO-GetUserStatics-it) · [es](API-UO-GetUserStatics-es) · [zh-tw](API-UO-GetUserStatics-zh-tw) · [ja](API-UO-GetUserStatics-ja) · [ko](API-UO-GetUserStatics-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
