# UO.Buy

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

現在のプロファイル Bad Newbie のメイン リスト Default の自動購入ルールを作成、更新、または削除します。このコマンドは、NPC 販売者オファーの今後の処理を構成します。彼女自身はbuy/sellを発音せず、ストアを開いたり、取引を確認したりしません。完全な手順: [ストアの掲載情報](Shop-Lists)。

## 正確な構文

```text
UO.Buy(type:Any) -> Unit
UO.Buy(type:Any, color:Any) -> Unit
UO.Buy(type:Any, color:Any, quantity:Any) -> Unit
UO.Buy(type:Any, color:Any, quantity:Any, maxPrice:Any) -> Unit
UO.Buy(type:Any, color:Any, quantity:Any, maxPrice:Any, name:Any) -> Unit
```

## パラメーター

- `type` — Graphic 製品 0..65535: 例: 0x0F7A - Black Pearl、0x0F51 - 短剣。これは、serial ベンダー/アイテムまたは body キャラクターではありません。負の数または 65535 より大きい数は拒否されます。ここで、0xFFFF は特定の graphic であり、すべての製品のマスクではありません。
- `color` — 製品の Hue: 負の数または 0xFFFF - 任意; 0 - 未塗装品のみ。正確な hue には、0..65534 を使用します。この範囲外の色は使用しないでください。正の値は ushort に変換されます。デフォルトは-1。
- `quantity` — スタックの数やバックパック内の望ましいバランスではなく、受け取った 1 店舗あたりのオファーごとの商品の単位数です。ポジは65535限定。 0/negative は、一致ルール type+color を Default から削除します。それは「全量」ではありません。デフォルトは1。
- `maxPrice` — 取引全体ではなく、1 ユニットの最大価格。 0/ネガティブ - 価格上限なし。プラスの制限よりも高価な商品は通過できます。価格はサーバー上で取引または変更されません。デフォルトは0です。
- `name` — PRODUCT 名の部分文字列。大文字と小文字は区別されません。エッジスペースは削除され、空の行 - フィルターはありません。これは販売者の名前や出品の名前ではありません。たとえば、"Black Pearl" は、サーバーがまさにそのような名前を送信したかどうか、店舗の位置のテキストをチェックします。デフォルトは空の文字列です。

## 戻り値

Unit - 値なし。 VAR result = および IF を使用せずに、別の回線として呼び出します。呼び出しの終了は、トランザクションの成功ではなく、セットアップの終了を意味します。プロファイルがない場合、または無効な graphic の場合、ルールは作成されません。誤差の数値結果はありません。実際のトランザクションをバックパックの中身、ゴールド、サーバーの応答で確認します。

## 動作

- Buy は、1 から 5 までの引数を受け入れます。右から color=-1、quantity=1、maxPrice=0、name="" がありません。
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

### 1 ユニットの試薬の購入を準備する

```vb
SUB Main()
    # 標準 type Black Pearl;チームはルールを守ります。
    UO.Buy(0x0F7A)
    # 次に、NPC に移動し、メニュー/音声を通じて Buy を開きます。
    # スクリプトを完了しても、ルールはプロファイルから削除されません。
END SUB
```

**パラメーターと実行の説明:**

- 0x0F7A - ID NPC ではなく、graphic 試薬。数量 - 1;色 - 任意。このフォームでは価格の上限は指定されていません。スクリプト自体は何も言わず、ストアを開きません。このルールは、変更または無効にするまで、後続の文に適用され続けます。

### 1 つの店舗オファー用の試薬供給をセットアップする

```vb
SUB Main()
    # 正確な hue 0、適切な回線の合計で 20 ユニットを制限します。
    UO.Buy(0x0F7A, 0, 20, 5, "Black Pearl")
    # 取引するには、Buy を開きます。次にゴールドとバックパックを確認します。
END SUB
```

**パラメーターと実行の説明:**

- 20 - ストアからの 1 回の応答で最大値であり、「数量を 20 に持ってくる」ではありません。 5 は単位あたりの価格、"Black Pearl" は製品名の部分文字列です。サーバーが試薬を異なる方法で呼び出す場合は、フィルターを変更するか、"" を渡します。物品、資金、サーバーのルールの不足が結果を左右します。

### 残りのリストをリセットせずに、選択したルールを削除します

```vb
SUB DisableReagentRule(itemType)
    # 0 — 任意の hue のマスクを使用して、この type のルールを削除します。
    UO.Buy(itemType, -1, 0)
END SUB

SUB Main()
    DisableReagentRule(0x0F7A) # Black Pearl.
    DisableReagentRule(0x0F84) # Garlic.
END SUB
```

**パラメーターと実行の説明:**

- アシスタントは graphic を受け入れます。 AnyHue を持つルール Default のみが削除されます。個々のルール hue=0 は保持されます。これによって、サーバーに送信済みの取引はキャンセルされません。正確な色を削除するには、ルールを作成したのと同じ hue を渡します。

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-Buy) · [en](API-UO-Buy-en) · [uk](API-UO-Buy-uk) · [de](API-UO-Buy-de) · [fr](API-UO-Buy-fr) · [it](API-UO-Buy-it) · [es](API-UO-Buy-es) · [zh-tw](API-UO-Buy-zh-tw) · [ja](API-UO-Buy-ja) · [ko](API-UO-Buy-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
