[Українська](Settings-Enhanced-Map) · [Русский](RU-Settings-Enhanced-Map) · [English](EN-Settings-Enhanced-Map) · [Deutsch](DE-Settings-Enhanced-Map) · [Français](FR-Settings-Enhanced-Map) · [Italiano](IT-Settings-Enhanced-Map) · [Español](ES-Settings-Enhanced-Map) · [繁體中文](ZH-TW-Settings-Enhanced-Map) · [日本語](JA-Settings-Enhanced-Map) · [한국어](KO-Settings-Enhanced-Map)

# EnhancedMap：伺服器、參與者與共用地圖

Manager 與 Full Client 的內建地圖可連線到相容的 EnhancedMap 伺服器。兩個程式共用伺服器設定檔、地圖資料與地圖伺服器連線。

當 Manager 是作用中的視窗時，EnhancedMap 會傳送所選設定檔中角色的座標。當 Full Client 的遊戲視窗是作用中的視窗時，EnhancedMap 會傳送該視窗中角色的座標。切換座標來源時，既有的地圖伺服器連線會保持。即使角色的遊戲視窗已關閉，仍可在 Manager 選取已連線的角色。

## 連線

1. 在 Manager 中開啟地圖的連線區域。在 Full Client 中以滑鼠右鍵點擊地圖，選擇 **EnhancedMap 伺服器**。Full Client 的連線設定、設定檔清單與子選單採用快顯選單的深色半透明樣式。新增伺服器設定檔。
2. 輸入設定名稱、位址、連接埠及地圖伺服器使用者名稱並儲存。常見連接埠為 8887，請依伺服器設定填寫。
3. 輸入密碼並連線。帳號資料由地圖伺服器管理員提供。
4. 視需要啟用記住密碼、自動連線及斷線重連，並設定重試間隔。

遊戲進行中也可以開啟 EnhancedMap 設定。Manager 讀取已儲存的密碼時，會檢查所選伺服器設定檔的目前資料。

## 參與者、鏡頭與訊息

- 清單顯示同一伺服器房間的使用者，並分別顯示收到的生命、耐力與魔力。
- 顯示於地圖會將目標置中；追蹤會讓地圖鏡頭跟隨參與者。要移動角色，請使用地圖的移動操作。
- 在地圖上按滑鼠右鍵並選擇 **前往地點**。深色半透明視窗接受 `X,Y`、`X,Y,Z` 或六分儀座標。**顯示座標**會將地圖置中。**步行前往座標**與 **奔跑前往座標**會移動角色。
- 聊天將文字傳送給參與者。共用標記包含座標、地圖與說明；可以刪除自己的標記。
- 警示傳送座標。Panic 會在角色更新中啟用求助旗標，直到關閉、離開遊戲世界或切換連線。
- 使用者離開遊戲後仍可連線至地圖伺服器；重設為 0,0 的位置不會繪製標記。

## 儲存與相容性

伺服器設定儲存於 `Game Manager/Enhanced Map/connections.json`。連線密碼受目前 Windows 使用者保護，並放在同一可攜式資料夾。移至另一台電腦後請重新輸入密碼。伺服器設定為共用資料，選取的伺服器則屬於各角色設定。

支援 EnhancedMap 二進位通訊協定 2 與 3。不相容的伺服器會顯示原因與解決方式。協定文字採用 Latin-1，請替換不支援的字元。可在地圖資料區匯入 Definitions、Icon 與 Maps；無效圖片會顯示個別診斷。

## 伺服器指令

最低權限 1 為房間管理員，2 為伺服器管理員。adduser、addroom、setpassword 與 setroompassword 的密碼填入獨立遮罩欄位，不包含在下表文字參數中。權限由伺服器檢查。

| 指令 | 文字參數 | 最低權限 |
| --- | --- | --- |
| `adduser` | 使用者 房間 等級 | 1 |
| `removeuser` | 使用者 | 1 |
| `addroom` | 房間 | 2 |
| `removeroom` | 房間 | 2 |
| `setpassword` | 使用者 | 1 |
| `setroom` | 使用者 房間 | 2 |
| `allusersonline` | — | 2 |
| `userinfo` | 使用者 | 2 |
| `kick` | 使用者 | 1 |
| `ban` | 使用者 | 1 |
| `enableuser` | 使用者 | 1 |
| `allusersinroom` | 房間（選填） | 1 |
| `allusers` | — | 2 |
| `statistics` | — | 2 |
| `setprivileges` | 使用者 等級 | 2 |
| `setloginsys` | 0 或 1 | 2 |
| `setroompassword` | 房間 | 2 |
| `getroompassword` | 房間 | 2 |
| `allrooms` | — | 2 |
| `getport` | — | 2 |
| `setkicktime` | 秒數 | 2 |
| `setmaxusersconnection` | 數量 | 2 |
| `sendmsg` | 訊息 | 2 |

sendmsg 是否可用取決於伺服器版本。房間規則、帳號及支援指令也由伺服器決定。

## C# 座標範例

以下是已連線角色可執行的完整簡短 .csx 範例，不需要宣告 Main。

```csharp
var characterX = UO.GetX("self");
var characterY = UO.GetY("self");
UO.Print($"X={characterX}; Y={characterY}");
```

[UO.GetX](ZH-TW-UO-Commands-13#entry-api-uo-getx) · [UO.GetY](ZH-TW-UO-Commands-13#entry-api-uo-gety) · [C# Scripts IDE](ZH-TW-CSharp-IDE)

## Manager 地圖控制項

按鈕、選項、連線、標記、座標與距離集中在地圖上方。地圖畫布位於控制列下方。視窗較窄時控制項會換行；高度不足時可捲動上方控制列。選單與面板限制在地圖的可見範圍內，適用於 Manager 分頁與獨立視窗。


<!-- ENHANCEDMAP-CONTEXT-ENTRY -->
## 在圖形客戶端開啟 EnhancedMap

在 Full_Client 的地圖內按滑鼠右鍵，於快顯功能表中間選取 **EnhancedMap 伺服器**。這會開啟既有的連線、參與者、聊天、標記及命令視窗；再次選取會將該視窗移到最上層。覆蓋在地圖上的獨立按鈕已移除。Manager 地圖上方的控制項仍按原方式運作。

<!-- OPTIONS-PAGE-HELP -->
在 Options 中，Default 會重設所選頁面，Apply 會套用變更並保留目前頁面，Cancel 則捨棄尚未套用的變更。長內容可在頁面內捲動，控制項維持在頁面範圍內。如果調整遊戲視窗大小時 Options 已開啟，必要時請關閉並重新開啟 Options，以更新版面配置。
<!-- /OPTIONS-PAGE-HELP -->
<!-- /ENHANCEDMAP-CONTEXT-ENTRY -->

## 地圖區域

在地圖上按滑鼠右鍵並開啟 **地圖區域**。選擇每邊 32、64、128、256、512 或 1024 格，或選擇 **整張地圖**。將游標移到地圖上並滾動滑鼠滾輪即可縮放。角色追蹤會繼續作用。
