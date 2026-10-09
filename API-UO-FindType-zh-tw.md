# UO.FindType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

在客戶端已下載的項目和字元中搜尋。您可以按類型、顏色、容器、距離和其他濾鏡進行搜尋。結果為hex-所選物件的字串serial；空字串表示不符。團隊本身不會打開容器，不會拾取物品，也不會攻擊發現的目標。

## 完整語法

```text
UO.FindType(type:Any) -> String
UO.FindType(type:Any, color:Any) -> String
UO.FindType(type:Any, color:Any, container:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any, aliveOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any, aliveOnly:Any, visibleOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any, aliveOnly:Any, visibleOnly:Any, nameMask:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, recursive:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, range:Any) -> String
```

## 參數

- `type` — 一個項目的 graphic 或一個字元的 body：整數或數字字串。 0x0EED—金色；0x0190 (400) - 人類男性；0x0191 (401) - 女性人類。一台type 0x0190不包括0x0191。對於兩性的字元列表，請使用 GetMobiles 和 body="0x0190|0x0191"；遮罩未傳遞給該單一參數 FindType。負值或 0xFFFF 將刪除類型過濾器。
- `color` — Hue/color：整數或數字字串。 -1或0xFFFF 代表任何顏色；0 - 特別是 hue 0。雙參數形式的特點：第二個位置的 "ground"、"backpack"、"my" 行選擇搜尋區域而不是顏色。 "my" 可以繞過已載入的子容器。
- `container` — 搜尋區域："ground" - 世界，"backpack" - 背包的頂層，"my" - 裝有簡短形式的子容器的背包；您也可以傳遞容器的 serial 或儲存的物件名稱。容器不會自動開啟。參數的擴展形式 7–14 直接迭代給定容器的內容，並且沒有 recursive 標誌。
- `range` — 四參數形式的第四個參數：單元格中的距離。負值使用通用 FindDistance 設定; 0 僅在同一儲存格上留下匹配項。對於容器中的項目，會考慮容器在世界中的位置。
- `distance` — 位置 4 處的單元格距離採用五個參數的形式。 -1使用FindDistance；0 及更高的數字設定了明確的限制。這是搜尋半徑，而不是路線長度。
- `recursive` — 僅五個參數形式的第五個參數：1/TRUE - 也在載入的子容器中搜索，0/FALSE - 僅頂層。這不是notoriety。切換到六參數形式會改變位置 5 的意思。
- `notoriety` — 位置 5 以表格形式 6–14 論據。角色聲譽： 0 unknown, 1 innocent, 2 ally, 3 attackable, 4 criminal, 5 enemy, 6 murderer, 7 invulnerable。你可以傳遞一個數字，一個字串 "3|6" 或值數組。 -1, 0xFFFF 或者 "any" 禁用過濾器。當過濾器處於活動狀態時，項目將被排除：它們沒有 notoriety.
- `nearest` — 位置 6：1/TRUE - 選擇最接近的合適字符，並以擴展形式 7–14 - 任何允許類型的最接近候選者；如果距離相等，則使用 serial。 0/FALSE 保留搜尋順序。在六參數形式中，在繼續尋找項目時使用正常的項目搜尋順序。
- `maxZ` — 位置7：Z與自身字元的最大絕對高度差。 0——高度相同；-1 取 FindVertical。對於容器內的物品，會檢查容器的高度。這不是樓層數。
- `mobileOnly` — 位置 8：1/TRUE - 只留下角色和小怪；0/FALSE - 也允許物品。如果沒有爭論，FALSE。
- `itemOnly` — 位置 9：1/TRUE - 只留下物品；0/FALSE - 也允許字元。如果缺失，則為 FALSE。同時 mobileOnly=TRUE 和 itemOnly=TRUE 給出空結果。
- `includeIgnored` — 位置 10：1/TRUE - 允許來自 IgnoreList 的物件；0/FALSE - 排除它們。預設FALSE。 IgnoreList 指令本身不會改變。
- `includeSelf` — 位置 11：1/TRUE - 讓你自己的角色在 mobile候選者中；0/FALSE - 刪除。預設FALSE。不影響物品。
- `aliveOnly` — 位置 12：1/TRUE - 排除死字元；0/FALSE - 允許兩種狀態。預設FALSE。此過濾器不檢查項目的運作狀況。
- `visibleOnly` — 位置 13：1/TRUE - 需要對 IsVisible 進行正向檢查；0/FALSE - 請勿使用。預設FALSE。該命令仍然只適用於客戶端已知的物件。
- `nameMask` — 位置 14：名稱的文字部分，不區分大小寫。字串 "orc|troll" 允許這兩個符合中的任何一個；分隔符號也可以是逗號和分號。空字串 "any" 或 "-1" 將刪除過濾器。這是子字串搜索，而不是正規表示式或帶有 * 的遮罩。如果缺少參數，則過濾器被停用。

## 傳回值

String：例如"0x40001234"。如果什麼也沒找到 - ""。透過與空字串比較來檢查結果。不要將其與找到的物件數量或到達物件的步驟數量混淆。

## 行為

- 有些形式帶有 1–14 參數，但這不是一個帶有任意跳過參數的長簽名。選擇準確的語法行；參數按位置傳遞。
- 表格1–5使用正常搜尋並更新FindItem/FindCount/結果清單。對於 6–14 形式，直接使用傳回的字串：字元過濾是以單獨的方式完成的，並且不承諾更新這些共享值。
- 對於簡短形式，預設搜尋是在世界範圍內，任何顏色，距離 FindDistance，無遞歸。 "my" 系列是帶有子容器的背包的特殊縮寫形式。
- 六參數形式首先尋找匹配的字元；在沒有 notoriety 過濾器和合適的字元的情況下，可以搜尋物件。表格 7–14 組合允許的候選人並應用其他過濾器。
- 從五個參數到六個參數的變化特別重要：recursive 變成 notoriety，nearest 變成第六個參數。那麼位置 5 處的值 1 就意味著 innocent，而不是遞歸遍歷。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. FindType

在客戶端已下載的項目和字元中搜尋。您可以按類型、顏色、容器、距離和其他濾鏡進行搜尋。結果為hex-所選物件的字串serial；空字串表示不符。團隊本身不會打開容器，不會拾取物品，也不會攻擊發現的目標。有一些帶有 1–14 參數的表單，但這不是一個帶有隨機跳過參數的長簽名。選擇準確的語法行；參數按位置傳遞。表格1–5使用正常搜尋並更新FindItem/FindCount/結果清單。對於6–14形式，直接使用傳回的字串：字元過濾是以單獨的方式完成的，並且不承諾更新這些共享值。對於短格式，預設搜尋是在世界範圍內，任意顏色，距離 FindDistance，無遞歸。 "my" 系列是帶有子容器的背包的特殊縮寫形式。六參數形式首先尋找匹配的字元；在沒有 notoriety 過濾器和合適的字元的情況下，可以搜尋物件。表格 7–14 合併允許的候選人並應用其他過濾器。參數數量從五個變成六個的變化特別重要：recursive 被 notoriety 取代，nearest 成為第六個參數。那麼位置 5 處的值 1 就意味著 innocent，而不是遞歸遍歷。

```csharp
public string FindType(InjectionValue type)
            => FindType(ResolveType(type));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `FindType`.

#### 2. FindType

`FindType` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public string FindType(int type)
            => FindType(type, -1, -1);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `FindType`.

#### 3. FindType

`FindType` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public string FindType(InjectionValue type, InjectionValue color)
        {
            if (color.Kind == InjectionValueKind.String
                && (color.String.Equals("ground", StringComparison.OrdinalIgnoreCase)
                    || color.String.Equals("backpack", StringComparison.OrdinalIgnoreCase)
                    || color.String.Equals("my", StringComparison.OrdinalIgnoreCase)))
            {
                return FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase));
            }

            return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `FindType`.

#### 4. FindType

`FindType` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`FindType`。

```csharp
return FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase));
            }

            return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);
        }
        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)
            => FindType(type, color, container, new InjectionValue(-1));

        public string FindType(int type, int color, int containerId)
            => FindType(type, color, containerId, -1, false);

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)
        {
            if (container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase))
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
            else
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);

        public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
            if (result == 0)
                return string.Empty;

            return NumberConversions.ToHex(result);
        }

        private void RegisterCompactSearchApi(Metadata targetMetadata)
        {
            RegisterClassMaskApi(targetMetadata);
            // FindNotoriety(type, notoriety [, distance [, nearest [, maxZ [, color [, container]]]]])
            for (int arity = 2; arity <= 7; arity++)
            {
                int capturedArity = arity;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `FindType`.

#### 5. FindType

`FindType` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);
        }
        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)
            => FindType(type, color, container, new InjectionValue(-1));

        public string FindType(int type, int color, int containerId)
            => FindType(type, color, containerId, -1, false);

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)
        {
            if (container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase))
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `FindType`.

#### 6. FindType

`FindType` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)
            => FindType(type, color, container, new InjectionValue(-1));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `FindType`.

#### 7. FindType

`FindType` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public string FindType(int type, int color, int containerId)
            => FindType(type, color, containerId, -1, false);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `FindType`.

#### 8. FindType

`FindType` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)
        {
            if (container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase))
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
            else
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `FindType`.

#### 9. FindType

`FindType` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`FindType`。

```csharp
return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
            else
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);

        public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `FindType`.

#### 10. FindType

`FindType` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`FindType`。

```csharp
return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);

        public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `FindType`.

#### 11. FindType

`FindType` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `FindType`.

#### 12. FindType

`FindType` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`FindType`。

```csharp
public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
            if (result == 0)
                return string.Empty;

            return NumberConversions.ToHex(result);
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `FindType`.

#### 13. Register

`Register` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Register`.

#### 14. Register

`Register` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            // Public Basic contract: argument 5 is notoriety and argument 6 is nearest.
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Register`.

#### 15. Register

`Register` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            // Public Basic contract: argument 5 is notoriety and argument 6 is nearest.
            // Legacy recursive semantics stay available internally through IApiBridge.FindType
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Register`.

#### 16. Register

`Register` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            // Public Basic contract: argument 5 is notoriety and argument 6 is nearest.
            // Legacy recursive semantics stay available internally through IApiBridge.FindType
            // for Stealth compatibility calls (FindTypeEx/CountEx/etc.).
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Register`.

#### 17. Register

`Register` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
            // notoriety/nearest search remains available in the six-argument overload.
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", 5, values =>
                new InjectionValue(FindType(values[0], values[1], values[2], values[3], values[4])),
                new[] { "type", "color", "container", "distance", "recursive" },
                CompactRoute("FindType", new[] { "type", "color", "container", "distance", "recursive" }, 5,
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Register`.

#### 18. Register

`Register` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
                InjectionValueKind.String));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", 6, values =>
                CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5]),
                new[] { "type", "color", "container", "distance", "notoriety", "nearest" },
                CompactRoute("CompactFindType", new[] { "type", "color", "container", "distance", "notoriety", "nearest" }, 6,
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Register`.

#### 19. Register

`Register` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
                string[] names = { "type", "color", "container", "distance", "notoriety", "nearest", "maxZ", "mobileOnly", "itemOnly", "includeIgnored", "includeSelf", "aliveOnly", "visibleOnly", "nameMask" };
                metadata.Add(new NativeSubrutineDefinition("UO.FindType", capturedArity,
                    values => CompactFindTypeExtended(values), names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactFindTypeExtended", names, capturedArity,
                        "BRIDGE CONTRACT -> IApiBridge.GetMobiles",
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Register`.

#### 20. FindType

`FindType` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。 `IgnoreTypeLists`、`SelectedIgnoreList` 的狀態被讀取或改變。

```csharp
public int FindType(int type, int color, int containerId, int range, bool recursive)
        {
            return Invoke(() =>
            {
                ResetFindResults();
                IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList);
                int effectiveRange = ResolveFindRange(range);

                foreach (Item item in _world.Items.Values)
                {
                    if (!MatchesFindIdentity(item, type, color, ignoredTypes)
                        || !MatchesFindContainer(item, containerId, effectiveRange, recursive))
                    {
                        continue;
                    }

                    RegisterFound(item);
                }

                // Mobiles (players, NPCs and monsters) live in World.Mobiles rather
                // than World.Items. Basic treats a mobile as a ground/world object,
                // so include it whenever FindType searches the ground.
                if (IsGroundFindContainer(containerId))
                {
                    foreach (Mobile mobile in _world.Mobiles.Values)
                    {
                        if (!MatchesFindMobile(mobile, type, color, effectiveRange, ignoredTypes))
                        {
                            continue;
                        }

                        RegisterFound(mobile);
                    }
                }

                return _findItem;
            });
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `FindType`.

外部指令結果：String：例如"0x40001234"。如果什麼也沒找到 - ""。透過與空字串比較來檢查結果。不要將其與找到的物件數量或到達物件的步驟數量混淆。


## 範例

### 在背包的最上方一層找到金子並處理缺少的結果

```vb
# 在背包的最上方一層找到金子並處理缺少的結果
#
# 在客戶端已下載的項目和字元中搜尋。您可以按類型、顏色、容器、距離和其他濾鏡進行搜尋。結果為hex-所選物件的字串serial；空字串表示不符。團隊本身不會打開容器，不會拾取物品，也不會攻擊發現的目標。
#
# String：例如"0x40001234"。如果什麼也沒找到 - ""。透過與空字串比較來檢查結果。不要將其與找到的物件數量或到達物件的步驟數量混淆。

SUB Main()
    # 1：type=0x0EED - 尋找黃金。
    # 2：color=-1 - 任何 hue。
    # 3：container="backpack" - 僅背包內的直接內容。
    # gold 接收字串 serial。 gold="" 檢查將不存在物件與找到的物件分開。 Info(gold)顯示訊息；金子不動。

    # 1：type=0x0EED - 尋找黃金。
    VAR gold = UO.FindType(0x0EED, -1, 'backpack')
    IF gold = '' THEN
        UO.Print('Gold was not found in the loaded backpack')
    ELSE
        UO.Print('Gold serial: ' + gold)
        UO.Info(gold)
    END IF
END SUB
```

**參數與執行說明:**

- 1：type=0x0EED - 尋找黃金。
- 2：color=-1 - 任何 hue。
- 3：container="backpack" - 僅背包內的直接內容。
- gold 接收字串 serial。 gold="" 檢查將不存在物件與找到的物件分開。 Info(gold)顯示訊息；金子不動。

### 遞歸搜尋裝載背包中的物品

```vb
# 遞歸搜尋裝載背包中的物品
#
# 在客戶端已下載的項目和字元中搜尋。您可以按類型、顏色、容器、距離和其他濾鏡進行搜尋。結果為hex-所選物件的字串serial；空字串表示不符。團隊本身不會打開容器，不會拾取物品，也不會攻擊發現的目標。
#
# String：例如"0x40001234"。如果什麼也沒找到 - ""。透過與空字串比較來檢查結果。不要將其與找到的物件數量或到達物件的步驟數量混淆。

SUB Main()
    # 1：wantedType 包含 graphic 0x0EED。
    # 2：-1 去除濾色片。
    # 3："backpack" 選擇根容器。
    # 4：-1使用目前的FindDistance。
    # 5：recursive=1 啟用子容器遍歷；這是一個五參數形式。伺服器尚未發送的封閉包的內容不會以這種方式載入。
    # AddObject檢查結果後，才將找到的serial儲存在名稱found_gold下。

    # 1：wantedType 包含 graphic 0x0EED。
    VAR wantedType = 0x0EED
    VAR recursive = 1
    VAR found = UO.FindType(wantedType, -1, 'backpack', -1, recursive)
    IF found <> '' THEN
        UO.AddObject('found_gold', found)
        UO.Print('Saved object: ' + found)
    ELSE
        UO.Print('No matching item in loaded containers')
    END IF
END SUB
```

**參數與執行說明:**

- 1：wantedType 包含 graphic 0x0EED。
- 2：-1 去除濾色片。
- 3："backpack" 選擇根容器。
- 4：-1使用目前的FindDistance。
- 5：recursive=1 啟用子容器遍歷；這是一個五參數形式。伺服器尚未發送的封閉包的內容不會以這種方式載入。
- AddObject檢查結果後，才將找到的serial儲存在名稱found_gold下。

### 找到具有兩個聲譽之一的最接近的角色

```vb
# 找到具有兩個聲譽之一的最接近的角色
#
# 在客戶端已下載的項目和字元中搜尋。您可以按類型、顏色、容器、距離和其他濾鏡進行搜尋。結果為hex-所選物件的字串serial；空字串表示不符。團隊本身不會打開容器，不會拾取物品，也不會攻擊發現的目標。
#
# String：例如"0x40001234"。如果什麼也沒找到 - ""。透過與空字串比較來檢查結果。不要將其與找到的物件數量或到達物件的步驟數量混淆。

SUB Main()
    # 1：body=-1 允許任意body。
    # 2：color=-1 允許任何顏色。
    # 3："ground" 表示載入的世界物件。
    # 4：radius=10 將距離限制為十個儲存格。
    # 5：reputation="3|6" - attackable 或 murderer。這是 notoriety，不是 recursive。
    # 6: nearest=1 要求您選擇最接近的一個。聲譽過濾器排除項目。此範例僅顯示訊息，並不攻擊目標。

    # 1：body=-1 允許任意body。
    VAR body = -1
    VAR radius = 10
    VAR reputation = '3|6'
    VAR nearest = 1
    VAR found = UO.FindType(body, -1, 'ground', radius, reputation, nearest)
    IF found <> '' THEN
        UO.Print('Matching mobile: ' + found)
        UO.Info(found)
    ELSE
        UO.Print('No matching mobile within the radius')
    END IF
END SUB
```

**參數與執行說明:**

- 1：body=-1 允許任意body。
- 2：color=-1 允許任何顏色。
- 3："ground" 表示載入的世界物件。
- 4：radius=10 將距離限制為十個儲存格。
- 5：reputation="3|6" - attackable 或 murderer。這是 notoriety，不是 recursive。
- 6: nearest=1 要求您選擇最接近的一個。聲譽過濾器排除項目。此範例僅顯示訊息，並不攻擊目標。

### 所有十四個參數：一個活生生的可見生物，有一個合適的名字

```vb
# 所有十四個參數：一個活生生的可見生物，有一個合適的名字
#
# 在客戶端已下載的項目和字元中搜尋。您可以按類型、顏色、容器、距離和其他濾鏡進行搜尋。結果為hex-所選物件的字串serial；空字串表示不符。團隊本身不會打開容器，不會拾取物品，也不會攻擊發現的目標。
#
# String：例如"0x40001234"。如果什麼也沒找到 - ""。透過與空字串比較來檢查結果。不要將其與找到的物件數量或到達物件的步驟數量混淆。

SUB Main()
    # 1 body=-1 和 2 hue=-1 不限制型別和色彩。
    # 3 scope="ground" - 在世界中搜尋；4 radius=5 - 不超過五個單元。
    # 5 reputation=-1 允許任一notoriety;6 nearest=1 選擇最接近的一個。
    # 7 maxZ=16 允許最大 16 單位的絕對高度差。
    # 8 mobileOnly=1 排除項目；9 itemOnly=0 不禁止小怪。
    # 10 includeIgnored=0 保留IgnoreList 的效果。
    # 11 includeSelf=0 排除他的角色。
    # 12 aliveOnly=1 和 13 visibleOnly=1 讓可見候選者存活。
    # 14 names="orc|troll" 需要客戶端已知名稱中的子字串 orc 或 troll。所有過濾器必須同時執行。

    # 1 body=-1 和 2 hue=-1 不限制型別和色彩。
    VAR body = -1
    VAR hue = -1
    VAR scope = 'ground'
    VAR radius = 5
    VAR reputation = -1
    VAR nearest = 1
    VAR maxZ = 16
    VAR mobileOnly = 1
    VAR itemOnly = 0
    VAR includeIgnored = 0
    VAR includeSelf = 0
    VAR aliveOnly = 1
    VAR visibleOnly = 1
    VAR names = 'orc|troll'
    VAR found = UO.FindType(body, hue, scope, radius, reputation, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly, visibleOnly, names)
    IF found = '' THEN
        UO.Print('No loaded mobile satisfies every filter')
    ELSE
        UO.Print('Selected serial: ' + found)
    END IF
END SUB
```

**參數與執行說明:**

- 1 body=-1 和 2 hue=-1 不限制型別和色彩。
- 3 scope="ground" - 在世界中搜尋；4 radius=5 - 不超過五個單元。
- 5 reputation=-1 允許任一notoriety;6 nearest=1 選擇最接近的一個。
- 7 maxZ=16 允許最大 16 單位的絕對高度差。
- 8 mobileOnly=1 排除項目；9 itemOnly=0 不禁止小怪。
- 10 includeIgnored=0 保留IgnoreList 的效果。
- 11 includeSelf=0 排除他的角色。
- 12 aliveOnly=1 和 13 visibleOnly=1 讓可見候選者存活。
- 14 names="orc|troll" 需要客戶端已知名稱中的子字串 orc 或 troll。所有過濾器必須同時執行。

### 背包搜尋的縮寫形式

```vb
# 背包搜尋的縮寫形式
#
# 在客戶端已下載的項目和字元中搜尋。您可以按類型、顏色、容器、距離和其他濾鏡進行搜尋。結果為hex-所選物件的字串serial；空字串表示不符。團隊本身不會打開容器，不會拾取物品，也不會攻擊發現的目標。
#
# String：例如"0x40001234"。如果什麼也沒找到 - ""。透過與空字串比較來檢查結果。不要將其與找到的物件數量或到達物件的步驟數量混淆。

SUB Main()
    # 1 wantedType=0x0EED - 金色。
    # 2 "my" 是一個特殊的二元字串形式：選擇背包、啟用遞歸和任意顏色。這裡第二個參數不是 hue。
    # 對於頂層，傳遞"backpack"而不是"my"；為世界 - "ground"。相反，第二個位置的數字將是濾色器。

    # 1 wantedType=0x0EED - 金色。
    VAR wantedType = 0x0EED
    VAR found = UO.FindType(wantedType, 'my')
    IF found <> '' THEN
        UO.Print('Found in backpack or a loaded subcontainer: ' + found)
    ELSE
        UO.Print('Nothing found')
    END IF
END SUB
```

**參數與執行說明:**

- 1 wantedType=0x0EED - 金色。
- 2 "my" 是一個特殊的二元字串形式：選擇背包、啟用遞歸和任意顏色。這裡第二個參數不是 hue。
- 對於頂層，傳遞"backpack"而不是"my"；為世界 - "ground"。相反，第二個位置的數字將是濾色器。

---

[ru](API-UO-FindType) · [en](API-UO-FindType-en) · [uk](API-UO-FindType-uk) · [de](API-UO-FindType-de) · [fr](API-UO-FindType-fr) · [it](API-UO-FindType-it) · [es](API-UO-FindType-es) · [zh-tw](API-UO-FindType-zh-tw) · [ja](API-UO-FindType-ja) · [ko](API-UO-FindType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
