# UO.PlayWav

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

播放本地音訊檔案。

## 完整語法

```text
UO.PlayWav(FileName:Any) -> Any
UO.PlayWav(file:String) -> Integer
```

## 參數

- `file` — 音訊檔案的路徑。絕對路徑被保留，相對路徑從CUOEnviroment.ExecutablePath解析。不檢查副檔名本身：檔案讀取為 SoundEffect.FromStream。
- `FileName` — 音訊檔案的路徑。絕對路徑被保留，相對路徑從CUOEnviroment.ExecutablePath解析。不檢查副檔名本身：檔案讀取為 SoundEffect.FromStream。

## 傳回值

Integer Boolean：1 - sound.Play() 接受，0 - 無檔案、播放失敗或擷取錯誤。這不是播放結束。

## 行為

- Bridge 開啟檔案進行讀取，解碼 SoundEffect.FromStream，將接收的聲音儲存在有限清單 _sounds 中，並在達到限制時刪除/Dispose 舊的聲音。
- 如果檔案/錯誤不存在，則會顯示一則訊息，結果為 0。該命令不會等待聲音結束，也不會將檔案傳輸到伺服器。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. PlayWav

播放本地音訊檔案。

Bridge 開啟檔案進行讀取，解碼 SoundEffect.FromStream，將接收的聲音儲存在有限清單 _sounds 中，並在達到限制時刪除/Dispose 舊的聲音。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `PlayWav`.

#### 2. PlayWav

Bridge 開啟檔案進行讀取，解碼 SoundEffect.FromStream，將接收的聲音儲存在有限清單 _sounds 中，並在達到限制時刪除/Dispose 舊的聲音。

Integer Boolean：1 - sound.Play() 接受，0 - 無檔案、播放失敗或擷取錯誤。這不是播放結束。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `PlayWav`.

如果檔案/錯誤不存在，則會顯示一則訊息，結果為 0。該命令不會等待聲音結束，也不會將檔案傳輸到伺服器。


## 範例

### 直接來電

```vb
# 直接來電
#
# 播放本地音訊檔案。
#
# Integer Boolean：1 - sound.Play（）接受，0 - 無文件，播放失敗或被捕獲
# 錯誤。這不是播放結束。

Sub Main()
    # 播放本地音訊檔案。

    # 播放本地音訊檔案。
    UO.Print(UO.PlayWav("alert.wav"))
End Sub
```

**參數與執行說明:**

- 播放本地音訊檔案。

### 顯式選項

```vb
# 顯式選項
#
# 播放本地音訊檔案。
#
# Integer Boolean：1 - sound.Play（）接受，0 - 無文件，播放失敗或被捕獲
# 錯誤。這不是播放結束。

Sub Main()
    # Bridge 開啟檔案讀取，解碼 SoundEffect.FromStream，將接收到的聲音儲存在
    # 限制 _sounds 列表並在達到限制時刪除/Dispose 舊的。

    # Bridge 開啟檔案進行讀取，解碼 SoundEffect.FromStream，將接收的聲音儲存在有限清單 _sounds 中，並在達到限制時刪除/Dispose 舊的聲音。
    UO.Print(UO.PlayWav("C:\UO Sounds\alert.wav"))
End Sub
```

**參數與執行說明:**

- Bridge 開啟檔案進行讀取，解碼 SoundEffect.FromStream，將接收的聲音儲存在有限清單 _sounds 中，並在達到限制時刪除/Dispose 舊的聲音。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 播放本地音訊檔案。
#
# Integer Boolean：1 - sound.Play（）接受，0 - 無文件，播放失敗或被捕獲
# 錯誤。這不是播放結束。

Sub Main()
    # 如果檔案/錯誤不存在，則會顯示一則訊息，結果為 0。團隊沒有等到最後
    # 聲音並且不將檔案傳輸到伺服器。

    # 如果檔案/錯誤不存在，則會顯示一則訊息，結果為 0。該命令不會等待聲音結束，也不會將檔案傳輸到伺服器。
    Dim accepted = UO.PlayWav("alert.wav")
    If accepted = 0 Then
        UO.Print("Audio file could not be played")
    End If
End Sub
```

**參數與執行說明:**

- 如果檔案/錯誤不存在，則會顯示一則訊息，結果為 0。該命令不會等待聲音結束，也不會將檔案傳輸到伺服器。

---

[ru](API-UO-PlayWav) · [en](API-UO-PlayWav-en) · [uk](API-UO-PlayWav-uk) · [de](API-UO-PlayWav-de) · [fr](API-UO-PlayWav-fr) · [it](API-UO-PlayWav-it) · [es](API-UO-PlayWav-es) · [zh-tw](API-UO-PlayWav-zh-tw) · [ja](API-UO-PlayWav-ja) · [ko](API-UO-PlayWav-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
