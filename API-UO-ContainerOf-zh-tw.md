# UO.ContainerOf

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取該項目的直接父項。

## 完整語法

```text
UO.ContainerOf(name:Any) -> String
```

## 參數

- `name` — Serial/ID 具體對象： Integer, 小數/hex-字串或設定別名 self, backpack, lasttarget, lastobject 或姓名 AddObject。這不是 graphic/type.

## 傳回值

容器/字元擁有者的 String 形式為 "0x40001234" - serial。對於地面上的物品，它是 "0x00000000" 或 "0xFFFFFFFF"。對於未知名稱/物件或 Mobile - "0x00000000"。這不是容器的 graphic，不是專案本身的 ID，也不是嵌套套件的根擁有者。

## 行為

- 讀取本地項的欄位Container，無需遞歸遍歷和存取伺服器。在解釋空結果之前檢查 Exists。 Ground 使用兩種有效的表示方式。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ContainerOf

讀取該項目的直接父項。此階段稱為`ContainerOf`。讀取本機項目的欄位Container，無需遞歸遍歷和存取伺服器。在解釋空結果之前檢查 Exists。 Ground 使用兩種有效的表示方式。

```csharp
public string ContainerOf(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
            {
                var containerId = bridge.ContainerOf(id);
                if (containerId < 0)
                    return "0xFFFFFFFF";

                return $"0x{containerId:X8}";
            }

            return "0x00000000";
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ContainerOf`.

#### 2. ContainerOf

`ContainerOf` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int ContainerOf(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Container : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `ContainerOf`.

外部命令的結果：容器/所有者字元的 "0x40001234" - serial 形式的 String。對於地面上的物品，它是 "0x00000000" 或 "0xFFFFFFFF"。對於未知名稱/物件或 Mobile - "0x00000000"。這不是容器的 graphic，不是專案本身的 ID，也不是嵌套套件的根擁有者。


## 範例

### 找出物品的容器

```vb
# 找出物品的容器
#
# 讀取該項目的直接父項。
#
# 容器/字元擁有者的 String 形式為 "0x40001234" - serial。對於地面上的物品，它是 "0x00000000" 或 "0xFFFFFFFF"。對於未知名稱/物件或
# Mobile - "0x00000000"。這不是容器的 graphic，不是專案本身的 ID，也不是嵌套套件的根擁有者。

SUB Main()
    # item - 找到的堆疊的 serial。 type=0x0EED 僅由FindType 傳輸。
    # parent表示背包本身，而不是包含背包的角色。

    # item - 找到的堆疊的 serial。 type=0x0EED 僅由FindType 傳輸。
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR parent = UO.ContainerOf(item)
        UO.Print(CStr(parent))
    END IF
END SUB
```

**參數與執行說明:**

- item - 找到的堆疊的 serial。 type=0x0EED 僅由FindType 傳輸。
- parent表示背包本身，而不是包含背包的角色。

### 找出背包的主人

```vb
# 找出背包的主人
#
# 讀取該項目的直接父項。
#
# 容器/字元擁有者的 String 形式為 "0x40001234" - serial。對於地面上的物品，它是 "0x00000000" 或 "0xFFFFFFFF"。對於未知名稱/物件或
# Mobile - "0x00000000"。這不是容器的 graphic，不是專案本身的 ID，也不是嵌套套件的根擁有者。

SUB Main()
    # 爭論的焦點是背包本身。
    # 裝備背包的父級將是 serial 角色。

    # 爭論的焦點是背包本身。
    VAR bag = UO.GetSerial('backpack')
    IF UO.Exists(bag) THEN
        UO.Print(CStr(UO.ContainerOf(bag)))
    END IF
END SUB
```

**參數與執行說明:**

- 爭論的焦點是背包本身。
- 裝備背包的父級將是 serial 角色。

### 檢查地上的物品

```vb
# 檢查地上的物品
#
# 讀取該項目的直接父項。
#
# 容器/字元擁有者的 String 形式為 "0x40001234" - serial。對於地面上的物品，它是 "0x00000000" 或 "0xFFFFFFFF"。對於未知名稱/物件或
# Mobile - "0x00000000"。這不是容器的 graphic，不是專案本身的 ID，也不是嵌套套件的根擁有者。

SUB Main()
    # GetContent("ground") 在容器外提供 ID 物品。
    # 土地的兩種表述都是有效的。沒有 Exists 的空父級不足以推斷物體的位置。

    # GetContent("ground") 在容器外提供 ID 物品。
    VAR items = UO.GetContent('ground')
    IF GetArrayLength(items) > 0 THEN
        VAR item = items[0]
        IF UO.Exists(item) THEN
            UO.Print(CStr(UO.ContainerOf(item)))
        END IF
    END IF
END SUB
```

**參數與執行說明:**

- GetContent("ground") 在容器外提供 ID 物品。
- 土地的兩種表述都是有效的。沒有 Exists 的空父級不足以推斷物體的位置。

---

[ru](API-UO-ContainerOf) · [en](API-UO-ContainerOf-en) · [uk](API-UO-ContainerOf-uk) · [de](API-UO-ContainerOf-de) · [fr](API-UO-ContainerOf-fr) · [it](API-UO-ContainerOf-it) · [es](API-UO-ContainerOf-es) · [zh-tw](API-UO-ContainerOf-zh-tw) · [ja](API-UO-ContainerOf-ja) · [ko](API-UO-ContainerOf-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
