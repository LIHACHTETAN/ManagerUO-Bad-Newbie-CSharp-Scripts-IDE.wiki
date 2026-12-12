[Українська](Bad-Newbie-Features) · [Русский](RU-Bad-Newbie-Features) · [English](EN-Bad-Newbie-Features) · [Deutsch](DE-Bad-Newbie-Features) · [Français](FR-Bad-Newbie-Features) · [Italiano](IT-Bad-Newbie-Features) · [Español](ES-Bad-Newbie-Features) · [繁體中文](ZH-TW-Bad-Newbie-Features) · [日本語](JA-Bad-Newbie-Features) · [한국어](KO-Bad-Newbie-Features)

# BadNewbie：功能概述




部分 **Options → BadNewbie** 結合了先進的介面設定、世界顯示、運動和自動化。變更透過以下方式套用 **Apply** 並儲存到設定檔中。

## 從能力書拖曳快捷圖示

用滑鼠左鍵從法術書、戰鬥能力書或種族能力書拖曳可使用的圖示。分離後的快捷圖示會隨游標移動。放開滑鼠按鍵即可放置。

若要移動書本，請拖曳外框，或在拖曳時按住 `Alt`。如果設定檔要求按住 `Alt` 才能移動視窗，拖曳外框時也請按住這個按鍵。

## 運動和能見度

- 忽略體力檢查；
- 瓷磚的可見度範圍；
- 半徑、粗細和顏色可變的領地線；
- 自動避障；
- 用於計算遍歷`1–5`的額外單元格的供應。

<!-- CLIENT-AUTO-CLOSE-DOORS -->
## 自動關門

在 **Options → BadNewbie → 移動與可見性** 啟用 **Close doors behind me**，並將 **Close-door delay (ms)** 設為 0 至 5,000 毫秒。客戶端追蹤移動時由客戶端開啟的門，並在角色離開門口後送出關門請求。它會等待伺服器回報門已開啟，並考慮門扇可能移到另一格。角色離門太遠時，可能會略過關門。預設延遲為 0 毫秒。

腳本移動的設定請參閱 [UO.AutoCloseDoors](ZH-TW-UO-Topic-gameplay-settings#uo-autoclosedoors) 和 [UO.AutoCloseDoorDelayMs](ZH-TW-UO-Topic-gameplay-settings#uo-autoclosedoordelayms)。

**實作** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/OptionsGump.cs:3595` · `Project_Full/src/ClassicUO.Client/Game/GameObjects/PlayerMobile.cs:453` · `Project_Full/src/ClassicUO.Client/Game/GameObjects/PlayerMobile.cs:604`

## 演員指標

- 為你的角色單獨設定；
- 為其他玩家單獨設定；
- NPC和怪物單獨設定；
- 向左、向右、頂部或底部定位；
- `0–200`像素長度及粗細可調；
- 單獨的顏色、字體和簽名大小；
- 魔法圈和其他學校的時間安排。

## 版式

您可以獨立配置介面文字群組、日誌、聊天、世界、名稱、傷害、工具提示和種姓的字體、大小和顏色。自訂`.ttf`/`.otf`從`Fonts`加載。

## 世界懸停

懸停卡可以顯示伺服器名稱、本地標題、serial、graphic/body、hue、數量、座標、容器、圖層和可用物件屬性。可調節延遲、佈局、背景、透明度和文字。

## Info 酒吧

支援25角色遊戲參數。單元格按內容測量，用分隔符號分隔，並隨著寬度減小而換行。對於武器，顯示可用傷害範圍；如果沒有可用數據，則使用`N/A`而不是虛構值。

## 物品自動化

- AutoLoot;
- AutoBuy;
- AutoSell;
- graphic、hue、數量、價格、名稱規則；
- 透過遊戲目標選擇一個物件。

## 實驗設定

保存標誌是透過 **Apply** 完成的。該群組還包括標準熱鍵、自動開門、點擊自動移動和其他附加客戶端功能的管理。

更多詳情：

- [字體與顏色](ZH-TW-Typography-and-Fonts)
- [懸停卡和Info欄](ZH-TW-Hover-Cards-and-Info-Bar)
- [施法指標與動作](ZH-TW-Cast-Indicators-and-Movement)
- [設定與設定檔](ZH-TW-Settings-and-Profiles)

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [API](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes)

## 繃帶與藥水指示條

在 Options → BadNewbie → 繃帶與藥水指示條設定啟用、顏色和顯示時間。共用位置在上方的施法指示條 → 我的指示條位置設定，可選左、右、上、下。長度 0 會隱藏全部指示條。作用中的指示條和文字會分開顯示。

選擇治療對象後，繃帶指示條開始估算治療時間；藥水指示條依設定時間顯示物品使用。沒有施法時，兩者也可獨立顯示。Manager 的 BadNewbie 設定提供相同選項，並儲存至所選設定檔。

<!-- CLIENT-ACTION-INDICATOR-LIMITS -->
每個滑桿的可調範圍為 100 至 20,000 毫秒。新設定檔的繃帶預設為 6,000 毫秒，藥水預設為 1,000 毫秒。這些設定控制指示條的顯示時間。治療與冷卻時間由伺服器決定。

**實作** `Project_Full/src/ClassicUO.Client/Game/Constants.cs:89` · `Project_Full/src/ClassicUO.Client/Configuration/Profile.cs:452` · `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/OptionsGump.cs:3759`

## 地圖上的玩家房屋

在客戶端地圖選單啟用 Loaded house footprints，或在 Manager 啟用已載入房屋。地圖會顯示遊戲伺服器已傳送的標準與自訂房屋輪廓，包括內部空洞和形狀更新。兩個地圖共用這些房屋資料。

伺服器尚未傳送的遠處房屋無法得知。EnhancedMap 連線可交換支援的參與者資料，但不會自動下載整個遊戲世界的房屋。
