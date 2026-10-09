# UO.SetCatchBag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

転送自体で他のコンテナが指定されていない場合、Grab を介して後続の転送の宛先コンテナを指定します。現在のBasic runtimeの設定です。チームは自ら何かを受け取ることはなく、受け取ったアイテムの自動転送にサインアップすることもありません。

## 正確な構文

```text
UO.SetCatchBag() -> Unit
UO.SetCatchBag(container:Any) -> Unit
```

## パラメーター

- `container` — Serial コンテナー、その保存名、"backpack" または "my"。 0 は割り当てをキャンセルします。引数を指定しないと、リセットではなく、最後に適用されたオブジェクトである lastobject が使用されます。名前が正の serial に解決されない場合、割り当ては削除されます。インストール自体は、サーバーの可用性と移行対象のオブジェクトの適合性をチェックしません。

## 戻り値

Unit: 戻り値はありません。 VAR result = UO.SetCatchBag(...)、IF UO.SetCatchBag(...) を使用したり、確認として数値 1 を期待したりすることはできません。実際の移動は、Grab などの別のコマンドによって実行されます。

## 動作

- UO.SetCatchBag() と UO.SetReceivingContainer() は引数なしで異なる形式の値を持ちます。最初のものは lastobject を受け取り、2 つ目はコンテナーをリセットします。
- 明示的なリセット: UO.UnsetCatchBag()、UO.UnsetReceivingContainer() または UO.SetCatchBag(0)。リセット後、Grab はバックパックを別の目的なしに使用します。
- serial がインストールされていても、サーバーがアイテムをそこに配置できることを意味するものではありません。実際の転送時に距離、存在、空き状況が確認されます。
- 通常のクライアント host では、この状態データは manager.GetPersistentState から取得し、同じ世界・プロファイルのスクリプト、チャット、マクロで共有します。単一スクリプト専用ではありません。別プロセスや明示的に独立した InjectionRuntimeState は別状態です。プロファイルの読み込み・消去で置き換わり、保存した serial は現在の世界で確認が必要です。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteLegacyManualAlias

転送自体で他のコンテナが指定されていない場合、Grab を介して後続の転送の宛先コンテナを指定します。現在のBasic runtimeの設定です。チームは自ら何かを受け取ることはなく、受け取ったアイテムの自動転送にサインアップすることもありません。

登録フォーム:
```text
UO.SetCatchBag() -> Unit
UO.SetCatchBag(container:Any) -> Unit
```

UO.SetCatchBag() と UO.SetReceivingContainer() は、引数のない異なる形式の値を持ちます。最初のものは lastobject を受け取り、2 つ目はコンテナーをリセットします。

テストされたフラグメント C#:
```csharp
case "setcatchbag":
                    SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject");
                    break;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

Unit: 戻り値はありません。 VAR result = UO.SetCatchBag(...)、IF UO.SetCatchBag(...) を使用したり、確認として数値 1 を期待したりすることはできません。実際の移動は、Grab などの別のコマンドによって実行されます。


## 使用例

### バックパックを明示的に割り当てる

```vb
# バックパックを明示的に割り当てる
#
# 転送自体に転送がない場合、Grab 経由で後続の転送に宛先コンテナを割り当てます。
# 別のコンテナが指定されています。現在のBasic runtimeの設定です。チーム自体は何も上げない
# また、受け取ったアイテムの自動転送には加入しません。
#
# Unit: 戻り値はありません。 VAR result = UO.SetCatchBag(...)、IF は使用できません。
# UO.SetCatchBag(...) または確認として番号 1 を待ちます。リアルな動き
# 別のコマンド (Grab など) によって実行されます。

SUB Main()
    # 単一パラメータ container は文字列 "backpack" を受け取ります。 Runtime は serial で解決します
    # あなたのバックパック。
    # 呼び出しは Unit を返すため、VAR result なしで別の行に記述されます。メッセージ Print
    # アイテムの転送の確認ではなく、設定について説明します。

    VAR destination = 'backpack'
    UO.SetCatchBag(destination)
    UO.Print('Receiving container: own backpack')
    # その後、Grab を呼び出して必要な項目を取得できます。
    # この設定自体はアイテムを移動しません。
END SUB
```

**パラメーターと実行の説明:**

- 単一パラメータ container は文字列 "backpack" を受け取ります。 Runtime はバックパックの serial でそれを許可します。
- 呼び出しは Unit を返すため、VAR result なしで別の行に記述されます。メッセージ Print は設定について説明するものであり、アイテムの転送を確認するものではありません。

### 最後に使用したコンテナを選択してください

```vb
# 最後に使用したコンテナを選択してください
#
# 転送自体に転送がない場合、Grab 経由で後続の転送に宛先コンテナを割り当てます。
# 別のコンテナが指定されています。現在のBasic runtimeの設定です。チーム自体は何も上げない
# また、受け取ったアイテムの自動転送には加入しません。
#
# Unit: 戻り値はありません。 VAR result = UO.SetCatchBag(...)、IF は使用できません。
# UO.SetCatchBag(...) または確認として番号 1 を待ちます。リアルな動き
# 別のコマンド (Grab など) によって実行されます。

SUB Main()
    # このオーバーロードにはパラメータがありません。内部的な名前は lastobject です。
    # 空の括弧はリセットを意味しません。通常のダブルで適切なコンテナを事前に選択します
    # 実際にキャリーできるバッグの有無は、ゲームの現在の状態によって異なります。

    # 開始する前に、ゲーム内で目的のバッグをダブルクリックします。
    # 最後に使用するオブジェクトはこのバッグです。
    UO.SetCatchBag()
    UO.Print('Destination taken from lastobject')
    # 後続の Grab はこの割り当てを使用します。
END SUB
```

**パラメーターと実行の説明:**

- このオーバーロードにはパラメータがありません。内部的な名前は lastobject です。
- 空の括弧はリセットを意味しません。ダブルクリックするだけで、適切なコンテナを事前に選択できます。実際にキャリーできるバッグは、ゲームの現在の状態によって異なります。

### 特定の serial を設定し、標準の割り当てを返します

```vb
# 特定の serial を設定し、標準の割り当てを返します
#
# 転送自体に転送がない場合、Grab 経由で後続の転送に宛先コンテナを割り当てます。
# 別のコンテナが指定されています。現在のBasic runtimeの設定です。チーム自体は何も上げない
# また、受け取ったアイテムの自動転送には加入しません。
#
# Unit: 戻り値はありません。 VAR result = UO.SetCatchBag(...)、IF は使用できません。
# UO.SetCatchBag(...) または確認として番号 1 を待ちます。リアルな動き
# 別のコマンド (Grab など) によって実行されます。

SUB Main()
    # 最初の呼び出しでは、container=bag に hex 文字列 serial が含まれます。 0x40001234 - 例、必須です
    # 独自の値に置き換えてください。
    # 2 番目の呼び出しでは、container=0 によって割り当てが解除されます。明示的なコンテナのない次の Grab
    # バックパックを使用します。
    # リセットは、意図したキャリー ブロックの後に配置されます。インストールとリセットが戻らない
    # 結果としてオブジェクトが勝手に移動することはありません。

    # おおよその serial を、利用可能なバッグの serial に置き換えます。
    VAR bag = '0x40001234'
    UO.SetCatchBag(bag)
    UO.Print('Configured destination: ' + bag)
    # ここに転送コマンドが送られます。
    UO.SetCatchBag(0)
    UO.Print('Destination reset to the normal backpack fallback')
END SUB
```

**パラメーターと実行の説明:**

- 最初の呼び出しでは、container=bag に hex 文字列 serial が含まれます。 0x40001234 は一例です。独自の値に置き換える必要があります。
- 2 番目の呼び出しでは、container=0 によって割り当てが解除されます。明示的なコンテナのない次の Grab はバックパックを使用します。
- リセットは、意図したキャリー ブロックの後に配置されます。セットとリセットは結果を返さず、項目を独自に移動しません。

---

[ru](API-UO-SetCatchBag) · [en](API-UO-SetCatchBag-en) · [uk](API-UO-SetCatchBag-uk) · [de](API-UO-SetCatchBag-de) · [fr](API-UO-SetCatchBag-fr) · [it](API-UO-SetCatchBag-it) · [es](API-UO-SetCatchBag-es) · [zh-tw](API-UO-SetCatchBag-zh-tw) · [ja](API-UO-SetCatchBag-ja) · [ko](API-UO-SetCatchBag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
