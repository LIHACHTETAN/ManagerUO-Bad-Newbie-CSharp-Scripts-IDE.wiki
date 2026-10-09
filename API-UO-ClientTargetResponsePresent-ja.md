# UO.ClientTargetResponsePresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

最後のローカル選択リクエストに対する応答が受信されたかどうかを確認します。

## 正確な構文

```text
UO.ClientTargetResponsePresent() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Integer 1 - callback はキャンセルを含めてすでに応答しています。 0 - 新しい選択はまだ完了していません。値 1 はオブジェクトの存在を保証しません。キャンセルされると、ClientTargetResponse は空の Array を返します。

論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

## 動作

- これはサーバーサイトの存在を意味するものではなく、WaitTarget キューについても説明しません。
- 結果を読んでもこのフラグはクリアされません。次の ClientRequest* によってリセットされます。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

最後のローカル選択リクエストに対する応答が受信されたかどうかを確認します。この段階で、`ClientTargetResponsePresent` が呼び出されます。これはサーバーサイトの存在を意味するものではなく、WaitTarget キューについても説明しません。結果を読んでもこのフラグはクリアされません。次の ClientRequest* によってリセットされます。

```csharp
case "clienttargetresponsepresent": return new InjectionValue(bridge.ClientTargetResponsePresent());
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. ClientTargetResponsePresent

`ClientTargetResponsePresent` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int ClientTargetResponsePresent() => _clientTargetResponsePresent ? 1 : 0;
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `ClientTargetResponsePresent`.

外部コマンドの結果: Integer 1 - callback はキャンセルを含めてすでに応答しています。 0 - 新しい選択はまだ完了していません。値 1 はオブジェクトの存在を保証しません。キャンセルされると、ClientTargetResponse は空の Array を返します。


## 使用例

### アイテムまたはキャラクターを選択してください

```vb
# アイテムまたはキャラクターを選択してください
#
# 最後のローカル選択リクエストに対する応答が受信されたかどうかを確認します。
#
# Integer 1 - callback はキャンセルを含めてすでに応答しています。 0 - 新しい選択はまだ完了していません。値 1
# はオブジェクトの存在を保証しません。キャンセルされると、ClientTargetResponse は空の Array を返します。
#
# 論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF
# result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE
# に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

SUB Main()
    # 5000 — [待機タイムアウト] (ミリ秒単位) をクリックします。新しいクエリは前の結果をリセットします。
    # 5 つのフィールドの配列は、選択されたオブジェクトを示します。 result[0] - type ではなく、serial。

    # 5000 — [待機タイムアウト] (ミリ秒単位) をクリックします。新しいクエリは前の結果をリセットします。
    UO.ClientRequestObjectTarget()
    IF UO.WaitForClientTargetResponse(5000) THEN
        VAR result = UO.ClientTargetResponse()
        IF GetArrayLength(result) = 5 THEN
            UO.Print('Serial: ' + UO.Int2Hex(result[0]))
        ELSE
            UO.Print('Selection cancelled')
        END IF
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 5000 — [待機タイムアウト] (ミリ秒単位) をクリックします。新しいクエリは前の結果をリセットします。
- 5 つのフィールドの配列は、選択されたオブジェクトを示します。 result[0] - type ではなく、serial。

### 選択したタイルの座標を読み取ります

```vb
# 選択したタイルの座標を読み取ります
#
# 最後のローカル選択リクエストに対する応答が受信されたかどうかを確認します。
#
# Integer 1 - callback はキャンセルを含めてすでに応答しています。 0 - 新しい選択はまだ完了していません。値 1
# はオブジェクトの存在を保証しません。キャンセルされると、ClientTargetResponse は空の Array を返します。
#
# 論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF
# result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE
# に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

SUB Main()
    # result[1] - graphic、result[2]/[3]/[4] - X/Y/Z。ワールド タイル serial result[0] は 0 と同等です。
    # タイプ、座標、serial は別のフィールドです。この配列には静的なレイヤー インデックスがありません。

    # result[1] - graphic、result[2]/[3]/[4] - X/Y/Z。ワールド タイル serial result[0] は 0 と同等です。
    UO.ClientRequestTileTarget()
    IF UO.WaitForClientTargetResponse(5000) THEN
        VAR result = UO.ClientTargetResponse()
        IF GetArrayLength(result) = 5 THEN
            UO.Print('Type: ' + UO.Int2Hex(result[1]))
            UO.Print(STR(result[2]) + ',' + STR(result[3]) + ',' + STR(result[4]))
        END IF
    END IF
END SUB
```

**パラメーターと実行の説明:**

- result[1] - graphic、result[2]/[3]/[4] - X/Y/Z。ワールド タイル serial result[0] は 0 と同等です。
- タイプ、座標、serial は別のフィールドです。この配列には静的なレイヤー インデックスがありません。

### キャンセルは応答ですが、オブジェクトではありません

```vb
# キャンセルは応答ですが、オブジェクトではありません
#
# 最後のローカル選択リクエストに対する応答が受信されたかどうかを確認します。
#
# Integer 1 - callback はキャンセルを含めてすでに応答しています。 0 - 新しい選択はまだ完了していません。値 1
# はオブジェクトの存在を保証しません。キャンセルされると、ClientTargetResponse は空の Array を返します。
#
# 論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF
# result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE
# に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

SUB Main()
    # CancelTarget はローカル選択をキャンセルします。 callback は空の結果を返します。
    # ClientTargetResponsePresent は 1 を返しますが、配列の長さは 0 です。長さを確認せずに result[0] にアクセスしないでください。

    # CancelTarget はローカル選択をキャンセルします。 callback は空の結果を返します。
    UO.ClientRequestObjectTarget()
    UO.CancelTarget()
    IF UO.ClientTargetResponsePresent() THEN
        VAR result = UO.ClientTargetResponse()
        UO.Print('Fields: ' + STR(GetArrayLength(result)))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- CancelTarget はローカル選択をキャンセルします。 callback は空の結果を返します。
- ClientTargetResponsePresent は 1 を返しますが、配列の長さは 0 です。長さを確認せずに result[0] にアクセスしないでください。

---

[ru](API-UO-ClientTargetResponsePresent) · [en](API-UO-ClientTargetResponsePresent-en) · [uk](API-UO-ClientTargetResponsePresent-uk) · [de](API-UO-ClientTargetResponsePresent-de) · [fr](API-UO-ClientTargetResponsePresent-fr) · [it](API-UO-ClientTargetResponsePresent-it) · [es](API-UO-ClientTargetResponsePresent-es) · [zh-tw](API-UO-ClientTargetResponsePresent-zh-tw) · [ja](API-UO-ClientTargetResponsePresent-ja) · [ko](API-UO-ClientTargetResponsePresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
