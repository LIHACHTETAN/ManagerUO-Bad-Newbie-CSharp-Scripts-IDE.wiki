# UO.DropHere

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

指定されたアイテム/スタック全体をキャラクターの現在のポイントの地面に転送します。

## 正確な構文

```text
UO.DropHere(object:Any) -> Integer
```

## パラメーター

- `object` — 特定の項目/文字の Serial: 数字、hex/10 進数文字列、self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus、または保存された名前 AddObject。これはtypeではありません。オブジェクトはロードされている必要があります。続行する前に、Exists を確認してください。

## 戻り値

Integer 1 — 転送リクエストはクライアントによって受け入れられました。 0 - 未完了。これはserialやサーバーの確認ではありません。

論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

## 動作

- フォームは 1 つの引数だけで登録されています。スタックの一部には、Drop(item,count) または MoveItem を使用します。
- X/Y/Z は通話中にキャラクターから取得されます。以前の DragItem は必要ありません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteLegacyManualAlias

指定されたアイテム/スタック全体をキャラクターの現在のポイントの地面に転送します。フォームは 1 つの引数だけで登録されています。スタックの一部には、Drop(item,count) または MoveItem を使用します。 X/Y/Z は通話中のキャラクターから取得されます。以前の DragItem は必要ありません。

```csharp
case "drophere":
                    if (arguments.Length > 0)
                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ())));
                    return InjectionValue.False;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

外部コマンドの結果: Integer 1 - 転送リクエストはクライアントによって受け入れられました。 0 - 未完了。これはserialやサーバーの確認ではありません。


## 使用例

### 既知のアイテムを投げる

```vb
# 既知のアイテムを投げる
#
# 指定されたアイテム/スタック全体をキャラクターの現在のポイントの地面に転送します。
#
# Integer 1 — 転送リクエストはクライアントによって受け入れられました。 0 - 未完了。これはserialやサーバーの確認ではありません。
#
# 論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF
# result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE
# に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

SUB Main()
    # object ～ serial、実際のものに置き換えます。
    # スタック全体がキャラクターに転送されます。

    # object ～ serial、実際のものに置き換えます。
    VAR ok = UO.DropHere(0x40001234)
END SUB
```

**パラメーターと実行の説明:**

- object ～ serial、実際のものに置き換えます。
- スタック全体がキャラクターに転送されます。

### 保存した名前を使用する

```vb
# 保存した名前を使用する
#
# 指定されたアイテム/スタック全体をキャラクターの現在のポイントの地面に転送します。
#
# Integer 1 — 転送リクエストはクライアントによって受け入れられました。 0 - 未完了。これはserialやサーバーの確認ではありません。
#
# 論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF
# result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE
# に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

SUB Main()
    # loot は AddObject によって指定されます。
    # Exists は、サーバーの移行許可ではなく、可用性をチェックします。

    # loot は AddObject によって指定されます。
    IF UO.Exists('loot') THEN
        VAR ok = UO.DropHere('loot')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- loot は AddObject によって指定されます。
- Exists は、サーバーの移行許可ではなく、可用性をチェックします。

### クライアントの拒否に対処する

```vb
# クライアントの拒否に対処する
#
# 指定されたアイテム/スタック全体をキャラクターの現在のポイントの地面に転送します。
#
# Integer 1 — 転送リクエストはクライアントによって受け入れられました。 0 - 未完了。これはserialやサーバーの確認ではありません。
#
# 論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF
# result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE
# に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

SUB Main()
    # ok — Integer 1/0.
    # サーバー結果を確認するには、アイテムの位置とコンテナを個別に確認してください。

    # ok — Integer 1/0.
    VAR ok = UO.DropHere('loot')
    IF ok = 0 THEN
        UO.Print('Drop request was not accepted')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- ok — Integer 1/0.
- サーバー結果を確認するには、アイテムの位置とコンテナを個別に確認してください。

---

[ru](API-UO-DropHere) · [en](API-UO-DropHere-en) · [uk](API-UO-DropHere-uk) · [de](API-UO-DropHere-de) · [fr](API-UO-DropHere-fr) · [it](API-UO-DropHere-it) · [es](API-UO-DropHere-es) · [zh-tw](API-UO-DropHere-zh-tw) · [ja](API-UO-DropHere-ja) · [ko](API-UO-DropHere-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
