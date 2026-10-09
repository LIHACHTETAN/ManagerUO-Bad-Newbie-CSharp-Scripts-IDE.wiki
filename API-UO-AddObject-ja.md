# UO.AddObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

後でスクリプトで使用できるように、名前付き serial オブジェクトを保存します。 2 つの引数の形式では、オブジェクトがすぐに指定されます。 1 つの引数は、カーソルによるオブジェクトの選択をトリガーします。

## 正確な構文

```text
UO.AddObject(name:Any, objectRawId:Any) -> Unit
UO.AddObject(name:String) -> Unit
```

## パラメーター

- `name` — runtime でオブジェクトを使用できるようにする空でない名前。
- `objectRawId` — serial またはすでに保存されているオブジェクト名。 1 引数のオーバーロードはこのパラメーターを受け入れませんが、代わりにオブジェクトの選択を要求します。

## 戻り値

`Unit`。オブジェクトを名前で読み取ることにより、保存されたバインディングを確認します。呼び出しは serial を返しません。

## 動作

- 2 つの引数を指定すると、runtime は `objectRawId` を解決し、serial を `name` の下に保存します。 1 つの引数を使用して、クライアントはオブジェクトの選択を要求します。アイテムまたは mobile は選択されますが、マップ セルは選択されません。選択する前に、同じ名前を持つ以前のバインディングが削除されます。カーソルをキャンセルまたは削除しても、カーソルは復元されません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. AddObject

後でスクリプトで使用できるように、名前付き serial オブジェクトを保存します。 2 つの引数の形式では、オブジェクトがすぐに指定されます。 1 つの引数は、カーソルによるオブジェクトの選択をトリガーします。 2 つの引数を指定すると、runtime は `objectRawId` を解決し、serial を `name` の下に保存します。 1 つの引数を使用して、クライアントはオブジェクトの選択を要求します。アイテムまたは mobile は選択されますが、マップ セルは選択されません。選択する前に、同じ名前を持つ以前のバインディングが削除されます。カーソルをキャンセルまたは削除しても、カーソルは復元されません。

```csharp
public void AddObject(InjectionValue name, InjectionValue objectRawId) 
            => ObjectChecked(objectRawId, id => AddObject((string)name, id));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `AddObject`.

#### 2. AddObject

`AddObject` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`Set` が呼び出されます。

```csharp
public void AddObject(string name, int id)
            => objects.Set(name, id);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `AddObject`.

#### 3. AddObject

`AddObject` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`AddObject` が呼び出されます。

```csharp
public void AddObject(string name)
        {
            SystemMessage($"What is {name}");
            bridge.AddObject(name);
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `AddObject`.

#### 4. AddObject

`AddObject` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。 `Objects` のステータスが読み取られるか変更されます。

```csharp
public void AddObject(string name)
        {
            if (string.IsNullOrWhiteSpace(name) || _runtime == null)
            {
                Error("UO.AddObject: object name is empty");
                return;
            }

            _runtime.State.Objects.Remove(name);
            GameObject result = SelectObject();
            if (result is Entity entity)
            {
                _runtime.SetObject(name, (int)entity.Serial);
                ReportStatus($"Object '{name}' = 0x{entity.Serial:X8}");
            }
            else if (result != null)
                Error("UO.AddObject: select an item or mobile, not a map tile");
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `AddObject`.

外部コマンド結果: `Unit`。オブジェクトを名前で読み取ることにより、保存されたバインディングを確認します。呼び出しは serial を返しません。


## 使用例

### 既知の項目の serial をわかりやすい名前で保存します。

```vb
# 既知の項目の serial をわかりやすい名前で保存します。
#
# 後でスクリプトで使用できるように、名前付き serial オブジェクトを保存します。 2 つの引数の形式では、オブジェクトがすぐに指定されます。 1
# つの引数は、カーソルによるオブジェクトの選択をトリガーします。
#
# `Unit`。オブジェクトを名前で読み取ることにより、保存されたバインディングを確認します。呼び出しは serial を返しません。

SUB Main()
    # 既知の項目の serial をわかりやすい名前で保存します。

    # 既知の項目の serial をわかりやすい名前で保存します。
    UO.AddObject('supplyBox', '0x40012345')
END SUB
```

**パラメーターと実行の説明:**

- 既知の項目の serial をわかりやすい名前で保存します。

### カーソルを使用して項目または mobile の選択を要求し、それに target という名前を付けます。

```vb
# カーソルを使用して項目または mobile の選択を要求し、それに target という名前を付けます。
#
# 後でスクリプトで使用できるように、名前付き serial オブジェクトを保存します。 2 つの引数の形式では、オブジェクトがすぐに指定されます。 1
# つの引数は、カーソルによるオブジェクトの選択をトリガーします。
#
# `Unit`。オブジェクトを名前で読み取ることにより、保存されたバインディングを確認します。呼び出しは serial を返しません。

SUB Main()
    # カーソルを使用して項目または mobile の選択を要求し、それに target という名前を付けます。

    # カーソルを使用して項目または mobile の選択を要求し、それに target という名前を付けます。
    UO.AddObject('target')
END SUB
```

**パラメーターと実行の説明:**

- カーソルを使用して項目または mobile の選択を要求し、それに target という名前を付けます。

### 名前を再度保存すると、バインディングが新しい serial に置き換えられます。

```vb
# 名前を再度保存すると、バインディングが新しい serial に置き換えられます。
#
# 後でスクリプトで使用できるように、名前付き serial オブジェクトを保存します。 2 つの引数の形式では、オブジェクトがすぐに指定されます。 1
# つの引数は、カーソルによるオブジェクトの選択をトリガーします。
#
# `Unit`。オブジェクトを名前で読み取ることにより、保存されたバインディングを確認します。呼び出しは serial を返しません。

SUB Main()
    # 名前を再度保存すると、バインディングが新しい serial に置き換えられます。

    # 名前を再度保存すると、バインディングが新しい serial に置き換えられます。
    VAR selectedSerial = '0x40012345'
    UO.AddObject('supplyBox', selectedSerial)
END SUB
```

**パラメーターと実行の説明:**

- 名前を再度保存すると、バインディングが新しい serial に置き換えられます。

---

[ru](API-UO-AddObject) · [en](API-UO-AddObject-en) · [uk](API-UO-AddObject-uk) · [de](API-UO-AddObject-de) · [fr](API-UO-AddObject-fr) · [it](API-UO-AddObject-it) · [es](API-UO-AddObject-es) · [zh-tw](API-UO-AddObject-zh-tw) · [ja](API-UO-AddObject-ja) · [ko](API-UO-AddObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
