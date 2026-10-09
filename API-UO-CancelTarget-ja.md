# UO.CancelTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

アクティブなカーソルをキャンセルし、準備された十字線の応答をクリアします。

## 正確な構文

```text
UO.CancelTarget() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 戻り値はありません。別の回線で電話してください。 true/false、serial、または type としては使用しないでください。互換性のあるフォームのメタデータ Any は、実際の結果 Unit を変更しません。

## 動作

- すでにサーバーに送信された応答は取り消されません。
- ローカル callback スコープはキャンセルされます。アクティブなサーバー ターゲットの場合、ターゲットのキャンセルが送信されます。
- キューはクライアントに共通です。キューのクリアは、すべてのプロシージャの準備された応答に適用されます。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. CancelTarget

アクティブなカーソルをキャンセルし、準備された十字線の応答をクリアします。エラー分岐は NativeSubrutineException をスローします: 条件はコードで指定されます。すでにサーバーに送信された応答は取り消されません。ローカルの callback サイトがキャンセルされます。アクティブなサーバー ターゲットの場合、ターゲットのキャンセルが送信されます。キューはクライアントに共通です。キューのクリアは、すべてのプロシージャの準備された応答に適用されます。

```csharp
else CancelTarget();
                    break;
                case "unsetcatchbag": UnsetReceivingContainer(); break;
                case "version": SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}"); break;
                case "boxhack":
                case "fixtalk":
                case "fixwalk":
                    SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.");
                    break;
                case "shutdownwindows":
                    throw new NativeSubrutineException("shutdownwindows is intentionally blocked: scripts may not shut down Windows.");
                default:
                    throw new NativeSubrutineException($"{name}: unknown or unregistered legacy API route.");
            }
            return InjectionValue.Unit;
        }

        private static bool LegacyListEntryMatches(string entry, IReadOnlyList<InjectionValue> expected,
            bool valueStartsWithListName = true)
        {
            string[] fields = (entry ?? string.Empty).Split('|');
            if (expected == null || expected.Count == 0)
                return true;
            int offset = valueStartsWithListName ? 0 : 1;
            if (fields.Length < expected.Count + offset)
                return false;
            for (int index = 0; index < expected.Count; index++)
                if (!fields[index + offset].Equals(expected[index].ToString(),
                        StringComparison.OrdinalIgnoreCase))
                    return false;
            return true;
        }

        public void WaitGump(string triggerId)
        {
            string text = (triggerId ?? string.Empty).Trim();
            if (text.Contains('|') || text.Contains(','))
            {
                InjectionValue[] chain = text.Split(new[] { '|', ',' }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `CancelTarget`.

#### 2. CancelTarget

`CancelTarget` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階では、`GetWaitTargetQueue`、`IsTargeting`、`CancelTarget` が呼び出されます。

```csharp
public void CancelTarget()
        {
            var waitTargetQueue = bridge.GetWaitTargetQueue();
            if (waitTargetQueue.Length > 0 || bridge.IsTargeting() != 0)
            {
                bridge.CancelTarget();
                SystemMessage("Targeting cancelled");
            }
            else
                SystemMessage("Error: no target to cancel");
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `CancelTarget`.

#### 3. GetWaitTargetQueue

`GetWaitTargetQueue` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`GetPendingTargetSerials` が呼び出されます。

```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetWaitTargetQueue`.

#### 4. IsTargeting

`IsTargeting` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `IsTargeting`.

#### 5. CancelTarget

`CancelTarget` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`ClearPendingTargets` が呼び出されます。

```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `CancelTarget`.

外部コマンドの結果: Unit - 戻り値なし。別の回線で電話してください。 true/false、serial、または type としては使用しないでください。互換性のあるフォームのメタデータ Any は、実際の結果 Unit を変更しません。


## 使用例

### 準備を削除します

```vb
# 準備を削除します
#
# アクティブなカーソルをキャンセルし、準備された十字線の応答をクリアします。
#
# Unit - 戻り値はありません。別の回線で電話してください。 true/false、serial、または type としては使用しないでください。互換性のあるフォームのメタデータ Any
# は、実際の結果 Unit を変更しません。

SUB Main()
    # 議論はありません。
    # self に対する保留中の応答は削除されます。

    # 議論はありません。
    UO.WaitTargetSelf()
    UO.CancelTarget()
END SUB
```

**パラメーターと実行の説明:**

- 議論はありません。
- self に対する保留中の応答は削除されます。

### 以前に準備したポイントを置き換える

```vb
# 以前に準備したポイントを置き換える
#
# アクティブなカーソルをキャンセルし、準備された十字線の応答をクリアします。
#
# Unit - 戻り値はありません。別の回線で電話してください。 true/false、serial、または type としては使用しないでください。互換性のあるフォームのメタデータ Any
# は、実際の結果 Unit を変更しません。

SUB Main()
    # 1445/1690/0 は、世界の新しいポイントの例です。
    # 古い回答は、新しい目標を設定する前に削除されます。

    # 1445/1690/0 は、世界の新しいポイントの例です。
    UO.CancelTarget()
    UO.WaitTargetXYZ(1445, 1690, 0)
END SUB
```

**パラメーターと実行の説明:**

- 1445/1690/0 は、世界の新しいポイントの例です。
- 古い回答は、新しい目標を設定する前に削除されます。

### タイムアウト後の拒否

```vb
# タイムアウト後の拒否
#
# アクティブなカーソルをキャンセルし、準備された十字線の応答をクリアします。
#
# Unit - 戻り値はありません。別の回線で電話してください。 true/false、serial、または type としては使用しないでください。互換性のあるフォームのメタデータ Any
# は、実際の結果 Unit を変更しません。

SUB Main()
    # WAIT=1000 ミリ秒は、この例の制限です。
    # スキルの成功ではなく、残りのキューがチェックされます。サーバー十字線がない場合、次の外部コマンドは古い応答を受信しません。

    # WAIT=1000 ミリ秒は、この例の制限です。
    UO.WaitTargetSelf()
    UO.UseSkill('Anatomy')
    WAIT(1000)
    IF UO.IsWaitTargetActive() THEN
        UO.CancelTarget()
    END IF
END SUB
```

**パラメーターと実行の説明:**

- WAIT=1000 ミリ秒は、この例の制限です。
- スキルの成功ではなく、残りのキューがチェックされます。サーバー十字線がない場合、次の外部コマンドは古い応答を受信しません。

---

[ru](API-UO-CancelTarget) · [en](API-UO-CancelTarget-en) · [uk](API-UO-CancelTarget-uk) · [de](API-UO-CancelTarget-de) · [fr](API-UO-CancelTarget-fr) · [it](API-UO-CancelTarget-it) · [es](API-UO-CancelTarget-es) · [zh-tw](API-UO-CancelTarget-zh-tw) · [ja](API-UO-CancelTarget-ja) · [ko](API-UO-CancelTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
