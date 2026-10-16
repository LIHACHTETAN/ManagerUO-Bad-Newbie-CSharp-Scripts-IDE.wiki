[Українська](API-UO-SetGlobal) · [Русский](RU-API-UO-SetGlobal) · [English](EN-API-UO-SetGlobal) · [Deutsch](DE-API-UO-SetGlobal) · [Français](FR-API-UO-SetGlobal) · [Italiano](IT-API-UO-SetGlobal) · [Español](ES-API-UO-SetGlobal) · [繁體中文](ZH-TW-API-UO-SetGlobal) · [日本語](JA-API-UO-SetGlobal) · [한국어](KO-API-UO-SetGlobal)

# UO.SetGlobal

## C# 簽章

```csharp
void UO.SetGlobal(object? name, object? value);
void UO.SetGlobal(object? globalRegion, object? varName, object? varValue);
```

## 行為與結果

SetGlobal 與 GetGlobal 在所有腳本、設定檔及 Full Client/Client 處理程序之間共用。值為字串；不存在的鍵回傳 "N/A"，鍵區分大小寫；region 形式使用 region/name。Manager/Game Manager/CSharp/globals.json 持久保存，並在跨程序鎖定下重新讀取。Shared 形式使用同一儲存區。

## 參數

- `globalRegion` — 與鍵名組合的命名空間。
- `name` — 區分大小寫的共用鍵名。
- `value` — 以文字儲存的值。
- `varName` — 區分大小寫的共用鍵名。
- `varValue` — 以文字儲存的值。

每個程式碼區塊都是完整的獨立 .csx。請替換範例 serial、type 與座標；參數順序及 C# 具名參數依照簽章。

## 聊天指令

```text
#setglobal team.target 0x40001234
#set global team.message Привіт усім
```

## 完整 C# 範例

每個程式碼區塊都是完整的獨立 .csx。請替換範例 serial、type 與座標；參數順序及 C# 具名參數依照簽章。

### 1

```csharp
UO.SetGlobal("team.target", 0x40001234);
UO.Print(UO.GetGlobal("team.target"));
```

### 2

```csharp
UO.SetGlobal("team.message", "Привіт");
UO.Print(UO.GetGlobal("team.message"));
```

### 3

```csharp
UO.SetGlobal("team", "delay", "350");
UO.Print(Convert.ToString(UO.GetGlobal("team", "delay")));
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.SetGlobal("team.target", 0x40001234);
        api.Print(api.GetGlobal("team.target"));
    }
}
```

## 內部呼叫

```text
CSharpGameApi.SetGlobal
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.RegisterClientApiCompatibility
  -> InjectionScript.Runtime.State.Globals.SetGlobal
```

```text
Globals -> SharedGlobalStore -> named mutex -> atomic JSON replacement
```


[InjectionScript.Runtime.State.SharedGlobalStore.Set](ZH-TW-Runtime-Helpers-2#helper-2b04b57be6653635)
