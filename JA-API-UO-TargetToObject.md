[Українська](API-UO-TargetToObject) · [Русский](RU-API-UO-TargetToObject) · [English](EN-API-UO-TargetToObject) · [Deutsch](DE-API-UO-TargetToObject) · [Français](FR-API-UO-TargetToObject) · [Italiano](IT-API-UO-TargetToObject) · [Español](ES-API-UO-TargetToObject) · [繁體中文](ZH-TW-API-UO-TargetToObject) · [日本語](JA-API-UO-TargetToObject) · [한국어](KO-API-UO-TargetToObject)

# UO.TargetToObject

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.TargetToObject(object? objID);
```

すでにアクティブなサーバーターゲット serial オブジェクトに即座に応答します。

## 引数

- `objID` — 項目または文字のシリアル/ID、数値または 16 進数/10 進数の文字列、self/backpack/lasttarget/lastobject、または保存された名前 AddObject。これはtypeではありません。名前付きオブジェクトを操作する前に、Exists を確認してください。未解決のエイリアスは serial 0 を与えます。

## 戻り値

void - 戻り値はありません。別の回線で電話してください。 true/false、serial、またはtypeとしては使用しないでください。メタデータ object?互換性のあるフォームの場合、実際の結果 void は変わりません。

## 動作

- アクティブなサーバー カーソルがないと、何も行われず、遅延応答も作成されません。事前準備にはWaitTargetObject/WaitTargetTile/WaitTargetXYZを使用します。
- ローカル ClientRequest* およびその他のコールバック サイトは、このコマンドでは処理されません。
- サーバーはターゲットが有効かどうかを判断します。メモリ不足の serial の場合、ID はグラフィック/座標フィールドがゼロで送信されます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.TargetToObject");
UO.TargetToObject("self");
```

### 1。オープンサイトへの返信 - 直接スクリプト

**引数と実行の流れ：**

- パラメーターはキャラクター自体を定義します。
- 将来のスコープ キューには何も追加されません。

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToObject("self");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。まずは視界を待つ - スクリプト関数

**引数と実行の流れ：**

- 3000 — ミリ秒単位の最大待機時間。照準を要求したアクションは事前に実行する必要があります。
- このコマンドは、サイトが表示された後にのみ呼び出されます。ゲームのアクションはサーバー障害で終了する可能性があります。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitForTarget(3000)))
    {
        UO.TargetToObject("self");
    }
    else
    {
        UO.Print("Target timeout");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。遅延応答のチェック - スクリプト クラス

**引数と実行の流れ：**

- CancelTarget は古いサイトを閉じてキューをクリアします。
- 新しい範囲がなければ、その挑戦は期待を引き起こしません。別のスクリプトが変更しない限り、キューの出力は 0 のままです。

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
        UO.CancelTarget();
        UO.TargetToObject("self");
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

### `UO.TargetToObject(objID)` — `UO.TargetToObject(Any)`

**引数:** `objID` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-A#helper-a5d9c9fbd6ef904b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToObject`](JA-Runtime-Helpers-A#helper-a85a2a8befb4e862): `bridge.TargetToObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "targettoobject": bridge.TargetToObject(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
