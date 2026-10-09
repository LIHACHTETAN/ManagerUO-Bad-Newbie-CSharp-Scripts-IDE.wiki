# UO.LastStepQUsedDoor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

最後のコマンド StepQ を使用して、ドアを開けようとしたマークを読み取るか、手動で変更します。

## 正確な構文

```text
UO.LastStepQUsedDoor() -> Any
UO.LastStepQUsedDoor(value:Any) -> Any
```

## パラメーター

- `value` — オプションの整数。まさにこの数値が引数とともに保存されます。引数がない場合、読み取りが実行されます。

## 戻り値

Integer — 保存されたマーク。通常の StepQ はそれを 0 にリセットし、moveOpenDoor が有効な場合、TryOpenDoorForStep の結果を書き込みます: 試行が検出された場合は 1、それ以外の場合は 0。手動フォームでは他の番号も使用できます。これは、serial ドアまたはその開閉の確認ではありません。

## 動作

- このチェックでは、サーバーからドアのステータスを読み取りません。フォールバック呼び出し OpenDoor はゼロマークを変更しません。
- 接続/耐久により StepQ が早期に失敗した場合、リセットがまだ実行されていないため、以前の値が残る可能性があります。
- 通常のクライアント host では、この状態データは manager.GetPersistentState から取得し、同じ世界・プロファイルのスクリプト、チャット、マクロで共有します。単一スクリプト専用ではありません。別プロセスや明示的に独立した InjectionRuntimeState は別状態です。プロファイルの読み込み・消去で置き換わり、保存した serial は現在の世界で確認が必要です。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

最後のコマンド StepQ でドアを開けようとしたマークを読み取るか、手動で変更します。

登録フォーム:
```text
UO.LastStepQUsedDoor() -> Any
UO.LastStepQUsedDoor(value:Any) -> Any
```

このチェックでは、サーバーからドアのステータスを読み取りません。バックアップ呼び出し OpenDoor はゼロマークを変更しません。

テストされたフラグメント C#:
```csharp
case "laststepquseddoor":
                    if (arguments.Length > 0) state.LastStepUsedDoor = Arg(0);
                    return new InjectionValue(state.LastStepUsedDoor);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

Integer — 保存されたマーク。通常の StepQ はそれを 0 にリセットし、moveOpenDoor が有効な場合、TryOpenDoorForStep の結果を書き込みます: 試行が検出された場合は 1、それ以外の場合は 0。手動フォームでは他の番号も使用できます。これは、serial ドアまたはその開閉の確認ではありません。


## 使用例

### 既読マーク

```vb
# 既読マーク
#
# 最後のコマンド StepQ を使用して、ドアを開けようとしたマークを読み取るか、手動で変更します。
#
# Integer — 保存されたマーク。通常の StepQ は 0 にリセットされ、moveOpenDoor がオンになると
# 結果 TryOpenDoorForStep を書き込みます。試行が検出された場合は 1、それ以外の場合は 0。 Manual form
# allows other numbers.これは、serial ドアまたはその開閉の確認ではありません。

SUB Main()
    # 引数を指定しないと、保存されている数値が読み取られます。
    # UseObjectのIDとしては使用しないでください。

    UO.Print(STR(UO.LastStepQUsedDoor()))
END SUB
```

**パラメーターと実行の説明:**

- 引数を指定しないと、保存されている数値が読み取られます。
- UseObjectのIDとしては使用しないでください。

### ステップを試行する前にリセットしてください

```vb
# ステップを試行する前にリセットしてください
#
# 最後のコマンド StepQ を使用して、ドアを開けようとしたマークを読み取るか、手動で変更します。
#
# Integer — 保存されたマーク。通常の StepQ は 0 にリセットされ、moveOpenDoor がオンになると
# 結果 TryOpenDoorForStep を書き込みます。試行が検出された場合は 1、それ以外の場合は 0。 Manual form
# allows other numbers.これは、serial ドアまたはその開閉の確認ではありません。

SUB Main()
    # value=0 は前のマークをクリアします。 direction=2 - E; run=FALSE.
    # 結果のStepQとドアマークは意味が異なります。

    UO.LastStepQUsedDoor(0)
    VAR status = UO.StepQ(2, FALSE)
    UO.Print(STR(UO.LastStepQUsedDoor()))
END SUB
```

**パラメーターと実行の説明:**

- value=0 は前のマークをクリアします。 direction=2 - E; run=FALSE.
- 結果のStepQとドアマークは意味が異なります。

### Save and restore mark

```vb
# Save and restore mark
#
# 最後のコマンド StepQ を使用して、ドアを開けようとしたマークを読み取るか、手動で変更します。
#
# Integer — 保存されたマーク。通常の StepQ は 0 にリセットされ、moveOpenDoor がオンになると
# 結果 TryOpenDoorForStep を書き込みます。試行が検出された場合は 1、それ以外の場合は 0。 Manual form
# allows other numbers.これは、serial ドアまたはその開閉の確認ではありません。

SUB Main()
    # previous — saved value.
    # 手動回復では、ドアに対して何もアクションは実行されません。

    VAR previous = UO.LastStepQUsedDoor()
    UO.LastStepQUsedDoor(0)
    UO.Print(STR(UO.LastStepQUsedDoor()))
    UO.LastStepQUsedDoor(previous)
END SUB
```

**パラメーターと実行の説明:**

- previous — saved value.
- 手動回復では、ドアに対して何もアクションは実行されません。

---

[ru](API-UO-LastStepQUsedDoor) · [en](API-UO-LastStepQUsedDoor-en) · [uk](API-UO-LastStepQUsedDoor-uk) · [de](API-UO-LastStepQUsedDoor-de) · [fr](API-UO-LastStepQUsedDoor-fr) · [it](API-UO-LastStepQUsedDoor-it) · [es](API-UO-LastStepQUsedDoor-es) · [zh-tw](API-UO-LastStepQUsedDoor-zh-tw) · [ja](API-UO-LastStepQUsedDoor-ja) · [ko](API-UO-LastStepQUsedDoor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
