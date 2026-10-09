# UO.ClientRequestObjectTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

アイテムまたはキャラクターを手動で選択するためのローカル十字線を開きます。

## 正確な構文

```text
UO.ClientRequestObjectTarget() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 戻り値はありません。別の回線で電話してください。 true/false、serial、または type としては使用しないでください。互換性のあるフォームのメタデータ Any は、実際の結果 Unit を変更しません。

## 動作

- この runtime の以前の結果はリセットされます。コマンドはクリックを待たずにすぐに戻ります。
- 結果は、WaitForClientTargetResponse または ClientTargetResponsePresent の後に、ClientTargetResponse を通じて読み取られます。
- 実行中のプロシージャを停止すると、そのプロシージャに属するスコープが最も近いフレームから削除されます。別のリクエストがすでにカーソルを置き換えている場合、それをキャンセルしても影響を受けません。
- 1 つのクライアント インターフェイスの十字線を 2 つの独立した手動選択に同時に使用することはできません。前のリクエストが処理されるまで、新しいリクエストを開始しないでください。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

アイテムまたはキャラクターを手動で選択するためのローカル十字線を開きます。この段階で、`RequestClientTarget` が呼び出されます。この runtime の以前の結果はリセットされます。コマンドはクリックを待たずにすぐに戻ります。結果は、WaitForClientTargetResponse または ClientTargetResponsePresent の後に、ClientTargetResponse を通じて読み取られます。実行中のプロシージャを停止すると、そのプロシージャに属するスコープが最も近いフレームから削除されます。別のリクエストがすでにカーソルを置き換えている場合、それをキャンセルしても影響を受けません。 1 つのクライアント インターフェイスの十字線を 2 つの独立した手動選択に同時に使用することはできません。前のリクエストが処理されるまで、新しいリクエストを開始しないでください。

```csharp
case "clientrequestobjecttarget": bridge.RequestClientTarget(false); return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. RequestClientTarget

`RequestClientTarget` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`ReleaseObjectSelection` が呼び出されます。

```csharp
public void RequestClientTarget(bool tileTarget)
        {
            int request = Interlocked.Increment(ref _clientTargetRequest);
            _clientTargetResponsePresent = false;
            _clientTargetResponse = Array.Empty<int>();
            Invoke(() =>
            {
                _clientTargetCancellation.Unregister();
                Action<GameObject> callback = target =>
                {
                    if (request != Volatile.Read(ref _clientTargetRequest))
                        return;
                    _clientTargetCancellation.Unregister();
                    if (target == null || (!tileTarget && !(target is Entity)))
                        _clientTargetResponse = Array.Empty<int>();
                    else
                    {
                        int serial = target is Entity entity ? (int)entity.Serial : 0;
                        _clientTargetResponse = new[] { serial, (int)target.Graphic, target.X, target.Y, target.Z };
                    }
                    _clientTargetResponsePresent = true;
                };
                _world.TargetManager.SetTargeting(callback, 0, TargetType.Neutral);
                // Cancellation may run on a worker thread. Queue ownership-checked
                // cleanup without waiting for the game thread or clearing a newer cursor.
                _clientTargetCancellation = _cancellationToken.Register(
                    () => _manager.ReleaseObjectSelection(callback));
            });
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `RequestClientTarget`.

外部コマンドの結果: Unit - 戻り値なし。別の回線で電話してください。 true/false、serial、または type としては使用しないでください。互換性のあるフォームのメタデータ Any は、実際の結果 Unit を変更しません。


## 使用例

### アイテムまたはキャラクターを選択してください

```vb
# アイテムまたはキャラクターを選択してください
#
# アイテムまたはキャラクターを手動で選択するためのローカル十字線を開きます。
#
# Unit - 戻り値はありません。別の回線で電話してください。 true/false、serial、または type としては使用しないでください。互換性のあるフォームのメタデータ Any
# は、実際の結果 Unit を変更しません。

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
# アイテムまたはキャラクターを手動で選択するためのローカル十字線を開きます。
#
# Unit - 戻り値はありません。別の回線で電話してください。 true/false、serial、または type としては使用しないでください。互換性のあるフォームのメタデータ Any
# は、実際の結果 Unit を変更しません。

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
# アイテムまたはキャラクターを手動で選択するためのローカル十字線を開きます。
#
# Unit - 戻り値はありません。別の回線で電話してください。 true/false、serial、または type としては使用しないでください。互換性のあるフォームのメタデータ Any
# は、実際の結果 Unit を変更しません。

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

[ru](API-UO-ClientRequestObjectTarget) · [en](API-UO-ClientRequestObjectTarget-en) · [uk](API-UO-ClientRequestObjectTarget-uk) · [de](API-UO-ClientRequestObjectTarget-de) · [fr](API-UO-ClientRequestObjectTarget-fr) · [it](API-UO-ClientRequestObjectTarget-it) · [es](API-UO-ClientRequestObjectTarget-es) · [zh-tw](API-UO-ClientRequestObjectTarget-zh-tw) · [ja](API-UO-ClientRequestObjectTarget-ja) · [ko](API-UO-ClientRequestObjectTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
