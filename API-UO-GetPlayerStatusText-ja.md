# UO.GetPlayerStatusText

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

オブジェクトの名前と状態の短いテキストを生成します。

## 正確な構文

```text
UO.GetPlayerStatusText(ObjID:Any) -> Any
```

## パラメーター

- `ObjID` — 特定のオブジェクトの Serial/ID: Integer、10 進数/hex 文字列、または確立されたエイリアス self、backpack、lasttarget、lastobject、または名前 AddObject。これはgraphic/typeではありません。

## 戻り値

「名前 HP/MaxHP」の形式の String。たとえば、"Raven 75/100"。不明なオブジェクトの場合は、通常、先頭にスペースが付いた " 0/0" です。これはテキストであり、構造体、Boolean、またはオープン ステータス ガンプではありません。

## 動作

- 更新をリクエストせずに、GetName/GetHP/GetMaxHP を読み取ります。 ID または HP を取得するためにテキストをスペースで解析しないでください。名前にはスペースが含まれる可能性があります。数値には別の getter コマンドを使用してください。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

オブジェクトの名前と状態の短いテキストを生成します。この段階では、`GetName`、`GetHP`、`GetMaxHP` が呼び出されます。アップデートをリクエストせずに、GetName/GetHP/GetMaxHP を読んでください。 ID または HP を取得するためにテキストをスペースで解析しないでください。名前にはスペースが含まれる可能性があります。数値には別の getter コマンドを使用してください。

```csharp
case "getplayerstatustext": return new InjectionValue(bridge.GetName(Arg(0)) + " " + bridge.GetHP(Arg(0)) + "/" + bridge.GetMaxHP(Arg(0)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. GetName

`GetName` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`Get` が呼び出されます。

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetName`.

#### 3. GetHP

`GetHP` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetHP`.

#### 4. GetMaxHP

`GetMaxHP` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetMaxHP`.

外部コマンドの結果: 「name HP/MaxHP」形式の String。たとえば、"Raven 75/100"。不明なオブジェクトの場合は、通常、先頭にスペースが付いた " 0/0" です。これはテキストであり、構造体、Boolean、またはオープン ステータス ガンプではありません。


## 使用例

### 健康状態を示す

```vb
# 健康状態を示す
#
# オブジェクトの名前と状態の短いテキストを生成します。
#
# 「名前 HP/MaxHP」の形式の String。たとえば、"Raven 75/100"。不明なオブジェクトの場合は、通常、先頭にスペースが付いた " 0/0"
# です。これはテキストであり、構造体、Boolean、またはオープン ステータス ガンプではありません。

SUB Main()
    # ObjID=self - 現在のキャラクター。
    # Print は、日記の完成したテキストを示します。

    # ObjID=self - 現在のキャラクター。
    UO.Print(UO.GetPlayerStatusText('self'))
END SUB
```

**パラメーターと実行の説明:**

- ObjID=self - 現在のキャラクター。
- Print は、日記の完成したテキストを示します。

### 表示する前にターゲットを確認してください

```vb
# 表示する前にターゲットを確認してください
#
# オブジェクトの名前と状態の短いテキストを生成します。
#
# 「名前 HP/MaxHP」の形式の String。たとえば、"Raven 75/100"。不明なオブジェクトの場合は、通常、先頭にスペースが付いた " 0/0"
# です。これはテキストであり、構造体、Boolean、またはオープン ステータス ガンプではありません。

SUB Main()
    # 最後のターゲットの ObjID=serial。
    # Exists は、未知のオブジェクトが 0/0 として出力されるのを防ぎます。

    # 最後のターゲットの ObjID=serial。
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        UO.Print(UO.GetPlayerStatusText(target))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 最後のターゲットの ObjID=serial。
- Exists は、未知のオブジェクトが 0/0 として出力されるのを防ぎます。

### 写真を 2 枚保存する

```vb
# 写真を 2 枚保存する
#
# オブジェクトの名前と状態の短いテキストを生成します。
#
# 「名前 HP/MaxHP」の形式の String。たとえば、"Raven 75/100"。不明なオブジェクトの場合は、通常、先頭にスペースが付いた " 0/0"
# です。これはテキストであり、構造体、Boolean、またはオープン ステータス ガンプではありません。

SUB Main()
    # 500 - 読み取り間のミリ秒。
    # 文字のすべての特性ではなく、名前/HP のテキストが比較されます。

    # 500 - 読み取り間のミリ秒。
    VAR before = UO.GetPlayerStatusText('self')
    WAIT(500)
    VAR after = UO.GetPlayerStatusText('self')
    IF before <> after THEN
        UO.Print(after)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 500 - 読み取り間のミリ秒。
- 文字のすべての特性ではなく、名前/HP のテキストが比較されます。

---

[ru](API-UO-GetPlayerStatusText) · [en](API-UO-GetPlayerStatusText-en) · [uk](API-UO-GetPlayerStatusText-uk) · [de](API-UO-GetPlayerStatusText-de) · [fr](API-UO-GetPlayerStatusText-fr) · [it](API-UO-GetPlayerStatusText-it) · [es](API-UO-GetPlayerStatusText-es) · [zh-tw](API-UO-GetPlayerStatusText-zh-tw) · [ja](API-UO-GetPlayerStatusText-ja) · [ko](API-UO-GetPlayerStatusText-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
