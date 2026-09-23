# UO.GetProfile

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Commands](Runtime-API-Alphabetical-Index)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取伺服器Profile視窗的公開人物介紹，供筆記或文字搜尋使用；不是管理員設定檔。

## 完整語法

```text
UO.GetProfile(serial:Any) -> String
```

## 參數

- `serial` — 人物serial：數字、0x字串、"self"/"lasttarget"。不是身體類型、檔案或管理員設定檔。

## 傳回值

String：不含標頭頁尾的本文。空本文有效，3秒無回應也回空值。不是Boolean。每次都傳送要求，但已保存本文及視窗草稿會立即回傳，不保證新回應。

## 行為

- 本文與草稿保存在工作階段。關閉圖形不發布，重開恢復Profile。明確關閉自己的Profile會傳送變更一次，不更新他人文字。新回應取代資料，斷線清除。GetProfile不編輯。

### 內部函式：從呼叫到結果

SessionCharacterPanels檢查完整封包並在工作階段執行緒保存。bridge無圖形也可讀取。GetProfile傳送0xB8，每25ms等待，最多3秒。Track更新獨立標記。ProfileGump/QuestArrowGump顯示相同記錄；箭頭不列入GetGumpsCount。

#### 1. GetProfile

讀取伺服器Profile視窗的公開人物介紹，供筆記或文字搜尋使用；不是管理員設定檔。

String：不含標頭頁尾的本文。空本文有效，3秒無回應也回空值。不是Boolean。每次都傳送要求，但已保存本文及視窗草稿會立即回傳，不保證新回應。

專案原始碼: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 函式 `GetProfile`.

#### 2. SessionCharacterPanels

本文與草稿保存在工作階段。關閉圖形不發布，重開恢復Profile。明確關閉自己的Profile會傳送變更一次，不更新他人文字。新回應取代資料，斷線清除。GetProfile不編輯。

SessionCharacterPanels檢查完整封包並在工作階段執行緒保存。bridge無圖形也可讀取。GetProfile傳送0xB8，每25ms等待，最多3秒。Track更新獨立標記。ProfileGump/QuestArrowGump顯示相同記錄；箭頭不列入GetGumpsCount。

專案原始碼: `src/ClassicUO.Client/Game/Managers/SessionCharacterPanels.cs`; 函式 `SessionCharacterPanels`.

String：不含標頭頁尾的本文。空本文有效，3秒無回應也回空值。不是Boolean。每次都傳送要求，但已保存本文及視窗草稿會立即回傳，不保證新回應。


## 範例

### 直接使用

```vb
# 直接使用
#
# 讀取伺服器Profile視窗的公開人物介紹，供筆記或文字搜尋使用；不是管理員設定檔。
#
# String：不含標頭頁尾的本文。空本文有效，3秒無回應也回空值。不是Boolean。每次都傳送要求，但已保存本文及視窗草稿會立即回傳，不保證新回應。

SUB Main()
    # "self"讀自己的公開本文，不是設定；來源為回應或保存副本。

    VAR note = UO.GetProfile("self")
    IF note <> "" THEN
        UO.Print(note)
    END IF
END SUB
```

**參數與執行說明:**

- "self"讀自己的公開本文，不是設定；來源為回應或保存副本。

### 遊戲條件

```vb
# 遊戲條件
#
# 讀取伺服器Profile視窗的公開人物介紹，供筆記或文字搜尋使用；不是管理員設定檔。
#
# String：不含標頭頁尾的本文。空本文有效，3秒無回應也回空值。不是Boolean。每次都傳送要求，但已保存本文及視窗草稿會立即回傳，不保證新回應。

SUB Main()
    # 檢查lasttarget及區分大小寫的"Healer"。AddObject把serial存為healerNote。文字不是NPC職業的證明。

    IF NOT UO.Exists("lasttarget") THEN
        RETURN
    END IF
    VAR note = UO.GetProfile("lasttarget")
    IF InStr(note, "Healer") > 0 THEN
        UO.AddObject("healerNote", "lasttarget")
    END IF
END SUB
```

**參數與執行說明:**

- 檢查lasttarget及區分大小寫的"Healer"。AddObject把serial存為healerNote。文字不是NPC職業的證明。

### 完整輔助函式

```vb
# 完整輔助函式
#
# 讀取伺服器Profile視窗的公開人物介紹，供筆記或文字搜尋使用；不是管理員設定檔。
#
# String：不含標頭頁尾的本文。空本文有效，3秒無回應也回空值。不是Boolean。每次都傳送要求，但已保存本文及視窗草稿會立即回傳，不保證新回應。

SUB Main()
    # 完整HasPublicNote檢查存在及子字串，回true/false。"Guild"是例子；空結果不能證明伺服器沒有筆記。

    IF HasPublicNote("lasttarget", "Guild") THEN
        UO.AddObject("guildNote", "lasttarget")
    END IF
END SUB

FUNCTION HasPublicNote(serial, phrase)
    IF NOT UO.Exists(serial) THEN
        RETURN FALSE
    END IF
    RETURN InStr(UO.GetProfile(serial), phrase) > 0
END FUNCTION
```

**參數與執行說明:**

- 完整HasPublicNote檢查存在及子字串，回true/false。"Guild"是例子；空結果不能證明伺服器沒有筆記。

[Русский](API-UO-GetProfile) · [English](API-UO-GetProfile-en) · [Українська](API-UO-GetProfile-uk) · [Deutsch](API-UO-GetProfile-de) · [Français](API-UO-GetProfile-fr) · [Italiano](API-UO-GetProfile-it) · [Español](API-UO-GetProfile-es) · [繁體中文](API-UO-GetProfile-zh-tw) · [日本語](API-UO-GetProfile-ja) · [한국어](API-UO-GetProfile-ko)
