# UO.ProxyIP

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Proxy](UO-Topic-proxy)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取目前設定檔的代理主機，以便在連線前檢查路由。

## 完整語法

```text
UO.ProxyIP() -> Any
```

## 參數

沒有參數。

## 傳回值

String：代理的設定 IP 或 DNS 主機名稱；直接連線為空字串。本呼叫不解析 DNS，也不傳回遊戲伺服器位址。

## 行為

- 無參數。即使離線也讀取此工作階段的設定；不啟用、停用或聯絡代理，不重新連線，也不洩漏認證資料。獨立 Full 未使用受管理代理時傳回直接連線值。修改設定檔並重新啟動其工作階段才套用連線變更；登入與遊戲傳輸使用同一設定檔。

### 內部函式：從呼叫到結果

無參數。即使離線也讀取此工作階段的設定；不啟用、停用或聯絡代理，不重新連線，也不洩漏認證資料。獨立 Full 未使用受管理代理時傳回直接連線值。修改設定檔並重新啟動其工作階段才套用連線變更；登入與遊戲傳輸使用同一設定檔。

#### 1. ExecuteLegacyManualAlias

讀取目前設定檔的代理主機，以便在連線前檢查路由。

String：代理的設定 IP 或 DNS 主機名稱；直接連線為空字串。本呼叫不解析 DNS，也不傳回遊戲伺服器位址。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `ExecuteLegacyManualAlias`.

#### 2. ProxyAddress

無參數。即使離線也讀取此工作階段的設定；不啟用、停用或聯絡代理，不重新連線，也不洩漏認證資料。獨立 Full 未使用受管理代理時傳回直接連線值。修改設定檔並重新啟動其工作階段才套用連線變更；登入與遊戲傳輸使用同一設定檔。

String：代理的設定 IP 或 DNS 主機名稱；直接連線為空字串。本呼叫不解析 DNS，也不傳回遊戲伺服器位址。

專案原始碼: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 函式 `ProxyAddress`.




## 範例

### UO.ProxyIP — 1

```vb
# UO.ProxyIP — 1
#
# 讀取目前設定檔的代理主機，以便在連線前檢查路由。
#
# String：代理的設定 IP 或 DNS 主機名稱；直接連線為空字串。本呼叫不解析 DNS，也不傳回遊戲伺服器位址。

SUB Main()
    # Main 傳回目前設定。proxy.example.invalid:1080 對應 "proxy.example.invalid"、1080、UseProxy = 1；直接連線為
    # ""、0、0。範例網域只是預留值，並非可用代理。

    RETURN UO.ProxyIP()
END SUB
```

**參數與執行說明:**

- Main 傳回目前設定。proxy.example.invalid:1080 對應 "proxy.example.invalid"、1080、UseProxy = 1；直接連線為 ""、0、0。範例網域只是預留值，並非可用代理。

### UO.ProxyIP — 2

```vb
# UO.ProxyIP — 2
#
# 讀取目前設定檔的代理主機，以便在連線前檢查路由。
#
# String：代理的設定 IP 或 DNS 主機名稱；直接連線為空字串。本呼叫不解析 DNS，也不傳回遊戲伺服器位址。

SUB Main()
    # 清單包含兩個須完全相符的允許名稱。僅在 UseProxy 為真時迴圈檢查名稱，相符回傳 1，否則 0。請替換名稱；此檢查不驗證遠端代理身分。

    DIM allowed[1]
    allowed[0] = "proxy.example.invalid"
    allowed[1] = "127.0.0.1"
    IF UO.UseProxy() THEN
        VAR index = 0
        WHILE index < GetArrayLength(allowed)
            IF UO.ProxyIP() = allowed[index] THEN
                RETURN 1
            END IF
            index = index + 1
        WEND
    END IF
    RETURN 0
END SUB
```

**參數與執行說明:**

- 清單包含兩個須完全相符的允許名稱。僅在 UseProxy 為真時迴圈檢查名稱，相符回傳 1，否則 0。請替換名稱；此檢查不驗證遠端代理身分。

### UO.ProxyIP — 3

```vb
# UO.ProxyIP — 3
#
# 讀取目前設定檔的代理主機，以便在連線前檢查路由。
#
# String：代理的設定 IP 或 DNS 主機名稱；直接連線為空字串。本呼叫不解析 DNS，也不傳回遊戲伺服器位址。

SUB Main()
    # RequireRoute 接收 address="proxy.example.invalid"、port=1080，先檢查三項設定才呼叫 UO.Connect。不符傳回 0
    # 且不連線；符合則要求連線並傳回 1，不代表登入成功。請替換預留值，另外檢查 UO.Connected。

    RETURN RequireRoute("proxy.example.invalid",1080)
END SUB

SUB RequireRoute(address,port)
    IF NOT UO.UseProxy() THEN
        RETURN 0
    END IF
    IF UO.ProxyIP() <> address OR UO.ProxyPort() <> port THEN
        RETURN 0
    END IF
    UO.Connect()
    RETURN 1
END SUB
```

**參數與執行說明:**

- RequireRoute 接收 address="proxy.example.invalid"、port=1080，先檢查三項設定才呼叫 UO.Connect。不符傳回 0 且不連線；符合則要求連線並傳回 1，不代表登入成功。請替換預留值，另外檢查 UO.Connected。

[Русский](API-UO-ProxyIP) · [English](API-UO-ProxyIP-en) · [Українська](API-UO-ProxyIP-uk) · [Français](API-UO-ProxyIP-fr) · [Deutsch](API-UO-ProxyIP-de) · [Italiano](API-UO-ProxyIP-it) · [Español](API-UO-ProxyIP-es) · [繁體中文](API-UO-ProxyIP-zh-tw) · [日本語](API-UO-ProxyIP-ja) · [한국어](API-UO-ProxyIP-ko)
