[Українська](API-UO-FollowAccuracyZ) · [Русский](RU-API-UO-FollowAccuracyZ) · [English](EN-API-UO-FollowAccuracyZ) · [Deutsch](DE-API-UO-FollowAccuracyZ) · [Français](FR-API-UO-FollowAccuracyZ) · [Italiano](IT-API-UO-FollowAccuracyZ) · [Español](ES-API-UO-FollowAccuracyZ) · [繁體中文](ZH-TW-API-UO-FollowAccuracyZ) · [日本語](JA-API-UO-FollowAccuracyZ) · [한국어](KO-API-UO-FollowAccuracyZ)

# UO.FollowAccuracyZ

[UO API](ZH-TW-Runtime-API-Alphabetical-Index) · [UO.Follow](ZH-TW-UO-Topic-movement#uo-follow)

讀取或設定 `Follow` 依角色或 NPC ID 跟隨時所允許的最大 Z 高度差。

自 V65.0.6 起提供。

```csharp
int UO.FollowAccuracyZ();
int UO.FollowAccuracyZ(int accuracyZ);
```

## 參數

- `accuracyZ` — 可使用 `0` 到 `255` 的整數。`0` 要求高度相同。預設值為 `16`。

## 傳回值

不帶參數時讀取容許差值。傳入參數時設定並傳回新值。

## 運作方式

同一次指令碼執行中，之後依 ID 啟動的 `Follow` 路線會採用此容許差值。已啟動的路線保留原本的值。依座標使用 `Follow` 時，數值 Z 要求精確高度，`"all"` 則允許任何可到達的高度。`distance` 仍用於設定 X/Y 的容許差值。

若要將新的容許值套用到目前的目標，請設定數值，再以相同的 ID 呼叫一次 `UO.Follow(serial, distance, running)`。超出 `0` 至 `255` 的數值會引發腳本錯誤，原有的容許值會保留。

## 範例

```csharp
// Read and temporarily set the maximum Z difference for Follow by ID.
int savedAccuracyZ = UO.FollowAccuracyZ();
try
{
    UO.Print($"FollowAccuracyZ = {UO.FollowAccuracyZ(5)}");
}
finally
{
    UO.FollowAccuracyZ(savedAccuracyZ);
}
```

若要以 5 的 Z 容許差值啟動 `Follow`，請先選取要跟隨的角色或 NPC。

```csharp
int serial = UO.LastTarget();
if (serial != 0)
{
    UO.FollowAccuracyZ(5);
    UO.Print($"Follow = {UO.Follow(serial, 1, true)}");
}
```

[UO.Follow](ZH-TW-UO-Topic-movement#uo-follow) · [UO.FollowState](ZH-TW-API-UO-FollowState)
