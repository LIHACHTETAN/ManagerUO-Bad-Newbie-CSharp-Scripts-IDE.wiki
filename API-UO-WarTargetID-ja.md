# UO.WarTargetID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

最後の攻撃ターゲットのserialを読み取ります。

## 正確な構文

```text
UO.WarTargetID() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Integer — serial を保存しました。 0 は、serial がインストールされていないことを意味します。これはBooleanでもgraphic/typeでもありません。ゼロ以外の ID はもう世界に存在しない可能性があります。

## 動作

- フィールドソース: bridge.LastAttack。このコマンドはオブジェクトを選択、使用、または攻撃しません。
- 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

最後の攻撃ターゲットのserialを読み取ります。

Integer — serial を保存しました。 0 は、serial がインストールされていないことを意味します。これはBooleanでもgraphic/typeでもありません。ゼロ以外の ID はもう世界に存在しない可能性があります。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 最後の攻撃ターゲットのserialを読み取ります。
#
# Integer — serial を保存しました。 0 は、serial がインストールされていないことを意味します。これはBooleanではなく、
# graphic/type;ゼロ以外の ID はもう世界に存在しない可能性があります。

Sub Main()
    # 最後の攻撃ターゲットのserialを読み取ります。

    # 最後の攻撃ターゲットのserialを読み取ります。
    Dim id = UO.WarTargetID()
    UO.Print(Hex(id))
End Sub
```

**パラメーターと実行の説明:**

- 最後の攻撃ターゲットのserialを読み取ります。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 最後の攻撃ターゲットのserialを読み取ります。
#
# Integer — serial を保存しました。 0 は、serial がインストールされていないことを意味します。これはBooleanではなく、
# graphic/type;ゼロ以外の ID はもう世界に存在しない可能性があります。

Sub Main()
    # フィールドソース: bridge.LastAttack。このコマンドはオブジェクトを選択、使用、または攻撃しません。

    # フィールドソース: bridge.LastAttack。このコマンドはオブジェクトを選択、使用、または攻撃しません。
    Dim id = UO.WarTargetID()
    If id <> 0 And UO.Exists(id) Then
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**パラメーターと実行の説明:**

- フィールドソース: bridge.LastAttack。このコマンドはオブジェクトを選択、使用、または攻撃しません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 最後の攻撃ターゲットのserialを読み取ります。
#
# Integer — serial を保存しました。 0 は、serial がインストールされていないことを意味します。これはBooleanではなく、
# graphic/type;ゼロ以外の ID はもう世界に存在しない可能性があります。

Sub Main()
    # 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。別々の
    # 測定値ではさまざまな状態がわかります。

    # 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。
    Dim before = UO.WarTargetID()
    UO.Wait(500)
    Dim after = UO.WarTargetID()
    UO.Print(before = after)
End Sub
```

**パラメーターと実行の説明:**

- 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

---

[ru](API-UO-WarTargetID) · [en](API-UO-WarTargetID-en) · [uk](API-UO-WarTargetID-uk) · [de](API-UO-WarTargetID-de) · [fr](API-UO-WarTargetID-fr) · [it](API-UO-WarTargetID-it) · [es](API-UO-WarTargetID-es) · [zh-tw](API-UO-WarTargetID-zh-tw) · [ja](API-UO-WarTargetID-ja) · [ko](API-UO-WarTargetID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
