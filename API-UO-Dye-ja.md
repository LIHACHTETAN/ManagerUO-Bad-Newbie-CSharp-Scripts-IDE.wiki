# UO.Dye

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

転写されたカラーリングアイテムを使用します。 2 番目の引数を使用すると、オブジェクト wait ～ target を事前設定します。

## 正確な構文

```text
UO.Dye(dyeObject:Any) -> Unit
UO.Dye(dyeObject:Any, target:Any) -> Unit
```

## パラメーター

- `dyeObject` — Serial オブジェクトまたはサポートされている名前 self/backpack/lasttarget/保存されたオブジェクト。 runtime では、数値文字列と 0x 文字列が許可されます。
- `target` — 次のターゲットのオプションのオブジェクト/serial。 2 番目の引数がないと、新しい目標は設定されません。

## 戻り値

Unit - 戻り値はありません。

## 動作

- 2 引数の形式では、最初に WaitTargetObject(target) を呼び出し、次に UseObject(dyeObject) を呼び出します。引数が 1 つの形式では、主語のみが使用されます。これはアクションを送信しています。色、着色権、合計はサーバーによって決定されます。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteLegacyManualAlias

転写されたカラーリングアイテムを使用します。 2 番目の引数を使用すると、オブジェクト wait ～ target を事前設定します。この段階では、`WaitTargetObject`、`UseObject`、`GetLastObject` が呼び出されます。 2 つの引数の形式は、最初に WaitTargetObject(target) を呼び出し、次に UseObject(dyeObject) を呼び出します。引数が 1 つの形式では、主語のみが使用されます。これはアクションを送信しています。色、着色権、合計はサーバーによって決定されます。

```csharp
case "dye":
                    if (arguments.Length > 1) bridge.WaitTargetObject(Arg(1));
                    bridge.UseObject(Arg(0, bridge.GetLastObject()));
                    break;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. WaitTargetObject

`WaitTargetObject` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`QueueTarget` が呼び出されます。

```csharp
public void WaitTargetObject(int id) => _manager.QueueTarget((uint)id, _cancellationToken);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `WaitTargetObject`.

#### 3. WaitTargetObject

`WaitTargetObject` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`QueueTarget` が呼び出されます。

```csharp
public void WaitTargetObject(int id1, int id2)
        {
            _manager.QueueTarget((uint)id1, _cancellationToken);
            _manager.QueueTarget((uint)id2, _cancellationToken);
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `WaitTargetObject`.

#### 4. UseObject

`UseObject` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void UseObject(int id) => Invoke(() => GameActions.DoubleClick(_world, (uint)id));
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `UseObject`.

#### 5. GetLastObject

`GetLastObject` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetLastObject() => Invoke(() => (int)_world.LastObject);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetLastObject`.

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### ぬりえアイテムを使う

```vb
# ぬりえアイテムを使う
#
# 転写されたカラーリングアイテムを使用します。 2 番目の引数を使用すると、オブジェクト wait ～ target を事前設定します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 引数が 1 つの呼び出しでは、ターゲットは指定されません。

    # 引数が 1 つの呼び出しでは、ターゲットは指定されません。
    VAR dye = UO.LastObject()
    IF UO.Exists(dye) THEN
        UO.Dye(dye)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 引数が 1 つの呼び出しでは、ターゲットは指定されません。

### 選択したターゲットに色を付けます

```vb
# 選択したターゲットに色を付けます
#
# 転写されたカラーリングアイテムを使用します。 2 番目の引数を使用すると、オブジェクト wait ～ target を事前設定します。
#
# Unit - 戻り値はありません。

SUB Main()
    # Target は、dye をダブルクリックする前に配置されます。

    # Target は、dye をダブルクリックする前に配置されます。
    VAR dye = UO.LastObject()
    VAR target = UO.LastTarget()
    IF UO.Exists(dye) AND UO.Exists(target) THEN
        UO.Dye(dye,target)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- Target は、dye をダブルクリックする前に配置されます。

### 保存された名前

```vb
# 保存された名前
#
# 転写されたカラーリングアイテムを使用します。 2 番目の引数を使用すると、オブジェクト wait ～ target を事前設定します。
#
# Unit - 戻り値はありません。

SUB Main()
    # この例では、以前に保存した名前 dye および cloth を使用します。

    # この例では、以前に保存した名前 dye および cloth を使用します。
    IF UO.Exists('dye') AND UO.Exists('cloth') THEN
        UO.Dye('dye','cloth')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- この例では、以前に保存した名前 dye および cloth を使用します。

---

[ru](API-UO-Dye) · [en](API-UO-Dye-en) · [uk](API-UO-Dye-uk) · [de](API-UO-Dye-de) · [fr](API-UO-Dye-fr) · [it](API-UO-Dye-it) · [es](API-UO-Dye-es) · [zh-tw](API-UO-Dye-zh-tw) · [ja](API-UO-Dye-ja) · [ko](API-UO-Dye-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
