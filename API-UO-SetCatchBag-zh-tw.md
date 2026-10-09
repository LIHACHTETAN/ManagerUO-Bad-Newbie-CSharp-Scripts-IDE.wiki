# UO.SetCatchBag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

當傳輸本身未指定其他容器時，為透過 Grab 的後續傳輸指定目標容器。這是目前Basic runtime的設定。團隊不會自行提取任何物品，也不會簽署自動轉移收到的任何物品的協議。

## 完整語法

```text
UO.SetCatchBag() -> Unit
UO.SetCatchBag(container:Any) -> Unit
```

## 參數

- `container` — Serial 容器，其儲存名稱為 "backpack" 或 "my"。 0 取消分配。如果沒有參數，則使用 lastobject - 最後應用的對象，而不是重置。如果名稱未解析為正 serial，則分配將被刪除。安裝本身不會檢查伺服器可用性和物件遷移的適用性。

## 傳回值

Unit：無回傳值。您不能使用 VAR result = UO.SetCatchBag(...)、IF UO.SetCatchBag(...) 或期望數字 1 作為確認。實際運動由單獨的命令執行，例如 Grab。

## 行為

- UO.SetCatchBag() 和 UO.SetReceivingContainer() 有不同的不含參數的形式值：第一個採用 lastobject，第二個重置容器。
- 明確重設：UO.UnsetCatchBag()、UO.UnsetReceivingContainer() 或 UO.SetCatchBag(0)。重置後，Grab 沒有其他目的地使用他的背包。
- 安裝了 serial 並不意味著伺服器將允許該項目放置在那裡。在實際傳輸過程中會檢查距離、存在性和可用性。
- 一般客戶端 host 的這些狀態資料來自 manager.GetPersistentState，同一世界/設定檔的腳本、聊天與巨集共用，並非單一腳本私有。另一行程或明確獨立的 InjectionRuntimeState 使用其他狀態。載入或清理設定檔可能替換它；儲存的 serial 仍須驗證目前世界是否已載入該物件。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteLegacyManualAlias

當傳輸本身未指定其他容器時，為透過 Grab 的後續傳輸指定目標容器。這是目前Basic runtime的設定。團隊不會自行提取任何物品，也不會簽署自動轉移收到的任何物品的協議。

報名表：
```text
UO.SetCatchBag() -> Unit
UO.SetCatchBag(container:Any) -> Unit
```

UO.SetCatchBag() 和 UO.SetReceivingContainer() 有不同的不含參數的形式值：第一個採用 lastobject，第二個重置容器。

測試片段C#：
```csharp
case "setcatchbag":
                    SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject");
                    break;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

Unit：無回傳值。您不能使用 VAR result = UO.SetCatchBag(...)、IF UO.SetCatchBag(...) 或期望數字 1 作為確認。實際運動由單獨的命令執行，例如 Grab。


## 範例

### 明確分配你的背包

```vb
# 明確分配你的背包
#
# 當傳輸本身沒有傳輸時，透過 Grab 為後續傳輸分配目標容器
# 指定了另一個容器。這是目前Basic runtime的設定。團隊本身不籌措任何東西
# 並且不同意自動轉移收到的任何物品。
#
# Unit：無回傳值。不能使用 VAR result = UO.SetCatchBag(...), IF
# UO.SetCatchBag(...) 或等待號碼 1 作為確認。真實運動
# 由單獨的命令執行，例如 Grab。

SUB Main()
    # 單一參數 container 接收字串 "backpack"。 Runtime 在 serial 中解決它
    # 你的背包。
    # 該呼叫寫在單獨的一行上，沒有 VAR result，因為它傳回 Unit。留言Print
    # 描述設定而不是確認項目的傳輸。

    VAR destination = 'backpack'
    UO.SetCatchBag(destination)
    UO.Print('Receiving container: own backpack')
    # 然後您可以撥打Grab索取必要的物品。
    # 此設定本身不會移動項目。
END SUB
```

**參數與執行說明:**

- 單一參數 container 接收字串 "backpack"。 Runtime允許它放在他背包的serial中。
- 該呼叫寫在單獨的一行上，沒有 VAR result，因為它傳回 Unit。訊息 Print 描述了設置，但不確認項目的傳輸。

### 選擇上次使用的容器

```vb
# 選擇上次使用的容器
#
# 當傳輸本身沒有傳輸時，透過 Grab 為後續傳輸分配目標容器
# 指定了另一個容器。這是目前Basic runtime的設定。團隊本身不籌措任何東西
# 並且不同意自動轉移收到的任何物品。
#
# Unit：無回傳值。不能使用 VAR result = UO.SetCatchBag(...), IF
# UO.SetCatchBag(...) 或等待號碼 1 作為確認。真實運動
# 由單獨的命令執行，例如 Grab。

SUB Main()
    # 此重載沒有參數：內部名稱為 lastobject。
    # 空括號並不意味著重置。預先選擇一個合適的容器，並帶有常規雙
    # 點擊袋子的實際攜帶情況取決於遊戲的當前狀態。

    # 開始之前，雙擊遊戲中所需的包。
    # 最後使用的物品應該是這個包。
    UO.SetCatchBag()
    UO.Print('Destination taken from lastobject')
    # 後續 Grab 使用此分配。
END SUB
```

**參數與執行說明:**

- 此重載沒有參數：內部名稱為 lastobject。
- 空括號並不意味著重置。只需雙擊即可預先選擇適當的容器。實際攜帶的包的可用性取決於遊戲的當前狀態。

### 設定具體的serial，然後返回標準分配

```vb
# 設定具體的serial，然後返回標準分配
#
# 當傳輸本身沒有傳輸時，透過 Grab 為後續傳輸分配目標容器
# 指定了另一個容器。這是目前Basic runtime的設定。團隊本身不籌措任何東西
# 並且不同意自動轉移收到的任何物品。
#
# Unit：無回傳值。不能使用 VAR result = UO.SetCatchBag(...), IF
# UO.SetCatchBag(...) 或等待號碼 1 作為確認。真實運動
# 由單獨的命令執行，例如 Grab。

SUB Main()
    # 在第一次呼叫中，container=bag 包含 hex 字串 serial。 0x40001234 - 例如，這是必要的
    # 替換成你自己的值。
    # 在第二次呼叫中，container=0 取消分配。以下 Grab 沒有明確容器
    # 使用背包。
    # 重設位於預期進位區塊之後。安裝重置不返回
    # 結果且不自行移動物體。

    # 將大約 serial 替換為可用套件中的 serial。
    VAR bag = '0x40001234'
    UO.SetCatchBag(bag)
    UO.Print('Configured destination: ' + bag)
    # 這是您的傳輸命令所在的位置。
    UO.SetCatchBag(0)
    UO.Print('Destination reset to the normal backpack fallback')
END SUB
```

**參數與執行說明:**

- 在第一次呼叫中，container=bag 包含 hex 字串 serial。 0x40001234 為例；你需要用自己的值來取代它。
- 在第二次呼叫中，container=0 取消分配。下面的Grab沒有明確的容器使用背包。
- 重設位於預期進位區塊之後。設定和重置不會傳回結果，也不會自行移動項目。

---

[ru](API-UO-SetCatchBag) · [en](API-UO-SetCatchBag-en) · [uk](API-UO-SetCatchBag-uk) · [de](API-UO-SetCatchBag-de) · [fr](API-UO-SetCatchBag-fr) · [it](API-UO-SetCatchBag-it) · [es](API-UO-SetCatchBag-es) · [zh-tw](API-UO-SetCatchBag-zh-tw) · [ja](API-UO-SetCatchBag-ja) · [ko](API-UO-SetCatchBag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
