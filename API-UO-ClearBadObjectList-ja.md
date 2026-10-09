# UO.ClearBadObjectList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

現在の runtime の SetBadObject によって追加されたすべての type/hue/radius ルールを削除します。

## 正確な構文

```text
UO.ClearBadObjectList() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 戻り値はありません。別の回線で電話してください。これは true/false ではなく、ステップ数でもありません。

## 動作

- パラメータはありません。リストが空のときに再度呼び出しても安全です。
- SetBadLocation を掃除したり、自然の障害物を除去したりしません。新しい移動またはパスの要求では、クリアされたリストが使用されます。以前に開始されたルートは、独自のスナップショットを保存します。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

現在の runtime の SetBadObject によって追加されたすべての type/hue/radius ルールを削除します。 `BadObjects` のステータスが読み取られるか変更されます。パラメータはありません。リストが空のときに再度呼び出しても安全です。 SetBadLocation を掃除したり、自然の障害物を除去したりしません。新しい移動またはパスの要求では、クリアされたリストが使用されます。以前に開始されたルートは、独自のスナップショットを保存します。

```csharp
case "clearbadobjectlist": state.BadObjects.Clear(); return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

外部コマンドの結果: Unit - 戻り値なし。別の回線で電話してください。これは true/false ではなく、ステップ数でもありません。


## 使用例

### アイテムルールのリセット

```vb
# アイテムルールのリセット
#
# 現在の runtime の SetBadObject によって追加されたすべての type/hue/radius ルールを削除します。
#
# Unit - 戻り値はありません。別の回線で電話してください。これは true/false ではなく、ステップ数でもありません。

SUB Main()
    # 引数はありません。通話は別の回線に記録されます。
    # 結果 true/false はなく、削除されたルールの数もありません。

    # 引数はありません。通話は別の回線に記録されます。
    UO.ClearBadObjectList()
END SUB
```

**パラメーターと実行の説明:**

- 引数はありません。通話は別の回線に記録されます。
- 結果 true/false はなく、削除されたルールの数もありません。

### ルールセットの置換

```vb
# ルールセットの置換
#
# 現在の runtime の SetBadObject によって追加されたすべての type/hue/radius ルールを削除します。
#
# Unit - 戻り値はありません。別の回線で電話してください。これは true/false ではなく、ステップ数でもありません。

SUB Main()
    # クリア後は任意の色のtype=0x398Cのみ追加されます。
    # Radius=2 は、次のルートで適切なアイテムの周囲の四角形 5×5 を削除します。

    # クリア後は任意の色のtype=0x398Cのみ追加されます。
    UO.ClearBadObjectList()
    UO.SetBadObject(0x398C, -1, 2)
END SUB
```

**パラメーターと実行の説明:**

- クリア後は任意の色のtype=0x398Cのみ追加されます。
- Radius=2 は、次のルートで適切なアイテムの周囲の四角形 5×5 を削除します。

### アプリケーション制限を完全にリセットした後、パスを再計算します

```vb
# アプリケーション制限を完全にリセットした後、パスを再計算します
#
# 現在の runtime の SetBadObject によって追加されたすべての type/hue/radius ルールを削除します。
#
# Unit - 戻り値はありません。別の回線で電話してください。これは true/false ではなく、ステップ数でもありません。

SUB Main()
    # 2 つのリストは独立しています。両方のコマンドを呼び出して両方をリセットします。
    # 東の 3 つの正方形はターゲットの例です。マップの通行可能性、高度、探索限界は維持されます。空の配列も有効な結果です。

    # 2 つのリストは独立しています。両方のコマンドを呼び出して両方をリセットします。
    UO.ClearBadObjectList()
    UO.ClearBadLocationList()
    VAR path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), TRUE, 0)
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**パラメーターと実行の説明:**

- 2 つのリストは独立しています。両方のコマンドを呼び出して両方をリセットします。
- 東の 3 つの正方形はターゲットの例です。マップの通行可能性、高度、探索限界は維持されます。空の配列も有効な結果です。

---

[ru](API-UO-ClearBadObjectList) · [en](API-UO-ClearBadObjectList-en) · [uk](API-UO-ClearBadObjectList-uk) · [de](API-UO-ClearBadObjectList-de) · [fr](API-UO-ClearBadObjectList-fr) · [it](API-UO-ClearBadObjectList-it) · [es](API-UO-ClearBadObjectList-es) · [zh-tw](API-UO-ClearBadObjectList-zh-tw) · [ja](API-UO-ClearBadObjectList-ja) · [ko](API-UO-ClearBadObjectList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
