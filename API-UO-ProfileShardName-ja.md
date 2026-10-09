# UO.ProfileShardName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

シャード名を読み取ります。

## 正確な構文

```text
UO.ProfileShardName() -> Any
```

## パラメーター

引数はありません。

## 戻り値

String — bridge.ShardName フィールドのテキスト。利用可能なデータがない場合は、空の文字列が可能です。これは接続の兆候ではなく、ID という数値でもありません。

## 動作

- ExecuteClientApiCompatibility は、プロファイルまたはサーバーの選択を変更せずに、bridge.ShardName を返します。
- 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

シャード名を読み取ります。

String — bridge.ShardName フィールドのテキスト。利用可能なデータがない場合は、空の文字列が可能です。これは接続の兆候ではなく、ID という数値でもありません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。


## 使用例

### 直接電話

```vb
# 直接電話
#
# シャード名を読み取ります。
#
# String — bridge.ShardName フィールドのテキスト。利用可能なデータがない場合は、空の文字列が可能です。これはそうではありません
# 数値 ID ではなく、接続記号です。

Sub Main()
    # シャード名を読み取ります。

    # シャード名を読み取ります。
    Dim value = UO.ProfileShardName()
    UO.Print(value)
End Sub
```

**パラメーターと実行の説明:**

- シャード名を読み取ります。

### 明示的なオプション

```vb
# 明示的なオプション
#
# シャード名を読み取ります。
#
# String — bridge.ShardName フィールドのテキスト。利用可能なデータがない場合は、空の文字列が可能です。これはそうではありません
# 数値 ID ではなく、接続記号です。

Sub Main()
    # ExecuteClientApiCompatibility は、プロファイルの選択を変更せずに bridge.ShardName を返します。
    # サーバー。

    # ExecuteClientApiCompatibility は、プロファイルまたはサーバーの選択を変更せずに、bridge.ShardName を返します。
    Dim value = UO.ProfileShardName()
    If Len(value) > 0 Then
        UO.TextPrint(value)
    End If
End Sub
```

**パラメーターと実行の説明:**

- ExecuteClientApiCompatibility は、プロファイルまたはサーバーの選択を変更せずに、bridge.ShardName を返します。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# シャード名を読み取ります。
#
# String — bridge.ShardName フィールドのテキスト。利用可能なデータがない場合は、空の文字列が可能です。これはそうではありません
# 数値 ID ではなく、接続記号です。

Sub Main()
    # 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。別々の
    # 測定値ではさまざまな状態がわかります。

    # 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。
    Dim before = UO.ProfileShardName()
    UO.Wait(500)
    Dim after = UO.ProfileShardName()
    UO.Print(before = after)
End Sub
```

**パラメーターと実行の説明:**

- 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

---

[ru](API-UO-ProfileShardName) · [en](API-UO-ProfileShardName-en) · [uk](API-UO-ProfileShardName-uk) · [de](API-UO-ProfileShardName-de) · [fr](API-UO-ProfileShardName-fr) · [it](API-UO-ProfileShardName-it) · [es](API-UO-ProfileShardName-es) · [zh-tw](API-UO-ProfileShardName-zh-tw) · [ja](API-UO-ProfileShardName-ja) · [ko](API-UO-ProfileShardName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
