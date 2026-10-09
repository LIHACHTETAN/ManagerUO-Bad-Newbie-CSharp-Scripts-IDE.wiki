# UO.WaitForClientTargetResponse

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ローカル選択 ClientRequestObjectTarget/ClientRequestTileTarget が完了するまで待機します。

## 正確な構文

```text
UO.WaitForClientTargetResponse(MaxWaitTimeMS:Any) -> Any
```

## パラメーター

- `MaxWaitTimeMS` — ミリ秒単位の最大時間。 0 と負の値を指定すると、無期限に待機することなく 1 回のチェックが行われます。

## 戻り値

Integer 1 - キャンセルを含む応答がすでに受信されています。 0 - タイムアウトが経過しました。 1 の場合も、ClientTargetResponse の長さを確認してください。 0ではカーソル自体は自動で閉じません。

論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

## 動作

- 待機はスクリプト スレッド内で最大 25 ミリ秒の間隔で発生し、スクリプトを停止すると中断されます。
- 前の ClientRequest* がないと、新しい選択は開始されません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

ローカル選択 ClientRequestObjectTarget/ClientRequestTileTarget の完了を待ちます。

登録フォーム:
```text
UO.WaitForClientTargetResponse(MaxWaitTimeMS:Any) -> Any
```

待機はスクリプト スレッド内で最大 25 ミリ秒の間隔で発生し、スクリプトを停止すると中断されます。

テストされたフラグメント C#:
```csharp
case "waitforclienttargetresponse": return new InjectionValue(bridge.WaitForClientTargetResponse(Arg(0)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. WaitForClientTargetResponse

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

前の ClientRequest* がないと、新しい選択は開始されません。

テストされたフラグメント C#:
```csharp
public int WaitForClientTargetResponse(int maxWaitMs)
        {
            DateTime deadline = DateTime.UtcNow.AddMilliseconds(Math.Max(0, maxWaitMs));
            do
            {
                if (_clientTargetResponsePresent) return 1;
                if (DateTime.UtcNow >= deadline) return 0;
                Wait(Math.Min(25, Math.Max(1, maxWaitMs)));
            } while (true);
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `WaitForClientTargetResponse`.

Integer 1 - キャンセルを含む応答がすでに受信されています。 0 - タイムアウトが経過しました。 1 の場合も、ClientTargetResponse の長さを確認してください。 0ではカーソル自体は自動で閉じません。


## 使用例

### アイテムまたはキャラクターを選択してください

```vb
# アイテムまたはキャラクターを選択してください
#
# ローカル選択 ClientRequestObjectTarget/ClientRequestTileTarget が完了するまで待機します。
#
# Integer 1 - キャンセルを含む応答はすでに受信されています。 0 - タイムアウトが経過しました。 1 ではすべて同じです
# ClientTargetResponseの長さを確認してください。 0 では、カーソル自体は自動的に閉じません。

SUB Main()
    # 5000 — [待機タイムアウト] (ミリ秒単位) をクリックします。新しいクエリは前の結果をリセットします。
    # 5 つのフィールドの配列は、選択されたオブジェクトを示します。 result[0] - type ではなく、serial。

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
# ローカル選択 ClientRequestObjectTarget/ClientRequestTileTarget が完了するまで待機します。
#
# Integer 1 - キャンセルを含む応答はすでに受信されています。 0 - タイムアウトが経過しました。 1 ではすべて同じです
# ClientTargetResponseの長さを確認してください。 0 では、カーソル自体は自動的に閉じません。

SUB Main()
    # result[1] - graphic、result[2]/[3]/[4] - X/Y/Z。ワールド タイル serial result[0] は 0 と同等です。
    # タイプ、座標、serial は別のフィールドです。この配列には静的なレイヤー インデックスがありません。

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
# ローカル選択 ClientRequestObjectTarget/ClientRequestTileTarget が完了するまで待機します。
#
# Integer 1 - キャンセルを含む応答はすでに受信されています。 0 - タイムアウトが経過しました。 1 ではすべて同じです
# ClientTargetResponseの長さを確認してください。 0 では、カーソル自体は自動的に閉じません。

SUB Main()
    # CancelTarget はローカル選択をキャンセルします。 callback は空の結果を返します。
    # ClientTargetResponsePresent は 1 を返しますが、配列の長さは 0 です。 result[0]にアクセスしないでください。
    # 長さのチェック。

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

[ru](API-UO-WaitForClientTargetResponse) · [en](API-UO-WaitForClientTargetResponse-en) · [uk](API-UO-WaitForClientTargetResponse-uk) · [de](API-UO-WaitForClientTargetResponse-de) · [fr](API-UO-WaitForClientTargetResponse-fr) · [it](API-UO-WaitForClientTargetResponse-it) · [es](API-UO-WaitForClientTargetResponse-es) · [zh-tw](API-UO-WaitForClientTargetResponse-zh-tw) · [ja](API-UO-WaitForClientTargetResponse-ja) · [ko](API-UO-WaitForClientTargetResponse-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
