[Українська](CSharp-Protected-Scripts) · [Русский](RU-CSharp-Protected-Scripts) · [English](EN-CSharp-Protected-Scripts) · [Deutsch](DE-CSharp-Protected-Scripts) · [Français](FR-CSharp-Protected-Scripts) · [Italiano](IT-CSharp-Protected-Scripts) · [Español](ES-CSharp-Protected-Scripts) · [繁體中文](ZH-TW-CSharp-Protected-Scripts) · [日本語](JA-CSharp-Protected-Scripts) · [한국어](KO-CSharp-Protected-Scripts)

# 受保護的 C# 腳本與密碼

[Home](ZH-TW-Home) · [C# IDE](ZH-TW-CSharp-IDE) · [C# 編譯與反編譯](ZH-TW-CSharp-Compile-and-Decompile) · [受保護的 C# 腳本與密碼](ZH-TW-CSharp-Protected-Scripts)

儲存 `.csx`、`.cs` 或 `.csproj`，選擇加密、輸入並確認密碼，再儲存 `.cse`。檔案包含可執行組件與分開加密的原始內容。原始檔請另行保管。

執行 `.cse` 不需要密碼。加入 AutoLoad 或腳本集合即可執行。IDE 顯示受保護檔的中繼資料；暫停、繼續、停止與具名程序使用相同 C# runtime。

選擇解密並輸入正確密碼才能還原原始碼。每次解密都會詢問密碼；錯誤密碼不會顯示程式碼或變更輸出。`.csproj` 請選空資料夾以還原專案、程式碼、資源與設定。加密前請把外部來源檔移入專案或修正其引用。

密碼只用於加密與解密。精確原始內容受密碼保護，但可執行程式碼仍可近似反編譯。密碼不會寫入腳本、設定或日誌。
