[Українська](API-UO-ClearBadLocationList) · [Русский](RU-API-UO-ClearBadLocationList) · [English](EN-API-UO-ClearBadLocationList) · [Deutsch](DE-API-UO-ClearBadLocationList) · [Français](FR-API-UO-ClearBadLocationList) · [Italiano](IT-API-UO-ClearBadLocationList) · [Español](ES-API-UO-ClearBadLocationList) · [繁體中文](ZH-TW-API-UO-ClearBadLocationList) · [日本語](JA-API-UO-ClearBadLocationList) · [한국어](KO-API-UO-ClearBadLocationList)

# UO.ClearBadLocationList

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.ClearBadLocationList();
```

SetBadLocation によって保存されたすべてのペアを削除します。

## 引数

パラメータはありません。

## 戻り値

void - 戻り値はありません。別の回線で電話してください。 true/false や歩数ではありません。

## 動作

- サーバー上のマップ、キャラクター、障害物は変更されません。アプリケーションのランタイム リストのみがクリアされます。
- すでに受信したパス配列および走行ルートの禁止スナップショットは変更されない。新しい結果を得るには、パス要求を繰り返すか、移動を再度開始します。リスト SetBadObject は個別にクリアされます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。リストのクリア - 直接スクリプト

**引数と実行の流れ：**

- パラメータはありません。
- 戻り値はありません。

```csharp
UO.ClearBadLocationList();
```

### 2。新しい禁止セットの開始 - スクリプト関数

**引数と実行の流れ：**

- まず、前のペアが削除され、次に新しいペアが追加されます。
- これは物理的な障害やクライアント カードの変更ではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadLocationList();
    UO.SetBadLocation(1445, 1690);
    return null;
}
```

### 3。クリーニング後の繰り返し計算 - シナリオ クラス

**引数と実行の流れ：**

- 目標は東の 4 セル、最適化 = true、精度 = 0 です。
- クリア後​​の空の配列は、一般的な障害または検索制限が原因である可能性があります。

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
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
        if (Truth(ArrayLength(path) == 0))
        {
            UO.Print("No complete path under current constraints");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
