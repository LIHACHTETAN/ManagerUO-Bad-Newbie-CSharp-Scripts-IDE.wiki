[Українська](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/Runtime-Helpers-EnhancedMap) · [English](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/EN-Runtime-Helpers-EnhancedMap) · [Deutsch](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/DE-Runtime-Helpers-EnhancedMap) · [Français](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/FR-Runtime-Helpers-EnhancedMap) · [Italiano](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/IT-Runtime-Helpers-EnhancedMap) · [Español](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/ES-Runtime-Helpers-EnhancedMap) · [繁體中文](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/ZH-TW-Runtime-Helpers-EnhancedMap) · [日本語](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/JA-Runtime-Helpers-EnhancedMap) · [한국어](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/KO-Runtime-Helpers-EnhancedMap) · [Русский](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/RU-Runtime-Helpers-EnhancedMap)

# Manager 與 EnhancedMap 的內部程序

這些程序在 Manager、Full Client 與本機地圖服務內執行。.csx 腳本請使用公開的 UO 指令。除錯時，依序檢查呼叫鏈各層的動作、引數與結果。

在離線手冊中，可開啟 `Runtime-Call-Flow.md` 查看呼叫鏈，或開啟 `Settings-Enhanced-Map.md` 查看地圖設定。

[如何閱讀呼叫鏈](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/ZH-TW-Runtime-Call-Flow)

<a id="map-profile-save"></a>

## `MapRelayProfileStore.SaveAsync`

**用途.** 一次寫入設定，以儲存 EnhancedMap 設定檔、角色選擇的設定檔與修改後的密碼。

**引數.** `owner` 是角色設定檔的識別碼，`expectedRevision` 是已開啟的設定版本，`profiles` 是清單，`selected` 是選取的設定檔，`editedPassword` 是新密碼或 `null`，`token` 用於取消。

**結果.** `Task<MapRelayProfilesSnapshot>` 傳回新版本、選取項目與設定檔，不包含密碼。資料驗證失敗、版本過期或寫入前取消時，仍可使用原有的設定檔與密碼。

**內部呼叫.** `Validate` 與 `EnhancedMapRelayProtocol.Login` 驗證資料。`LockAsync` 和 `Read` 比對版本。憑證儲存區先寫入新密碼，`CommitAsync` 替換檔案，`DeleteUnneededCredential` 再清除舊密碼。

<a id="map-request"></a>

## `ManagerForm.HandleMapRelayAsync`

**用途.** 接收 EnhancedMap 面板的動作，並轉送到角色工作階段或本機服務。

**引數.** `payload` 包含動作與相關欄位，`requestedBy` 指定 Manager 視窗，`focusTimestamp` 記錄取得焦點的時間。

**結果.** 狀態查詢會傳回設定檔版本及地圖狀態。如果 `knownProfilesRevision` 相符，設定檔清單可以是 `null`，面板會繼續使用目前的清單。

**內部呼叫.** `RelayProfiles.LoadForDisplay` 讀取顯示用的設定檔。`SaveAsync` 儲存變更。`SendRelayAsync` 或 `OfflineRelay(owner).Handle` 傳送動作，再由 `AssembleRelayAsync` 組合回覆的各頁。

<a id="map-state"></a>

## `MapRelaySession.Observe`

**用途.** 固定當下的地圖狀態，供後續依序讀取各頁。

**引數.** `request` 包含可選的 `ObservationId`，以及參與者、標記、訊息和警示各自的位移。第一頁的各項位移均為 0。

**結果.** `SessionMapRelayReply` 傳回該頁、觀測識別碼與總數。後續查詢沿用該識別碼，便可讀取同一份快照。

**內部呼叫.** `sharedProxy.Snapshot` 或 `BrokerSnapshot` 提供來源狀態。`Skip` 與 `Take` 依位移擷取頁面的四個區段。

<a id="map-broker"></a>

## `SharedMapRelayBroker.RunAsync`

**用途.** 為本機的 Manager 和 Full Client 維持共用的 EnhancedMap 連線。

**引數.** `pipeName` 指定本機具名管道，`stopping` 取消服務，`idleTimeout` 設定無用戶端時的等候時間，`vaultFactory` 提供憑證儲存區。

**結果.** 服務停止時，`Task` 完成。新管道的第一個回覆包含完整狀態。若用戶端接受 `AcceptUnchangedState`，之後不含指令的查詢在狀態與上次相同時可收到 `State = null`。

**內部呼叫.** `ReadAsync<Request>` 讀取要求，`MapRelaySession.Handle` 分派指令，`BrokerSnapshot` 擷取狀態，`WriteAsync<Response>` 送出回覆。

<a id="map-frame"></a>

## `MapRelayReplyBudget.Fit`

**用途.** 將 EnhancedMap 分頁調整至 IPC 大小限制內，保留繼續讀取的位置。

**引數.** `reply` 包含 EnhancedMap 狀態，分頁讀取時還包含 `MapRelayPage`。

**結果.** 傳回編碼後不超過 512 KiB 的 `SessionReply`。必要時會縮小區段。若最小分頁仍超限，會擲出 `InvalidDataException`，讀取位移保持原值。

**內部呼叫.** `SessionProtocol.PrepareMapReply` 序列化回覆並檢查大小。`MeasureFrameSize` 協助選擇要縮小的區段。`WriteFrameAsync` 可在直接回覆或傳輸外層封包中重用已準備的位元組。
