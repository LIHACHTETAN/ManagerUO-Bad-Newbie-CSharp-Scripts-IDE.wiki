[Українська](Examples-and-Recipes) · [Русский](RU-Examples-and-Recipes) · [English](EN-Examples-and-Recipes) · [Deutsch](DE-Examples-and-Recipes) · [Français](FR-Examples-and-Recipes) · [Italiano](IT-Examples-and-Recipes) · [Español](ES-Examples-and-Recipes) · [繁體中文](ZH-TW-Examples-and-Recipes) · [日本語](JA-Examples-and-Recipes) · [한국어](KO-Examples-and-Recipes)

# C#-スクリプトの例

すべての例は `.csx` として保存されます。現在のセッションのゲーム データを使用します。

## ローカルメッセージ

```csharp
UO.Print("Hello from C#!");
await WaitAsync(100);
```

## いくつかの座標チェック

```csharp
for (int i = 0; i < 3; i++)
{
    UO.Print($"Position: {UO.GetX()}, {UO.GetY()}, {UO.GetZ()}");
    await WaitAsync(500);
}
```

## 収集と計算

```csharp
var values = new List<int> { 2, 3, 4 };
int total = values.Sum();
UO.Print($"Total = {total}");
```

## 起動引数

```csharp
string message = Args.Length > 0 ? Args[0] : "No arguments";
UO.Print(message);
```

構文、非同期、UO 呼び出し、および引数の分割は、自動 C# プローブによってチェックされます。実サーバーの応答は個別にチェックされます。
