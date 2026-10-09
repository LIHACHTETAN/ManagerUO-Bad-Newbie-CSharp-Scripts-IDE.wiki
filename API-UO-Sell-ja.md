# UO.Sell

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

現在のプロファイル Bad Newbie のメイン リスト Default の自動販売ルールを作成、更新、または削除します。このコマンドは、NPC 販売者オファーの今後の処理を構成します。彼女自身はbuy/sellを発音せず、ストアを開いたり、取引を確認したりしません。完全な手順: [ストアの掲載情報](Shop-Lists)。

## 正確な構文

```text
UO.Sell(type:Any) -> Unit
UO.Sell(type:Any, color:Any) -> Unit
UO.Sell(type:Any, color:Any, quantity:Any) -> Unit
```

## パラメーター

- `type` — Graphic 製品 0..65535: 例: 0x0F7A - Black Pearl、0x0F51 - 短剣。これは、serial ベンダー/アイテムまたは body キャラクターではありません。負の数または 65535 より大きい数は拒否されます。ここで、0xFFFF は特定の graphic であり、すべての製品のマスクではありません。
- `color` — 製品の Hue: 負の数または 0xFFFF - 任意; 0 - 未塗装品のみ。正確な hue には、0..65534 を使用します。この範囲外の色は使用しないでください。正の値は ushort に変換されます。デフォルトは-1。
- `quantity` — スタックの数やバックパック内の望ましいバランスではなく、受け取った 1 店舗あたりのオファーごとの商品の単位数です。ポジは65535限定。 0/negative は、一致ルール type+color を Default から削除します。それは「全量」ではありません。デフォルトは1。

## 戻り値

Unit - 値なし。 VAR result = および IF を使用せずに、別の回線として呼び出します。呼び出しの終了は、トランザクションの成功ではなく、セットアップの終了を意味します。プロファイルがない場合、または無効な graphic の場合、ルールは作成されません。誤差の数値結果はありません。実際のトランザクションをバックパックの中身、ゴールド、サーバーの応答で確認します。

## 動作

- Sell は、1 から 3 までの引数を受け入れます。右から color=-1、quantity=1 がありません。
- ルールキーは graphic で、Default のマスクは hue です。呼び出しを繰り返すと、このルールの数量およびその他のフィールドが置き換えられます。前の制限に加えて別の制限が追加されることはありません。価格/名前を指定しないと、これらのフィールドに対する以前の制限が削除されます。
- 新しい/更新されたルール Enabled=true。一般的な売買スイッチはルールの存在に基づいて設定され、プロファイルが保存されます。無効化された Default リスト自体は自動的にオンになりません。設定で一般モードとリストの両方を有効にする必要があります。他の名前付きリストは変更されません。
- 商品リストが到着すると処理が始まります。この制限は、1 つのルールに一致する行の合計で消費されます。各位置について、最初に一致する有効なルールが使用されます。ルールが有効な間、ストアを再開すると、新しいオファーと新しい制限が提供されます。
- Full と Bad Newbie で動作します。 Classic では、この自動化は無効になっています。名前 NPC または保存されたリストの名前をパラメーターに代入しないでください。 [AutoBuyEx](API-UO-AutoBuyEx-ja) は、購入時に価格/名前フィルターを追加します。 [ClearShopList](API-UO-ClearShopList-ja) は両方のオートメーションを完全にリセットします。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. ExecuteLegacyManualAlias

位置引数を読み取り、SetAutoBuyRule または SetAutoSellRule に渡します。

スクリプトは Unit を返します。言葉や期待が呼び起こされない。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. SetAutoShopRule

一致するルール Default を検索し、更新/削除し、プロファイルを保存します。

量 <=0 削除、>0 ルールが含まれます。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SetAutoShopRule`.

#### 3. SelectVendorItems

その後、NPC から受信した文字列を、ルールごとの合計制限に対して有効なルールと照合します。

serial と要求する数量を選択します。トランザクションの結果はサーバーによって決定されます。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BackNewbieAutomationManager.cs`; функция `SelectVendorItems`.

セットアップとその後のトランザクションは別の段階です。以下のスクリプトは、ダミーの結果 Buy/Sell を待ちません。


## 使用例

### ダガー1本の販売を許可する

```vb
SUB Main()
    # 電源を入れる前に製品を確認してください。ルールはプロファイルに保存されます。
    UO.Sell(0x0F51)
    # このアイテムを購入している NPC から Sell を開きます。
END SUB
```

**パラメーターと実行の説明:**

- 0x0F51 - graphic ダガー、hue、1 - オファーごとに 1 つ。チームは特定の serial を選択せず​​、アイテムの有用性や価値をテストしません。アイテムの正確な type/color を選択してください。

### 特定の色のローブのみを販売する

```vb
SUB Main()
    # Graphic ローブ、正確な hue 0x0044、オファーごとに最大 5 ユニット。
    UO.Sell(0x1F03, 0x0044, 5)
    # Sell を開きます。別の hue のローブはこのルールに当てはまりません。
END SUB
```

**パラメーターと実行の説明:**

- 0x1F03 は標準 graphic ローブの例であり、0x0044 は hue の例です。両方を製品と交換してください。 5 - 価格ではなく単位。最低価格および名前パラメータ Sell/AutoSell は受け入れられません。サーバーは販売オファーに商品を含める必要があります。

### NPC に行く前に 2 種類の販売を無効にしてください

```vb
SUB RemoveSaleRule(itemType, hue)
    # カウントが 0 の場合は、一致するルールが正確に削除されます。
    UO.Sell(itemType, hue, 0)
END SUB

SUB Main()
    RemoveSaleRule(0x0F51, -1)     # hue のダガー。
    RemoveSaleRule(0x1F03, 0x0044) # ローブの指定色のみとなります。
END SUB
```

**パラメーターと実行の説明:**

- プロシージャ名は任意です。 itemType と hue はそのパラメータです。他のルール、購入、およびカスタムの名前付きリストは保持されます。別の有効なリストでもこれらのアイテムを販売している場合は、設定を通じてそのリスト内の対応するルールを無効にします。

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-Sell) · [en](API-UO-Sell-en) · [uk](API-UO-Sell-uk) · [de](API-UO-Sell-de) · [fr](API-UO-Sell-fr) · [it](API-UO-Sell-it) · [es](API-UO-Sell-es) · [zh-tw](API-UO-Sell-zh-tw) · [ja](API-UO-Sell-ja) · [ko](API-UO-Sell-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
