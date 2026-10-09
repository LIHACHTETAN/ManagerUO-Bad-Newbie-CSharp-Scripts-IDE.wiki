# UO.GetContextMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

現在のコンテキスト メニュー モデルの項目文字列を読み取ります。

## 正確な構文

```text
UO.GetContextMenu() -> Any
```

## パラメーター

引数はありません。

## 戻り値

ServerMenus.Context.GetYokoItems() からの Array 行;モデルがない場合は空の配列。

## 動作

- RequestContextMenu を送信せず、サーバーの応答を待ちません。新しいメニューを取得するには、まず個別にリクエストし、モデルが表示されるのを待ちます。 ClearContextMenu は読み込み後にモデルを削除します。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

現在のコンテキスト メニュー モデルの項目文字列を読み取ります。この段階で、`GetContextMenu` が呼び出されます。 RequestContextMenu を送信せず、サーバーの応答を待ちません。新しいメニューを取得するには、まず個別にリクエストし、モデルが表示されるのを待ちます。 ClearContextMenuは読み込み後にモデルを削除します。

```csharp
case "getcontextmenu": return StringArray(bridge.GetContextMenu());
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. StringArray

`StringArray` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
private static InjectionValue StringArray(IEnumerable<string> values)
            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `StringArray`.

#### 3. StringArray

`StringArray` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
return StringArray(lines);
        }


        private int GetJournalStartAge(InjectionValue value)
        {
            double raw = value.Kind == InjectionValueKind.Decimal ? value.Decimal : NumberConversions.ToInt(value);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `StringArray`.

#### 4. GetContextMenu

`GetContextMenu` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public string[] GetContextMenu() => Invoke(() => _world.ServerMenus.Context?.GetYokoItems() ?? Array.Empty<string>());
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetContextMenu`.

#### 5. GetYokoItems

`GetYokoItems` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
internal string[] GetYokoItems() => Items.Select(i => i.Name).ToArray();
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; 機能 `GetYokoItems`.

#### 6. GetYokoItems

`GetYokoItems` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
internal string[] GetYokoItems() => IsDisposed ? Array.Empty<string>() : _data.Items.Select(item =>
        $"0x{item.Index:X4}|0x{item.Cliloc:X8}|{Client.UO.FileManager.Clilocs.GetString(item.Cliloc)}|0x{item.Flags:X4}|0x{item.Hue:X4}").ToArray();
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; 機能 `GetYokoItems`.

外部コマンドの結果: ServerMenus.Context.GetYokoItems() からの Array 行;モデルがない場合は空の配列。


## 使用例

### 現在のメニューを読む

```vb
# 現在のメニューを読む
#
# 現在のコンテキスト メニュー モデルの項目文字列を読み取ります。
#
# ServerMenus.Context.GetYokoItems() からの Array 行;モデルがない場合は空の配列。

SUB Main()
    # 既存のモデルが読み込まれます。

    # 既存のモデルが読み込まれます。
    VAR entries = UO.GetContextMenu()
    FOR i = 0 TO GetArrayLength(entries)-1
        UO.Print(entries[i])
    NEXT
END SUB
```

**パラメーターと実行の説明:**

- 既存のモデルが読み込まれます。

### リクエストして後で読む

```vb
# リクエストして後で読む
#
# 現在のコンテキスト メニュー モデルの項目文字列を読み取ります。
#
# ServerMenus.Context.GetYokoItems() からの Array 行;モデルがない場合は空の配列。

SUB Main()
    # 500 ms - 一時停止の例ですが、サーバーの応答を保証するものではありません。空の配列も受け入れられます。

    # 500 ms - 一時停止の例ですが、サーバーの応答を保証するものではありません。空の配列も受け入れられます。
    UO.RequestContextMenu(UO.Self())
    WAIT(500)
    VAR entries = UO.GetContextMenu()
    UO.Print(STR(GetArrayLength(entries)))
END SUB
```

**パラメーターと実行の説明:**

- 500 ms - 一時停止の例ですが、サーバーの応答を保証するものではありません。空の配列も受け入れられます。

### 掃除前の写真

```vb
# 掃除前の写真
#
# 現在のコンテキスト メニュー モデルの項目文字列を読み取ります。
#
# ServerMenus.Context.GetYokoItems() からの Array 行;モデルがない場合は空の配列。

SUB Main()
    # 保存した配列はメニューモデルをクリアしても消えません。

    # 保存した配列はメニューモデルをクリアしても消えません。
    VAR entries = UO.GetContextMenu()
    UO.ClearContextMenu()
    UO.Print(STR(GetArrayLength(entries)))
END SUB
```

**パラメーターと実行の説明:**

- 保存した配列はメニューモデルをクリアしても消えません。

---

[ru](API-UO-GetContextMenu) · [en](API-UO-GetContextMenu-en) · [uk](API-UO-GetContextMenu-uk) · [de](API-UO-GetContextMenu-de) · [fr](API-UO-GetContextMenu-fr) · [it](API-UO-GetContextMenu-it) · [es](API-UO-GetContextMenu-es) · [zh-tw](API-UO-GetContextMenu-zh-tw) · [ja](API-UO-GetContextMenu-ja) · [ko](API-UO-GetContextMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
