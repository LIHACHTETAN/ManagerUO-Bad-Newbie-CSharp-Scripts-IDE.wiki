# UO.TicksTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

WaitTargetObject/WaitTargetTile およびその呼び出しシェルを介して、ターゲットの最後のプロビジョニング タイムスタンプを読み取ります。

## 正確な構文

```text
UO.TicksTarget() -> Integer
```

## パラメーター

引数はありません。

## 戻り値

Integer — 準備時の UO.Timer の値 (runtime の起動から 10 分の 1 秒)。最初のそのような準備の前 - 0。これはマークであり、待機期間、ミリ秒、ID ターゲットではありません。

## 動作

- 即時 TargetToObject/TargetToTile/TargetToXYZ はキューを準備せず、このマークを更新しません。
- 一部の検索コマンドは、bridge を通じて直接答えを返します。 TicksTarget は、target が変更される世界時ではありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. TicksTarget

WaitTargetObject/WaitTargetTile およびその呼び出しシェルを介して、ターゲットの最後のプロビジョニング タイムスタンプを読み取ります。

登録フォーム:
```text
UO.TicksTarget() -> Integer
```

即時 TargetToObject/TargetToTile/TargetToXYZ はキューを準備せず、このマークを更新しません。

テストされたフラグメント C#:
```csharp
public int TicksTarget() => ticksTarget;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `TicksTarget`.

Integer — 準備時の UO.Timer の値 (runtime の起動から 10 分の 1 秒)。最初のそのような準備の前 - 0。これはマークであり、待機期間、ミリ秒、ID ターゲットではありません。


## 使用例

### 準備の瞬間を思い出してください

```vb
# 準備の瞬間を思い出してください
#
# WaitTargetObject/WaitTargetTile を介してターゲットの最後の準備のタイムスタンプとそのタイムスタンプを読み取ります。
# シェルを呼び出します。
#
# Integer — 準備時の UO.Timer の値 (runtime の起動から 10 分の 1 秒)。
# 最初のそのような準備の前 - 0。これはマークであり、タイムアウト、ミリ秒、ID ではありません。
# 目標。

SUB Main()
    # 引数はありません。 WaitTargetSelf は標高を更新します。
    # stamp は 10 分の 1 秒単位で測定されます。

    UO.WaitTargetSelf()
    VAR stamp = UO.TicksTarget()
    UO.Print(STR(stamp))
    UO.CancelWaitTarget()
END SUB
```

**パラメーターと実行の説明:**

- 引数はありません。 WaitTargetSelf は標高を更新します。
- stamp は 10 分の 1 秒単位で測定されます。

### 経過時間を計算する

```vb
# 経過時間を計算する
#
# WaitTargetObject/WaitTargetTile を介してターゲットの最後の準備のタイムスタンプとそのタイムスタンプを読み取ります。
# シェルを呼び出します。
#
# Integer — 準備時の UO.Timer の値 (runtime の起動から 10 分の 1 秒)。
# 最初のそのような準備の前 - 0。これはマークであり、タイムアウト、ミリ秒、ID ではありません。
# 目標。

SUB Main()
    # WAIT=250 ミリ秒。
    # elapsed マークは離散的であるため、通常は 250 ではなく、2 または 3 になります。

    UO.WaitTargetObject('self')
    WAIT(250)
    VAR elapsed = UO.Timer() - UO.TicksTarget()
    UO.Print('Tenths: ' + STR(elapsed))
    UO.CancelWaitTarget()
END SUB
```

**パラメーターと実行の説明:**

- WAIT=250 ミリ秒。
- elapsed マークは離散的であるため、通常は 250 ではなく、2 または 3 になります。

### 数値 serial が同じ時刻であることを確認します。

```vb
# 数値 serial が同じ時刻であることを確認します。
#
# WaitTargetObject/WaitTargetTile を介してターゲットの最後の準備のタイムスタンプとそのタイムスタンプを読み取ります。
# シェルを呼び出します。
#
# Integer — 準備時の UO.Timer の値 (runtime の起動から 10 分の 1 秒)。
# 最初のそのような準備の前 - 0。これはマークであり、タイムアウト、ミリ秒、ID ではありません。
# 目標。

SUB Main()
    # あなたのキャラクターの selfId - Integer serial。
    # 数値形式は文字列形式と同様にマークを更新します。 TicksTarget にはパラメータがありません。

    VAR selfId = UO.Hex2Int(UO.GetSerial('self'))
    UO.WaitTargetObject(selfId)
    UO.Print(STR(UO.TicksTarget()))
    UO.CancelWaitTarget()
END SUB
```

**パラメーターと実行の説明:**

- あなたのキャラクターの selfId - Integer serial。
- 数値形式は文字列形式と同様にマークを更新します。 TicksTarget にはパラメータがありません。

---

[ru](API-UO-TicksTarget) · [en](API-UO-TicksTarget-en) · [uk](API-UO-TicksTarget-uk) · [de](API-UO-TicksTarget-de) · [fr](API-UO-TicksTarget-fr) · [it](API-UO-TicksTarget-it) · [es](API-UO-TicksTarget-es) · [zh-tw](API-UO-TicksTarget-zh-tw) · [ja](API-UO-TicksTarget-ja) · [ko](API-UO-TicksTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
