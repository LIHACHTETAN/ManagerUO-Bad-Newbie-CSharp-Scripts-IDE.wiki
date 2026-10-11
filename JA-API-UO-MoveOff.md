[Українська](API-UO-MoveOff) · [Русский](RU-API-UO-MoveOff) · [English](EN-API-UO-MoveOff) · [Deutsch](DE-API-UO-MoveOff) · [Français](FR-API-UO-MoveOff) · [Italiano](IT-API-UO-MoveOff) · [Español](ES-API-UO-MoveOff) · [繁體中文](ZH-TW-API-UO-MoveOff) · [日本語](JA-API-UO-MoveOff) · [한국어](KO-API-UO-MoveOff)

# UO.MoveOff

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.MoveOff();
```

互換性のある PMove キー ステップを無効にします。

## 引数

パラメータはありません。

## 戻り値

void - 戻り値はありません。別の回線で電話してください。 true/false や歩数ではありません。

## 動作

- 実行時状態で MoveEnabled フラグを変更します。これはユニバーサル文字ロックではありません。NewMoveXY、MoveXYZ、Step、マウスはこのフラグによって制御されません。
- MoveOff は、すでに実行中のパスファインダーを停止しません。 MoverStop が必要です。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。キーステップ解決の変更 - 直接スクリプト

**引数と実行の流れ：**

- 議論はありません。
- PMove フラグは変更されますが、戻り値はありません。

```csharp
UO.MoveOff();
```

### 2。次の PMove を明示的に許可する - スクリプト関数

**引数と実行の流れ：**

- MoveOn は、PMove の前の主要なステップを有効にします。 MoveOff は正常に完了するとオフになります。
- これらは連続したコマンドです。無効フラグは、すべての手順の緊急停止を意味するものではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MoveOn();
    UO.PMove(UO.GetX() + 1, UO.GetY());
    UO.MoveOff();
    return null;
}
```

### 3。ステップをオフにして自動ルートを個別に削除する - スクリプト クラス

**引数と実行の流れ：**

- 2 つのチームは異なる動作メカニズムを制御します。
- Move() は自動ルートを読み取ります。 MoveEnabled のテストとは考えないでください。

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
        UO.MoveOff();
        UO.MoverStop();
        UO.Print(Convert.ToString(UO.Move()));
        return null;
    }
}
```
