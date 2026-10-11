[Українська](API-UO-SetCatchBag) · [Русский](RU-API-UO-SetCatchBag) · [English](EN-API-UO-SetCatchBag) · [Deutsch](DE-API-UO-SetCatchBag) · [Français](FR-API-UO-SetCatchBag) · [Italiano](IT-API-UO-SetCatchBag) · [Español](ES-API-UO-SetCatchBag) · [繁體中文](ZH-TW-API-UO-SetCatchBag) · [日本語](JA-API-UO-SetCatchBag) · [한국어](KO-API-UO-SetCatchBag)

# UO.SetCatchBag

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.SetCatchBag();
void UO.SetCatchBag(object? arg0);
```

## 引数

- `container` — コンテナのシリアル、その保存名、「backpack」または「my」。 0 割り当てを解除します。引数を指定しないと、リセットではなく、最後に適用されたオブジェクトである lastobject が使用されます。名前が正の serial に解決されない場合、割り当ては削除されます。インストール自体は、サーバーの可用性と移行対象のオブジェクトの適合性をチェックしません。

## 戻り値

void: 戻り値はありません。 UO.SetCatchBag(...) の場合、var 結果 = UO.SetCatchBag(...) を使用したり、確認として数値 1 を期待したりすることはできません。実際の移動は、Grab などの別のコマンドによって実行されます。

## 動作

- UO.SetCatchBag() と UO.SetReceivingContainer() は、引数なしで異なる形式の値を持ちます。最初のものは lastobject を受け取り、2 つ目はコンテナをリセットします。
- 明示的なリセット: UO.UnsetCatchBag()、UO.UnsetReceivingContainer()、または UO.SetCatchBag(0)。リセット後、Grab は個別の割り当てなしでバックパックを使用します。
- serial を設定しても、サーバーがアイテムをそこに配置できることを意味するものではありません。実際の転送時に距離、存在、空き状況が確認されます。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。バックパックを明示的に割り当てる - 直接スクリプト

**引数と実行の流れ：**

- 単一のコンテナー パラメーターは文字列「backpack」を受け取ります。ランタイムにより、バックパックの serial でそれが許可されます。
- 呼び出しは Unit を返すため、var の結果なしで別の行に書き込まれます。メッセージPrint は設定を説明するものであり、アイテムの転送を確認するものではありません。

```csharp
var destination = "backpack";
UO.SetCatchBag(destination);
UO.Print("Receiving container: own backpack");
```

### 2。最後に使用したコンテナの選択 - スクリプト関数

**引数と実行の流れ：**

- このオーバーロードにはパラメーターがありません。内部的には lastobject という名前が使用されます。
- 空の括弧はリセットを意味しません。ダブルクリックするだけで、適切なコンテナを事前に選択できます。実際のキャリーバッグが利用できるかどうかは、ゲームの現在の状況によって異なります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetCatchBag();
    UO.Print("Destination taken from lastobject");
    return null;
}
```

### 3。特定の serial を設定し、デフォルトの宛先 - スクリプト クラスを返します。

**引数と実行の流れ：**

- 最初の呼び出しでは、container=bag に 16 進文字列 serial が含まれています。 0x40001234 は例です。独自の値に置き換える必要があります。
- 2 回目の呼び出しでは、container=0 によって割り当てが解除されます。明示的なコンテナを持たない次の Grab はバックパックを使用します。
- リセットは、意図したキャリー ブロックの後に配置されます。セットとリセットは結果を返さず、項目を独自に移動しません。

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
        var bag = "0x40001234";
        UO.SetCatchBag(bag);
        UO.Print("Configured destination: " + bag);
        UO.SetCatchBag(0);
        UO.Print("Destination reset to the normal backpack fallback");
        return null;
    }
}
```
