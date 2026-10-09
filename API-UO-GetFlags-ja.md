# UO.GetFlags

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ローカルの既知のオブジェクトからビットマスク Entity.Flags を読み取ります。

## 正確な構文

```text
UO.GetFlags(id:Any) -> Integer
```

## パラメーター

- `id` — Serial オブジェクトまたはサポートされている名前 self/backpack/lasttarget/保存されたオブジェクト。 runtime では、数値文字列と 0x 文字列が許可されます。

## 戻り値

Integer - オリジナルの Entity.Flags。不明または欠落している Entity は 0 を返します。これはマスクであり、論理的な結果ではありません。

## 動作

- GetObject はリンクを解決し、その後 bridge.World.Get はゲーム ストリーム上の Entity.Flags を読み取ります。 null 値は、フラグまたはモデルのないオブジェクトを意味する可能性があります。 Exists はこれらのケースを分離します。このコマンドはステータスの更新を要求しません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. GetFlags

ローカルの既知のオブジェクトからビットマスク Entity.Flags を読み取ります。この段階で、`GetFlags` が呼び出されます。 GetObject はリンクを解決し、その後 bridge.World.Get はゲーム ストリーム上の Entity.Flags を読み取ります。 null 値は、フラグまたはモデルのないオブジェクトを意味する可能性があります。 Exists はこれらのケースを分離します。このコマンドはステータスの更新を要求しません。

```csharp
public int GetFlags(InjectionValue id) => bridge.GetFlags(GetObject(id));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetFlags`.

#### 2. GetFlags

`GetFlags` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`Get` が呼び出されます。

```csharp
public int GetFlags(int id) => Invoke(() => _world.Get((uint)id) is Entity entity ? (int)entity.Flags : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetFlags`.

外部コマンドの結果: Integer - 元の Entity.Flags。不明または欠落している Entity は 0 を返します。これはマスクであり、論理的な結果ではありません。


## 使用例

### 自分にフラグを立てる

```vb
# 自分にフラグを立てる
#
# ローカルの既知のオブジェクトからビットマスク Entity.Flags を読み取ります。
#
# Integer - オリジナルの Entity.Flags。不明または欠落している Entity は 0 を返します。これはマスクであり、論理的な結果ではありません。

SUB Main()
    # 現在のキャラクターのマスクが表示されます。

    # 現在のキャラクターのマスクが表示されます。
    VAR flags = UO.GetFlags('self')
    UO.Print(STR(flags))
END SUB
```

**パラメーターと実行の説明:**

- 現在のキャラクターのマスクが表示されます。

### 既知のターゲットフラグ

```vb
# 既知のターゲットフラグ
#
# ローカルの既知のオブジェクトからビットマスク Entity.Flags を読み取ります。
#
# Integer - オリジナルの Entity.Flags。不明または欠落している Entity は 0 を返します。これはマスクであり、論理的な結果ではありません。

SUB Main()
    # Exists チェックは、欠落しているモデルを識別します。

    # Exists チェックは、欠落しているモデルを識別します。
    VAR id = UO.LastTarget()
    IF UO.Exists(id) THEN
        VAR flags = UO.GetFlags(id)
        UO.Print(STR(flags))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- Exists チェックは、欠落しているモデルを識別します。

### serialがありません

```vb
# serialがありません
#
# ローカルの既知のオブジェクトからビットマスク Entity.Flags を読み取ります。
#
# Integer - オリジナルの Entity.Flags。不明または欠落している Entity は 0 を返します。これはマスクであり、論理的な結果ではありません。

SUB Main()
    # 通常、null serial は Entity と一致せず、0 を返します。

    # 通常、null serial は Entity と一致せず、0 を返します。
    VAR flags = UO.GetFlags(0)
    UO.Print(STR(flags))
END SUB
```

**パラメーターと実行の説明:**

- 通常、null serial は Entity と一致せず、0 を返します。

---

[ru](API-UO-GetFlags) · [en](API-UO-GetFlags-en) · [uk](API-UO-GetFlags-uk) · [de](API-UO-GetFlags-de) · [fr](API-UO-GetFlags-fr) · [it](API-UO-GetFlags-it) · [es](API-UO-GetFlags-es) · [zh-tw](API-UO-GetFlags-zh-tw) · [ja](API-UO-GetFlags-ja) · [ko](API-UO-GetFlags-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
