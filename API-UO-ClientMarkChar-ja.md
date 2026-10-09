# UO.ClientMarkChar

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

クライアントラベル LastTarget および/または LastAttack を更新します。

## 正確な構文

```text
UO.ClientMarkChar(actionIndex:Any, id:Any) -> Unit
```

## パラメーター

- `actionIndex` — Integer: 1 - LastTarget; 2 - LastAttack; 3 - 両方。他の値ではエラーが出力されます。
- `id` — Serial オブジェクトまたはサポートされている名前 self/backpack/lasttarget/保存されたオブジェクト。 runtime では、数値文字列と 0x 文字列が許可されます。

## 戻り値

Unit - 戻り値はありません。

## 動作

- ClientMarkChar は、攻撃を送信したり、サーバー target に応答したりせずに、保存されたターゲットを変更します。後続のコマンドでは、新しいラベルを使用できます。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ClientMarkChar

クライアントラベル LastTarget および/または LastAttack を更新します。この段階で、`ClientMarkChar` が呼び出されます。 ClientMarkChar は、攻撃を送信したり、サーバー target に応答したりせずに、保存されたターゲットを変更します。後続のコマンドでは、新しいラベルを使用できます。

```csharp
public void ClientMarkChar(InjectionValue actionIndex, InjectionValue id)
            => bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ClientMarkChar`.

#### 2. ClientMarkChar

`ClientMarkChar` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void ClientMarkChar(int actionIndex, int id) => Invoke(() =>
        {
            if (actionIndex is 1 or 3)
            {
                _world.TargetManager.LastTargetInfo.SetEntity((uint)id);
            }
            if (actionIndex is 2 or 3)
            {
                _world.TargetManager.LastAttack = (uint)id;
            }
            if (actionIndex < 1 || actionIndex > 3)
            {
                Error("UO.ClientMarkChar: ActionIndex must be 1 (LastTarget), 2 (LastAttack), or 3 (both)");
            }
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `ClientMarkChar`.

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### LastTargetを更新

```vb
# LastTargetを更新
#
# クライアントラベル LastTarget および/または LastAttack を更新します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 保存した対象が自分のキャラクターとなります。

    # 保存した対象が自分のキャラクターとなります。
    UO.ClientMarkChar(1,'self')
END SUB
```

**パラメーターと実行の説明:**

- 保存した対象が自分のキャラクターとなります。

### 両方のラベルを更新します

```vb
# 両方のラベルを更新します
#
# クライアントラベル LastTarget および/または LastAttack を更新します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 後者のターゲットは両方のクライアント タグに使用されます。

    # 後者のターゲットは両方のクライアント タグに使用されます。
    VAR target = UO.LastTarget()
    IF UO.Exists(target) THEN
        UO.ClientMarkChar(3,target)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 後者のターゲットは両方のクライアント タグに使用されます。

### 間違った行動

```vb
# 間違った行動
#
# クライアントラベル LastTarget および/または LastAttack を更新します。
#
# Unit - 戻り値はありません。

SUB Main()
    # ゼロはアクション セットの一部ではないため、エラー メッセージが表示されます。

    # ゼロはアクション セットの一部ではないため、エラー メッセージが表示されます。
    UO.ClientMarkChar(0,'self')
END SUB
```

**パラメーターと実行の説明:**

- ゼロはアクション セットの一部ではないため、エラー メッセージが表示されます。

---

[ru](API-UO-ClientMarkChar) · [en](API-UO-ClientMarkChar-en) · [uk](API-UO-ClientMarkChar-uk) · [de](API-UO-ClientMarkChar-de) · [fr](API-UO-ClientMarkChar-fr) · [it](API-UO-ClientMarkChar-it) · [es](API-UO-ClientMarkChar-es) · [zh-tw](API-UO-ClientMarkChar-zh-tw) · [ja](API-UO-ClientMarkChar-ja) · [ko](API-UO-ClientMarkChar-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
