# UO.WaitForTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

アクティブなターゲット カーソルがタイムアウト内に表示されるまで待機します。

## 正確な構文

```text
UO.WaitForTarget(MaxWaitTimeMS:Any) -> Any
```

## パラメーター

- `MaxWaitTimeMS` — ミリ秒単位の最大待機時間。ゼロと負の値を指定すると、即時に 1 つのチェックが行われます。終わりのない待ち時間ではありません。

## 戻り値

Integer 1 — カーソルは検証中にアクティブでした。 0 - カーソルなしでタイムアウト。地元の callback 照準器もこのテストを満たしています。これは、準備された WaitTarget の使用を確認するものではありません。自動応答は、チェックする前にすでにカーソルを使い果たしている可能性があります。

論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

## 動作

- チェックはスクリプト スレッド内で最大 25 ミリ秒の一時停止を伴って実行され、スクリプト スレッドを停止することで中断できます。
- メソッド自体は十字線を作成したり、ターゲットを選択したりしません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

アクティブなターゲット カーソルがタイムアウト内に表示されるまで待機します。

登録フォーム:
```text
UO.WaitForTarget(MaxWaitTimeMS:Any) -> Any
```

チェックはスクリプト スレッド内で最大 25 ミリ秒の一時停止を伴って実行され、スクリプト スレッドを停止することで中断できます。

テストされたフラグメント C#:
```csharp
case "waitfortarget": return new InjectionValue(bridge.WaitUntilTargeting(Arg(0)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. WaitUntilTargeting

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

メソッド自体は十字線を作成したり、ターゲットを選択したりしません。

テストされたフラグメント C#:
```csharp
public int WaitUntilTargeting(int maxWaitMs)
        {
            DateTime deadline = DateTime.UtcNow.AddMilliseconds(Math.Max(0, maxWaitMs));
            do
            {
                if (IsTargeting() != 0) return 1;
                if (DateTime.UtcNow >= deadline) return 0;
                Wait(Math.Min(25, Math.Max(1, maxWaitMs)));
            } while (true);
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `WaitUntilTargeting`.

Integer 1 — カーソルは検証中にアクティブでした。 0 - カーソルなしでタイムアウト。地元の callback 照準器もこのテストを満たしています。これは、準備された WaitTarget の使用を確認するものではありません。自動応答は、チェックする前にすでにカーソルを使い果たしている可能性があります。


## 使用例

### スキルサイトに期待

```vb
# スキルサイトに期待
#
# アクティブなターゲット カーソルがタイムアウト内に表示されるまで待機します。
#
# Integer 1 — カーソルはテスト中にアクティブでした。 0 - カーソルなしでタイムアウト。地元
# callback サイトもこのテストを満たしています。これは使用証明ではありません
# WaitTarget によって準備されました: 自動応答はチェックする前にすでにカーソルを使い果たしている可能性があります。

SUB Main()
    # MaxWaitTimeMS=3000 の場合、self が選択されます。
    # WaitTargetSelf は事前設定されていません。この例では明示的に答えています。

    UO.UseSkill('Anatomy')
    IF UO.WaitForTarget(3000) THEN
        UO.TargetToObject('self')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- MaxWaitTimeMS=3000 の場合、self が選択されます。
- WaitTargetSelf は事前設定されていません。この例では明示的に答えています。

### 1 つのチェック

```vb
# 1 つのチェック
#
# アクティブなターゲット カーソルがタイムアウト内に表示されるまで待機します。
#
# Integer 1 — カーソルはテスト中にアクティブでした。 0 - カーソルなしでタイムアウト。地元
# callback サイトもこのテストを満たしています。これは使用証明ではありません
# WaitTarget によって準備されました: 自動応答はチェックする前にすでにカーソルを使い果たしている可能性があります。

SUB Main()
    # MaxWaitTimeMS=0.
    # ready - 1 または 0;長い休止期間はありません。

    VAR ready = UO.WaitForTarget(0)
    UO.Print(STR(ready))
END SUB
```

**パラメーターと実行の説明:**

- MaxWaitTimeMS=0.
- ready - 1 または 0;長い休止期間はありません。

### ハンドルタイムアウト

```vb
# ハンドルタイムアウト
#
# アクティブなターゲット カーソルがタイムアウト内に表示されるまで待機します。
#
# Integer 1 — カーソルはテスト中にアクティブでした。 0 - カーソルなしでタイムアウト。地元
# callback サイトもこのテストを満たしています。これは使用証明ではありません
# WaitTarget によって準備されました: 自動応答はチェックする前にすでにカーソルを使い果たしている可能性があります。

SUB Main()
    # 500 - 0.5秒。
    # 視界がない場合は、アクションまたはその自動処理の失敗を意味する可能性があります: 確認してください。
    # ゲーム雑誌。

    IF UO.WaitForTarget(500) = 0 THEN
        UO.CancelWaitTarget()
        UO.Print('Cursor did not arrive')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 500 - 0.5秒。
- 視界がない場合は、アクションが失敗したか、自動的に処理されている可能性があります。ゲーム ログを確認してください。

---

[ru](API-UO-WaitForTarget) · [en](API-UO-WaitForTarget-en) · [uk](API-UO-WaitForTarget-uk) · [de](API-UO-WaitForTarget-de) · [fr](API-UO-WaitForTarget-fr) · [it](API-UO-WaitForTarget-it) · [es](API-UO-WaitForTarget-es) · [zh-tw](API-UO-WaitForTarget-zh-tw) · [ja](API-UO-WaitForTarget-ja) · [ko](API-UO-WaitForTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
