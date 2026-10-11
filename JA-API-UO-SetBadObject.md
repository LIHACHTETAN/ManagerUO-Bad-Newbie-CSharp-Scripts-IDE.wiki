[Українська](API-UO-SetBadObject) · [Русский](RU-API-UO-SetBadObject) · [English](EN-API-UO-SetBadObject) · [Deutsch](DE-API-UO-SetBadObject) · [Français](FR-API-UO-SetBadObject) · [Italiano](IT-API-UO-SetBadObject) · [Español](ES-API-UO-SetBadObject) · [繁體中文](ZH-TW-API-UO-SetBadObject) · [日本語](JA-API-UO-SetBadObject) · [한국어](KO-API-UO-SetBadObject)

# UO.SetBadObject

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.SetBadObject(object? arg0, object? arg1, object? arg2);
```

次のルートから除外し、graphic と hue で選択されたロードされたワールド オブジェクトの周囲のセルのパスをクエリします。

## 引数

- `ObjType` - アイテムのグラフィック/type、0..65535。 0xFFFF または -1 は任意のタイプを許可します。これは serial 固有のインスタンスではありません。
- `Color` — アイテムの色合い、0..65535。 0xFFFF または -1 では任意の色を使用できます。 0 は正確に hue 0 を意味します。
- `Radius` — セル内の半径、0..255 を含みます。 0 は項目セルを除外します。 R は、対角のセルを含め、周囲の正方形 max(abs(dx),abs(dy)) <= R を除外します。

## 戻り値

void - 戻り値はありません。別の回線で電話してください。 true/false や歩数ではありません。

## 動作

- パラメータは必須です。範囲が不適切な場合、サイレント数値切り捨てではなく、スクリプト エラーが発生します。
- ルールは現在のランタイムに蓄積されます。一致ルールが結合されます。最大の半径が 1 つの項目に適用されます。 ClearBadObjectList はこれらのルールをすべて削除します。
- Container=0 でロードされた動的アイテムは、クライアントがアクセスできるドアを含めて考慮されます。コンテナ内のアイテム、NPC、およびマップの静的情報は、このフィルターでは選択されません。文字には avoidMobiles を使用し、個々のセルには SetBadLocation を使用します。
- MoveXY/NewMoveXY/MoveXYZ/PMove または GetPathArray/GetPathArray3D を開始すると、アイテムのルールと位置のスナップショットが作成されます。ワールドとリストをさらに変更しても、このスナップショットは変更されません。新たに起動すると、新しいデータが受信されます。
- フィルターはサーバーに何も送信せず、閉じたコンテナーにコンテンツを強制的にロードしたり、手動の動作を変更したりしません。 X/Y ルールには個別の Z 制限はありません。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。特定のタイプのオブジェクトをバイパスする - 直接スクリプト

**引数と実行の流れ：**

- ObjType=0x398C - 例 graphic: サーバー上の障害物のタイプに置き換えます。 Color=0xFFFF は任意の色を選択します。半径=1 は、一致する各アイテムの周囲の3×3 の正方形を削除します。
- NewMoveXY は、コールバックなし、タイムアウト = 5000 ミリ秒で、正確な X/Y で 5 セル東に徒歩で移動します。 ok=1 は目標を達成することを意味します。 0 はバイパスを確認しません。

```csharp
UO.SetBadObject(0x398C, 0xFFFF, 1);
var ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), true, 0, false, 0, 5000);
UO.Print(Convert.ToString(ok));
```

### 2。動きのない正確な色でパスを確認 - スクリプト機能

**引数と実行の流れ：**

- Color=0x0044 は hue のみを選択し、Radius=0 は項目が占有しているセルのみを除外します。 ClearBadObjectList は、以前のタイプと色のルールを削除します。
- GetPathArray は、原点を含むエントリ [x,y,z] を返します。空の配列は、現在の制約を考慮すると完全なパスが存在しないことを意味します。キャラクターはそのまま残ります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, 0x0044, 0);
    var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
    UO.Print("Path records: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3。世界中のオブジェクトのセルを一時的に除外します - スクリプト クラス

**引数と実行の流れ：**

- ObjType=-1 と Color=-1 は両方ともワイルドカードです。 Radius=0 は、読み込まれたすべてのワールド アイテムのセルを除外しますが、NPC やバッグの中身は除外しません。
- クリーンアップは今後のリクエストに適用されます。すでに受信したパスは保存されます。これは座標の配列であり、アクティブなルートではありません。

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
        UO.SetBadObject(-1, -1, 0);
        var path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), true, 0);
        UO.ClearBadObjectList();
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
