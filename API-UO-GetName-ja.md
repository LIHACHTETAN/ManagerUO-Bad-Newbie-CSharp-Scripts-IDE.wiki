# UO.GetName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

クライアントが知っているアイテムまたはキャラクターの名前を読み取ります。

## 正確な構文

```text
UO.GetName() -> String
UO.GetName(ObjID:Any) -> Any
UO.GetName(id:Integer) -> String
UO.GetName(id:String) -> String
```

## パラメーター

- `id` — graphic/type ではなく、Serial/ID オブジェクト。番号、hex 文字列、標準名 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse または名前 AddObject。エイリアスを設定する必要があります。 Existsで存在を確認します。引数なしで登録されたフォームは self を使用します。
- `ObjID` — graphic/type ではなく、Serial/ID オブジェクト。番号、hex 文字列、標準名 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse または名前 AddObject。エイリアスを設定する必要があります。 Existsで存在を確認します。引数なしで登録されたフォームは self を使用します。

## 戻り値

String はオブジェクトの名前です。不明なオブジェクトまたはまだ取得されていない名前の場合、空の文字列 "" が返されます。これは、serial、type、または tooltip のプロパティの完全なリストではありません。

## 動作

- クライアントがすでに知っている最新のデータが読み取られます。更新リクエストはサーバーに送信されません。
- 不明なオブジェクトおよびまだ取得されていないプロパティは、null/空の値を持つ可能性があります。 Exists と特定のアクションの条件を確認してください。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. GetName

クライアントが知っているアイテムまたはキャラクターの名前を読み取ります。この段階では、`GetName`、`GetGraphics`、`GetColor`、`GetLayer`、`ContainerOf`が呼び出されます。クライアントがすでに知っている最新のデータが読み取られます。更新リクエストはサーバーに送信されません。不明なオブジェクトおよびまだ取得されていないプロパティは、null/空の値を持つ可能性があります。 Exists と特定のアクションの条件を確認してください。

```csharp
return GetName("self");

            return "UNKNOWN";
        }

        public string GetName() => GetName("self");
        public string GetName(string id) => GetName(GetObject(id));
        public string GetName(int id) => bridge.GetName(id);

        public string GetGraphics() => GetGraphics(bridge.Self);
        public string GetGraphics(string id) => GetGraphics(GetObject(id));
        public string GetGraphics(int id) => $"0x{bridge.GetGraphics(id):X4}";

        public string GetColor() => GetColor(new InjectionValue(bridge.Self));
        public string GetColor(InjectionValue id) => NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)));
        public string GetLayer() => GetLayer(new InjectionValue(bridge.Self));
        public string GetLayer(InjectionValue id) => ConvertLayer(bridge.GetLayer(GetObject(id)));

        public string ContainerOf(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
            {
                var containerId = bridge.ContainerOf(id);
                if (containerId < 0)
                    return "0xFFFFFFFF";

                return $"0x{containerId:X8}";
            }

            return "0x00000000";
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetName`.

#### 2. GetName

`GetName` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public string GetName() => GetName("self");
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetName`.

#### 3. GetName

`GetName` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public string GetName(string id) => GetName(GetObject(id));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetName`.

#### 4. GetName

`GetName` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`GetName` が呼び出されます。

```csharp
public string GetName(int id) => bridge.GetName(id);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetName`.

#### 5. ExecuteClientApiCompatibility

`ExecuteClientApiCompatibility` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`GetName` が呼び出されます。

```csharp
case "getname":
                case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 6. GetName

`GetName` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`Get` が呼び出されます。

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetName`.

#### 7. GetGraphics

`GetGraphics` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetGraphics`.

#### 8. GetColor

`GetColor` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetColor`.

#### 9. GetLayer

`GetLayer` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetLayer(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Layer : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetLayer`.

#### 10. ContainerOf

`ContainerOf` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int ContainerOf(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Container : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `ContainerOf`.

外部コマンドの結果: String - オブジェクト名。不明なオブジェクトまたはまだ取得されていない名前の場合、空の文字列 "" が返されます。これは、serial、type、または tooltip のプロパティの完全なリストではありません。


## 使用例

### キャラクター名を印刷する

```vb
# キャラクター名を印刷する
#
# クライアントが知っているアイテムまたはキャラクターの名前を読み取ります。
#
# String はオブジェクトの名前です。不明なオブジェクトまたはまだ取得されていない名前の場合、空の文字列 "" が返されます。これは、serial、type、または tooltip
# のプロパティの完全なリストではありません。

SUB Main()
    # 引数を指定しないと、self が使用されます。
    # 結果は名前のテキストであり、直接表示できます。

    # 引数を指定しないと、self が使用されます。
    VAR name = UO.GetName()
    UO.Print(name)
END SUB
```

**パラメーターと実行の説明:**

- 引数を指定しないと、self が使用されます。
- 結果は名前のテキストであり、直接表示できます。

### プロセス不明のターゲット名

```vb
# プロセス不明のターゲット名
#
# クライアントが知っているアイテムまたはキャラクターの名前を読み取ります。
#
# String はオブジェクトの名前です。不明なオブジェクトまたはまだ取得されていない名前の場合、空の文字列 "" が返されます。これは、serial、type、または tooltip
# のプロパティの完全なリストではありません。

SUB Main()
    # lasttarget — オブジェクトのエイリアス。 GetName は新しい target を開きません。
    # 名前が空であっても、オブジェクトが存在しないことは証明されません。まず、serial に関する情報は名前なしで提供される可能性があります。

    # lasttarget — オブジェクトのエイリアス。 GetName は新しい target を開きません。
    VAR name = UO.GetName('lasttarget')
    IF name = '' THEN
        UO.Print('Name is not available')
    ELSE
        UO.Print('Target: ' + name)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- lasttarget — オブジェクトのエイリアス。 GetName は新しい target を開きません。
- 名前が空であっても、オブジェクトが存在しないことは証明されません。まず、serial に関する情報は名前なしで提供される可能性があります。

### 大文字と小文字を区別せずに名前を比較します

```vb
# 大文字と小文字を区別せずに名前を比較します
#
# クライアントが知っているアイテムまたはキャラクターの名前を読み取ります。
#
# String はオブジェクトの名前です。不明なオブジェクトまたはまだ取得されていない名前の場合、空の文字列 "" が返されます。これは、serial、type、または tooltip
# のプロパティの完全なリストではありません。

SUB Main()
    # LCASE は比較のために文字列を小文字に変換します。
    # 名前はサーバーによって設定され、ローカライズできます。グラフィックタイプで選択するには、FindType/GetGraphicを使用します。

    # LCASE は比較のために文字列を小文字に変換します。
    VAR name = UO.GetName('lastobject')
    IF LCASE(name) = 'gold' THEN
        UO.Print('Known name matches')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- LCASE は比較のために文字列を小文字に変換します。
- 名前はサーバーによって設定され、ローカライズできます。グラフィックタイプで選択するには、FindType/GetGraphicを使用します。

---

[ru](API-UO-GetName) · [en](API-UO-GetName-en) · [uk](API-UO-GetName-uk) · [de](API-UO-GetName-de) · [fr](API-UO-GetName-fr) · [it](API-UO-GetName-it) · [es](API-UO-GetName-es) · [zh-tw](API-UO-GetName-zh-tw) · [ja](API-UO-GetName-ja) · [ko](API-UO-GetName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
