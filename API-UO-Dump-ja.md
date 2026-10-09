# UO.Dump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

クライアントが認識しているオブジェクトの診断スナップショットを印刷します。

## 正確な構文

```text
UO.Dump() -> Unit
UO.Dump(object:Any) -> Unit
```

## パラメーター

- `object` — オプションの serial/リンク。引数を指定しないと、bridge.LastTarget が使用されます。

## 戻り値

Unit - 戻り値はありません。

## 動作

- メッセージには、0xXXXXXXXX、名前、graphic/type、hue、および X/Y/Z としての serial が含まれています。フィールドはローカル モデルから読み取られます。オブジェクトが見つからない場合、名前は空になり、フィールドは null になります。このコマンドは、新しい server properties を要求しません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteLegacyManualAlias

クライアントが認識しているオブジェクトの診断スナップショットを印刷します。この段階では、`GetName`、`GetGraphics`、`GetColor`、`GetX`、`GetY`、`GetZ`と呼ばれます。メッセージには、0xXXXXXXXX、名前、graphic/type、hue、および X/Y/Z としての serial が含まれています。フィールドはローカル モデルから読み取られます。オブジェクトが見つからない場合、名前は空になり、フィールドは null になります。このコマンドは、新しい server properties を要求しません。

```csharp
case "dump":
                {
                    int id = Arg(0, bridge.LastTarget);
                    SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}");
                    break;
                }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. GetName

`GetName` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`Get` が呼び出されます。

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetName`.

#### 3. GetGraphics

`GetGraphics` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetGraphics`.

#### 4. GetColor

`GetColor` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetColor`.

#### 5. GetX

`GetX` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetX`.

#### 6. GetY

`GetY` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetY`.

#### 7. GetZ

`GetZ` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetZ`.

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### 最後のターゲットのスナップショット

```vb
# 最後のターゲットのスナップショット
#
# クライアントが認識しているオブジェクトの診断スナップショットを印刷します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 引数が欠落している場合は、LastTarget を意味します。

    # 引数が欠落している場合は、LastTarget を意味します。
    UO.Dump()
END SUB
```

**パラメーターと実行の説明:**

- 引数が欠落している場合は、LastTarget を意味します。

### セルフショット

```vb
# セルフショット
#
# クライアントが認識しているオブジェクトの診断スナップショットを印刷します。
#
# Unit - 戻り値はありません。

SUB Main()
    # すべてのフィールドは自分のキャラクターに固有です。

    # すべてのフィールドは自分のキャラクターに固有です。
    UO.Dump('self')
END SUB
```

**パラメーターと実行の説明:**

- すべてのフィールドは自分のキャラクターに固有です。

### 検証されたオブジェクトのスナップショット

```vb
# 検証されたオブジェクトのスナップショット
#
# クライアントが認識しているオブジェクトの診断スナップショットを印刷します。
#
# Unit - 戻り値はありません。

SUB Main()
    # Exists チェックは、フィールドがゼロのオブジェクトから欠落しているモデルを分離します。

    # Exists チェックは、フィールドがゼロのオブジェクトから欠落しているモデルを分離します。
    VAR id = UO.LastTarget()
    IF UO.Exists(id) THEN
        UO.Dump(id)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- Exists チェックは、フィールドがゼロのオブジェクトから欠落しているモデルを分離します。

---

[ru](API-UO-Dump) · [en](API-UO-Dump-en) · [uk](API-UO-Dump-uk) · [de](API-UO-Dump-de) · [fr](API-UO-Dump-fr) · [it](API-UO-Dump-it) · [es](API-UO-Dump-es) · [zh-tw](API-UO-Dump-zh-tw) · [ja](API-UO-Dump-ja) · [ko](API-UO-Dump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
