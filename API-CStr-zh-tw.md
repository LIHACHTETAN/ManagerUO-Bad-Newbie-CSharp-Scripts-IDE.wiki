# CStr

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將腳本值轉換為文字。

## 完整語法

```text
CStr(value:Any) -> String
```

## 參數

- `value` — BASIC 的任意值：數字、String、Array、Object 或 Unit。

## 傳回值

String：無論哪種語言，數字都格式化為Windows，分數處有一個點；該行已儲存。 Array用符號|連接元素的文本，Object給出物件類型的名稱，Unit給出文本<unit>。這是輸出表示，而不是數組的可逆序列化。

## 行為

- 數位格式與本地化無關。對於沒有前綴的顯式 hex，請使用 Hex。
- 分隔符號|數組內部的元素沒有被轉義。若要儲存結構化數據，請使用明確欄位而不是解析 CStr(Array)。
- 循環數組（直接或間接包含自身）和嵌套超過 256 等級會導致腳本錯誤。具有兩個獨立元素的相同巢狀數組是可以接受的。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. Register

將腳本值轉換為文字。數位格式與本地化無關。對於沒有前綴的顯式 hex，請使用 Hex。分隔符號|數組內部的元素沒有被轉義。若要儲存結構化數據，請使用明確欄位而不是解析 CStr(Array)。循環數組（直接或間接包含自身）和嵌套超過 256 等級會導致腳本錯誤。具有兩個獨立元素的相同巢狀數組是可以接受的。

```csharp
            metadata.Add(new NativeSubrutineDefinition("CLng", (Func<InjectionValue, int>)(value => BasicInteger(Math.Round(BasicDouble(value), MidpointRounding.AwayFromZero), "CLng"))));
            metadata.Add(new NativeSubrutineDefinition("CStr", (Func<InjectionValue, string>)(value => value.ToString())));
            metadata.Add(new NativeSubrutineDefinition("CBool", (Func<InjectionValue, int>)(value => BasicDouble(value) != 0 ? 1 : 0)));
            metadata.Add(new NativeSubrutineDefinition("IsNumeric", (Func<InjectionValue, int>)BasicIsNumeric));
            metadata.Add(new NativeSubrutineDefinition("Hex", (Func<int, string>)(value => value.ToString("X", CultureInfo.InvariantCulture))));
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 功能 `Register`.

外部指令的結果：String：無論哪種語言，數字都格式化為Windows，分數處帶點；該行已儲存。 Array用符號|連接元素的文本，Object給出物件類型的名稱，Unit給出文本<unit>。這是輸出表示，而不是數組的可逆序列化。


## 範例

### 任何介面語言中的小數

```vb
# 任何介面語言中的小數
#
# 將腳本值轉換為文字。
#
# String：無論哪種語言，數字都格式化為Windows，分數處有一個點；該行已儲存。
# Array用符號|連接元素的文本，Object給出物件類型的名稱，Unit給出文本<unit>。這是輸出表示，而不是數組的可逆序列化。

SUB Main()
    # value - Decimal。小數點分隔符號總是點。
    # 預期結果：字串 -1.25。 result 儲存表達式的結果；Print 只顯示它。

    # value - Decimal。小數點分隔符號總是點。
    VAR result = CStr(-1.25)
    UO.Print(CStr(result))
END SUB
```

**參數與執行說明:**

- value - Decimal。小數點分隔符號總是點。
- 預期結果：字串 -1.25。 result 儲存表達式的結果；Print 只顯示它。

### 用號碼撰寫訊息

```vb
# 用號碼撰寫訊息
#
# 將腳本值轉換為文字。
#
# String：無論哪種語言，數字都格式化為Windows，分數處有一個點；該行已儲存。
# Array用符號|連接元素的文本，Object給出物件類型的名稱，Unit給出文本<unit>。這是輸出表示，而不是數組的可逆序列化。

SUB Main()
    # CStr 轉換 Integer 以連接到簽章。
    # 預期結果：字串 Amount：50。 result 儲存表達式的結果；Print 僅顯示它。

    # CStr 轉換 Integer 以連接到簽章。
    VAR result = 'Amount: ' + CStr(50)
    UO.Print(CStr(result))
END SUB
```

**參數與執行說明:**

- CStr 轉換 Integer 以連接到簽章。
- 預期結果：字串 Amount：50。 result 儲存表達式的結果；Print 僅顯示它。

### 保存字串而不再次解析它

```vb
# 保存字串而不再次解析它
#
# 將腳本值轉換為文字。
#
# String：無論哪種語言，數字都格式化為Windows，分數處有一個點；該行已儲存。
# Array用符號|連接元素的文本，Object給出物件類型的名稱，Unit給出文本<unit>。這是輸出表示，而不是數組的可逆序列化。

SUB Main()
    # 輸入已經是 String：hex 未轉換為十進位。
    # 預期結果：字串 0x0EED。 result 儲存表達式的結果；Print 只顯示它。

    # 輸入已經是 String：hex 未轉換為十進位。
    VAR result = CStr('0x0EED')
    UO.Print(CStr(result))
END SUB
```

**參數與執行說明:**

- 輸入已經是 String：hex 未轉換為十進位。
- 預期結果：字串 0x0EED。 result 儲存表達式的結果；Print 只顯示它。

---

[ru](API-CStr) · [en](API-CStr-en) · [uk](API-CStr-uk) · [de](API-CStr-de) · [fr](API-CStr-fr) · [it](API-CStr-it) · [es](API-CStr-es) · [zh-tw](API-CStr-zh-tw) · [ja](API-CStr-ja) · [ko](API-CStr-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
