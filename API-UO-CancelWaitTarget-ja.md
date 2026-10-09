# UO.CancelWaitTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

準備された十字線の応答をクリアします。

## 正確な構文

```text
UO.CancelWaitTarget() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 戻り値はありません。別の回線で電話してください。 true/false、serial、または type としては使用しないでください。互換性のあるフォームのメタデータ Any は、実際の結果 Unit を変更しません。

## 動作

- すでにサーバーに送信された応答は取り消されません。
- 開いているカーソルはアクティブのままです。後で手動で処理できます。
- キューはクライアントに共通です。キューのクリアは、すべてのプロシージャの準備された応答に適用されます。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

準備された十字線の応答をクリアします。この段階で、`CancelWaitTarget` が呼び出されます。すでにサーバーに送信された応答は取り消されません。開いているカーソルはアクティブのままです。後で手動で処理できます。キューはクライアントに共通です。キューのクリアは、すべてのプロシージャの準備された応答に適用されます。

```csharp
case "cancelwaittarget": bridge.CancelWaitTarget(); return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. CancelWaitTarget

`CancelWaitTarget` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void CancelWaitTarget() => Invoke(_manager.ClearPendingTargets);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `CancelWaitTarget`.

外部コマンドの結果: Unit - 戻り値なし。別の回線で電話してください。 true/false、serial、または type としては使用しないでください。互換性のあるフォームのメタデータ Any は、実際の結果 Unit を変更しません。


## 使用例

### 準備を削除します

```vb
# 準備を削除します
#
# 準備された十字線の応答をクリアします。
#
# Unit - 戻り値はありません。別の回線で電話してください。 true/false、serial、または type としては使用しないでください。互換性のあるフォームのメタデータ Any
# は、実際の結果 Unit を変更しません。

SUB Main()
    # 議論はありません。
    # self に対する保留中の応答は削除されます。

    # 議論はありません。
    UO.WaitTargetSelf()
    UO.CancelWaitTarget()
END SUB
```

**パラメーターと実行の説明:**

- 議論はありません。
- self に対する保留中の応答は削除されます。

### 以前に準備したポイントを置き換える

```vb
# 以前に準備したポイントを置き換える
#
# 準備された十字線の応答をクリアします。
#
# Unit - 戻り値はありません。別の回線で電話してください。 true/false、serial、または type としては使用しないでください。互換性のあるフォームのメタデータ Any
# は、実際の結果 Unit を変更しません。

SUB Main()
    # 1445/1690/0 は、世界の新しいポイントの例です。
    # 古い回答は、新しい目標を設定する前に削除されます。

    # 1445/1690/0 は、世界の新しいポイントの例です。
    UO.CancelWaitTarget()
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
# 準備された十字線の応答をクリアします。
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
        UO.CancelWaitTarget()
    END IF
END SUB
```

**パラメーターと実行の説明:**

- WAIT=1000 ミリ秒は、この例の制限です。
- スキルの成功ではなく、残りのキューがチェックされます。サーバー十字線がない場合、次の外部コマンドは古い応答を受信しません。

---

[ru](API-UO-CancelWaitTarget) · [en](API-UO-CancelWaitTarget-en) · [uk](API-UO-CancelWaitTarget-uk) · [de](API-UO-CancelWaitTarget-de) · [fr](API-UO-CancelWaitTarget-fr) · [it](API-UO-CancelWaitTarget-it) · [es](API-UO-CancelWaitTarget-es) · [zh-tw](API-UO-CancelWaitTarget-zh-tw) · [ja](API-UO-CancelWaitTarget-ja) · [ko](API-UO-CancelWaitTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
