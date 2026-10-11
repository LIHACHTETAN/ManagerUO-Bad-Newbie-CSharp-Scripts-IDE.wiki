[Українська](API-UO-Set) · [Русский](RU-API-UO-Set) · [English](EN-API-UO-Set) · [Deutsch](DE-API-UO-Set) · [Français](FR-API-UO-Set) · [Italiano](IT-API-UO-Set) · [Español](ES-API-UO-Set) · [繁體中文](ZH-TW-API-UO-Set) · [日本語](JA-API-UO-Set) · [한국어](KO-API-UO-Set)

# UO.Set

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.Set(object? arg0, object? arg1);
```

3 つの従来の設定の 1 つを変更します。

## 引数

- `name` — 大文字と小文字を区別しない文字列: "find distance"、"grablay"、または "equipfordress"。不明な名前は黙って無視されます。
- `value` - int または double/0x-text。文字列形式の場合は TryStr2Int;間違ったテキストはエラーではなく 0 になります。
- `valueStr` - int または double/0x-text。文字列形式の場合は TryStr2Int;間違ったテキストはエラーではなく 0 になります。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- find distance は Bridge.SetFindDistance を呼び出し、grabDelay は Bridge.SetGrabDelay を呼び出し、equipfordress は state を割り当てます。UseEquipForDress。これらは 3 つの個別の設定です。任意のプロパティに対する汎用セッターはありません。
- 文字列値は最初に、fallback=0 を使用して TryStr2Int に変換されます。したがって、タイプミスにより、認識された設定に 0 が書き込まれる可能性があります。 Set 自身は物を探したり、服を着替えたりしません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 3 つの従来の設定の 1 つを変更します。

```csharp
UO.Set("finddistance", 10);
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- find distance は Bridge.SetFindDistance を呼び出し、grabDelay は Bridge.SetGrabDelay を呼び出し、equipfordress は state を割り当てます。UseEquipForDress。これらは 3 つの個別の設定です。任意のプロパティに対する汎用セッターはありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Set("grabdelay", "250");
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 文字列値は最初に、fallback=0 を使用して TryStr2Int に変換されます。したがって、タイプミスにより、認識された設定に 0 が書き込まれる可能性があります。 Set 自身は物を探したり、服を着替えたりしません。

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
        UO.Set("equipfordress", 1);
        UO.Print(UO.FindDistance());
        return null;
    }
}
```
