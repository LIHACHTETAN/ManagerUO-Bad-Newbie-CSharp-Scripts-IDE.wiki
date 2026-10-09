# UO.Light

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

局部設定客戶端的整體照明。

## 完整語法

```text
UO.Light() -> Unit
UO.Light(value:Any) -> Unit
```

## 參數

- `value` — 可選整數：0..30，僅限於該範圍。無參形式使用0；這是寫，不是讀。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ExecuteLegacyManualAlias 傳遞 Arg(0)，其中缺少的參數是 0。 SetLight將byte的限定值賦予Light.Overall和Light.RealOverall。
- 不會改變其他玩家的光照，也不會向伺服器請求。以下照明伺服器包可以替代該值。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteLegacyManualAlias

局部設定客戶端的整體照明。

ExecuteLegacyManualAlias 傳遞 Arg(0)，其中缺少的參數是 0。 SetLight將byte的限定值賦予Light.Overall和Light.RealOverall。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. SetLight

ExecuteLegacyManualAlias 傳遞 Arg(0)，其中缺少的參數是 0。 SetLight將byte的限定值賦予Light.Overall和Light.RealOverall。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `SetLight`.

不會改變其他玩家的光照，也不會向伺服器請求。以下照明伺服器包可以替代該值。


## 範例

### 直接來電

```vb
# 直接來電
#
# 局部設定客戶端的整體照明。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 局部設定客戶端的整體照明。

    # 局部設定客戶端的整體照明。
    UO.Light()
End Sub
```

**參數與執行說明:**

- 局部設定客戶端的整體照明。

### 顯式選項

```vb
# 顯式選項
#
# 局部設定客戶端的整體照明。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # ExecuteLegacyManualAlias 傳遞 Arg(0)，其中缺少的參數是 0。 SetLight
    # 將限制值 byte 指派給 Light.Overall 和 Light.RealOverall。

    # ExecuteLegacyManualAlias 傳遞 Arg(0)，其中缺少的參數是 0。 SetLight將byte的限定值賦予Light.Overall和Light.RealOverall。
    UO.Light(15)
End Sub
```

**參數與執行說明:**

- ExecuteLegacyManualAlias 傳遞 Arg(0)，其中缺少的參數是 0。 SetLight將byte的限定值賦予Light.Overall和Light.RealOverall。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 局部設定客戶端的整體照明。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 不會改變其他玩家的光照，也不會向伺服器請求。下一個伺服器
    # 照明套件可以替代價值。

    # 不會改變其他玩家的光照，也不會向伺服器請求。以下照明伺服器包可以替代該值。
    UO.Light(99)
    UO.Print("Light clamped to 30")
End Sub
```

**參數與執行說明:**

- 不會改變其他玩家的光照，也不會向伺服器請求。以下照明伺服器包可以替代該值。

---

[ru](API-UO-Light) · [en](API-UO-Light-en) · [uk](API-UO-Light-uk) · [de](API-UO-Light-de) · [fr](API-UO-Light-fr) · [it](API-UO-Light-it) · [es](API-UO-Light-es) · [zh-tw](API-UO-Light-zh-tw) · [ja](API-UO-Light-ja) · [ko](API-UO-Light-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
