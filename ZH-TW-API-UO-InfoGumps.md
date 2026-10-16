[Українська](API-UO-InfoGumps) · [Русский](RU-API-UO-InfoGumps) · [English](EN-API-UO-InfoGumps) · [Deutsch](DE-API-UO-InfoGumps) · [Français](FR-API-UO-InfoGumps) · [Italiano](IT-API-UO-InfoGumps) · [Español](ES-API-UO-InfoGumps) · [繁體中文](ZH-TW-API-UO-InfoGumps) · [日本語](JA-API-UO-InfoGumps) · [한국어](KO-API-UO-InfoGumps)

# UO.InfoGumps

## C# 簽章

```csharp
string UO.InfoGumps();
string UO.InfoGumps(object? gump);
```

## 行為與結果

Info 查詢會將資料傳回腳本；遊戲視窗開啟時，另外顯示欄位名稱與值分開的表格，支援分隔線、選取、Ctrl+C 與捲動。沒有圖形視窗時不建立圖形控制項。報告僅包含用戶端已知資料，無法讀取伺服器私有狀態。

InfoGump() 與 InfoGump last / Info Gump Last Gump 讀取最後作用中的伺服器視窗；明確 ID 選擇指定視窗。檢查器不會取代最後的伺服器 gump。InfoGumps 傳回清單，並於圖形視窗開啟時顯示表格。

## 參數

- `gump` — 伺服器視窗 ID 或索引；-1 選取最後作用中的視窗。

在 C# Scripts IDE 設定前綴；# 僅為範例。參數以空白分隔，引號將文字保留為單一參數。id 是 serial，type 是 graphic。xy x y [z] 選擇該位置第一個已載入物件；只有 type 時選第一個符合物件。InfoTile(x,y,map) 第三個參數是地圖，不是 Z。

## 聊天指令

```text
#infogumps
```

## 完整 C# 範例

每個程式碼區塊都是完整的獨立 .csx。請替換範例 serial、type 與座標；參數順序及 C# 具名參數依照簽章。

### 1

```csharp
UO.Print(UO.InfoGumps());
```

### 2

```csharp
string report = UO.InfoGumps(0x12345678);
UO.Print(report);
```

### 3

```csharp
string ReadAllWindows() => UO.InfoGumps();
UO.Print(ReadAllWindows());
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Print(api.InfoGumps());
    }
}
```

## 內部呼叫

```text
CSharpGameApi.InfoGumps
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoGumps
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```
