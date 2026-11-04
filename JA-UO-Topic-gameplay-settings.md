[Українська](UO-Topic-gameplay-settings) · [English](EN-UO-Topic-gameplay-settings) · [Русский](RU-UO-Topic-gameplay-settings) · [Deutsch](DE-UO-Topic-gameplay-settings) · [Français](FR-UO-Topic-gameplay-settings) · [Italiano](IT-UO-Topic-gameplay-settings) · [Español](ES-UO-Topic-gameplay-settings) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings) · [日本語](JA-UO-Topic-gameplay-settings) · [한국어](KO-UO-Topic-gameplay-settings)

# 実行状態とゲーム設定 — 1

[Home](JA-Home) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [実行状態とゲーム設定](JA-Script-Gameplay-Settings)

[1](JA-UO-Topic-gameplay-settings) · [2](JA-UO-Topic-gameplay-settings-Part-2) · [3](JA-UO-Topic-gameplay-settings-Part-3)

- [UO.BackNewbieAutoCloseDoorDelayMs](#uobacknewbieautoclosedoordelayms) — 扉を閉じるまでの遅延.
- [UO.BackNewbieAutoCloseDoors](#uobacknewbieautoclosedoors) — 通過後に扉を閉じる設定.
- [UO.BackNewbieAutoNavigateAroundObstacles](#uobacknewbieautonavigatearoundobstacles) — Step コマンドの障害物回避.
- [UO.BackNewbieObstacleLookAhead](#uobacknewbieobstaclelookahead) — 経路の先読み.
- [UO.BackNewbieObstacleScanDistance](#uobacknewbieobstaclescandistance) — 横方向の迂回範囲.
- [UO.BackNewbieViewRange](#uobacknewbieviewrange) — 要求する可視距離.
- [UO.IgnoreDistanceCheck](#uoignoredistancecheck) — ローカル距離確認の省略.
- [UO.IgnoreStaminaCheck](#uoignorestaminacheck) — ローカルスタミナ閾値の省略.
- [UO.YokoPauseScriptsOnDisconnect](#uoyokopausescriptsondisconnect) — 切断後の一時停止.
- [UO.YokoSingleProcedureExecution](#uoyokosingleprocedureexecution) — 単一プロシージャの受付.
- [UO.YokoSingleProcedurePerFile](#uoyokosingleprocedureperfile) — 同じファイルのプロシージャの直列実行.

---

<a name="uo-backnewbieautoclosedoordelayms"></a>
## UO.BackNewbieAutoCloseDoorDelayMs

[Українська](UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [English](EN-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [Русский](RU-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [Deutsch](DE-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [Français](FR-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [Italiano](IT-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [Español](ES-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [日本語](JA-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [한국어](KO-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms)

<a name="uo-backnewbieautoclosedoordelayms-signatures"></a>
### C# シグネチャ

```csharp
int UO.BackNewbieAutoCloseDoorDelayMs();
void UO.BackNewbieAutoCloseDoorDelayMs(int value);
```

<a name="uo-backnewbieautoclosedoordelayms-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 扉を閉じるまでの遅延.

<a name="uo-backnewbieautoclosedoordelayms-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `int` | 扉を閉じるまでの遅延. ミリ秒. 値は 0…5000 に制限されます。 |

パラメーターはありません。 → getter.

<a name="uo-backnewbieautoclosedoordelayms-returns"></a>
### 戻り値

`int` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `0`.

<a name="uo-backnewbieautoclosedoordelayms-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-backnewbieautoclosedoordelayms-behavior"></a>
### 実際の動作

コントローラーは通過した扉と所有者の設定を記録します。到達できる位置から、開いていると確認できた扉だけを閉じます。Stop は保留動作を取り消します。遅延はサーバー規則を変えません。

`InjectionRuntimeState.AutoCloseDoorDelayMs → PendingAutoCloseDoor owner → PlayerMobile.TryCloseTrackedDoor`.

<a name="uo-backnewbieautoclosedoordelayms-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
int current = UO.BackNewbieAutoCloseDoorDelayMs();
UO.Print("BackNewbieAutoCloseDoorDelayMs: " + current);
```

```csharp
UO.BackNewbieAutoCloseDoorDelayMs(7000);
int applied = UO.BackNewbieAutoCloseDoorDelayMs();
UO.Print("Clamped delay: " + applied);
```

<a name="uo-backnewbieautoclosedoordelayms-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,BackNewbieAutoCloseDoorDelayMs
,BackNewbieAutoCloseDoorDelayMs 250
```

<a name="uo-backnewbieautoclosedoordelayms-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.BackNewbieAutoCloseDoors](JA-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors)

---

<a name="uo-backnewbieautoclosedoors"></a>
## UO.BackNewbieAutoCloseDoors

[Українська](UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [English](EN-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [Русский](RU-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [Deutsch](DE-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [Français](FR-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [Italiano](IT-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [Español](ES-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [日本語](JA-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [한국어](KO-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors)

<a name="uo-backnewbieautoclosedoors-signatures"></a>
### C# シグネチャ

```csharp
bool UO.BackNewbieAutoCloseDoors();
void UO.BackNewbieAutoCloseDoors(bool value);
```

<a name="uo-backnewbieautoclosedoors-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 通過後に扉を閉じる設定.

<a name="uo-backnewbieautoclosedoors-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `bool` | `true` は指定の方針を有効にし、`false` は無効にします。 |

パラメーターはありません。 → getter.

<a name="uo-backnewbieautoclosedoors-returns"></a>
### 戻り値

`bool` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `false`.

<a name="uo-backnewbieautoclosedoors-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-backnewbieautoclosedoors-behavior"></a>
### 実際の動作

コントローラーは通過した扉と所有者の設定を記録します。到達できる位置から、開いていると確認できた扉だけを閉じます。Stop は保留動作を取り消します。遅延はサーバー規則を変えません。

`PlayerMobile.TrackDoorForAutoClose / UpdateTrackedDoorMovement / TryCloseTrackedDoor`.

<a name="uo-backnewbieautoclosedoors-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
bool current = UO.BackNewbieAutoCloseDoors();
UO.Print("BackNewbieAutoCloseDoors: " + current);
```

```csharp
UO.BackNewbieAutoCloseDoors(true);
UO.BackNewbieAutoCloseDoorDelayMs(250);
UO.Print("Doors close behind this script after " + UO.BackNewbieAutoCloseDoorDelayMs() + " ms.");
```

<a name="uo-backnewbieautoclosedoors-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,BackNewbieAutoCloseDoors
,BackNewbieAutoCloseDoors true
```

<a name="uo-backnewbieautoclosedoors-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.BackNewbieAutoCloseDoorDelayMs](JA-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms)

---

<a name="uo-backnewbieautonavigatearoundobstacles"></a>
## UO.BackNewbieAutoNavigateAroundObstacles

[Українська](UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [English](EN-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [Русский](RU-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [Deutsch](DE-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [Français](FR-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [Italiano](IT-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [Español](ES-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [日本語](JA-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [한국어](KO-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles)

<a name="uo-backnewbieautonavigatearoundobstacles-signatures"></a>
### C# シグネチャ

```csharp
bool UO.BackNewbieAutoNavigateAroundObstacles();
void UO.BackNewbieAutoNavigateAroundObstacles(bool value);
```

<a name="uo-backnewbieautonavigatearoundobstacles-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — Step コマンドの障害物回避.

<a name="uo-backnewbieautonavigatearoundobstacles-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `bool` | `true` は指定の方針を有効にし、`false` は無効にします。 |

パラメーターはありません。 → getter.

<a name="uo-backnewbieautonavigatearoundobstacles-returns"></a>
### 戻り値

`bool` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `false`.

<a name="uo-backnewbieautonavigatearoundobstacles-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-backnewbieautonavigatearoundobstacles-behavior"></a>
### 実際の動作

Step は実行ごとの範囲を制限した回避プランナーを使います。探索は小分けで実行し、予算 0 では迂回を探しません。先読み 0 でも次のタイルは確認します。MoveTo 経路は独自の明示引数を持ちます。

`ClassicUOInjectionApiBridge.SelectScriptStep → BackNewbieObstaclePlanner.BeginAhead / Advance`.

<a name="uo-backnewbieautonavigatearoundobstacles-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
bool current = UO.BackNewbieAutoNavigateAroundObstacles();
UO.Print("BackNewbieAutoNavigateAroundObstacles: " + current);
```

```csharp
UO.BackNewbieAutoNavigateAroundObstacles(true);
UO.BackNewbieObstacleScanDistance(3);
UO.BackNewbieObstacleLookAhead(4);
UO.Print("Step result: " + UO.Step(0, false));
```

<a name="uo-backnewbieautonavigatearoundobstacles-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,BackNewbieAutoNavigateAroundObstacles
,BackNewbieAutoNavigateAroundObstacles true
```

<a name="uo-backnewbieautonavigatearoundobstacles-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.BackNewbieObstacleScanDistance](JA-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [UO.BackNewbieObstacleLookAhead](JA-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead)

---

<a name="uo-backnewbieobstaclelookahead"></a>
## UO.BackNewbieObstacleLookAhead

[Українська](UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [English](EN-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [Русский](RU-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [Deutsch](DE-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [Français](FR-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [Italiano](IT-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [Español](ES-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [日本語](JA-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [한국어](KO-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead)

<a name="uo-backnewbieobstaclelookahead-signatures"></a>
### C# シグネチャ

```csharp
int UO.BackNewbieObstacleLookAhead();
void UO.BackNewbieObstacleLookAhead(int value);
```

<a name="uo-backnewbieobstaclelookahead-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 経路の先読み.

<a name="uo-backnewbieobstaclelookahead-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `int` | 経路の先読み. ワールドのタイル. 値は 0…5 に制限されます。 |

パラメーターはありません。 → getter.

<a name="uo-backnewbieobstaclelookahead-returns"></a>
### 戻り値

`int` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `3`.

<a name="uo-backnewbieobstaclelookahead-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-backnewbieobstaclelookahead-behavior"></a>
### 実際の動作

Step は実行ごとの範囲を制限した回避プランナーを使います。探索は小分けで実行し、予算 0 では迂回を探しません。先読み 0 でも次のタイルは確認します。MoveTo 経路は独自の明示引数を持ちます。

`InjectionRuntimeState.ObstacleLookAhead → BackNewbieNavigationRoute.IsClearAhead`.

<a name="uo-backnewbieobstaclelookahead-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
int current = UO.BackNewbieObstacleLookAhead();
UO.Print("BackNewbieObstacleLookAhead: " + current);
```

```csharp
UO.BackNewbieAutoNavigateAroundObstacles(true);
UO.BackNewbieObstacleLookAhead(5);
UO.Print("Look-ahead: " + UO.BackNewbieObstacleLookAhead());
UO.Print("Step result: " + UO.Step(2, false));
```

<a name="uo-backnewbieobstaclelookahead-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,BackNewbieObstacleLookAhead
,BackNewbieObstacleLookAhead 5
```

<a name="uo-backnewbieobstaclelookahead-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.BackNewbieAutoNavigateAroundObstacles](JA-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [UO.BackNewbieObstacleScanDistance](JA-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance)

---

<a name="uo-backnewbieobstaclescandistance"></a>
## UO.BackNewbieObstacleScanDistance

[Українська](UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [English](EN-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [Русский](RU-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [Deutsch](DE-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [Français](FR-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [Italiano](IT-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [Español](ES-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [日本語](JA-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [한국어](KO-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance)

<a name="uo-backnewbieobstaclescandistance-signatures"></a>
### C# シグネチャ

```csharp
int UO.BackNewbieObstacleScanDistance();
void UO.BackNewbieObstacleScanDistance(int value);
```

<a name="uo-backnewbieobstaclescandistance-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 横方向の迂回範囲.

<a name="uo-backnewbieobstaclescandistance-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `int` | 横方向の迂回範囲. ワールドのタイル. 値は 0…5 に制限されます。 |

パラメーターはありません。 → getter.

<a name="uo-backnewbieobstaclescandistance-returns"></a>
### 戻り値

`int` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `2`.

<a name="uo-backnewbieobstaclescandistance-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-backnewbieobstaclescandistance-behavior"></a>
### 実際の動作

Step は実行ごとの範囲を制限した回避プランナーを使います。探索は小分けで実行し、予算 0 では迂回を探しません。先読み 0 でも次のタイルは確認します。MoveTo 経路は独自の明示引数を持ちます。

`InjectionRuntimeState.ObstacleScanDistance → bounded Step detour planner`.

<a name="uo-backnewbieobstaclescandistance-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
int current = UO.BackNewbieObstacleScanDistance();
UO.Print("BackNewbieObstacleScanDistance: " + current);
```

```csharp
UO.BackNewbieAutoNavigateAroundObstacles(true);
UO.BackNewbieObstacleScanDistance(0);
UO.Print("No detour search: " + UO.BackNewbieObstacleScanDistance());
UO.BackNewbieObstacleScanDistance(3);
UO.Print("Lateral budget: " + UO.BackNewbieObstacleScanDistance());
```

<a name="uo-backnewbieobstaclescandistance-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,BackNewbieObstacleScanDistance
,BackNewbieObstacleScanDistance 3
```

<a name="uo-backnewbieobstaclescandistance-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.BackNewbieAutoNavigateAroundObstacles](JA-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [UO.BackNewbieObstacleLookAhead](JA-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead)

---

<a name="uo-backnewbieviewrange"></a>
## UO.BackNewbieViewRange

[Українська](UO-Topic-gameplay-settings#uobacknewbieviewrange) · [English](EN-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [Русский](RU-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [Deutsch](DE-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [Français](FR-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [Italiano](IT-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [Español](ES-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [日本語](JA-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [한국어](KO-UO-Topic-gameplay-settings#uobacknewbieviewrange)

<a name="uo-backnewbieviewrange-signatures"></a>
### C# シグネチャ

```csharp
int UO.BackNewbieViewRange();
void UO.BackNewbieViewRange(int value);
```

<a name="uo-backnewbieviewrange-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 要求する可視距離.

<a name="uo-backnewbieviewrange-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `int` | 要求する可視距離. ワールドのタイル. 値は 5…24 に制限されます。 |

パラメーターはありません。 → getter.

<a name="uo-backnewbieviewrange-returns"></a>
### 戻り値

`int` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `18`.

<a name="uo-backnewbieviewrange-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-backnewbieviewrange-behavior"></a>
### 実際の動作

クライアントは GUI、実行中スクリプト、明示したチャット設定の最大値を `0xC8` で要求します。所有者の終了でその要求を解放します。サーバー応答はオブジェクト保持範囲を制限しますが、GUI／スクリプトの要求値は変更しません。`FindDistance` は別設定です。

`YokoGameplayContexts.RefreshSessionViewRange → Send_ClientViewRange (0xC8) → World.EffectiveObjectViewRange`.

<a name="uo-backnewbieviewrange-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
int current = UO.BackNewbieViewRange();
UO.Print("BackNewbieViewRange: " + current);
```

```csharp
UO.FindDistance(7);
UO.BackNewbieViewRange(22);
UO.Print("Visibility: " + UO.BackNewbieViewRange());
UO.Print("Find distance is separate: " + UO.FindDistance());
UO.Wait(2500);
```

<a name="uo-backnewbieviewrange-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,BackNewbieViewRange
,BackNewbieViewRange 22
```

<a name="uo-backnewbieviewrange-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)

---

<a name="uo-ignoredistancecheck"></a>
## UO.IgnoreDistanceCheck

[Українська](UO-Topic-gameplay-settings#uoignoredistancecheck) · [English](EN-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Русский](RU-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Deutsch](DE-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Français](FR-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Italiano](IT-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Español](ES-UO-Topic-gameplay-settings#uoignoredistancecheck) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoignoredistancecheck) · [日本語](JA-UO-Topic-gameplay-settings#uoignoredistancecheck) · [한국어](KO-UO-Topic-gameplay-settings#uoignoredistancecheck)

<a name="uo-ignoredistancecheck-signatures"></a>
### C# シグネチャ

```csharp
bool UO.IgnoreDistanceCheck();
void UO.IgnoreDistanceCheck(bool value);
```

<a name="uo-ignoredistancecheck-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — ローカル距離確認の省略.

<a name="uo-ignoredistancecheck-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `bool` | `true` は指定の方針を有効にし、`false` は無効にします。 |

パラメーターはありません。 → getter.

<a name="uo-ignoredistancecheck-returns"></a>
### 戻り値

`bool` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `false`.

<a name="uo-ignoredistancecheck-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-ignoredistancecheck-behavior"></a>
### 実際の動作

このフラグは取得／ドラッグと Follow の対応するローカル距離確認を省略します。未知のオブジェクトは読み込まず、独立した `DropCheckCoord` とサーバー確認は有効なままです。

`InjectionRuntimeState.IgnoreDistanceCheck → GameActions.PickUp / NativeFollowController`.

<a name="uo-ignoredistancecheck-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
bool current = UO.IgnoreDistanceCheck();
UO.Print("IgnoreDistanceCheck: " + current);
```

```csharp
bool previous = UO.IgnoreDistanceCheck();
UO.IgnoreDistanceCheck(true);
UO.Print("Local distance override: " + UO.IgnoreDistanceCheck());
UO.IgnoreDistanceCheck(previous);
```

<a name="uo-ignoredistancecheck-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,IgnoreDistanceCheck
,IgnoreDistanceCheck true
```

<a name="uo-ignoredistancecheck-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)

---

<a name="uo-ignorestaminacheck"></a>
## UO.IgnoreStaminaCheck

[Українська](UO-Topic-gameplay-settings#uoignorestaminacheck) · [English](EN-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Русский](RU-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Deutsch](DE-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Français](FR-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Italiano](IT-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Español](ES-UO-Topic-gameplay-settings#uoignorestaminacheck) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoignorestaminacheck) · [日本語](JA-UO-Topic-gameplay-settings#uoignorestaminacheck) · [한국어](KO-UO-Topic-gameplay-settings#uoignorestaminacheck)

<a name="uo-ignorestaminacheck-signatures"></a>
### C# シグネチャ

```csharp
bool UO.IgnoreStaminaCheck();
void UO.IgnoreStaminaCheck(bool value);
```

<a name="uo-ignorestaminacheck-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — ローカルスタミナ閾値の省略.

<a name="uo-ignorestaminacheck-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `bool` | `true` は指定の方針を有効にし、`false` は無効にします。 |

パラメーターはありません。 → getter.

<a name="uo-ignorestaminacheck-returns"></a>
### 戻り値

`bool` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `true`.

<a name="uo-ignorestaminacheck-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-ignorestaminacheck-behavior"></a>
### 実際の動作

この実行で true は `moveCheckStamina=0`、false は 1 を設定します。キャラクターの通り抜けには別の `moveThroughNPC` 閾値を使い、GUI IgnoreStamina は明示値を置き換えません。サーバーは移動を拒否できます。

`InjectionRuntimeState.MoveCheckStamina → ScriptGameActionContext → PlayerMobile.Walk / Pathfinder`.

<a name="uo-ignorestaminacheck-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
bool current = UO.IgnoreStaminaCheck();
UO.Print("IgnoreStaminaCheck: " + current);
```

```csharp
UO.IgnoreStaminaCheck(true);
UO.moveThroughNPC(1000);
UO.Print("Ignore stamina: " + UO.IgnoreStaminaCheck());
UO.Print("NPC threshold: " + UO.moveThroughNPC());
```

<a name="uo-ignorestaminacheck-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,IgnoreStaminaCheck
,IgnoreStaminaCheck false
```

<a name="uo-ignorestaminacheck-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)

---

<a name="uo-yokopausescriptsondisconnect"></a>
## UO.YokoPauseScriptsOnDisconnect

[Українська](UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [English](EN-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [Русский](RU-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [Deutsch](DE-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [Français](FR-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [Italiano](IT-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [Español](ES-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [日本語](JA-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [한국어](KO-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect)

<a name="uo-yokopausescriptsondisconnect-signatures"></a>
### C# シグネチャ

```csharp
bool UO.YokoPauseScriptsOnDisconnect();
void UO.YokoPauseScriptsOnDisconnect(bool value);
```

<a name="uo-yokopausescriptsondisconnect-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 切断後の一時停止.

<a name="uo-yokopausescriptsondisconnect-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `bool` | `true` は指定の方針を有効にし、`false` は無効にします。 |

パラメーターはありません。 → getter.

<a name="uo-yokopausescriptsondisconnect-returns"></a>
### 戻り値

`bool` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `false`.

<a name="uo-yokopausescriptsondisconnect-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-yokopausescriptsondisconnect-behavior"></a>
### 実際の動作

接続喪失後、チェックポイントは true の場合だけこの実行を一時停止します。初期値 false では独立した接続コマンドを実行できます。明示的な Disconnect の所有者は後続の Connect に到達できます。

`YokoRunningScript.ExecutionState → ApplyDisconnectPauseState → cooperative checkpoints`.

<a name="uo-yokopausescriptsondisconnect-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
bool current = UO.YokoPauseScriptsOnDisconnect();
UO.Print("YokoPauseScriptsOnDisconnect: " + current);
```

```csharp
UO.YokoPauseScriptsOnDisconnect(false);
UO.Print("This run may issue connection commands while offline.");
UO.Print("Pause policy: " + UO.YokoPauseScriptsOnDisconnect());
```

<a name="uo-yokopausescriptsondisconnect-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,YokoPauseScriptsOnDisconnect
,YokoPauseScriptsOnDisconnect false
```

<a name="uo-yokopausescriptsondisconnect-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)

---

<a name="uo-yokosingleprocedureexecution"></a>
## UO.YokoSingleProcedureExecution

[Українська](UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [English](EN-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [Русский](RU-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [Deutsch](DE-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [Français](FR-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [Italiano](IT-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [Español](ES-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [日本語](JA-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [한국어](KO-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution)

<a name="uo-yokosingleprocedureexecution-signatures"></a>
### C# シグネチャ

```csharp
bool UO.YokoSingleProcedureExecution();
void UO.YokoSingleProcedureExecution(bool value);
```

<a name="uo-yokosingleprocedureexecution-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 単一プロシージャの受付.

<a name="uo-yokosingleprocedureexecution-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `bool` | `true` は指定の方針を有効にし、`false` は無効にします。 |

パラメーターはありません。 → getter.

<a name="uo-yokosingleprocedureexecution-returns"></a>
### 戻り値

`bool` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `false`.

<a name="uo-yokosingleprocedureexecution-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-yokosingleprocedureexecution-behavior"></a>
### 実際の動作

管理機能が新しいプロシージャの受付を確認します。true では他のプロシージャが実行中、一時停止中、停止処理中の場合に受付を拒否します。既存の実行は終了させません。

`ProcedureLaunchRequest.ExecutionState → RejectOverlappingProcedure / TryAddRunning`.

<a name="uo-yokosingleprocedureexecution-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
bool current = UO.YokoSingleProcedureExecution();
UO.Print("YokoSingleProcedureExecution: " + current);
```

```csharp
UO.YokoSingleProcedureExecution(true);
int Square(int value) => value * value;
UO.Print("Ordinary C# call: " + Square(7));
UO.Print("Launch policy: " + UO.YokoSingleProcedureExecution());
```

<a name="uo-yokosingleprocedureexecution-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,YokoSingleProcedureExecution
,YokoSingleProcedureExecution true
```

<a name="uo-yokosingleprocedureexecution-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)

---

<a name="uo-yokosingleprocedureperfile"></a>
## UO.YokoSingleProcedurePerFile

[Українська](UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [English](EN-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [Русский](RU-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [Deutsch](DE-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [Français](FR-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [Italiano](IT-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [Español](ES-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [日本語](JA-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [한국어](KO-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile)

<a name="uo-yokosingleprocedureperfile-signatures"></a>
### C# シグネチャ

```csharp
bool UO.YokoSingleProcedurePerFile();
void UO.YokoSingleProcedurePerFile(bool value);
```

<a name="uo-yokosingleprocedureperfile-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 同じファイルのプロシージャの直列実行.

<a name="uo-yokosingleprocedureperfile-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `bool` | `true` は指定の方針を有効にし、`false` は無効にします。 |

パラメーターはありません。 → getter.

<a name="uo-yokosingleprocedureperfile-returns"></a>
### 戻り値

`bool` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `false`.

<a name="uo-yokosingleprocedureperfile-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-yokosingleprocedureperfile-behavior"></a>
### 実際の動作

同じファイルの管理対象プロシージャは取り消し可能な受付キューを使います。待機はゲームスレッドを止めません。通常の直接 C# メソッド呼び出しの意味は変わりません。

`ClassicUOInjectionApiBridge.AcquireProcedureAsync → CSharpProcedureGate`.

<a name="uo-yokosingleprocedureperfile-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
bool current = UO.YokoSingleProcedurePerFile();
UO.Print("YokoSingleProcedurePerFile: " + current);
```

```csharp
UO.YokoSingleProcedurePerFile(true);
bool serialWorkers = UO.YokoSingleProcedurePerFile();
UO.Print("Managed file procedures are serial: " + serialWorkers);
```

<a name="uo-yokosingleprocedureperfile-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,YokoSingleProcedurePerFile
,YokoSingleProcedurePerFile true
```

<a name="uo-yokosingleprocedureperfile-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)
