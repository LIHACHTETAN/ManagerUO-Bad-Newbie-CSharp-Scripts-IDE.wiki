[Українська](Troubleshooting) · [Русский](RU-Troubleshooting) · [English](EN-Troubleshooting) · [Deutsch](DE-Troubleshooting) · [Français](FR-Troubleshooting) · [Italiano](IT-Troubleshooting) · [Español](ES-Troubleshooting) · [繁體中文](ZH-TW-Troubleshooting) · [日本語](JA-Troubleshooting) · [한국어](KO-Troubleshooting)

# 故障排除

[遊戲工作階段與重新連線](ZH-TW-Session-Workflow) · [錯誤編號與解決方式](ZH-TW-Errors)

## 該文件不會運行

將其儲存為 `.csx`，運行驗證並修復 Roslyn 診斷。程式碼從上到下運行；不需要類別`Program`。

## 無提示

在 C# Scripts IDE 將檔案開啟為 C# 指令碼。即使在 Manager 的離線編輯器中，Roslyn 也會提供自動完成與驗證。

## 停止等待操作完成

使用 `WaitAsync` 並將 `Cancellation` 傳遞給非同步操作。任意阻止第三方呼叫不需要支援取消。

## 管理器和獨立客戶端是不同的

檢查所選的設定檔、會話和安裝目錄。不要混合不同程序集的可執行檔。 [成分](ZH-TW-Installation)

<!-- MANAGER-WORKFLOW-REV10 -->

## C# IDE 缺少角色或檔案

1. 從正確的 ManagerUO 執行個體開啟 IDE 並選取設定檔。確認該工作階段已允許使用 C# 模組。編輯器勾選方塊控制編輯器介面。
2. 檢查設定檔的 Autoload 目錄。ManagerUO 在 `Game Manager/ScriptWorkspaces` 中為個別設定檔儲存已載入檔案清單。實際執行的腳本和狀態顯示在執行清單中。
3. 確認角色已連線。離線編輯器支援編輯和編譯程式碼。在遊戲世界中執行動作需要有效的遊戲工作階段。

[設定檔設定](ZH-TW-Settings-and-Profiles) · [ManagerUO 工作階段](ZH-TW-Session-Workflow)
