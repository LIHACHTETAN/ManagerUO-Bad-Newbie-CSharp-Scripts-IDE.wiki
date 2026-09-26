# UO.UOSayColor

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Journal](UO-Topic-journal)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將角色的一般發言送至伺服器，例如向銀行員提出要求或命令寵物。

## 完整語法

```text
UO.UOSayColor(Text:Any, Color:Any) -> Unit
```

## 參數

- `Text` — 訊息文字。數字請明確使用 CStr 連接；名稱與座標不會自動代入。引號是字串界線，不會作為文字傳送。
- `Color` — UO hue，不是 RGB。接受數字或十六進位字串，使用低 16 位元。不是 graphic/type。範例選用 0x0044。 通訊協定 2.0.0 以上使用 Unicode 發言，較舊版本使用 ASCII。SayU 不會強迫舊協定使用 Unicode。未指定顏色時使用設定檔 SpeechHue；UO.UOSayColor 的 0xFFFF 也代表該顏色。文字不會當成腳本執行。

## 傳回值

Unit：沒有傳回值。請獨立呼叫；結果不是 True/False、serial 或數量。呼叫結束不代表伺服器已回應。

## 行為

- 需要已連線角色。文字以一般發言傳送，不解析 Basic 指令前綴。bank 與 Shadow follow me 是伺服器用語範例，請依伺服器及寵物名稱調整。距離、權限與 NPC 反應由伺服器決定；呼叫不等待 gump，也不保證動作成功。
- 通訊協定 2.0.0 以上使用 Unicode 發言，較舊版本使用 ASCII。SayU 不會強迫舊協定使用 Unicode。未指定顏色時使用設定檔 SpeechHue；UO.UOSayColor 的 0xFFFF 也代表該顏色。文字不會當成腳本執行。
- [UO.Print](API-UO-Print) · [UO.CharPrint](API-UO-CharPrint) · [UO.Say](API-UO-Say) · [UO.ConColor](API-UO-ConColor)

### 內部函式：從呼叫到結果

需要已連線角色。文字以一般發言傳送，不解析 Basic 指令前綴。bank 與 Shadow follow me 是伺服器用語範例，請依伺服器及寵物名稱調整。距離、權限與 NPC 反應由伺服器決定；呼叫不等待 gump，也不保證動作成功。

#### 1. ExecuteClientApiCompatibility

訊息文字。數字請明確使用 CStr 連接；名稱與座標不會自動代入。引號是字串界線，不會作為文字傳送。

Unit：沒有傳回值。請獨立呼叫；結果不是 True/False、serial 或數量。呼叫結束不代表伺服器已回應。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `ExecuteClientApiCompatibility`.

#### 2. Say

將角色的一般發言送至伺服器，例如向銀行員提出要求或命令寵物。

需要已連線角色。文字以一般發言傳送，不解析 Basic 指令前綴。bank 與 Shadow follow me 是伺服器用語範例，請依伺服器及寵物名稱調整。距離、權限與 NPC 反應由伺服器決定；呼叫不等待 gump，也不保證動作成功。

專案原始碼: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 函式 `Say`.

#### 3. Say

UO hue，不是 RGB。接受數字或十六進位字串，使用低 16 位元。不是 graphic/type。範例選用 0x0044。

通訊協定 2.0.0 以上使用 Unicode 發言，較舊版本使用 ASCII。SayU 不會強迫舊協定使用 Unicode。未指定顏色時使用設定檔 SpeechHue；UO.UOSayColor 的 0xFFFF 也代表該顏色。文字不會當成腳本執行。

專案原始碼: `src/ClassicUO.Client/Game/GameActions.cs`; 函式 `Say`.




## 範例

### 向銀行員提出要求

```vb
# 向銀行員提出要求
#
# 將角色的一般發言送至伺服器，例如向銀行員提出要求或命令寵物。
#
# Unit：沒有傳回值。請獨立呼叫；結果不是 True/False、serial 或數量。呼叫結束不代表伺服器已回應。

SUB Main()
    # 傳送前檢查 Connected。bank 是發言字串，不是 API 名稱。通常需要附近有適當 NPC；請依伺服器調整用語。

    IF UO.Connected() THEN
        UO.UOSayColor("bank", 0x0044)
    END IF
END SUB
```

**參數與執行說明:**

- 傳送前檢查 Connected。bank 是發言字串，不是 API 名稱。通常需要附近有適當 NPC；請依伺服器調整用語。

### 以名稱命令寵物

```vb
# 以名稱命令寵物
#
# 將角色的一般發言送至伺服器，例如向銀行員提出要求或命令寵物。
#
# Unit：沒有傳回值。請獨立呼叫；結果不是 True/False、serial 或數量。呼叫結束不代表伺服器已回應。

SUB Main()
    # petName 是您的寵物名稱，此處為 Shadow。組成 Shadow follow me，命令寵物跟隨您。UO.Follow 則會移動您的角色。

    VAR petName = "Shadow"
    IF UO.Connected() THEN
        UO.UOSayColor(petName + " follow me", 0x0044)
    END IF
END SUB
```

**參數與執行說明:**

- petName 是您的寵物名稱，此處為 Shadow。組成 Shadow follow me，命令寵物跟隨您。UO.Follow 則會移動您的角色。

### 僅超重時要求開啟銀行

```vb
# 僅超重時要求開啟銀行
#
# 將角色的一般發言送至伺服器，例如向銀行員提出要求或命令寵物。
#
# Unit：沒有傳回值。請獨立呼叫；結果不是 True/False、serial 或數量。呼叫結束不代表伺服器已回應。

SUB Main()
    # RequestBankIfHeavy 檢查連線與已知的正數重量上限。只有超重才傳送 bank 並傳回 1，表示已送出要求；否則為 0。這是輔助函式的結果，不是發言指令的結果。

    RETURN RequestBankIfHeavy()
END SUB

SUB RequestBankIfHeavy()
    IF NOT UO.Connected() THEN
        RETURN 0
    END IF
    VAR maximum = UO.MaxWeight()
    IF maximum <= 0 OR UO.Weight() < maximum THEN
        RETURN 0
    END IF
    UO.UOSayColor("bank", 0x0044)
    RETURN 1
END SUB
```

**參數與執行說明:**

- RequestBankIfHeavy 檢查連線與已知的正數重量上限。只有超重才傳送 bank 並傳回 1，表示已送出要求；否則為 0。這是輔助函式的結果，不是發言指令的結果。

[Русский](API-UO-UOSayColor) · [English](API-UO-UOSayColor-en) · [Українська](API-UO-UOSayColor-uk) · [Deutsch](API-UO-UOSayColor-de) · [Français](API-UO-UOSayColor-fr) · [Italiano](API-UO-UOSayColor-it) · [Español](API-UO-UOSayColor-es) · [繁體中文](API-UO-UOSayColor-zh-tw) · [日本語](API-UO-UOSayColor-ja) · [한국어](API-UO-UOSayColor-ko)
