[Українська](API-UO-TicksSkill) · [Русский](RU-API-UO-TicksSkill) · [English](EN-API-UO-TicksSkill) · [Deutsch](DE-API-UO-TicksSkill) · [Français](FR-API-UO-TicksSkill) · [Italiano](IT-API-UO-TicksSkill) · [Español](ES-API-UO-TicksSkill) · [繁體中文](ZH-TW-API-UO-TicksSkill) · [日本語](JA-API-UO-TicksSkill) · [한국어](KO-API-UO-TicksSkill)

# UO.TicksSkill

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.TicksSkill();
```

保存されたマークTicksSkillを読み取ります。

## 引数

パラメータはありません。

## 戻り値

int — ランタイムの開始から 10 分の 1 秒で UO.Timer をマークします。 0 - マークがまだ設定されていない、またはイベントが最初の 10 分の 1 秒以内に発生しました。ミリ秒やカレンダー時間ではありません。

## 動作

- フィールド ticksSkill を返します。正常に受け入れられた UseSkill/UseSkillAtTarget によって更新されます。すべての手動/サーバーアクティビティを自動的に監視するわけではありません。コマンド自体はマークを変更しません。
- UO.Timer() - マークは年齢を 10 分の 1 秒単位で計算します。異なるランタイム間ではマークは比較されません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.TicksSkill();
UO.Print("TicksSkill: " + Convert.ToString(result));
```

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 保存されたマークTicksSkillを読み取ります。

```csharp
var stamp = UO.TicksSkill();
UO.Print(stamp);
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- フィールド ticksSkill を返します。正常に受け入れられた UseSkill/UseSkillAtTarget によって更新されます。すべての手動/サーバーアクティビティを自動的に監視するわけではありません。コマンド自体はマークを変更しません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var stamp = UO.TicksSkill();
    var ageTenths = UO.Timer() - stamp;
    UO.Print(ageTenths);
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- UO.Timer() - マークは年齢を 10 分の 1 秒単位で計算します。異なるランタイム間ではマークは比較されません。

## スキル

[スキル](JA-Skill-Catalog)

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var before = UO.TicksSkill();
        UO.Wait(250);
        var after = UO.TicksSkill();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

### `UO.TicksSkill()` — `UO.TicksSkill()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.TicksSkill`](JA-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuoticksskill).

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int TicksSkill() => ticksSkill;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
