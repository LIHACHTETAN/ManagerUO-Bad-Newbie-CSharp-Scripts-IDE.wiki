[Українська](API-UO-InfoColor) · [Русский](RU-API-UO-InfoColor) · [English](EN-API-UO-InfoColor) · [Deutsch](DE-API-UO-InfoColor) · [Français](FR-API-UO-InfoColor) · [Italiano](IT-API-UO-InfoColor) · [Español](ES-API-UO-InfoColor) · [繁體中文](ZH-TW-API-UO-InfoColor) · [日本語](JA-API-UO-InfoColor) · [한국어](KO-API-UO-InfoColor)

# UO.InfoColor

## C# 簽章

```csharp
string UO.InfoColor();
string UO.InfoColor(object? serial);
```

## 行為與結果

Info 查詢會將資料傳回腳本；遊戲視窗開啟時，另外顯示欄位名稱與值分開的表格，支援分隔線、選取、Ctrl+C 與捲動。沒有圖形視窗時不建立圖形控制項。報告僅包含用戶端已知資料，無法讀取伺服器私有狀態。

Info 檢查物品或角色；InfoTile 檢查地面與靜態物件；InfoGump 檢查指定伺服器視窗；InfoGumps 列出所有作用中視窗。Info 與 InfoTile 不帶參數時顯示圖形目標游標。無視窗時必須提供 serial 或座標；無參數傳回字串只是選取提示。

## 參數

- `serial` — 物件序號或已儲存的別名。

在 C# Scripts IDE 設定前綴；# 僅為範例。參數以空白分隔，引號將文字保留為單一參數。id 是 serial，type 是 graphic。xy x y [z] 選擇該位置第一個已載入物件；只有 type 時選第一個符合物件。InfoTile(x,y,map) 第三個參數是地圖，不是 Z。

## 聊天指令

```text
#infocolor 0x40001234
```

## 完整 C# 範例

每個程式碼區塊都是完整的獨立 .csx。請替換範例 serial、type 與座標；參數順序及 C# 具名參數依照簽章。

### 1

```csharp
UO.Print(UO.InfoColor(0x40001234));
```

### 2

```csharp
string report = UO.InfoColor();
UO.Print(report);
```

### 3

```csharp
foreach (int serial in new[] { 0x40001234, 0x40005678 })
    UO.Print(UO.InfoColor(serial));
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Print(api.InfoColor(0x40001234));
    }
}
```

## 內部呼叫

```text
CSharpGameApi.InfoColor
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoColor
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```
