# UO.ClientTargetResponse

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

最後のローカル ClientRequest* の結果を配列にコピーします。

## 正確な構文

```text
UO.ClientTargetResponse() -> Any
```

## パラメーター

引数はありません。

## 戻り値

5 つの Integer のうち Array: [0]=serial オブジェクト (地面/静止付近の 0)、[1]=graphic/type、[2]=X、[3]=Y、 [4]=Z。選択前、新しいリクエストによってリセットされた後、またはキャンセルまたは不適切な選択時に、空の配列が返されます。 hue、map、静的レイヤー インデックス、land/static 属性がありません。これは名前付きフィールドを持つオブジェクトではありません。

## 動作

- 読み取りによって結果は消費されません。結果は再度読み取ることができます。新しい ClientRequest* がこれに置き換わります。
- インデックスにアクセスする前に、必ず GetArrayLength(result)=5 を確認してください。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

最後のローカル ClientRequest* の結果を配列にコピーします。この段階で、`ClientTargetResponse` が呼び出されます。読み取りによって結果は消費されません。結果は再度読み取ることができます。新しい ClientRequest* がこれに置き換わります。インデックスにアクセスする前に、必ず GetArrayLength(result)=5 を確認してください。

```csharp
case "clienttargetresponse":
                    return new InjectionValue(bridge.ClientTargetResponse().Select(value => new InjectionValue(value)).ToArray());
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. ClientTargetResponse

`ClientTargetResponse` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int[] ClientTargetResponse() => _clientTargetResponse.ToArray();
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `ClientTargetResponse`.

外部コマンドの結果: 5 つの Integer のうち Array: [0]=serial オブジェクト (地面/静止付近の 0)、[1]=graphic/type、[2]=X、[3]=Y、 [4]=Z。選択前、新しいリクエストによってリセットされた後、またはキャンセルまたは不適切な選択時に、空の配列が返されます。 hue、map、静的レイヤー インデックス、land/static 属性がありません。これは名前付きフィールドを持つオブジェクトではありません。


## 使用例

### アイテムまたはキャラクターを選択してください

```vb
# アイテムまたはキャラクターを選択してください
#
# 最後のローカル ClientRequest* の結果を配列にコピーします。
#
# 5 つの Integer のうち Array: [0]=serial オブジェクト (地面/静止付近の 0)、[1]=graphic/type、[2]=X、[3]=Y、
# [4]=Z。選択前、新しいリクエストによってリセットされた後、またはキャンセルまたは不適切な選択時に、空の配列が返されます。 hue、map、静的レイヤー
# インデックス、land/static 属性がありません。これは名前付きフィールドを持つオブジェクトではありません。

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
# 最後のローカル ClientRequest* の結果を配列にコピーします。
#
# 5 つの Integer のうち Array: [0]=serial オブジェクト (地面/静止付近の 0)、[1]=graphic/type、[2]=X、[3]=Y、
# [4]=Z。選択前、新しいリクエストによってリセットされた後、またはキャンセルまたは不適切な選択時に、空の配列が返されます。 hue、map、静的レイヤー
# インデックス、land/static 属性がありません。これは名前付きフィールドを持つオブジェクトではありません。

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
# 最後のローカル ClientRequest* の結果を配列にコピーします。
#
# 5 つの Integer のうち Array: [0]=serial オブジェクト (地面/静止付近の 0)、[1]=graphic/type、[2]=X、[3]=Y、
# [4]=Z。選択前、新しいリクエストによってリセットされた後、またはキャンセルまたは不適切な選択時に、空の配列が返されます。 hue、map、静的レイヤー
# インデックス、land/static 属性がありません。これは名前付きフィールドを持つオブジェクトではありません。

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

[ru](API-UO-ClientTargetResponse) · [en](API-UO-ClientTargetResponse-en) · [uk](API-UO-ClientTargetResponse-uk) · [de](API-UO-ClientTargetResponse-de) · [fr](API-UO-ClientTargetResponse-fr) · [it](API-UO-ClientTargetResponse-it) · [es](API-UO-ClientTargetResponse-es) · [zh-tw](API-UO-ClientTargetResponse-zh-tw) · [ja](API-UO-ClientTargetResponse-ja) · [ko](API-UO-ClientTargetResponse-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
