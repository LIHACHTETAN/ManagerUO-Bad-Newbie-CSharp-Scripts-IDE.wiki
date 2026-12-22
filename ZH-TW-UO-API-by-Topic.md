[Українська](UO-API-by-Topic) · [Русский](RU-UO-API-by-Topic) · [English](EN-UO-API-by-Topic) · [Deutsch](DE-UO-API-by-Topic) · [Français](FR-UO-API-by-Topic) · [Italiano](IT-UO-API-by-Topic) · [Español](ES-UO-API-by-Topic) · [繁體中文](ZH-TW-UO-API-by-Topic) · [日本語](JA-UO-API-by-Topic) · [한국어](KO-UO-API-by-Topic)

# UO API 依主題

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

請依想完成的任務選擇主題。每個指令頁面都有參數、傳回值和範例。

[引擎呼叫與內部函式](ZH-TW-Runtime-Call-Flow)

[何時使用 UO 命令](ZH-TW-API-When-to-Use)

<!-- UO-TOPIC-NAV -->

- [角色、裝備與生物](ZH-TW-UO-API-by-Topic#uo-task-character)
- [物品、容器與交易](ZH-TW-UO-API-by-Topic#uo-task-items)
- [移動、地圖與遊戲世界](ZH-TW-UO-API-by-Topic#uo-task-movement)
- [選取目標、戰鬥與魔法](ZH-TW-UO-API-by-Topic#uo-task-targeting)
- [通訊與紀錄](ZH-TW-UO-API-by-Topic#uo-task-journal)
- [用戶端介面與操作](ZH-TW-UO-API-by-Topic#uo-task-client-ui)
- [連線工作階段、設定檔與指令碼](ZH-TW-UO-API-by-Topic#uo-task-client-connection)
- [資料、整合與診斷](ZH-TW-UO-API-by-Topic#uo-task-http)

<a name="uo-task-character"></a>

## 角色、裝備與生物

|部分|目的地 |
| --- | --- |
| [人物](ZH-TW-UO-Topic-character) |你的性格、特質、抵抗力和裝備的狀態。對於特定實體，如果指令卡上有serial，請使用重載。 [UO.Equipt](ZH-TW-UO-Topic-character#uo-equipt-integer). |
| [角色與生物](ZH-TW-UO-Topic-mobiles) |客戶已知的角色、NPC、怪物和寵物。 Serial定義了一個特定的生物，body/type其圖形；這些是不同的意義。 [UO.IsNPC](ZH-TW-UO-Topic-mobiles#uo-isnpc-explicit). |
| [增益和效果](ZH-TW-UO-Topic-buffs-effects) |效果和狀態檢查面板。負面的狀態檢查並不意味著所有可能的影響都不存在。 |
| [技能](ZH-TW-UO-Topic-skills) |應用技能、讀取數值和管理技能鎖。技能的名稱和操作的可用性取決於客戶端/伺服器支援的資料。 |

<a name="uo-task-items"></a>

## 物品、容器與交易

|部分|目的地 |
| --- | --- |
| [物品](ZH-TW-UO-Topic-items) |物件的屬性、使用與轉讓。 Serial選擇一個特定的項目； type/graphic 選擇視圖。堆疊單元的傳輸和傳輸的項目數量具有不同的參數。 |
| [容器](ZH-TW-UO-Topic-containers) |閱讀內容，開啟並選擇目標容器。關閉或尚未裝載的貨櫃不會向客戶提供完整的物品清單。 |
| [搜尋](ZH-TW-UO-Topic-search) |選擇搜尋區域和過濾器，處理結果、找到的項目清單和例外情況。檢查命令卡上的「未找到」值：serial、數量和清單 - 結果不同。 |
| [商店和供應商](ZH-TW-UO-Topic-shops-vendors) |購買、銷售、商店清單、延遲和個人商家價格。 AllPrice 和 MassPriceMove 使用其選項中指定的項目的 type。 |
| [交易](ZH-TW-UO-Topic-trade) |玩家之間安全交換的視窗：參與者、容器、狀態、確認和取消。 |

<a name="uo-task-movement"></a>

## 移動、地圖與遊戲世界

|部分|目的地 |
| --- | --- |
| [運動](ZH-TW-UO-Topic-movement) |角色移動、路徑建構、門、障礙物與步驟延遲。移動物品的命令位於項目 → Moving 項目中。 [UO.LimitMove](ZH-TW-API-UO-LimitMove) — 移動距離上限. |
| [世界與幾何](ZH-TW-UO-Topic-world-geometry) |座標、距離、視線、越野能力與地圖資料。取得路線在Movement中單獨描述。 |
| [多用途住宅](ZH-TW-UO-Topic-multis-houses) |世界的複合物體：房屋和其他多物體，它們的部分和在地圖上的位置。 |
| [船](ZH-TW-UO-Topic-boats) |控制船隻的移動和停止；團隊可用性由當前船隻和服務器決定。 |

<a name="uo-task-targeting"></a>

## 選取目標、戰鬥與魔法

|部分|目的地 |
| --- | --- |
| [Targeting](ZH-TW-UO-Topic-targeting) |使用目標遊標和預設響應WaitTarget進行手動響應。設定預期目標和執行操作是不同的操作。 |
| [戰鬥](ZH-TW-UO-Topic-combat) |攻擊、戰鬥模式、武器能力與繃帶治療。客戶端的請求和伺服器採取的操作是不同的。 |
| [Magic](ZH-TW-UO-Topic-magic) |法術、能力與魔法移動。對於有針對性的行動，請提前設定目標並檢查應用條件。 |


<a name="uo-task-journal"></a>

## 通訊與紀錄

|部分|目的地 |
| --- | --- |
| [Journal](ZH-TW-UO-Topic-journal) |搜尋並等待訊息、線路索引、時間、顏色和serial作者。將舊日誌行與操作後預期的訊息分開。 |
| [語音聊天](ZH-TW-UO-Topic-speech-chat) |角色言語、情緒、聊天頻道和過濾器。客戶端本機訊息列印位於ClientUI。 |
| [隊伍](ZH-TW-UO-Topic-party) |群組邀請、成員、退出和訊息。這些交易不同於一般的言語和商業交換。 |
| [書籍](ZH-TW-UO-Topic-books) |閱讀和編輯遊戲書籍：標題、頁面和文字。查看卡片的有效頁碼和記錄效果。 |

<a name="uo-task-client-ui"></a>

## 用戶端介面與操作

|部分|目的地 |
| --- | --- |
| [客戶UI](ZH-TW-UO-Topic-client-ui) |顯示訊息、服務視窗、顯示物件並開啟IDE。這些步驟不會取代向伺服器發送語音。 |
| [Gump 視窗](ZH-TW-UO-Topic-gumps) |讀取伺服器視窗並傳送回應：按鈕、複選框、單選按鈕和欄位。 ID 視窗、serial 擁有者和開啟的視窗索引不可互換。 |
| [選單和上下文選單](ZH-TW-UO-Topic-menus-context-menus) |舊選單、上下文選單和文字輸入。這些是獨立的機制；從所需選單的答案中取得項目編號。 |
| [滑鼠和鍵盤](ZH-TW-UO-Topic-mouse-keyboard) |滑鼠和鍵盤輸入。螢幕座標、世界單元和口令內的座標有不同的意義。 |
| [Sound & 視覺環境](ZH-TW-UO-Topic-sound-visual-environment) |聲音、燈光、季節與顧客天氣效果。 |

<a name="uo-task-client-connection"></a>

## 連線工作階段、設定檔與指令碼

|部分|目的地 |
| --- | --- |
| [客戶端與連線](ZH-TW-UO-Topic-client-connection) |連線、世界進入狀態、延遲、伺服器位址與角色清單。 |
| [代理伺服器](ZH-TW-UO-Topic-proxy) |代理的相容名稱 API。僅在註冊表中存在名稱並不能證明對傳輸的支援：每張卡中都指示了實際的限制。 |
| [簡介與設定](ZH-TW-UO-Topic-profiles-configuration) |設定檔、儲存設定、全域值和熱鍵。全域運行時值和局部製程變數具有不同的生存期。 [UO.GetGlobalShared](ZH-TW-API-UO-GetGlobalShared) · [UO.SetGlobalShared](ZH-TW-API-UO-SetGlobalShared). |
| [腳本和運行時](ZH-TW-UO-Topic-scripts-runtime) |啟動、暫停、停止腳本和程序、實例資訊、事件和等待。 Terminate和StopScript在不同的執行等級上運行。 |
| [錄音/回放](ZH-TW-UO-Topic-record-playback) |記錄並重複支援的操作。錄製和播放限制的構成是由命令的執行決定的。 |

<a name="uo-task-http"></a>

## 資料、整合與診斷

|部分|目的地 |
| --- | --- |
| [HTTP](ZH-TW-UO-Topic-http) | HTTP-查詢並讀取回應。狀態代碼、標頭和回應正文是單獨的資料。 [UO.Messenger](ZH-TW-UO-Topic-http#uo-messenger) ​​- Telegram、Discord 和 Viber 上的簡訊。 |
| [檔案/JSON/資料](ZH-TW-UO-Topic-files-json-data) |檔案、JSON、C#陣列與集合，以及相容的UO幫助程式。內建函數C#是在沒有UO的情況下編寫的。 |
| [轉換與相容性](ZH-TW-UO-Topic-conversion-compatibility) |轉換數字、serial 與舊腳本格式。相容名稱可能有限製或明確禁止的操作 - 這在卡上註明。 |
| [本地化](ZH-TW-UO-Topic-localization) |檢索本地化的 cliloc 文字和編碼資訊。更改語言時，指令名稱API不會翻譯。 |
| [诊断与自省](ZH-TW-UO-Topic-diagnostics-introspection) |检查物体、瓷砖和橡胶，检查名称、参数和签名API。簽名的存在並不確認在目前狀態下遊戲動作的可能性。 [Info / Hide / Mount / Global](ZH-TW-Information-and-Shared-Globals). |

<!-- EXECUTION-OWNERSHIP -->

## 執行狀態與遊戲設定

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

GUI 的 C# IDE 核取方塊只控制編輯器，不控制引擎執行。Manager 中明確的工作階段模組權限為另一項控制。

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)
