# 購入と売却：ルールの所有者と商人の提示

[Українська](Shop-Lists) · [English](EN-Shop-Lists) · [Русский](RU-Shop-Lists) · [Deutsch](DE-Shop-Lists) · [Français](FR-Shop-Lists) · [Italiano](IT-Shop-Lists) · [Español](ES-Shop-Lists) · [繁體中文](ZH-TW-Shop-Lists) · [日本語](JA-Shop-Lists) · [한국어](KO-Shop-Lists)

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

GUI エディターで表示中のリストに関係なく、有効なすべてのリスト（`Enabled=true`）のルールを処理します。`default` リストは保持され、参照先がないリストは無効なリストとして復元されます。

コントローラーはサーバーから実際に届いた販売リストに数量／価格制限を適用し、購入／売却要求を送ります。読み取りだけでは取引を開きません。遅延は要求後に設定され、Wait ではなく、既存期限も変更しません。 スクリプトの自動処理は実行完了または Stop で終了します。必要な処理中は実行を継続してください。ルール設定後すぐ戻るスクリプトは、バックグラウンドのコントローラーを残しません。

スクリプトの自動処理は実行中に動作し、完了または Stop でそのコントローラーを解除します。例の 5000 は待機ミリ秒数で、この間に対象 NPC の提示を手動で開いてください。ルール設定は取引を開かず、成立も保証しません。

この実行の default リストのルールを作成、更新、削除します。新しいルールは有効ですが、無効なリストを自動で有効にはしません。GUI のプロファイルは変更しません。

-1 または65535はすべての色、0は未染色です。正確な色には0…65534を指定します。

提示1回あたりの正の単位数上限で、最大65535です。0または負数はルールを削除し、型付き DTO の Amount=0とは異なります。バックパックの目標在庫数ではありません。

この所有者の購入／売却ルールを空にして両方の自動処理を無効にします。リスト定義と戦利品ルールは残し、送信済みサーバー要求は取り消しません。

初期値: Buy/Sell `color=-1`, `quantity=1`; Buy `maxPrice=0`, `name=""`.

C# は型付き配列を使います。読み取りは別のコピーを返し、設定は配列全体を置き換えます。戻されたオブジェクトだけを編集しても自動処理は変わりません。チャットではフィールド名が snake_case の JSON を渡します。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

## 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

### 購入ルール

```csharp
UO.BackNewbieAutoBuyRules(Array.Empty<global::ClassicUO.CSharp.GameplayItemRule>());
UO.BackNewbieAutoBuyLists(new[] { new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true } });
UO.Buy(0x0E21, -1, 10, 4, "");
UO.Wait(5000);
```

### 売却ルール

```csharp
UO.BackNewbieAutoSellRules(Array.Empty<global::ClassicUO.CSharp.GameplayItemRule>());
UO.BackNewbieAutoSellLists(new[] { new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true } });
UO.Sell(0x0F51, -1, 3);
UO.Wait(5000);
```

### UO.GetShopList

```csharp
foreach (string row in UO.GetShopList())
    UO.Print(row);
```

[UO.AutoBuy](JA-UO-Topic-shops-vendors#uoautobuy) · [UO.AutoBuyEx](JA-UO-Topic-shops-vendors#uoautobuyex) · [UO.AutoSell](JA-UO-Topic-shops-vendors#uoautosell) · [UO.Buy](JA-UO-Topic-shops-vendors#uobuy) · [UO.Sell](JA-UO-Topic-shops-vendors#uosell) · [UO.ClearShopList](JA-UO-Topic-shops-vendors#uoclearshoplist) · [UO.GetShopList](JA-UO-Topic-shops-vendors#uogetshoplist) · [UO.SendShopReply](JA-UO-Topic-shops-vendors#uosendshopreply)
