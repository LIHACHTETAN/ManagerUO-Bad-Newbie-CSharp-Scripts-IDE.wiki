[Українська](API-UO-Equipt-Integer) · [Русский](RU-API-UO-Equipt-Integer) · [English](EN-API-UO-Equipt-Integer) · [Deutsch](DE-API-UO-Equipt-Integer) · [Français](FR-API-UO-Equipt-Integer) · [Italiano](IT-API-UO-Equipt-Integer) · [Español](ES-API-UO-Equipt-Integer) · [繁體中文](ZH-TW-API-UO-Equipt-Integer) · [日本語](JA-API-UO-Equipt-Integer) · [한국어](KO-API-UO-Equipt-Integer)

# UO.Equipt

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.Equipt(object? arg0, object? arg1);
```

## 引数

- `arg0` / 層 - 機器層の整数。右手 - 1、左手 - 2。実際のアイテムスロットを選択してください。
- `arg1` / type - アイテムの graphic 全体、たとえばダガーの場合は 0x0F51 です。ここはserialではありません。バックパックとネストされたコンテナのロードされた内容で、任意の hue を検索します。

## 戻り値

この C# フォームは int を返します: クライアントが衣装リクエストを受け入れた場合は 1、そうでない場合は 0 を返します。 2 つの整数 (レイヤー番号と graphic) を渡します。文字列値は別のランタイム コントラクトを選択するため、この形式には適していません。呼び出しはサーバーの確認を待ちません。文字列レイヤー名には [UO.EquipT](JA-API-UO-EquipT) を使用します。これは void を返します。

## 動作

- 両方の引数が必要です。まず、FindType がバックパック内のアイテムを探し、次に Equip がその適合性を確認します。検索により、全体的な結果 FindItem/FindCount/GetFoundItems が更新されます。複数の一致がある場合は、検索に適した最初の項目が選択されます。品質、hue、または名前を個別に選択することはできません。
- クライアントは、ウェアラブル フラグ、アイテムの実際のレイヤー (1..29)、およびそれを持ち上げる機能をチェックします。アイテムをロードする必要があります。サーバーはさらに、着用を許可するかどうかを決定します。受け入れられたローカル要求は成功とは証明されません。
- 項目が見つからない場合、null フォームには「項目が見つかりませんでした」というメッセージが表示されます。数値形式は 0 を返します。カラー/serialで特定のアイテムを選択する必要がある場合は、FindTypeとEquipを別々にご使用ください。 [UO.Equip](JA-API-UO-Equip)は、見つかったアイテムのIDを受け取ります。
- 応答を待っている間は、同時に別のアイテムの転送を開始しないでください。アクションを延々と繰り返すのではなく、レイヤーの変化を確認してください。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 graphic によるダガー装備のリクエスト - 直接スクリプト

**引数と実行の流れ：**

- 両方の引数は整数です: ダガーの​​レイヤー1 と graphic。値 1 は、リクエストがサーバーではなくクライアントによって受け入れられたことを確認します。

```csharp
int accepted = UO.Equipt(1, 0x0F51);
UO.Print(accepted != 0 ? "Equip request accepted locally" : "Equip request not accepted");
```

### 2。リクエスト後のスロットのチェック - スクリプト関数

**引数と実行の流れ：**

- 待機はチェックの代替ではありません。レイヤー上の実際のものが読み取られます。スクリプトは転送を際限なく繰り返すことはありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    int accepted = UO.Equipt(1, 0x0F51);
    if (accepted == 0)
        return false;
    await WaitAsync(300);
    int worn = UO.ObjAtLayer(1);
    return worn != 0 && UO.GetType(worn) == 0x0F51;
    return null;
}
```

### 3。必要なアイテムが入手できない場合にのみ着用 - シナリオクラス

**引数と実行の流れ：**

- まず、現在の機器をチェックします。 1 回のリクエストの後、検証の試行は 20 回に制限されます。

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
        return await EnsureDagger();
        return null;
    }

    async Task<bool> EnsureDagger()
    {
        int current = UO.ObjAtLayer(1);
        if (current != 0 && UO.GetType(current) == 0x0F51)
            return true;
        if (UO.Equipt(1, 0x0F51) == 0)
            return false;
        for (int attempt = 0; attempt < 20; attempt++)
        {
            await WaitAsync(100);
            current = UO.ObjAtLayer(1);
            if (current != 0 && UO.GetType(current) == 0x0F51)
                return true;
        }

        return false;
    }
}
```
