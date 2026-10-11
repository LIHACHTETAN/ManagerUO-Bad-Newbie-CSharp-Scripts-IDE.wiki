[Українська](API-UO-WaitGump) · [Русский](RU-API-UO-WaitGump) · [English](EN-API-UO-WaitGump) · [Deutsch](DE-API-UO-WaitGump) · [Français](FR-API-UO-WaitGump) · [Italiano](IT-API-UO-WaitGump) · [Español](ES-API-UO-WaitGump) · [繁體中文](ZH-TW-API-UO-WaitGump) · [日本語](JA-API-UO-WaitGump) · [한국어](KO-API-UO-WaitGump)

# UO.WaitGump

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.WaitGump(object? arg0);
void UO.WaitGump(object? arg0, object? arg1);
void UO.WaitGump(object? arg0, object? arg1, object? arg2);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
```

ボタンに対する一連のワンタイム応答を登録します。スクリプトはすぐに実行を続けます。ウィンドウがない場合でも、30 秒の遅延は発生しません。

## 引数

- `triggerId` - int ButtonID または数値の string。 1 行には | までのシーケンスを含めることができます。またはカンマ。 2..16 引数を持つフォームはシーケンスを受け取ります。配列やネストされたシーケンスも許可されます。すべての ID は登録前に整理されます。空のシーケンス、256 を超える保留中のクライアント ボタン、または 32 を超えるレベルのネストがある場合、部分的な登録がないとエラーが発生します。
- `Value` — シーケンス要素: int ButtonID、数値 string、|/カンマを含む文字列、またはそのような要素の配列。順序は左から右です。一般的な境界と規則 triggerId が適用されます。値は object? 形式の唯一のパラメータの名前であり、配列も受け入れます。
- `trigger1` — シーケンス要素: int ButtonID、数値 string、|/カンマを含む文字列、またはそのような要素の配列。順序は左から右です。一般的な境界と規則 triggerId が適用されます。値は object? 形式の唯一のパラメータの名前であり、配列も受け入れます。
- `trigger2` — シーケンス要素: int ButtonID、数値 string、|/カンマを含む文字列、またはそのような要素の配列。順序は左から右です。一般的な境界と規則 triggerId が適用されます。値は object? 形式の唯一のパラメータの名前であり、配列も受け入れます。
- `trigger3` — シーケンス要素: int ButtonID、数値 string、|/カンマを含む文字列、またはそのような要素の配列。順序は左から右です。一般的な境界と規則 triggerId が適用されます。値は object? 形式の唯一のパラメータの名前であり、配列も受け入れます。
- `trigger4` — シーケンス要素: int ButtonID、数値 string、|/カンマを含む文字列、またはそのような要素の配列。順序は左から右です。一般的な境界と規則 triggerId が適用されます。値は object? 形式の唯一のパラメータの名前であり、配列も受け入れます。
- `trigger5` — シーケンス要素: int ButtonID、数値 string、|/カンマを含む文字列、またはそのような要素の配列。順序は左から右です。一般的な境界と規則 triggerId が適用されます。値は object? 形式の唯一のパラメータの名前であり、配列も受け入れます。
- `trigger6` — シーケンス要素: int ButtonID、数値 string、|/カンマを含む文字列、またはそのような要素の配列。順序は左から右です。一般的な境界と規則 triggerId が適用されます。値は object? 形式の唯一のパラメータの名前であり、配列も受け入れます。
- `trigger7` — シーケンス要素: int ButtonID、数値 string、|/カンマを含む文字列、またはそのような要素の配列。順序は左から右です。一般的な境界と規則 triggerId が適用されます。値は object? 形式の唯一のパラメータの名前であり、配列も受け入れます。
- `trigger8` — シーケンス要素: int ButtonID、数値 string、|/カンマを含む文字列、またはそのような要素の配列。順序は左から右です。一般的な境界と規則 triggerId が適用されます。値は object? 形式の唯一のパラメータの名前であり、配列も受け入れます。
- `trigger9` — シーケンス要素: int ButtonID、数値 string、|/カンマを含む文字列、またはそのような要素の配列。順序は左から右です。一般的な境界と規則 triggerId が適用されます。値は object? 形式の唯一のパラメータの名前であり、配列も受け入れます。
- `trigger10` — シーケンス要素: int ButtonID、数値 string、|/カンマを含む文字列、またはそのような要素の配列。順序は左から右です。一般的な境界と規則 triggerId が適用されます。値は object? 形式の唯一のパラメータの名前であり、配列も受け入れます。
- `trigger11` — シーケンス要素: int ButtonID、数値 string、|/カンマを含む文字列、またはそのような要素の配列。順序は左から右です。一般的な境界と規則 triggerId が適用されます。値は object? 形式の唯一のパラメータの名前であり、配列も受け入れます。
- `trigger12` — シーケンス要素: int ButtonID、数値 string、|/カンマを含む文字列、またはそのような要素の配列。順序は左から右です。一般的な境界と規則 triggerId が適用されます。値は object? 形式の唯一のパラメータの名前であり、配列も受け入れます。
- `trigger13` — シーケンス要素: int ButtonID、数値 string、|/カンマを含む文字列、またはそのような要素の配列。順序は左から右です。一般的な境界と規則 triggerId が適用されます。値は object? 形式の唯一のパラメータの名前であり、配列も受け入れます。
- `trigger14` — シーケンス要素: int ButtonID、数値 string、|/カンマを含む文字列、またはそのような要素の配列。順序は左から右です。一般的な境界と規則 triggerId が適用されます。値は object? 形式の唯一のパラメータの名前であり、配列も受け入れます。
- `trigger15` — シーケンス要素: int ButtonID、数値 string、|/カンマを含む文字列、またはそのような要素の配列。順序は左から右です。一般的な境界と規則 triggerId が適用されます。値は object? 形式の唯一のパラメータの名前であり、配列も受け入れます。
- `trigger16` — シーケンス要素: int ButtonID、数値 string、|/カンマを含む文字列、またはそのような要素の配列。順序は左から右です。一般的な境界と規則 triggerId が適用されます。値は object? 形式の唯一のパラメータの名前であり、配列も受け入れます。

## 戻り値

void - 何も返しません。成功も、新しい値も、サーバーの確認も返しません。

## 動作

- 目的の ButtonID を持つ実際の Activate ボタンを探します。必要なボタンがないページやウィンドウを切り替えるボタンはスキップされます。後続の ID は、最初に待機しているものをバイパスしません。 1 つのマークアップ配信の場合、1 つのウィンドウに複数の応答はありません。更新されたマークアップでは、同じウィンドウ オブジェクトを使用できます。
- 同じスクリプトの次の WaitGump は、保留中のシーケンスを完了します。検索は GumpID に限定されません。正確に選択するには、NumGumpButton または SendGumpSelect を使用します。 ButtonID=0 は、ID 0 の既存のアクティブ化ボタンがある場合にのみ機能します。これは普遍的な閉鎖ではありません。
- プロシージャが正常に完了すると、待ち時間が短縮されます。所有者またはその名前を含む Terminate をキャンセルすると、待機が解消されます。 TerminateAllは、手続き完了後に残ったものも含めて全て削除します。世界を変えるとキューがクリアされます。期待値はプロファイルに保存されません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 1 つの答え - 直接スクリプト

**引数と実行の流れ：**

- 100 — 応答の ButtonID。 WaitGump は UseObject の前に登録します。さらに実行しても、サーバーがすでに応答を受け入れたことを意味するわけではありません。

```csharp
UO.WaitGump(100);
UO.UseObject("0x40001234");
```

### 2。複数のステップ - スクリプト関数

**引数と実行の流れ：**

- 7、22、1 はシーケンシャルフォームの ButtonID です。これらのIDは順番にチェックされます。引数の数は遅延を指定しません。呼び出しによりシーケンス全体が記録されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitGump(7, 22, 1);
    UO.UseObject("0x40001234");
    return null;
}
```

### 3。期待のキャンセル - スクリプト クラス

**引数と実行の流れ：**

- 行 7|22|1 は同じシーケンスを指定します。次に、TerminateAll は保留中のガンプをすべてクリアし、すべての手順を停止します。これは世界規模の行動です。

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
        UO.WaitGump("7|22|1");
        UO.TerminateAll();
        return null;
    }
}
```
