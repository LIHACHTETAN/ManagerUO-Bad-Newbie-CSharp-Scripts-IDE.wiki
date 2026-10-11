[Українська](Examples-and-Recipes) · [Русский](RU-Examples-and-Recipes) · [English](EN-Examples-and-Recipes) · [Deutsch](DE-Examples-and-Recipes) · [Français](FR-Examples-and-Recipes) · [Italiano](IT-Examples-and-Recipes) · [Español](ES-Examples-and-Recipes) · [繁體中文](ZH-TW-Examples-and-Recipes) · [日本語](JA-Examples-and-Recipes) · [한국어](KO-Examples-and-Recipes)

# C#-腳本範例

所有範例均保存為`.csx`。他們使用當前會話中的遊戲數據。

## 本地訊息

```csharp
UO.Print("Hello from C#!");
await WaitAsync(100);
```

## 多次坐標檢查

```csharp
for (int i = 0; i < 3; i++)
{
    UO.Print($"Position: {UO.GetX()}, {UO.GetY()}, {UO.GetZ()}");
    await WaitAsync(500);
}
```

## 集合和計算

```csharp
var values = new List<int> { 2, 3, 4 };
int total = values.Sum();
UO.Print($"Total = {total}");
```

## 啟動參數

```csharp
string message = Args.Length > 0 ? Args[0] : "No arguments";
UO.Print(message);
```

語法、非同步、UO 呼叫和參數分割由自動 C# 探針檢查。真實的伺服器回應是單獨檢查的。
