[Українська](UO-Topic-gameplay-settings-Part-2) · [English](EN-UO-Topic-gameplay-settings-Part-2) · [Русский](RU-UO-Topic-gameplay-settings-Part-2) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2) · [Français](FR-UO-Topic-gameplay-settings-Part-2) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2) · [Español](ES-UO-Topic-gameplay-settings-Part-2) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2) · [日本語](JA-UO-Topic-gameplay-settings-Part-2) · [한국어](KO-UO-Topic-gameplay-settings-Part-2)

# 実行状態とゲーム設定 — 2

[Home](JA-Home) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [実行状態とゲーム設定](JA-Script-Gameplay-Settings)

[1](JA-UO-Topic-gameplay-settings) · [2](JA-UO-Topic-gameplay-settings-Part-2) · [3](JA-UO-Topic-gameplay-settings-Part-3)

- [UO.BackNewbieAutoBuyDelay](#uobacknewbieautobuydelay) — 自動購入の遅延.
- [UO.BackNewbieAutoBuyEnabled](#uobacknewbieautobuyenabled) — 自動購入.
- [UO.BackNewbieAutoBuyLists](#uobacknewbieautobuylists) — 購入ルールのリスト.
- [UO.BackNewbieAutoBuyRules](#uobacknewbieautobuyrules) — 購入ルール.
- [UO.BackNewbieAutoLootBagSerial](#uobacknewbieautolootbagserial) — 戦利品の格納バッグ.
- [UO.BackNewbieAutoLootDelay](#uobacknewbieautolootdelay) — 戦利品取得の遅延.
- [UO.BackNewbieAutoLootEnabled](#uobacknewbieautolootenabled) — 戦利品の自動取得.
- [UO.BackNewbieAutoLootFromGround](#uobacknewbieautolootfromground) — 地面からの取得.
- [UO.BackNewbieAutoLootLists](#uobacknewbieautolootlists) — 戦利品ルールのリスト.
- [UO.BackNewbieAutoLootRange](#uobacknewbieautolootrange) — 取得半径.
- [UO.BackNewbieAutoLootRules](#uobacknewbieautolootrules) — 戦利品ルール.
- [UO.BackNewbieAutoSellDelay](#uobacknewbieautoselldelay) — 自動売却の遅延.
- [UO.BackNewbieAutoSellEnabled](#uobacknewbieautosellenabled) — 自動売却.
- [UO.BackNewbieAutoSellLists](#uobacknewbieautoselllists) — 売却ルールのリスト.
- [UO.BackNewbieAutoSellRules](#uobacknewbieautosellrules) — 売却ルール.

---

<a name="uo-backnewbieautobuydelay"></a>
## UO.BackNewbieAutoBuyDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay)

<a name="uo-backnewbieautobuydelay-signatures"></a>
### C# シグネチャ

```csharp
int UO.BackNewbieAutoBuyDelay();
void UO.BackNewbieAutoBuyDelay(int value);
```

<a name="uo-backnewbieautobuydelay-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 自動購入の遅延.

<a name="uo-backnewbieautobuydelay-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `int` | 自動購入の遅延. ミリ秒. 値は 0…65535 に制限されます。 |

パラメーターはありません。 → getter.

<a name="uo-backnewbieautobuydelay-returns"></a>
### 戻り値

`int` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `3`.

<a name="uo-backnewbieautobuydelay-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-backnewbieautobuydelay-behavior"></a>
### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-backnewbieautobuydelay-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
int current = UO.BackNewbieAutoBuyDelay();
UO.Print("BackNewbieAutoBuyDelay: " + current);
```

```csharp
UO.BackNewbieAutoBuyDelay(70000);
UO.Print("Effective buy delay: " + UO.GetAutoBuyDelay());
```

<a name="uo-backnewbieautobuydelay-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,BackNewbieAutoBuyDelay
,BackNewbieAutoBuyDelay 250
```

<a name="uo-backnewbieautobuydelay-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyRules](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [UO.BackNewbieAutoBuyLists](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists)

---

<a name="uo-backnewbieautobuyenabled"></a>
## UO.BackNewbieAutoBuyEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled)

<a name="uo-backnewbieautobuyenabled-signatures"></a>
### C# シグネチャ

```csharp
bool UO.BackNewbieAutoBuyEnabled();
void UO.BackNewbieAutoBuyEnabled(bool value);
```

<a name="uo-backnewbieautobuyenabled-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 自動購入.

<a name="uo-backnewbieautobuyenabled-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `bool` | `true` は指定の方針を有効にし、`false` は無効にします。 |

パラメーターはありません。 → getter.

<a name="uo-backnewbieautobuyenabled-returns"></a>
### 戻り値

`bool` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `false`.

<a name="uo-backnewbieautobuyenabled-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-backnewbieautobuyenabled-behavior"></a>
### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`YokoGameplayContexts → BackNewbieAutomationManager.TryAutoBuy`.

<a name="uo-backnewbieautobuyenabled-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
bool current = UO.BackNewbieAutoBuyEnabled();
UO.Print("BackNewbieAutoBuyEnabled: " + current);
```

```csharp
UO.BackNewbieAutoBuyRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 } });
UO.BackNewbieAutoBuyEnabled(true);
UO.Print("Buy automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-backnewbieautobuyenabled-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,BackNewbieAutoBuyEnabled
,BackNewbieAutoBuyEnabled true
```

<a name="uo-backnewbieautobuyenabled-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyDelay](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [UO.BackNewbieAutoBuyLists](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists)

---

<a name="uo-backnewbieautobuylists"></a>
## UO.BackNewbieAutoBuyLists

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists)

<a name="uo-backnewbieautobuylists-signatures"></a>
### C# シグネチャ

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.BackNewbieAutoBuyLists();
void UO.BackNewbieAutoBuyLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-backnewbieautobuylists-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 購入ルールのリスト.

<a name="uo-backnewbieautobuylists-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。 |

パラメーターはありません。 → getter.

<a name="uo-backnewbieautobuylists-returns"></a>
### 戻り値

`GameplayRuleList[]` — C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。

初期値: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-backnewbieautobuylists-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-backnewbieautobuylists-behavior"></a>
### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

GUI エディターで表示中のリストに関係なく、有効なすべてのリスト（`Enabled=true`）のルールを処理します。`default` リストは保持され、参照先がないリストは無効なリストとして復元されます。

<a name="uo-backnewbieautobuylists-fields"></a>
### 要素のフィールド

| C# / JSON | 型 | 意味 |
| --- | --- | --- |
| `Id` / `id` | `string` | リスト ID。初期値は default。 |
| `Name` / `name` | `string` | 表示用ラベル。名前フィルターではありません。 |
| `Enabled` / `enabled` | `bool` | `true` は指定の方針を有効にし、`false` は無効にします。 |


<a name="uo-backnewbieautobuylists-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
foreach (var list in UO.BackNewbieAutoBuyLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.BackNewbieAutoBuyLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.BackNewbieAutoBuyLists().Length);
```

<a name="uo-backnewbieautobuylists-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,BackNewbieAutoBuyLists
,BackNewbieAutoBuyLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-backnewbieautobuylists-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

---

<a name="uo-backnewbieautobuyrules"></a>
## UO.BackNewbieAutoBuyRules

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

<a name="uo-backnewbieautobuyrules-signatures"></a>
### C# シグネチャ

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.BackNewbieAutoBuyRules();
void UO.BackNewbieAutoBuyRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-backnewbieautobuyrules-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 購入ルール.

<a name="uo-backnewbieautobuyrules-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。 |

パラメーターはありません。 → getter.

<a name="uo-backnewbieautobuyrules-returns"></a>
### 戻り値

`GameplayItemRule[]` — C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。

初期値: `[]`.

<a name="uo-backnewbieautobuyrules-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-backnewbieautobuyrules-behavior"></a>
### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

GUI エディターで表示中のリストに関係なく、有効なすべてのリスト（`Enabled=true`）のルールを処理します。`default` リストは保持され、参照先がないリストは無効なリストとして復元されます。

<a name="uo-backnewbieautobuyrules-fields"></a>
### 要素のフィールド

| C# / JSON | 型 | 意味 |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | リスト ID。初期値は default。 |
| `Name` / `name` | `string` | 表示用ラベル。名前フィルターではありません。 |
| `Graphic` / `graphic` | `ushort` | 正確なアイテム graphic/type、0…65535。serial ではありません。 |
| `Hue` / `hue` | `ushort` | AnyHue=false の場合の正確な色、0…65535。 |
| `AnyHue` / `any_hue` | `bool` | true はすべての色を許可します。 |
| `Amount` / `amount` | `ushort` | 0 は利用できるスタック全体、他の値は数量制限です。販売リストでは1つの提示内で同じルールに一致する行を合計します。 |
| `MaxPrice` / `max_price` | `uint` | 販売リストの最大単価。0 は無制限。戦利品取得では使いません。 |
| `MatchName` / `match_name` | `string` | 任意の名前部分文字列。大文字小文字は区別せず、空ならすべての名前に一致。 |
| `Enabled` / `enabled` | `bool` | true かつ所属リストも Enabled=true の場合にだけ適用します。 |


<a name="uo-backnewbieautobuyrules-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.BackNewbieAutoBuyRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.BackNewbieAutoBuyRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 }
});
UO.Print("Rules: " + UO.BackNewbieAutoBuyRules().Length);
```

<a name="uo-backnewbieautobuyrules-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,BackNewbieAutoBuyRules
,BackNewbieAutoBuyRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":4,"match_name":"","enabled":true}]'
```

<a name="uo-backnewbieautobuyrules-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyLists](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists)

---

<a name="uo-backnewbieautolootbagserial"></a>
## UO.BackNewbieAutoLootBagSerial

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial)

<a name="uo-backnewbieautolootbagserial-signatures"></a>
### C# シグネチャ

```csharp
uint UO.BackNewbieAutoLootBagSerial();
void UO.BackNewbieAutoLootBagSerial(uint value);
```

<a name="uo-backnewbieautolootbagserial-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 戦利品の格納バッグ.

<a name="uo-backnewbieautolootbagserial-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `uint` | 読み込まれたコンテナの serial。`0` は現在のバックパックです。不明または不適切なバッグを指定しても利用可能にはなりません。 |

パラメーターはありません。 → getter.

<a name="uo-backnewbieautolootbagserial-returns"></a>
### 戻り値

`uint` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `0`.

<a name="uo-backnewbieautolootbagserial-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-backnewbieautolootbagserial-behavior"></a>
### 実際の動作

専用のセッションコントローラーが読み込み済みアイテムと有効なルールを調べます。利用可能なコンテナ／死体、または許可した地面取得と適切なバッグが必要です。読み取りで隠れた中身は取得せず、移動結果はサーバーが確定します。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`BackNewbieAutomationManager.ResolveLootBag → script pickup/drop request`.

<a name="uo-backnewbieautolootbagserial-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
uint current = UO.BackNewbieAutoLootBagSerial();
UO.Print("BackNewbieAutoLootBagSerial: " + current);
```

```csharp
UO.BackNewbieAutoLootBagSerial(0u);
uint configuredBag = UO.BackNewbieAutoLootBagSerial();
UO.Print(configuredBag == 0 ? "Destination: current backpack" : "Bag: 0x" + configuredBag.ToString("X8"));
```

<a name="uo-backnewbieautolootbagserial-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,BackNewbieAutoLootBagSerial
,BackNewbieAutoLootBagSerial 0u
```

<a name="uo-backnewbieautolootbagserial-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

---

<a name="uo-backnewbieautolootdelay"></a>
## UO.BackNewbieAutoLootDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay)

<a name="uo-backnewbieautolootdelay-signatures"></a>
### C# シグネチャ

```csharp
int UO.BackNewbieAutoLootDelay();
void UO.BackNewbieAutoLootDelay(int value);
```

<a name="uo-backnewbieautolootdelay-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 戦利品取得の遅延.

<a name="uo-backnewbieautolootdelay-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `int` | 戦利品取得の遅延. ミリ秒. 値は 0…10000 に制限されます。 |

パラメーターはありません。 → getter.

<a name="uo-backnewbieautolootdelay-returns"></a>
### 戻り値

`int` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `600`.

<a name="uo-backnewbieautolootdelay-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-backnewbieautolootdelay-behavior"></a>
### 実際の動作

専用のセッションコントローラーが読み込み済みアイテムと有効なルールを調べます。利用可能なコンテナ／死体、または許可した地面取得と適切なバッグが必要です。読み取りで隠れた中身は取得せず、移動結果はサーバーが確定します。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-backnewbieautolootdelay-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
int current = UO.BackNewbieAutoLootDelay();
UO.Print("BackNewbieAutoLootDelay: " + current);
```

```csharp
UO.BackNewbieAutoLootDelay(750);
UO.Print("Applied: " + UO.BackNewbieAutoLootDelay());
```

<a name="uo-backnewbieautolootdelay-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,BackNewbieAutoLootDelay
,BackNewbieAutoLootDelay 750
```

<a name="uo-backnewbieautolootdelay-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootRules](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [UO.BackNewbieAutoLootLists](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists)

---

<a name="uo-backnewbieautolootenabled"></a>
## UO.BackNewbieAutoLootEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled)

<a name="uo-backnewbieautolootenabled-signatures"></a>
### C# シグネチャ

```csharp
bool UO.BackNewbieAutoLootEnabled();
void UO.BackNewbieAutoLootEnabled(bool value);
```

<a name="uo-backnewbieautolootenabled-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 戦利品の自動取得.

<a name="uo-backnewbieautolootenabled-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `bool` | `true` は指定の方針を有効にし、`false` は無効にします。 |

パラメーターはありません。 → getter.

<a name="uo-backnewbieautolootenabled-returns"></a>
### 戻り値

`bool` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `false`.

<a name="uo-backnewbieautolootenabled-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-backnewbieautolootenabled-behavior"></a>
### 実際の動作

専用のセッションコントローラーが読み込み済みアイテムと有効なルールを調べます。利用可能なコンテナ／死体、または許可した地面取得と適切なバッグが必要です。読み取りで隠れた中身は取得せず、移動結果はサーバーが確定します。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`YokoGameplayContexts → BackNewbieAutomationManager.Update`.

<a name="uo-backnewbieautolootenabled-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
bool current = UO.BackNewbieAutoLootEnabled();
UO.Print("BackNewbieAutoLootEnabled: " + current);
```

```csharp
UO.BackNewbieAutoLootRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 } });
UO.BackNewbieAutoLootEnabled(true);
UO.Print("Loot automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-backnewbieautolootenabled-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,BackNewbieAutoLootEnabled
,BackNewbieAutoLootEnabled true
```

<a name="uo-backnewbieautolootenabled-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootDelay](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [UO.BackNewbieAutoLootLists](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists)

---

<a name="uo-backnewbieautolootfromground"></a>
## UO.BackNewbieAutoLootFromGround

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground)

<a name="uo-backnewbieautolootfromground-signatures"></a>
### C# シグネチャ

```csharp
bool UO.BackNewbieAutoLootFromGround();
void UO.BackNewbieAutoLootFromGround(bool value);
```

<a name="uo-backnewbieautolootfromground-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 地面からの取得.

<a name="uo-backnewbieautolootfromground-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `bool` | `true` は指定の方針を有効にし、`false` は無効にします。 |

パラメーターはありません。 → getter.

<a name="uo-backnewbieautolootfromground-returns"></a>
### 戻り値

`bool` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `false`.

<a name="uo-backnewbieautolootfromground-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-backnewbieautolootfromground-behavior"></a>
### 実際の動作

専用のセッションコントローラーが読み込み済みアイテムと有効なルールを調べます。利用可能なコンテナ／死体、または許可した地面取得と適切なバッグが必要です。読み取りで隠れた中身は取得せず、移動結果はサーバーが確定します。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="uo-backnewbieautolootfromground-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
bool current = UO.BackNewbieAutoLootFromGround();
UO.Print("BackNewbieAutoLootFromGround: " + current);
```

```csharp
UO.BackNewbieAutoLootFromGround(true);
UO.BackNewbieAutoLootRange(2);
UO.Print("Ground sources: " + UO.BackNewbieAutoLootFromGround());
```

<a name="uo-backnewbieautolootfromground-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,BackNewbieAutoLootFromGround
,BackNewbieAutoLootFromGround true
```

<a name="uo-backnewbieautolootfromground-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

---

<a name="uo-backnewbieautolootlists"></a>
## UO.BackNewbieAutoLootLists

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists)

<a name="uo-backnewbieautolootlists-signatures"></a>
### C# シグネチャ

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.BackNewbieAutoLootLists();
void UO.BackNewbieAutoLootLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-backnewbieautolootlists-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 戦利品ルールのリスト.

<a name="uo-backnewbieautolootlists-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。 |

パラメーターはありません。 → getter.

<a name="uo-backnewbieautolootlists-returns"></a>
### 戻り値

`GameplayRuleList[]` — C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。

初期値: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-backnewbieautolootlists-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-backnewbieautolootlists-behavior"></a>
### 実際の動作

専用のセッションコントローラーが読み込み済みアイテムと有効なルールを調べます。利用可能なコンテナ／死体、または許可した地面取得と適切なバッグが必要です。読み取りで隠れた中身は取得せず、移動結果はサーバーが確定します。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

GUI エディターで表示中のリストに関係なく、有効なすべてのリスト（`Enabled=true`）のルールを処理します。`default` リストは保持され、参照先がないリストは無効なリストとして復元されます。

<a name="uo-backnewbieautolootlists-fields"></a>
### 要素のフィールド

| C# / JSON | 型 | 意味 |
| --- | --- | --- |
| `Id` / `id` | `string` | リスト ID。初期値は default。 |
| `Name` / `name` | `string` | 表示用ラベル。名前フィルターではありません。 |
| `Enabled` / `enabled` | `bool` | `true` は指定の方針を有効にし、`false` は無効にします。 |


<a name="uo-backnewbieautolootlists-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
foreach (var list in UO.BackNewbieAutoLootLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.BackNewbieAutoLootLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.BackNewbieAutoLootLists().Length);
```

<a name="uo-backnewbieautolootlists-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,BackNewbieAutoLootLists
,BackNewbieAutoLootLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-backnewbieautolootlists-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

---

<a name="uo-backnewbieautolootrange"></a>
## UO.BackNewbieAutoLootRange

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange)

<a name="uo-backnewbieautolootrange-signatures"></a>
### C# シグネチャ

```csharp
int UO.BackNewbieAutoLootRange();
void UO.BackNewbieAutoLootRange(int value);
```

<a name="uo-backnewbieautolootrange-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 取得半径.

<a name="uo-backnewbieautolootrange-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `int` | 取得半径. ワールドのタイル. 値は 0…30 に制限されます。 |

パラメーターはありません。 → getter.

<a name="uo-backnewbieautolootrange-returns"></a>
### 戻り値

`int` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `2`.

<a name="uo-backnewbieautolootrange-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-backnewbieautolootrange-behavior"></a>
### 実際の動作

専用のセッションコントローラーが読み込み済みアイテムと有効なルールを調べます。利用可能なコンテナ／死体、または許可した地面取得と適切なバッグが必要です。読み取りで隠れた中身は取得せず、移動結果はサーバーが確定します。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="uo-backnewbieautolootrange-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
int current = UO.BackNewbieAutoLootRange();
UO.Print("BackNewbieAutoLootRange: " + current);
```

```csharp
UO.BackNewbieAutoLootRange(3);
UO.Print("Applied: " + UO.BackNewbieAutoLootRange());
```

<a name="uo-backnewbieautolootrange-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,BackNewbieAutoLootRange
,BackNewbieAutoLootRange 3
```

<a name="uo-backnewbieautolootrange-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

---

<a name="uo-backnewbieautolootrules"></a>
## UO.BackNewbieAutoLootRules

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

<a name="uo-backnewbieautolootrules-signatures"></a>
### C# シグネチャ

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.BackNewbieAutoLootRules();
void UO.BackNewbieAutoLootRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-backnewbieautolootrules-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 戦利品ルール.

<a name="uo-backnewbieautolootrules-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。 |

パラメーターはありません。 → getter.

<a name="uo-backnewbieautolootrules-returns"></a>
### 戻り値

`GameplayItemRule[]` — C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。

初期値: `[]`.

<a name="uo-backnewbieautolootrules-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-backnewbieautolootrules-behavior"></a>
### 実際の動作

専用のセッションコントローラーが読み込み済みアイテムと有効なルールを調べます。利用可能なコンテナ／死体、または許可した地面取得と適切なバッグが必要です。読み取りで隠れた中身は取得せず、移動結果はサーバーが確定します。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

GUI エディターで表示中のリストに関係なく、有効なすべてのリスト（`Enabled=true`）のルールを処理します。`default` リストは保持され、参照先がないリストは無効なリストとして復元されます。

<a name="uo-backnewbieautolootrules-fields"></a>
### 要素のフィールド

| C# / JSON | 型 | 意味 |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | リスト ID。初期値は default。 |
| `Name` / `name` | `string` | 表示用ラベル。名前フィルターではありません。 |
| `Graphic` / `graphic` | `ushort` | 正確なアイテム graphic/type、0…65535。serial ではありません。 |
| `Hue` / `hue` | `ushort` | AnyHue=false の場合の正確な色、0…65535。 |
| `AnyHue` / `any_hue` | `bool` | true はすべての色を許可します。 |
| `Amount` / `amount` | `ushort` | 0 は利用できるスタック全体、他の値は数量制限です。販売リストでは1つの提示内で同じルールに一致する行を合計します。 |
| `MaxPrice` / `max_price` | `uint` | 販売リストの最大単価。0 は無制限。戦利品取得では使いません。 |
| `MatchName` / `match_name` | `string` | 任意の名前部分文字列。大文字小文字は区別せず、空ならすべての名前に一致。 |
| `Enabled` / `enabled` | `bool` | true かつ所属リストも Enabled=true の場合にだけ適用します。 |


<a name="uo-backnewbieautolootrules-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.BackNewbieAutoLootRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.BackNewbieAutoLootRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 }
});
UO.Print("Rules: " + UO.BackNewbieAutoLootRules().Length);
```

<a name="uo-backnewbieautolootrules-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,BackNewbieAutoLootRules
,BackNewbieAutoLootRules '[{"list_id":"default","name":"Gold","graphic":3821,"hue":0,"any_hue":true,"amount":0,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="uo-backnewbieautolootrules-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootLists](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists)

---

<a name="uo-backnewbieautoselldelay"></a>
## UO.BackNewbieAutoSellDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay)

<a name="uo-backnewbieautoselldelay-signatures"></a>
### C# シグネチャ

```csharp
int UO.BackNewbieAutoSellDelay();
void UO.BackNewbieAutoSellDelay(int value);
```

<a name="uo-backnewbieautoselldelay-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 自動売却の遅延.

<a name="uo-backnewbieautoselldelay-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `int` | 自動売却の遅延. ミリ秒. 値は 0…65535 に制限されます。 |

パラメーターはありません。 → getter.

<a name="uo-backnewbieautoselldelay-returns"></a>
### 戻り値

`int` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `3`.

<a name="uo-backnewbieautoselldelay-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-backnewbieautoselldelay-behavior"></a>
### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-backnewbieautoselldelay-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
int current = UO.BackNewbieAutoSellDelay();
UO.Print("BackNewbieAutoSellDelay: " + current);
```

```csharp
UO.BackNewbieAutoSellDelay(0);
UO.Print("No additional sell delay: " + UO.GetAutoSellDelay());
```

<a name="uo-backnewbieautoselldelay-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,BackNewbieAutoSellDelay
,BackNewbieAutoSellDelay 250
```

<a name="uo-backnewbieautoselldelay-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

---

<a name="uo-backnewbieautosellenabled"></a>
## UO.BackNewbieAutoSellEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled)

<a name="uo-backnewbieautosellenabled-signatures"></a>
### C# シグネチャ

```csharp
bool UO.BackNewbieAutoSellEnabled();
void UO.BackNewbieAutoSellEnabled(bool value);
```

<a name="uo-backnewbieautosellenabled-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 自動売却.

<a name="uo-backnewbieautosellenabled-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `bool` | `true` は指定の方針を有効にし、`false` は無効にします。 |

パラメーターはありません。 → getter.

<a name="uo-backnewbieautosellenabled-returns"></a>
### 戻り値

`bool` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `false`.

<a name="uo-backnewbieautosellenabled-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-backnewbieautosellenabled-behavior"></a>
### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`YokoGameplayContexts → BackNewbieAutomationManager.TryAutoSell`.

<a name="uo-backnewbieautosellenabled-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
bool current = UO.BackNewbieAutoSellEnabled();
UO.Print("BackNewbieAutoSellEnabled: " + current);
```

```csharp
UO.BackNewbieAutoSellRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 } });
UO.BackNewbieAutoSellEnabled(true);
UO.Print("Sell automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-backnewbieautosellenabled-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,BackNewbieAutoSellEnabled
,BackNewbieAutoSellEnabled true
```

<a name="uo-backnewbieautosellenabled-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

---

<a name="uo-backnewbieautoselllists"></a>
## UO.BackNewbieAutoSellLists

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists)

<a name="uo-backnewbieautoselllists-signatures"></a>
### C# シグネチャ

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.BackNewbieAutoSellLists();
void UO.BackNewbieAutoSellLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-backnewbieautoselllists-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 売却ルールのリスト.

<a name="uo-backnewbieautoselllists-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。 |

パラメーターはありません。 → getter.

<a name="uo-backnewbieautoselllists-returns"></a>
### 戻り値

`GameplayRuleList[]` — C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。

初期値: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-backnewbieautoselllists-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-backnewbieautoselllists-behavior"></a>
### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

GUI エディターで表示中のリストに関係なく、有効なすべてのリスト（`Enabled=true`）のルールを処理します。`default` リストは保持され、参照先がないリストは無効なリストとして復元されます。

<a name="uo-backnewbieautoselllists-fields"></a>
### 要素のフィールド

| C# / JSON | 型 | 意味 |
| --- | --- | --- |
| `Id` / `id` | `string` | リスト ID。初期値は default。 |
| `Name` / `name` | `string` | 表示用ラベル。名前フィルターではありません。 |
| `Enabled` / `enabled` | `bool` | `true` は指定の方針を有効にし、`false` は無効にします。 |


<a name="uo-backnewbieautoselllists-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
foreach (var list in UO.BackNewbieAutoSellLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.BackNewbieAutoSellLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.BackNewbieAutoSellLists().Length);
```

<a name="uo-backnewbieautoselllists-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,BackNewbieAutoSellLists
,BackNewbieAutoSellLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-backnewbieautoselllists-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

---

<a name="uo-backnewbieautosellrules"></a>
## UO.BackNewbieAutoSellRules

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules)

<a name="uo-backnewbieautosellrules-signatures"></a>
### C# シグネチャ

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.BackNewbieAutoSellRules();
void UO.BackNewbieAutoSellRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-backnewbieautosellrules-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 売却ルール.

<a name="uo-backnewbieautosellrules-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。 |

パラメーターはありません。 → getter.

<a name="uo-backnewbieautosellrules-returns"></a>
### 戻り値

`GameplayItemRule[]` — C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。

初期値: `[]`.

<a name="uo-backnewbieautosellrules-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-backnewbieautosellrules-behavior"></a>
### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

GUI エディターで表示中のリストに関係なく、有効なすべてのリスト（`Enabled=true`）のルールを処理します。`default` リストは保持され、参照先がないリストは無効なリストとして復元されます。

<a name="uo-backnewbieautosellrules-fields"></a>
### 要素のフィールド

| C# / JSON | 型 | 意味 |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | リスト ID。初期値は default。 |
| `Name` / `name` | `string` | 表示用ラベル。名前フィルターではありません。 |
| `Graphic` / `graphic` | `ushort` | 正確なアイテム graphic/type、0…65535。serial ではありません。 |
| `Hue` / `hue` | `ushort` | AnyHue=false の場合の正確な色、0…65535。 |
| `AnyHue` / `any_hue` | `bool` | true はすべての色を許可します。 |
| `Amount` / `amount` | `ushort` | 0 は利用できるスタック全体、他の値は数量制限です。販売リストでは1つの提示内で同じルールに一致する行を合計します。 |
| `MaxPrice` / `max_price` | `uint` | 販売リストの最大単価。0 は無制限。戦利品取得では使いません。 |
| `MatchName` / `match_name` | `string` | 任意の名前部分文字列。大文字小文字は区別せず、空ならすべての名前に一致。 |
| `Enabled` / `enabled` | `bool` | true かつ所属リストも Enabled=true の場合にだけ適用します。 |


<a name="uo-backnewbieautosellrules-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.BackNewbieAutoSellRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.BackNewbieAutoSellRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 }
});
UO.Print("Rules: " + UO.BackNewbieAutoSellRules().Length);
```

<a name="uo-backnewbieautosellrules-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,BackNewbieAutoSellRules
,BackNewbieAutoSellRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="uo-backnewbieautosellrules-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)
