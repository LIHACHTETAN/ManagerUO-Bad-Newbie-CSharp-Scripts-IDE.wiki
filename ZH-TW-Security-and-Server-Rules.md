[Українська](Security-and-Server-Rules) · [Русский](RU-Security-and-Server-Rules) · [English](EN-Security-and-Server-Rules) · [Deutsch](DE-Security-and-Server-Rules) · [Français](FR-Security-and-Server-Rules) · [Italiano](IT-Security-and-Server-Rules) · [Español](ES-Security-and-Server-Rules) · [繁體中文](ZH-TW-Security-and-Server-Rules) · [日本語](JA-Security-and-Server-Rules) · [한국어](KO-Security-and-Server-Rules)

# 安全和伺服器規則


## 分片規則


- 閱讀伺服器規則；
- 指定可接受的巨集類型；
- 如果腳本在分片上的合法性不清楚，請勿使用腳本；
- 考慮帳戶被封鎖的風險。

## 證書

切勿加到 GitHub：

- 登入名稱和密碼；
- 現成的個人檔案；
- 設定文件無需清理；
- 有地址、serial 或姓名的雜誌；
- 帶有秘密的腳本；
- 私鑰和令牌。

使用 `.gitignore` 並在每次推送之前檢查分階段的變更。

## 第三方文件

Ultima Online 遊戲資料和商業字體可能不會自動被視為有資格分發。僅發布您有權的內容，並維護第三方庫許可證。

## 檢查二進位版本

- 將SHA-256貼在ZIP旁邊；
- 在不改變版本的情況下不要替換release檔案；
- 儲存檢測報告；
- 用純木材建造釋放；
- 檢查解壓縮後的ZIP，而不僅僅是暫存資料夾。

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [API](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes)
