[Українська](Troubleshooting) · [Русский](RU-Troubleshooting) · [English](EN-Troubleshooting) · [Deutsch](DE-Troubleshooting) · [Français](FR-Troubleshooting) · [Italiano](IT-Troubleshooting) · [Español](ES-Troubleshooting) · [繁體中文](ZH-TW-Troubleshooting) · [日本語](JA-Troubleshooting) · [한국어](KO-Troubleshooting)

# 故障排除

## 該文件不會運行

將其儲存為 `.csx`，運行驗證並修復 Roslyn 診斷。程式碼從上到下運行；不需要類別`Program`。

## 無提示

使用连接的完整会话的C# Scripts IDE。檢查該檔案是否被識別為 C# 腳本。提示通过会话桥来自Roslyn。

## 停止等待操作完成

使用 `WaitAsync` 並將 `Cancellation` 傳遞給非同步操作。任意阻止第三方呼叫不需要支援取消。

## 管理器和獨立客戶端是不同的

檢查所選的設定檔、會話和安裝目錄。不要混合不同程序集的可執行檔。 [成分](ZH-TW-Installation)
