# UO.Info

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

顯示有關載入的項目或角色的資訊：serial、graphic/type、物件的顏色、座標和屬性。

## 完整語法

```text
UO.Info() -> Unit
UO.Info(object:Any) -> Unit
```

## 參數

- `object` — Serial 特定項目/字元：數字， hex/十進位字串， self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 或已儲存的名稱 AddObject。這不是 type。該物件必須已載入；行動前檢查 Exists。在無參形式中，正常過程使用 lasttarget;互動式指令提示您使用滑鼠選擇一個物件。

## 傳回值

Unit - 沒有回傳值。結果不能指定為 serial、graphic/type、數量或 true/false。資訊輸出到介面/日誌而不是返回到腳本。

## 行為

- 在命令列/命令巨集中，info 在不帶參數的情況下開啟十字準線，然後開啟 Basic Object Information 視窗和訊息。 info serial 無需視線，立刻打開一個窗口，顯示訊息。
- 在正常的 SUB/FUNCTION 中，包括從 AutoLoad 開始，Info 將文字輸出到日誌，並且不建立視窗或手動瞄準器。若要以程式方式讀取單一值，請使用 GetSerial/GetGraphic/GetX/GetQuantity 和其他 getters。
- 物件類型決定附加欄位：物件有Container、Layer、Amount；角色有HP/Mana/Stamina、notoriety等狀態。不可訪問的對象給出一條訊息，而不是有關另一個對象的信息。
- Info 指的是物件；InfoGump/InfoGumps - 到伺服器窗口，InfoTile - 到地面/靜態。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteLegacyManualAlias

顯示有關載入的項目或角色的資訊：serial、graphic/type、物件的顏色、座標和屬性。

報名表：
```text
UO.Info() -> Unit
UO.Info(object:Any) -> Unit
```

在命令列/命令巨集 info 上，不帶參數開啟十字準線，然後開啟 Basic Object Information 視窗和訊息。 info serial 無需視線，立刻打開一個窗口，顯示訊息。

測試片段C#：
```csharp
case "info":
                {
                    if (arguments.Length == 0 && bridge.RequestInteractiveObjectInfoTarget() != 0)
                        break;
                    int id = Arg(0, bridge.LastTarget);
                    SystemMessage(bridge.GetObjectInfoText(id));
                    break;
                }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. RequestInteractiveObjectInfoTarget

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

在正常的 SUB/FUNCTION 中，包括從 AutoLoad 開始，Info 將文字輸出到日誌，並且不建立視窗或手動瞄準器。若要以程式方式讀取單一值，請使用 GetSerial/GetGraphic/GetX/GetQuantity 和其他 getters。

測試片段C#：
```csharp
public int RequestInteractiveObjectInfoTarget()
        {
            if (!_interactiveCommands)
                return 0;

            return Invoke(() =>
            {
                _world.TargetManager.SetTargeting(selected =>
                {
                    bool valid = selected is Entity;
                    string result = valid
                        ? FormatObjectInfo((Entity)selected)
                        : "UO.Info: select an item or mobile; the selected target is not an object.";
                    if (valid)
                        OpenInteractiveInfoGump("Basic Object Information", result);
                    PrintInteractiveResult(result);
                }, 0, TargetType.Neutral);
                PrintInteractiveResult("UO.Info: target an item or mobile.");
                return 1;
            });
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `RequestInteractiveObjectInfoTarget`.

#### 3. GetObjectInfoText

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

物件類型決定附加欄位：物件有Container、Layer、Amount；角色有HP/Mana/Stamina、notoriety等狀態。不可訪問的對象給出一條訊息，而不是有關另一個對象的信息。

測試片段C#：
```csharp
public string GetObjectInfoText(int id) => Invoke(() =>
        {
            uint serial = unchecked((uint)id);
            if (_world.Get(serial) is not Entity entity || entity.IsDestroyed)
                return $"UO.Info: object is unavailable: 0x{serial:X8}";

            string result = FormatObjectInfo(entity);
            OpenInteractiveInfoGump("Basic Object Information", result);
            return result;
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetObjectInfoText`.

Unit - 沒有回傳值。結果不能指定為 serial、graphic/type、數量或 true/false。資訊輸出到介面/日誌而不是返回到腳本。


## 範例

### 腳本中有關您自己的信息

```vb
# 腳本中有關您自己的信息
#
# 顯示已載入物品或角色的資訊：serial、graphic/type、顏色、
# 物件座標和屬性。
#
# Unit - 沒有回傳值。結果不能指定為 serial、graphic/type、
# 數量或 true/false。資訊輸出到介面/日誌而不是返回到腳本。

SUB Main()
    # object=self - 自己的角色。
    # 文字輸出到日誌。 Info 沒有回傳字串。

    UO.Info('self')
END SUB
```

**參數與執行說明:**

- object=self - 自己的角色。
- 文字輸出到日誌。 Info 沒有回傳字串。

### 檢查命名對象

```vb
# 檢查命名對象
#
# 顯示已載入物品或角色的資訊：serial、graphic/type、顏色、
# 物件座標和屬性。
#
# Unit - 沒有回傳值。結果不能指定為 serial、graphic/type、
# 數量或 true/false。資訊輸出到介面/日誌而不是返回到腳本。

SUB Main()
    # chest 必須透過 AddObject 指定；這是胸部的serial。
    # Exists 阻止請求有關遺失物件的資訊。

    IF UO.Exists('chest') THEN
        UO.Info('chest')
    ELSE
        UO.Print('Chest is not loaded')
    END IF
END SUB
```

**參數與執行說明:**

- chest 必須透過 AddObject 指定；這是胸部的serial。
- Exists 阻止請求有關遺失物件的資訊。

### 最後目標和單獨讀取 type

```vb
# 最後目標和單獨讀取 type
#
# 顯示已載入物品或角色的資訊：serial、graphic/type、顏色、
# 物件座標和屬性。
#
# Unit - 沒有回傳值。結果不能指定為 serial、graphic/type、
# 數量或 true/false。資訊輸出到介面/日誌而不是返回到腳本。

SUB Main()
    # 此過程中的 Info() 選擇 lasttarget。
    # GetGraphic 分別回傳數字 graphic/type。 Info 本身不回傳任何內容。

    IF UO.Exists('lasttarget') THEN
        UO.Info()
        VAR graphic = UO.GetGraphic('lasttarget')
        UO.Print(UO.Int2Hex(graphic))
    END IF
END SUB
```

**參數與執行說明:**

- 此過程中的 Info() 選擇 lasttarget。
- GetGraphic 分別回傳數字 graphic/type。 Info 本身不回傳任何內容。

---

[ru](API-UO-Info) · [en](API-UO-Info-en) · [uk](API-UO-Info-uk) · [de](API-UO-Info-de) · [fr](API-UO-Info-fr) · [it](API-UO-Info-it) · [es](API-UO-Info-es) · [zh-tw](API-UO-Info-zh-tw) · [ja](API-UO-Info-ja) · [ko](API-UO-Info-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
