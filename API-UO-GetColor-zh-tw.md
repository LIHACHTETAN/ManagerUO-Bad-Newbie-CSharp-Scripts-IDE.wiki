# UO.GetColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取 hue 物件並將其格式化為十六進位字串。

## 完整語法

```text
UO.GetColor() -> String
UO.GetColor(id:Any) -> String
```

## 參數

- `id` — Serial/ID 對象，不是 graphic/type。數字， hex- 字串，標準名稱 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse 或姓名 AddObject。必須設定別名；檢查是否存在 Exists。在註冊形式中，不使用任何參數 self.

## 傳回值

String 的形式為 "0x0481" - hue/顏色代碼，0x 後的四個 hex 數字。對於缺少的對象，傳回"0x0000"；未繪製的項目也會出現相同的程式碼。該顏色不是 graphic/type 或 serial 獨有的。

## 行為

- 讀取客戶端已知的最新資料；更新請求不會傳送到伺服器。
- 未知物件和尚未檢索的屬性可以具有 null/空值。檢查Exists和特定動作的條件。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. GetColor

讀取 hue 物件並將其格式化為十六進位字串。讀取客戶端已知的最新資料；更新請求不會傳送到伺服器。未知物件和尚未檢索的屬性可以具有 null/空值。檢查Exists和特定動作的條件。

```csharp
public string GetColor() => GetColor(new InjectionValue(bridge.Self));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetColor`.

#### 2. GetColor

`GetColor` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`GetColor`。

```csharp
public string GetColor(InjectionValue id) => NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetColor`.

#### 3. GetColor

`GetColor` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetColor`.

外部指令的結果："0x0481" - hue/顏色代碼形式的 String，0x 後的四個 hex 數字。對於缺少的對象，傳回"0x0000"；未繪製的項目也會出現相同的程式碼。該顏色不是 graphic/type 或 serial 獨有的。


## 範例

### 找出最後一件物品的顏色

```vb
# 找出最後一件物品的顏色
#
# 讀取 hue 物件並將其格式化為十六進位字串。
#
# String 的形式為 "0x0481" - hue/顏色代碼，0x 後的四個 hex 數字。對於缺少的對象，傳回"0x0000"；未繪製的項目也會出現相同的程式碼。該顏色不是
# graphic/type 或 serial 獨有的。

SUB Main()
    # id=lastobject - 最後使用的物件。
    # 結果已經是 hex 字串，不需要 Int2Hex。

    # id=lastobject - 最後使用的物件。
    VAR hue = UO.GetColor('lastobject')
    UO.Print(hue)
END SUB
```

**參數與執行說明:**

- id=lastobject - 最後使用的物件。
- 結果已經是 hex 字串，不需要 Int2Hex。

### 尋找相同顏色的物體

```vb
# 尋找相同顏色的物體
#
# 讀取 hue 物件並將其格式化為十六進位字串。
#
# String 的形式為 "0x0481" - hue/顏色代碼，0x 後的四個 hex 數字。對於缺少的對象，傳回"0x0000"；未繪製的項目也會出現相同的程式碼。該顏色不是
# graphic/type 或 serial 獨有的。

SUB Main()
    # type和hue是不同特徵的樣品；FindType 接受 hex 兩種表示法。
    # match - 找到 serial 或空字串。顏色不能取代 type。

    # type和hue是不同特徵的樣品；FindType 接受 hex 兩種表示法。
    VAR sample = UO.GetSerial('lastobject')
    IF UO.Exists(sample) THEN
        VAR type = UO.GetGraphic(sample)
        VAR hue = UO.GetColor(sample)
        VAR match = UO.FindType(type, hue, 'backpack')
        UO.Print(match)
    END IF
END SUB
```

**參數與執行說明:**

- type和hue是不同特徵的樣品；FindType 接受 hex 兩種表示法。
- match - 找到 serial 或空字串。顏色不能取代 type。

### 將 hue 轉換為整數進行比較

```vb
# 將 hue 轉換為整數進行比較
#
# 讀取 hue 物件並將其格式化為十六進位字串。
#
# String 的形式為 "0x0481" - hue/顏色代碼，0x 後的四個 hex 數字。對於缺少的對象，傳回"0x0000"；未繪製的項目也會出現相同的程式碼。該顏色不是
# graphic/type 或 serial 獨有的。

SUB Main()
    # GetColor 讀作 self; Hex2Int 將 hex 文字轉換為 Integer。
    # 空 hue 本身並不會指示該角色是否存在於世界中。

    # GetColor 讀作 self; Hex2Int 將 hex 文字轉換為 Integer。
    VAR hue = UO.Hex2Int(UO.GetColor('self'))
    IF hue = 0 THEN
        UO.Print('Hue is zero')
    END IF
END SUB
```

**參數與執行說明:**

- GetColor 讀作 self; Hex2Int 將 hex 文字轉換為 Integer。
- 空 hue 本身並不會指示該角色是否存在於世界中。

---

[ru](API-UO-GetColor) · [en](API-UO-GetColor-en) · [uk](API-UO-GetColor-uk) · [de](API-UO-GetColor-de) · [fr](API-UO-GetColor-fr) · [it](API-UO-GetColor-it) · [es](API-UO-GetColor-es) · [zh-tw](API-UO-GetColor-zh-tw) · [ja](API-UO-GetColor-ja) · [ko](API-UO-GetColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
