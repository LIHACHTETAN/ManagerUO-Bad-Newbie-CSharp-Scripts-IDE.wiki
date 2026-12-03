[Українська](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/Runtime-Helpers-EnhancedMap) · [English](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/EN-Runtime-Helpers-EnhancedMap) · [Deutsch](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/DE-Runtime-Helpers-EnhancedMap) · [Français](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/FR-Runtime-Helpers-EnhancedMap) · [Italiano](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/IT-Runtime-Helpers-EnhancedMap) · [Español](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/ES-Runtime-Helpers-EnhancedMap) · [繁體中文](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/ZH-TW-Runtime-Helpers-EnhancedMap) · [日本語](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/JA-Runtime-Helpers-EnhancedMap) · [한국어](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/KO-Runtime-Helpers-EnhancedMap) · [Русский](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/RU-Runtime-Helpers-EnhancedMap)

# Manager と EnhancedMap の内部処理

これらの処理は Manager、Full Client、ローカルのマップサービス内で実行されます。.csx スクリプトでは公開されている UO コマンドを使用してください。デバッグ時は、呼び出しの各段階で操作、引数、結果を確認します。

オフラインのマニュアルでは、呼び出しの流れは `Runtime-Call-Flow.md`、マップ設定は `Settings-Enhanced-Map.md` を参照してください。

[呼び出しの流れの読み方](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/JA-Runtime-Call-Flow)

<a id="map-profile-save"></a>

## `MapRelayProfileStore.SaveAsync`

**用途.** EnhancedMap のプロファイル、キャラクターごとの選択、変更後のパスワードを一度の設定書き込みで保存します。

**引数.** `owner` はキャラクターのプロファイル ID、`expectedRevision` は開いている設定のリビジョン、`profiles` は一覧、`selected` は選択したプロファイル、`editedPassword` は新しいパスワードまたは `null`、`token` はキャンセル用です。

**結果.** `Task<MapRelayProfilesSnapshot>` は新しいリビジョン、選択項目、プロファイルを返します。パスワードは含みません。入力エラー、古いリビジョン、書き込み前のキャンセル時には、それまでのプロファイルとパスワードを引き続き利用できます。

**内部呼び出し.** `Validate` と `EnhancedMapRelayProtocol.Login` が入力を検証します。`LockAsync` と `Read` がリビジョンを確認します。資格情報ストアに新しいパスワードを保存し、`CommitAsync` がファイルを置き換えた後で、`DeleteUnneededCredential` が以前のパスワードを取り除きます。

<a id="map-request"></a>

## `ManagerForm.HandleMapRelayAsync`

**用途.** EnhancedMap パネルから操作を受け取り、キャラクターのセッションまたはローカルサービスへ送ります。

**引数.** `payload` は操作とその項目、`requestedBy` は Manager のウィンドウ、`focusTimestamp` はフォーカスを得た時刻です。

**結果.** 状態の要求にはプロファイルのリビジョンとマップの状態を返します。`knownProfilesRevision` が一致すると、プロファイルの一覧は `null` になる場合があり、パネルは現在の一覧を使います。

**内部呼び出し.** `RelayProfiles.LoadForDisplay` が表示用プロファイルを読み込み、`SaveAsync` が変更を保存します。`SendRelayAsync` または `OfflineRelay(owner).Handle` が操作を送り、`AssembleRelayAsync` が応答ページをまとめます。

<a id="map-state"></a>

## `MapRelaySession.Observe`

**用途.** 同じマップ状態をページ順に読み取れるよう、取得時点の状態を固定します。

**引数.** `request` は任意の `ObservationId` に加え、参加者、マーカー、メッセージ、警報それぞれのオフセットを含みます。最初のページはすべて 0 から始まります。

**結果.** `SessionMapRelayReply` はページ、観測 ID、各データの総数を返します。後続の要求で観測 ID を指定すると、同じスナップショットを読み取れます。

**内部呼び出し.** `sharedProxy.Snapshot` または `BrokerSnapshot` が元の状態を提供します。`Skip` と `Take` がオフセットに従ってページ内の 4 種類のデータを選びます。

<a id="map-broker"></a>

## `SharedMapRelayBroker.RunAsync`

**用途.** ローカルで動作する Manager と Full Client のために EnhancedMap の共有接続を維持します。

**引数.** `pipeName` はローカルパイプの名前、`stopping` は停止の通知、`idleTimeout` はクライアントがいない場合の待機時間、`vaultFactory` は資格情報ストアの生成処理です。

**結果.** サービスが停止すると `Task` が完了します。新しいパイプの最初の応答には完全な状態が含まれます。`AcceptUnchangedState` に対応するクライアントでは、後続のコマンドなしの要求で前回と同じ状態なら `State = null` を受け取ることがあります。

**内部呼び出し.** `ReadAsync<Request>` が要求を読み、`MapRelaySession.Handle` がコマンドを処理します。`BrokerSnapshot` が状態を取得し、`WriteAsync<Response>` が応答を送ります。

<a id="map-frame"></a>

## `MapRelayReplyBudget.Fit`

**用途.** 読み取りを再開する位置を保ちながら、EnhancedMap のページを IPC のサイズ上限に収めます。

**引数.** `reply` は EnhancedMap の状態と、ページ単位の読み取りで使う `MapRelayPage` を含みます。

**結果.** エンコード後のペイロードが 512 KiB 以下の `SessionReply` を返します。必要に応じてページの一部を縮小します。最小ページでも上限を超える場合は `InvalidDataException` を送出し、オフセットは進みません。

**内部呼び出し.** `SessionProtocol.PrepareMapReply` がシリアライズとサイズ確認を行い、`MeasureFrameSize` が縮小箇所の選択に使われます。`WriteFrameAsync` は準備済みのバイト列を直接応答やトランスポートの外枠に再利用できます。
