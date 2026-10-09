# UO.InfoColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

列印已知物件 hue。

## 完整語法

```text
UO.InfoColor() -> Unit
UO.InfoColor(object:Any) -> Unit
```

## 參數

- `object` — 可選 serial/別名。沒有參數 - bridge.LastTarget，而不是 self。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ExecuteLegacyManualAlias讀取bridge.GetColor，從X4格式化0x並透過SystemMessage輸出。對於值 Integer，請使用 GetColor；該指令的結果不回傳hue。
- 局部顏色可讀；未知物件根據規則 bridge（通常為 0）給出值 GetColor。零 hue 本身並不能證明物體不存在。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteLegacyManualAlias

列印已知物件 hue。

ExecuteLegacyManualAlias讀取bridge.GetColor，從X4格式化0x並透過SystemMessage輸出。對於值 Integer，請使用 GetColor；該指令的結果不回傳hue。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. GetColor

ExecuteLegacyManualAlias讀取bridge.GetColor，從X4格式化0x並透過SystemMessage輸出。對於值 Integer，請使用 GetColor；該指令的結果不回傳hue。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetColor`.

局部顏色可讀；未知物件根據規則 bridge（通常為 0）給出值 GetColor。零 hue 本身並不能證明物體不存在。


## 範例

### 直接來電

```vb
# 直接來電
#
# 列印已知物件 hue。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 列印已知物件 hue。

    # 列印已知物件 hue。
    UO.InfoColor()
End Sub
```

**參數與執行說明:**

- 列印已知物件 hue。

### 顯式選項

```vb
# 顯式選項
#
# 列印已知物件 hue。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # ExecuteLegacyManualAlias 讀取 bridge.GetColor，從 X4 格式化 0x 並透過
    # SystemMessage。對於值 Integer，請使用 GetColor；此指令不傳回結果
    # hue.

    # ExecuteLegacyManualAlias讀取bridge.GetColor，從X4格式化0x並透過SystemMessage輸出。對於值 Integer，請使用 GetColor；該指令的結果不回傳hue。
    UO.InfoColor("self")
End Sub
```

**參數與執行說明:**

- ExecuteLegacyManualAlias讀取bridge.GetColor，從X4格式化0x並透過SystemMessage輸出。對於值 Integer，請使用 GetColor；該指令的結果不回傳hue。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 列印已知物件 hue。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 局部顏色可讀；未知物件根據規則 bridge 給出值 GetColor（通常
    # 0）。零 hue 本身並不能證明物體不存在。

    # 局部顏色可讀；未知物件根據規則 bridge（通常為 0）給出值 GetColor。零 hue 本身並不能證明物體不存在。
    If UO.Exists("lasttarget") Then
        UO.InfoColor("lasttarget")
    End If
End Sub
```

**參數與執行說明:**

- 局部顏色可讀；未知物件根據規則 bridge（通常為 0）給出值 GetColor。零 hue 本身並不能證明物體不存在。

---

[ru](API-UO-InfoColor) · [en](API-UO-InfoColor-en) · [uk](API-UO-InfoColor-uk) · [de](API-UO-InfoColor-de) · [fr](API-UO-InfoColor-fr) · [it](API-UO-InfoColor-it) · [es](API-UO-InfoColor-es) · [zh-tw](API-UO-InfoColor-zh-tw) · [ja](API-UO-InfoColor-ja) · [ko](API-UO-InfoColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
