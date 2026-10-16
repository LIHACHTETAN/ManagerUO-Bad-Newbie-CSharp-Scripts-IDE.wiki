[Українська](API-UO-InfoTile) · [Русский](RU-API-UO-InfoTile) · [English](EN-API-UO-InfoTile) · [Deutsch](DE-API-UO-InfoTile) · [Français](FR-API-UO-InfoTile) · [Italiano](IT-API-UO-InfoTile) · [Español](ES-API-UO-InfoTile) · [繁體中文](ZH-TW-API-UO-InfoTile) · [日本語](JA-API-UO-InfoTile) · [한국어](KO-API-UO-InfoTile)

# UO.InfoTile

## C# 簽章

```csharp
string UO.InfoTile();
string UO.InfoTile(object? x);
string UO.InfoTile(object? x, object? y);
string UO.InfoTile(object? x, object? y, object? map);
string UO.InfoTile(object? type, object? x, object? y, object? z);
string UO.InfoTile(object? type, object? x, object? y, object? z, object? map);
```

## 行為與結果

Info 查詢會將資料傳回腳本；遊戲視窗開啟時，另外顯示欄位名稱與值分開的表格，支援分隔線、選取、Ctrl+C 與捲動。沒有圖形視窗時不建立圖形控制項。報告僅包含用戶端已知資料，無法讀取伺服器私有狀態。

Info 檢查物品或角色；InfoTile 檢查地面與靜態物件；InfoGump 檢查指定伺服器視窗；InfoGumps 列出所有作用中視窗。Info 與 InfoTile 不帶參數時顯示圖形目標游標。無視窗時必須提供 serial 或座標；無參數傳回字串只是選取提示。

## 參數

- `map` — 地圖編號；省略時使用目前地圖。
- `type` — 物品圖形 ID；-1 表示指定位置的任何類型。
- `x` — 世界 X 座標。
- `y` — 世界 Y 座標。
- `z` — Z 高度；簡短形式使用 0。

在 C# Scripts IDE 設定前綴；# 僅為範例。參數以空白分隔，引號將文字保留為單一參數。id 是 serial，type 是 graphic。xy x y [z] 選擇該位置第一個已載入物件；只有 type 時選第一個符合物件。InfoTile(x,y,map) 第三個參數是地圖，不是 Z。

## 聊天指令

```text
#infotile
#info tile xy 1450 1690
#infotile 1450 1690 0
#infotile type 0x0EED 1450 1690 0 0
```

## 完整 C# 範例

每個程式碼區塊都是完整的獨立 .csx。請替換範例 serial、type 與座標；參數順序及 C# 具名參數依照簽章。

### 1

```csharp
UO.Print(UO.InfoTile(1450, 1690));
```

### 2

```csharp
string report = UO.InfoTile(1450, 1690, 0);
UO.Print(report);
```

### 3

```csharp
UO.Print(UO.InfoTile(0x0EED, 1450, 1690, 0, 0));
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Print(api.InfoTile(1450, 1690));
    }
}
```

## 內部呼叫

```text
CSharpGameApi.InfoTile
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoTile
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```
