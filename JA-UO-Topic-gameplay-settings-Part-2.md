[Українська](UO-Topic-gameplay-settings-Part-2) · [English](EN-UO-Topic-gameplay-settings-Part-2) · [Русский](RU-UO-Topic-gameplay-settings-Part-2) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2) · [Français](FR-UO-Topic-gameplay-settings-Part-2) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2) · [Español](ES-UO-Topic-gameplay-settings-Part-2) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2) · [日本語](JA-UO-Topic-gameplay-settings-Part-2) · [한국어](KO-UO-Topic-gameplay-settings-Part-2)

# 実行状態とゲーム設定 — 2

[Home](JA-Home) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [実行状態とゲーム設定](JA-Script-Gameplay-Settings)

[1](JA-UO-Topic-gameplay-settings) · [2](JA-UO-Topic-gameplay-settings-Part-2) · [3](JA-UO-Topic-gameplay-settings-Part-3)

- [UO.AutoBuyDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) — 自動購入の遅延.
- [UO.AutoBuyEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) — 自動購入.
- [UO.AutoBuyLists](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) — 購入ルールのリスト.
- [UO.AutoBuyRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) — 購入ルール.
- [UO.AutoLootBagSerial](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) — 戦利品の格納バッグ.
- [UO.AutoLootDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) — 戦利品取得の遅延.
- [UO.AutoLootEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) — 戦利品の自動取得.
- [UO.AutoLootFromGround](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) — 地面からの取得.
- [UO.AutoLootLists](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) — 戦利品ルールのリスト.
- [UO.AutoLootRange](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) — 取得半径.
- [UO.AutoLootRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) — 戦利品ルール.
- [UO.AutoSellDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) — 自動売却の遅延.
- [UO.AutoSellEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) — 自動売却.
- [UO.AutoSellLists](JA-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) — 売却ルールのリスト.
- [UO.AutoSellRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) — 売却ルール.

---

<a name="uo-autobuydelay"></a>
## UO.AutoBuyDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay)

<a name="uo-autobuydelay-signatures"></a>
### C# シグネチャ

```csharp
int UO.AutoBuyDelay();
void UO.AutoBuyDelay(int value);
```

<a name="uo-autobuydelay-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 自動購入の遅延.

<a name="uo-autobuydelay-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `int` | 自動購入の遅延. ミリ秒. 値は 0…65535 に制限されます。 |

パラメーターはありません。 → getter.

<a name="uo-autobuydelay-returns"></a>
### 戻り値

`int` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `3`.

<a name="uo-autobuydelay-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-autobuydelay-behavior"></a>
### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-autobuydelay-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
int current = UO.AutoBuyDelay();
UO.Print("AutoBuyDelay: " + current);
```

```csharp
UO.AutoBuyDelay(70000);
UO.Print("Effective buy delay: " + UO.GetAutoBuyDelay());
```

<a name="uo-autobuydelay-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoBuyDelay
,AutoBuyDelay 250
```

<a name="uo-autobuydelay-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [UO.AutoBuyLists](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)

---

<a name="uo-autobuyenabled"></a>
## UO.AutoBuyEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled)

<a name="uo-autobuyenabled-signatures"></a>
### C# シグネチャ

```csharp
bool UO.AutoBuyEnabled();
void UO.AutoBuyEnabled(bool value);
```

<a name="uo-autobuyenabled-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 自動購入.

<a name="uo-autobuyenabled-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `bool` | `true` は指定の方針を有効にし、`false` は無効にします。 |

パラメーターはありません。 → getter.

<a name="uo-autobuyenabled-returns"></a>
### 戻り値

`bool` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `false`.

<a name="uo-autobuyenabled-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-autobuyenabled-behavior"></a>
### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`BadNewbieGameplayContexts → BackNewbieAutomationManager.TryAutoBuy`.

<a name="uo-autobuyenabled-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
bool current = UO.AutoBuyEnabled();
UO.Print("AutoBuyEnabled: " + current);
```

```csharp
UO.AutoBuyRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 } });
UO.AutoBuyEnabled(true);
UO.Print("Buy automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-autobuyenabled-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoBuyEnabled
,AutoBuyEnabled true
```

<a name="uo-autobuyenabled-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoBuyDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [UO.AutoBuyLists](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)

---

<a name="uo-autobuylists"></a>
## UO.AutoBuyLists

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)

<a name="uo-autobuylists-signatures"></a>
### C# シグネチャ

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.AutoBuyLists();
void UO.AutoBuyLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-autobuylists-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 購入ルールのリスト.

<a name="uo-autobuylists-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。 |

パラメーターはありません。 → getter.

<a name="uo-autobuylists-returns"></a>
### 戻り値

`GameplayRuleList[]` — C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。

初期値: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-autobuylists-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-autobuylists-behavior"></a>
### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

GUI エディターで表示中のリストに関係なく、有効なすべてのリスト（`Enabled=true`）のルールを処理します。`default` リストは保持され、参照先がないリストは無効なリストとして復元されます。

<a name="uo-autobuylists-fields"></a>
### 要素のフィールド

| C# / JSON | 型 | 意味 |
| --- | --- | --- |
| `Id` / `id` | `string` | リスト ID。初期値は default。 |
| `Name` / `name` | `string` | 表示用ラベル。名前フィルターではありません。 |
| `Enabled` / `enabled` | `bool` | `true` は指定の方針を有効にし、`false` は無効にします。 |


<a name="uo-autobuylists-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
foreach (var list in UO.AutoBuyLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.AutoBuyLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.AutoBuyLists().Length);
```

<a name="uo-autobuylists-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoBuyLists
,AutoBuyLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-autobuylists-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)

---

<a name="uo-autobuyrules"></a>
## UO.AutoBuyRules

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)

<a name="uo-autobuyrules-signatures"></a>
### C# シグネチャ

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.AutoBuyRules();
void UO.AutoBuyRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-autobuyrules-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 購入ルール.

<a name="uo-autobuyrules-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。 |

パラメーターはありません。 → getter.

<a name="uo-autobuyrules-returns"></a>
### 戻り値

`GameplayItemRule[]` — C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。

初期値: `[]`.

<a name="uo-autobuyrules-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-autobuyrules-behavior"></a>
### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

GUI エディターで表示中のリストに関係なく、有効なすべてのリスト（`Enabled=true`）のルールを処理します。`default` リストは保持され、参照先がないリストは無効なリストとして復元されます。

<a name="uo-autobuyrules-fields"></a>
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


<a name="uo-autobuyrules-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.AutoBuyRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.AutoBuyRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 }
});
UO.Print("Rules: " + UO.AutoBuyRules().Length);
```

<a name="uo-autobuyrules-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoBuyRules
,AutoBuyRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":4,"match_name":"","enabled":true}]'
```

<a name="uo-autobuyrules-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyLists](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)

---

<a name="uo-autolootbagserial"></a>
## UO.AutoLootBagSerial

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial)

<a name="uo-autolootbagserial-signatures"></a>
### C# シグネチャ

```csharp
uint UO.AutoLootBagSerial();
void UO.AutoLootBagSerial(uint value);
```

<a name="uo-autolootbagserial-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 戦利品の格納バッグ.

<a name="uo-autolootbagserial-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `uint` | 読み込まれたコンテナの serial。`0` は現在のバックパックです。不明または不適切なバッグを指定しても利用可能にはなりません。 |

パラメーターはありません。 → getter.

<a name="uo-autolootbagserial-returns"></a>
### 戻り値

`uint` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `0`.

<a name="uo-autolootbagserial-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-autolootbagserial-behavior"></a>
### 実際の動作

専用のセッションコントローラーが読み込み済みアイテムと有効なルールを調べます。利用可能なコンテナ／死体、または許可した地面取得と適切なバッグが必要です。読み取りで隠れた中身は取得せず、移動結果はサーバーが確定します。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`BackNewbieAutomationManager.ResolveLootBag → script pickup/drop request`.

<a name="uo-autolootbagserial-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
uint current = UO.AutoLootBagSerial();
UO.Print("AutoLootBagSerial: " + current);
```

```csharp
UO.AutoLootBagSerial(0u);
uint configuredBag = UO.AutoLootBagSerial();
UO.Print(configuredBag == 0 ? "Destination: current backpack" : "Bag: 0x" + configuredBag.ToString("X8"));
```

<a name="uo-autolootbagserial-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoLootBagSerial
,AutoLootBagSerial 0u
```

<a name="uo-autolootbagserial-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoLootEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)

---

<a name="uo-autolootdelay"></a>
## UO.AutoLootDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay)

<a name="uo-autolootdelay-signatures"></a>
### C# シグネチャ

```csharp
int UO.AutoLootDelay();
void UO.AutoLootDelay(int value);
```

<a name="uo-autolootdelay-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 戦利品取得の遅延.

<a name="uo-autolootdelay-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `int` | 戦利品取得の遅延. ミリ秒. 値は 0…10000 に制限されます。 |

パラメーターはありません。 → getter.

<a name="uo-autolootdelay-returns"></a>
### 戻り値

`int` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `600`.

<a name="uo-autolootdelay-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-autolootdelay-behavior"></a>
### 実際の動作

専用のセッションコントローラーが読み込み済みアイテムと有効なルールを調べます。利用可能なコンテナ／死体、または許可した地面取得と適切なバッグが必要です。読み取りで隠れた中身は取得せず、移動結果はサーバーが確定します。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-autolootdelay-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
int current = UO.AutoLootDelay();
UO.Print("AutoLootDelay: " + current);
```

```csharp
UO.AutoLootDelay(750);
UO.Print("Applied: " + UO.AutoLootDelay());
```

<a name="uo-autolootdelay-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoLootDelay
,AutoLootDelay 750
```

<a name="uo-autolootdelay-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoLootEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [UO.AutoLootLists](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)

---

<a name="uo-autolootenabled"></a>
## UO.AutoLootEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled)

<a name="uo-autolootenabled-signatures"></a>
### C# シグネチャ

```csharp
bool UO.AutoLootEnabled();
void UO.AutoLootEnabled(bool value);
```

<a name="uo-autolootenabled-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 戦利品の自動取得.

<a name="uo-autolootenabled-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `bool` | `true` は指定の方針を有効にし、`false` は無効にします。 |

パラメーターはありません。 → getter.

<a name="uo-autolootenabled-returns"></a>
### 戻り値

`bool` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `false`.

<a name="uo-autolootenabled-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-autolootenabled-behavior"></a>
### 実際の動作

専用のセッションコントローラーが読み込み済みアイテムと有効なルールを調べます。利用可能なコンテナ／死体、または許可した地面取得と適切なバッグが必要です。読み取りで隠れた中身は取得せず、移動結果はサーバーが確定します。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`BadNewbieGameplayContexts → BackNewbieAutomationManager.Update`.

<a name="uo-autolootenabled-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
bool current = UO.AutoLootEnabled();
UO.Print("AutoLootEnabled: " + current);
```

```csharp
UO.AutoLootRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 } });
UO.AutoLootEnabled(true);
UO.Print("Loot automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-autolootenabled-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoLootEnabled
,AutoLootEnabled true
```

<a name="uo-autolootenabled-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoLootDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [UO.AutoLootLists](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)

---

<a name="uo-autolootfromground"></a>
## UO.AutoLootFromGround

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground)

<a name="uo-autolootfromground-signatures"></a>
### C# シグネチャ

```csharp
bool UO.AutoLootFromGround();
void UO.AutoLootFromGround(bool value);
```

<a name="uo-autolootfromground-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 地面からの取得.

<a name="uo-autolootfromground-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `bool` | `true` は指定の方針を有効にし、`false` は無効にします。 |

パラメーターはありません。 → getter.

<a name="uo-autolootfromground-returns"></a>
### 戻り値

`bool` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `false`.

<a name="uo-autolootfromground-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-autolootfromground-behavior"></a>
### 実際の動作

専用のセッションコントローラーが読み込み済みアイテムと有効なルールを調べます。利用可能なコンテナ／死体、または許可した地面取得と適切なバッグが必要です。読み取りで隠れた中身は取得せず、移動結果はサーバーが確定します。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="uo-autolootfromground-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
bool current = UO.AutoLootFromGround();
UO.Print("AutoLootFromGround: " + current);
```

```csharp
UO.AutoLootFromGround(true);
UO.AutoLootRange(2);
UO.Print("Ground sources: " + UO.AutoLootFromGround());
```

<a name="uo-autolootfromground-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoLootFromGround
,AutoLootFromGround true
```

<a name="uo-autolootfromground-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoLootEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)

---

<a name="uo-autolootlists"></a>
## UO.AutoLootLists

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)

<a name="uo-autolootlists-signatures"></a>
### C# シグネチャ

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.AutoLootLists();
void UO.AutoLootLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-autolootlists-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 戦利品ルールのリスト.

<a name="uo-autolootlists-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。 |

パラメーターはありません。 → getter.

<a name="uo-autolootlists-returns"></a>
### 戻り値

`GameplayRuleList[]` — C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。

初期値: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-autolootlists-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-autolootlists-behavior"></a>
### 実際の動作

専用のセッションコントローラーが読み込み済みアイテムと有効なルールを調べます。利用可能なコンテナ／死体、または許可した地面取得と適切なバッグが必要です。読み取りで隠れた中身は取得せず、移動結果はサーバーが確定します。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

GUI エディターで表示中のリストに関係なく、有効なすべてのリスト（`Enabled=true`）のルールを処理します。`default` リストは保持され、参照先がないリストは無効なリストとして復元されます。

<a name="uo-autolootlists-fields"></a>
### 要素のフィールド

| C# / JSON | 型 | 意味 |
| --- | --- | --- |
| `Id` / `id` | `string` | リスト ID。初期値は default。 |
| `Name` / `name` | `string` | 表示用ラベル。名前フィルターではありません。 |
| `Enabled` / `enabled` | `bool` | `true` は指定の方針を有効にし、`false` は無効にします。 |


<a name="uo-autolootlists-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
foreach (var list in UO.AutoLootLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.AutoLootLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.AutoLootLists().Length);
```

<a name="uo-autolootlists-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoLootLists
,AutoLootLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-autolootlists-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoLootEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)

---

<a name="uo-autolootrange"></a>
## UO.AutoLootRange

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootrange)

<a name="uo-autolootrange-signatures"></a>
### C# シグネチャ

```csharp
int UO.AutoLootRange();
void UO.AutoLootRange(int value);
```

<a name="uo-autolootrange-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 取得半径.

<a name="uo-autolootrange-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `int` | 取得半径. ワールドのタイル. 値は 0…30 に制限されます。 |

パラメーターはありません。 → getter.

<a name="uo-autolootrange-returns"></a>
### 戻り値

`int` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `2`.

<a name="uo-autolootrange-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-autolootrange-behavior"></a>
### 実際の動作

専用のセッションコントローラーが読み込み済みアイテムと有効なルールを調べます。利用可能なコンテナ／死体、または許可した地面取得と適切なバッグが必要です。読み取りで隠れた中身は取得せず、移動結果はサーバーが確定します。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="uo-autolootrange-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
int current = UO.AutoLootRange();
UO.Print("AutoLootRange: " + current);
```

```csharp
UO.AutoLootRange(3);
UO.Print("Applied: " + UO.AutoLootRange());
```

<a name="uo-autolootrange-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoLootRange
,AutoLootRange 3
```

<a name="uo-autolootrange-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoLootEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)

---

<a name="uo-autolootrules"></a>
## UO.AutoLootRules

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)

<a name="uo-autolootrules-signatures"></a>
### C# シグネチャ

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.AutoLootRules();
void UO.AutoLootRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-autolootrules-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 戦利品ルール.

<a name="uo-autolootrules-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。 |

パラメーターはありません。 → getter.

<a name="uo-autolootrules-returns"></a>
### 戻り値

`GameplayItemRule[]` — C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。

初期値: `[]`.

<a name="uo-autolootrules-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-autolootrules-behavior"></a>
### 実際の動作

専用のセッションコントローラーが読み込み済みアイテムと有効なルールを調べます。利用可能なコンテナ／死体、または許可した地面取得と適切なバッグが必要です。読み取りで隠れた中身は取得せず、移動結果はサーバーが確定します。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

GUI エディターで表示中のリストに関係なく、有効なすべてのリスト（`Enabled=true`）のルールを処理します。`default` リストは保持され、参照先がないリストは無効なリストとして復元されます。

<a name="uo-autolootrules-fields"></a>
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


<a name="uo-autolootrules-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.AutoLootRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.AutoLootRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 }
});
UO.Print("Rules: " + UO.AutoLootRules().Length);
```

<a name="uo-autolootrules-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoLootRules
,AutoLootRules '[{"list_id":"default","name":"Gold","graphic":3821,"hue":0,"any_hue":true,"amount":0,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="uo-autolootrules-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoLootEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootLists](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)

---

<a name="uo-autoselldelay"></a>
## UO.AutoSellDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay)

<a name="uo-autoselldelay-signatures"></a>
### C# シグネチャ

```csharp
int UO.AutoSellDelay();
void UO.AutoSellDelay(int value);
```

<a name="uo-autoselldelay-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 自動売却の遅延.

<a name="uo-autoselldelay-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `int` | 自動売却の遅延. ミリ秒. 値は 0…65535 に制限されます。 |

パラメーターはありません。 → getter.

<a name="uo-autoselldelay-returns"></a>
### 戻り値

`int` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `3`.

<a name="uo-autoselldelay-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-autoselldelay-behavior"></a>
### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-autoselldelay-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
int current = UO.AutoSellDelay();
UO.Print("AutoSellDelay: " + current);
```

```csharp
UO.AutoSellDelay(0);
UO.Print("No additional sell delay: " + UO.GetAutoSellDelay());
```

<a name="uo-autoselldelay-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoSellDelay
,AutoSellDelay 250
```

<a name="uo-autoselldelay-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)

---

<a name="uo-autosellenabled"></a>
## UO.AutoSellEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled)

<a name="uo-autosellenabled-signatures"></a>
### C# シグネチャ

```csharp
bool UO.AutoSellEnabled();
void UO.AutoSellEnabled(bool value);
```

<a name="uo-autosellenabled-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 自動売却.

<a name="uo-autosellenabled-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `bool` | `true` は指定の方針を有効にし、`false` は無効にします。 |

パラメーターはありません。 → getter.

<a name="uo-autosellenabled-returns"></a>
### 戻り値

`bool` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `false`.

<a name="uo-autosellenabled-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-autosellenabled-behavior"></a>
### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`BadNewbieGameplayContexts → BackNewbieAutomationManager.TryAutoSell`.

<a name="uo-autosellenabled-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
bool current = UO.AutoSellEnabled();
UO.Print("AutoSellEnabled: " + current);
```

```csharp
UO.AutoSellRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 } });
UO.AutoSellEnabled(true);
UO.Print("Sell automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-autosellenabled-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoSellEnabled
,AutoSellEnabled true
```

<a name="uo-autosellenabled-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)

---

<a name="uo-autoselllists"></a>
## UO.AutoSellLists

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autoselllists)

<a name="uo-autoselllists-signatures"></a>
### C# シグネチャ

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.AutoSellLists();
void UO.AutoSellLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-autoselllists-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 売却ルールのリスト.

<a name="uo-autoselllists-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。 |

パラメーターはありません。 → getter.

<a name="uo-autoselllists-returns"></a>
### 戻り値

`GameplayRuleList[]` — C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。

初期値: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-autoselllists-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-autoselllists-behavior"></a>
### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

GUI エディターで表示中のリストに関係なく、有効なすべてのリスト（`Enabled=true`）のルールを処理します。`default` リストは保持され、参照先がないリストは無効なリストとして復元されます。

<a name="uo-autoselllists-fields"></a>
### 要素のフィールド

| C# / JSON | 型 | 意味 |
| --- | --- | --- |
| `Id` / `id` | `string` | リスト ID。初期値は default。 |
| `Name` / `name` | `string` | 表示用ラベル。名前フィルターではありません。 |
| `Enabled` / `enabled` | `bool` | `true` は指定の方針を有効にし、`false` は無効にします。 |


<a name="uo-autoselllists-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
foreach (var list in UO.AutoSellLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.AutoSellLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.AutoSellLists().Length);
```

<a name="uo-autoselllists-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoSellLists
,AutoSellLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-autoselllists-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)

---

<a name="uo-autosellrules"></a>
## UO.AutoSellRules

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autosellrules)

<a name="uo-autosellrules-signatures"></a>
### C# シグネチャ

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.AutoSellRules();
void UO.AutoSellRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-autosellrules-purpose"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 売却ルール.

<a name="uo-autosellrules-parameters"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。 |

パラメーターはありません。 → getter.

<a name="uo-autosellrules-returns"></a>
### 戻り値

`GameplayItemRule[]` — C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。

初期値: `[]`.

<a name="uo-autosellrules-ownership"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="uo-autosellrules-behavior"></a>
### 実際の動作

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

GUI エディターで表示中のリストに関係なく、有効なすべてのリスト（`Enabled=true`）のルールを処理します。`default` リストは保持され、参照先がないリストは無効なリストとして復元されます。

<a name="uo-autosellrules-fields"></a>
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


<a name="uo-autosellrules-examples"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.AutoSellRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.AutoSellRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 }
});
UO.Print("Rules: " + UO.AutoSellRules().Length);
```

<a name="uo-autosellrules-chat"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AutoSellRules
,AutoSellRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="uo-autosellrules-related"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)
