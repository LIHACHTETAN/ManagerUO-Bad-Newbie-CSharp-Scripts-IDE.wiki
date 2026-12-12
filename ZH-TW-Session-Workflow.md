[Українська](Session-Workflow) · [Русский](RU-Session-Workflow) · [English](EN-Session-Workflow) · [Deutsch](DE-Session-Workflow) · [Français](FR-Session-Workflow) · [Italiano](IT-Session-Workflow) · [Español](ES-Session-Workflow) · [繁體中文](ZH-TW-Session-Workflow) · [日本語](JA-Session-Workflow) · [한국어](KO-Session-Workflow)

# 使用 Manager 工作階段

V70.0.2 Rev 11

在 Manager 中可先啟動選定的指令碼，再連線。遊戲世界的操作需要連線。`UO.Connect()` 根據已儲存的設定檔啟動非同步連線。執行遊戲操作前請先用 `UO.Connected()` 檢查。

遊戲視窗在獨立程序中運作。視窗關閉或無回應時，連線和指令碼仍保留在工作階段。新視窗會接收目前世界與容器的狀態。伺服器對話框可能需要再開一次。

若連線中斷，`UO.SetPauseScriptOnDisconnectStatus(1)` 可在檢查點暫停這次執行，並在重新連線後繼續。在 Manager 結束工作階段也會停止其中的指令碼。

設定檔目錄、設定和指令碼清單通常保存在程式旁的 `Game Manager`。受管理的客戶端使用 `Data/Client` 與 `Data/Profiles`。請另外備份自行建立的指令碼。

<!-- MANAGER-WORKFLOW-REV10 -->

## ManagerUO 執行個體與工作階段

每個開啟的 ManagerUO 執行個體都使用自己的 SessionHost，執行由該執行個體啟動的設定檔。使用同一個資料目錄的執行個體共用已儲存的設定檔目錄和設定。連線、遊戲世界及執行中的腳本由啟動它們的執行個體管理。關閉遊戲視窗後，工作階段依然有效。停止設定檔會結束其工作階段及腳本。

## 群組連線與重新連線

連線整個群組也會處理目前篩選器隱藏的設定檔。ManagerUO 會略過已啟用的設定檔、連線其餘設定檔，並顯示群組結果。個別設定檔發生錯誤時，其他連線要求仍會繼續。

請在個別設定檔中開啟自動重新連線。等待時間可設定為 1 至 3600 秒，伺服器可能要求等待更久。暫時的連線錯誤或連線中斷可以重試。帳號或通訊協定發生錯誤時，請修正設定後再次連線。手動中斷連線會取消等候中的嘗試。

連線和暫停腳本分別控制。`UO.SetPauseScriptOnDisconnectStatus(1)` 會在檢查點暫停目前執行，直到連線恢復。關閉暫停設定後，離線工作可以繼續。在遊戲世界中執行動作之前，請檢查 `UO.Connected()`。

[設定與設定檔](ZH-TW-Settings-and-Profiles) · [IDE 疑難排解](ZH-TW-Troubleshooting)

[Errors](ZH-TW-Errors) · [API](ZH-TW-Runtime-API-Manual)
