# UO.Sound

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

透過 ID 從客戶端資源播放聲音。

## 完整語法

```text
UO.Sound(soundId:Any) -> Unit
```

## 參數

- `soundId` — Integer ID 聲音資源 UO；不是到 WAV 的路徑，也不是 duration 的路徑。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ExecuteLegacyManualAlias 呼叫 bridge.PlaySound，其中 RequireGameView("PlaySound").Audio.PlaySound(sound) 在遊戲執行緒上執行。
- 需要使用 audio 開啟圖形視窗。 GUI 遺失錯誤可能會終止呼叫；此Unit指令不回傳播放結果。對於本機文件，請使用 PlayWav。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteLegacyManualAlias

透過 ID 從客戶端資源播放聲音。

ExecuteLegacyManualAlias 呼叫 bridge.PlaySound，其中 RequireGameView("PlaySound").Audio.PlaySound(sound) 在遊戲執行緒上執行。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. PlaySound

ExecuteLegacyManualAlias 呼叫 bridge.PlaySound，其中 RequireGameView("PlaySound").Audio.PlaySound(sound) 在遊戲執行緒上執行。

需要使用 audio 開啟圖形視窗。 GUI 遺失錯誤可能會終止呼叫；此Unit指令不回傳播放結果。對於本機文件，請使用 PlayWav。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `PlaySound`.

#### 3. RequireGameView

需要使用 audio 開啟圖形視窗。 GUI 遺失錯誤可能會終止呼叫；此Unit指令不回傳播放結果。對於本機文件，請使用 PlayWav。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `RequireGameView`.

需要使用 audio 開啟圖形視窗。 GUI 遺失錯誤可能會終止呼叫；此Unit指令不回傳播放結果。對於本機文件，請使用 PlayWav。


## 範例

### 直接來電

```vb
# 直接來電
#
# 透過 ID 從客戶端資源播放聲音。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 透過 ID 從客戶端資源播放聲音。

    # 透過 ID 從客戶端資源播放聲音。
    UO.Sound(0x0040)
End Sub
```

**參數與執行說明:**

- 透過 ID 從客戶端資源播放聲音。

### 顯式選項

```vb
# 顯式選項
#
# 透過 ID 從客戶端資源播放聲音。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # ExecuteLegacyManualAlias 呼叫 bridge.PlaySound，其中
    # RequireGameView("PlaySound").Audio.PlaySound(sound) 在遊戲執行緒上執行。

    # ExecuteLegacyManualAlias 呼叫 bridge.PlaySound，其中 RequireGameView("PlaySound").Audio.PlaySound(sound) 在遊戲執行緒上執行。
    Dim soundId = 0x0040
    UO.Sound(soundId)
End Sub
```

**參數與執行說明:**

- ExecuteLegacyManualAlias 呼叫 bridge.PlaySound，其中 RequireGameView("PlaySound").Audio.PlaySound(sound) 在遊戲執行緒上執行。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 透過 ID 從客戶端資源播放聲音。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 需要使用 audio 開啟圖形視窗。 GUI 遺失錯誤可能會終止通話；
    # 此Unit指令不回傳播放結果。對於本機檔案使用
    # PlayWav.

    # 需要使用 audio 開啟圖形視窗。 GUI 遺失錯誤可能會終止呼叫；此Unit指令不回傳播放結果。對於本機文件，請使用 PlayWav。
    UO.Sound(0x0040)
    UO.Wait(250)
    UO.Print("Sound request made")
End Sub
```

**參數與執行說明:**

- 需要使用 audio 開啟圖形視窗。 GUI 遺失錯誤可能會終止呼叫；此Unit指令不回傳播放結果。對於本機文件，請使用 PlayWav。

---

[ru](API-UO-Sound) · [en](API-UO-Sound-en) · [uk](API-UO-Sound-uk) · [de](API-UO-Sound-de) · [fr](API-UO-Sound-fr) · [it](API-UO-Sound-it) · [es](API-UO-Sound-es) · [zh-tw](API-UO-Sound-zh-tw) · [ja](API-UO-Sound-ja) · [ko](API-UO-Sound-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
