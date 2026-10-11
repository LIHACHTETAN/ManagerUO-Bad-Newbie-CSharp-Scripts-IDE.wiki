[Українська](API-UO-BandageSelf) · [Русский](RU-API-UO-BandageSelf) · [English](EN-API-UO-BandageSelf) · [Deutsch](DE-API-UO-BandageSelf) · [Français](FR-API-UO-BandageSelf) · [Italiano](IT-API-UO-BandageSelf) · [Español](ES-API-UO-BandageSelf) · [繁體中文](ZH-TW-API-UO-BandageSelf) · [日本語](JA-API-UO-BandageSelf) · [한국어](KO-API-UO-BandageSelf)

# UO.BandageSelf

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.BandageSelf();
```

キャラクターをUO.Wait-ターゲットとして配置し、バックパックから選択したタイプ`0x0E21`の包帯を使用します。操作はクライアントによって送信され、サーバーによって非同期に実行されます。

## 引数

パラメータはありません。

## 戻り値

`void`。このメソッドは治療ステータスを返さず、包帯の巻き付けが完了するのを待ちません。

## 動作

- ランタイムはターゲット `Self` を設定し、バックパックからタイプ `0x0E21` と任意の hue に最もよく一致するアイテムを検索し、それを使用します。包帯が見つからない場合、検索によってシステム ログに報告されます。検索結果は呼び出し元のスクリプトに返されません。治療の可能性と結果はキャラクターのサーバー状態に依存します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。バックパックに入っている包帯を自分自身に一度使用してください。 - 直接スクリプト

**引数と実行の流れ：**

- バックパックに入っている包帯を自分自身に一度使用してください。

```csharp
UO.BandageSelf();
```

### 2。まず接続を確認してから、アクションをディスパッチします。呼び出しは治療の終了を待ちません。 - スクリプト機能

**引数と実行の流れ：**

- まず接続を確認してから、アクションをディスパッチします。呼び出しは治療の終了を待ちません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()))
    {
        UO.BandageSelf();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。この手順では包帯の使用のみが報告されており、治療の成功については報告されていません。 - スクリプトクラス

**引数と実行の流れ：**

- この手順では包帯の使用のみが報告されており、治療の成功については報告されていません。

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
        ApplyBandage();
        return null;
    }

    void ApplyBandage()
    {
        UO.BandageSelf();
    }
}
```
