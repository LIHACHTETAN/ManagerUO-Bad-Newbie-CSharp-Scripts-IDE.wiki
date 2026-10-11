[Українська](API-UO-DropCheckCoord) · [Русский](RU-API-UO-DropCheckCoord) · [English](EN-API-UO-DropCheckCoord) · [Deutsch](DE-API-UO-DropCheckCoord) · [Français](FR-API-UO-DropCheckCoord) · [Italiano](IT-API-UO-DropCheckCoord) · [Español](ES-API-UO-DropCheckCoord) · [繁體中文](ZH-TW-API-UO-DropCheckCoord) · [日本語](JA-API-UO-DropCheckCoord) · [한국어](KO-API-UO-DropCheckCoord)

# UO.DropCheckCoord

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.DropCheckCoord();
dynamic UO.DropCheckCoord(object? arg0);
```

地面にアイテムをドロップするときの座標範囲チェックを読み取りまたは変更します。

## 引数

- `value` — オプションの値: 0 は無効になり、ゼロ以外の int は有効になります。引数がない場合、状態は読み取られるだけです。

## 戻り値

int 0/1 — 可能な記録後の現在の状態。どちらの形式も数値を返します。

## 動作

- MoveItemChecked が地面に割り当てられ、フラグがオンになると、キャラクターから2 セルを超えるチェビシェフ X/Y 距離が拒否されます。このチェックでは座標は変更されず、サーバーの転送許可もチェックされません。コンテナの割り当てはこのフラグに限定されません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。フラグの読み取り - 直接スクリプト

**引数と実行の流れ：**

- 読み取りは、現在の正規化された設定を返します。

```csharp
var enabled = UO.DropCheckCoord();
UO.Print(Convert.ToString(enabled));
```

### 2。範囲保護を有効にする - スクリプト機能

**引数と実行の流れ：**

- MoveItemChecked を介した地上移動は 2 マスに制限されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var enabled = UO.DropCheckCoord(1);
    UO.Print(Convert.ToString(enabled));
    return null;
}
```

### 3。設定の復元 - スクリプトクラス

**引数と実行の流れ：**

- 元の値が保存され、明示的に復元されます。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var old = UO.DropCheckCoord();
        var temporary = UO.DropCheckCoord(0);
        var restored = UO.DropCheckCoord(old);
        return null;
    }
}
```
