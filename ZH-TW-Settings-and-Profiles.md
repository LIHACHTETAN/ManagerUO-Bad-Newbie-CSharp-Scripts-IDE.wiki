[Українська](Settings-and-Profiles) · [Русский](RU-Settings-and-Profiles) · [English](EN-Settings-and-Profiles) · [Deutsch](DE-Settings-and-Profiles) · [Français](FR-Settings-and-Profiles) · [Italiano](IT-Settings-and-Profiles) · [Español](ES-Settings-and-Profiles) · [繁體中文](ZH-TW-Settings-and-Profiles) · [日本語](JA-Settings-and-Profiles) · [한국어](KO-Settings-and-Profiles)

# 設定和設定檔


## 節省面積

有些參數是全域安裝的，有些則儲存在字元設定檔中。

### 人物簡介

- 選擇AutoLoad-文件；
- 物件的本地簽名；
- 大多數遊戲介面設定；
- 特定字元的佈局和參數。

### 全域設定

- 限制FPS和相關的一般安裝參數；
- 切換設定檔時應儲存的設定。

## 申請

在設定頁面上，**應用**應該：

1. 讀取欄位和複選框的目前狀態；
2. 將設定應用於活動客戶端；
3. 將它們寫在正確的個人資料區域；
4. 再次開啟頁面時不要重置複選框。

## 重要修復

- Apply後保存實驗標誌；
- 重啟後FPS不會自發性回60；
- 停用點擊自動移動會停止已排程的延續；
- 禁用標準 UO 熱鍵不會刪除自訂分配；
- 自動開門使用特定的 serial 門並限制重複請求。

## 備份

在更新之前，複製設定目錄和您自己的腳本。未經清除，請勿發布您的個人資料：它可能包含角色名稱、伺服器位址、路徑和自訂巨集。

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [API](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes)

<!-- MANAGER-PORTABLE -->
<a name="manager-data"></a>
## 管理器：刪除與本機資料

選取角色設定卡並按「刪除設定」，或選取群組並按「刪除」。確認視窗會顯示名稱。刪除群組也會刪除其設定；腳本檔案保留在磁碟上。

請先停止作用中的遊戲工作階段。設定或群組仍有執行中的工作階段時，管理器會拒絕刪除。取消確認會保留資料。

預設 Game Manager 資料夾位於 Manager 程式旁，包含設定、版面配置、WebView2 資料和新認證。Credentials 儲存由 Windows DPAPI 加密的密碼；換用其他 Windows 使用者或電腦時需要重新輸入。舊 Windows Credential Manager 記錄在被取代前仍可讀取。

[指令模式與離線 IDE](ZH-TW-Command-Modes-and-Offline-IDE)

## FPS 與清晰畫面

透過 Manager 開啟的遊戲視窗會使用所選的 FPS 上限，不會在每個畫面後額外暫停。請在客戶端選項中設定 FPS，然後按 Apply。視窗不在作用中時降低 FPS 是獨立選項。所選數值只是上限；實際效能取決於場景、電腦及顯示驅動程式。

每個畫面繪製前，都會清除世界的色彩、深度與模板緩衝區，避免移動鏡頭後，新露出的區域殘留舊陰影與影像。關閉遊戲視窗會保留連線及執行中的腳本。

## 已儲存的腳本組合

連線前或重新啟動 Manager 後，已儲存的檔案仍會顯示在主清單中。已儲存標籤表示檔案已保存，但尚未載入目前工作階段，並不代表正在執行。已載入檔案會顯示實際工作階段狀態，不會重複列出。

連線後可按載入按鈕，將已儲存組合加入目前工作階段，而不會自動執行其程序。檔案順序與自動啟動設定會保留。自動啟動只在重新登入遊戲時套用，不會因單純開啟或重新啟動 Manager 而執行。

從工作階段卸載檔案不會將其從已儲存組合刪除。若不想在日後載入，請在組合編輯器中移除該檔案並儲存變更。
