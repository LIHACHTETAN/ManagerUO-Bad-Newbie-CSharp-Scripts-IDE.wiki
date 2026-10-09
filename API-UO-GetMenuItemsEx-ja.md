# UO.GetMenuItemsEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

すでに開いている古いサーバーメニューの項目を読み取ります。

## 正確な構文

```text
UO.GetMenuItemsEx(Caption:Any) -> Any
```

## パラメーター

- `Caption` — 古いサーバーメニューのタイトルの部分文字列。 OrdinalIgnoreCaseを検索してください。空の行は任意のヘッダーと一致します。

## 戻り値

Array 行。 graphicHex|hueHex|index|name の行、たとえば、0x0001|0x0000|1|choice。適切なメニューが見つからない場合は、空の配列が返されます。

## 動作

- 一致するタイトル部分文字列を持つ最後の非 Disposed メニューが選択されます。このコマンドはメニューを開いたり、hook を入力したり、項目を選択したりしません。これはコンテキスト メニューではなく、通常のサーバー gump でもありません。
- 次数はモデルの点に対応します。リストはスナップショットです。その後メニューを変更しても、保存された配列は更新されません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

すでに開いている古いサーバーメニューの項目を読み取ります。この段階で、`GetMenuItems` が呼び出されます。一致するタイトル部分文字列を持つ最後の非 Disposed メニューが選択されます。このコマンドはメニューを開いたり、hook を配置したり、項目を選択したりしません。これはコンテキスト メニューではなく、通常のサーバー gump でもありません。次数はモデルの点に対応します。リストはスナップショットです。その後メニューを変更しても、保存された配列は更新されません。

```csharp
case "getmenuitemsex": return StringArray(bridge.GetMenuItems(Text(0), true));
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

#### 4. GetMenuItems

`GetMenuItems` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public string[] GetMenuItems(string caption, bool extended) => Invoke(() =>
        {
            SessionMenu menu = _world.ServerMenus.Snapshot().LastOrDefault(value => !value.IsDisposed
                && value.YokoCaption.IndexOf(caption ?? string.Empty, StringComparison.OrdinalIgnoreCase) >= 0);
            return menu == null ? Array.Empty<string>() : extended ? menu.GetYokoItemsEx() : menu.GetYokoItems();
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetMenuItems`.

#### 5. GetYokoItemsEx

`GetYokoItemsEx` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
internal string[] GetYokoItemsEx() => Items.Select(i => $"0x{i.Graphic:X4}|0x{i.Hue:X4}|{i.Index}|{i.Name}").ToArray();
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; 機能 `GetYokoItemsEx`.

外部コマンドの結果: Array 行。 graphicHex|hueHex|index|name の行、たとえば、0x0001|0x0000|1|choice。適切なメニューが見つからない場合は、空の配列が返されます。


## 使用例

### すべての項目を表示

```vb
# すべての項目を表示
#
# すでに開いている古いサーバーメニューの項目を読み取ります。
#
# Array 行。 graphicHex|hueHex|index|name
# の行、たとえば、0x0001|0x0000|1|choice。適切なメニューが見つからない場合は、空の配列が返されます。

SUB Main()
    # 空の配列はループセーフです。

    # 空の配列はループセーフです。
    VAR items = UO.GetMenuItemsEx('')
    FOR i = 0 TO GetArrayLength(items)-1
        UO.Print(items[i])
    NEXT
END SUB
```

**パラメーターと実行の説明:**

- 空の配列はループセーフです。

### 最初のポイント

```vb
# 最初のポイント
#
# すでに開いている古いサーバーメニューの項目を読み取ります。
#
# Array 行。 graphicHex|hueHex|index|name
# の行、たとえば、0x0001|0x0000|1|choice。適切なメニューが見つからない場合は、空の配列が返されます。

SUB Main()
    # インデックス 0 は、サイズを確認した後、読み取り専用になります。

    # インデックス 0 は、サイズを確認した後、読み取り専用になります。
    VAR items = UO.GetMenuItemsEx('')
    IF GetArrayLength(items) > 0 THEN
        UO.Print(items[0])
    END IF
END SUB
```

**パラメーターと実行の説明:**

- インデックス 0 は、サイズを確認した後、読み取り専用になります。

### 閉じる前にスナップショットを保存する

```vb
# 閉じる前にスナップショットを保存する
#
# すでに開いている古いサーバーメニューの項目を読み取ります。
#
# Array 行。 graphicHex|hueHex|index|name
# の行、たとえば、0x0001|0x0000|1|choice。適切なメニューが見つからない場合は、空の配列が返されます。

SUB Main()
    # サーバー メニューをキャンセルした後も、アレイは引き続き使用できます。

    # サーバー メニューをキャンセルした後も、アレイは引き続き使用できます。
    VAR items = UO.GetMenuItemsEx('')
    UO.CloseMenu()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**パラメーターと実行の説明:**

- サーバー メニューをキャンセルした後も、アレイは引き続き使用できます。

---

[ru](API-UO-GetMenuItemsEx) · [en](API-UO-GetMenuItemsEx-en) · [uk](API-UO-GetMenuItemsEx-uk) · [de](API-UO-GetMenuItemsEx-de) · [fr](API-UO-GetMenuItemsEx-fr) · [it](API-UO-GetMenuItemsEx-it) · [es](API-UO-GetMenuItemsEx-es) · [zh-tw](API-UO-GetMenuItemsEx-zh-tw) · [ja](API-UO-GetMenuItemsEx-ja) · [ko](API-UO-GetMenuItemsEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
