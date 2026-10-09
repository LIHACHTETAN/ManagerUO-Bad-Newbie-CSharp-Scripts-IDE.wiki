# UO.EquipT

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

バックパック内で指定された graphic/type のアイテムを検索し、指定されたキャラクター レイヤーに配置しようとします。たとえば、serial を保存せずにダガーを装備できるようになります。チームはキャラクターの体を選択しません。0x0190/0x0191 はここでの武器の適切な例ではありません。

## レイヤー名と番号

|番号 |有効な文字列名 |
| ---: | --- |
| 0 | `Invalid` |
| 1 | `Rhand`、`RightHand`、`OneHanded` |
| 2 | `Lhand`、`LeftHand`、`TwoHanded` |
| 3 | `Shoes` |
| 4 | `Pants` |
| 5 | `Shirt` |
| 6 | `Hat`、`Helmet` |
| 7 | `Gloves` |
| 8 | `Ring` |
| 9 | `Talisman` |
| 10 | `Neck`、`Necklace` |
| 11 | `Hair` |
| 12 | `Waist` |
| 13 | `Torso` |
| 14 | `Brace`、`Bracelet` |
| 15 | `Face` |
| 16 | `Beard` |
| 17 | `Tunic` |
| 18 | `Ear`、`Earrings` |
| 19 | `Arms` |
| 20 | `Cloak` |
| 21 | `Bpack`、`Backpack`、`BackpackLayer` |
| 22 | `Robe` |
| 23 | `Skirt` |
| 24 | `Legs` |
| 25 | `Mount` |
| 26 | `Rstk`、`ShopBuyRestock` |
| 27 | `NRstk`、`ShopBuy` |
| 28 | `Sell`、`ShopSell` |
| 29 | `Bank` |

認識できる名前があれば、そのレイヤーはどんなアイテムでも着用できるわけではありません。 Invalid (0) は拒否されます。マガジン、バンク、ヘア、マウントのレイヤーは通常の武器スロットではありません。アイテムを装備するには、適切なデータ wearable/layer が必要です。

## 正確な構文

```text
UO.EquipT(layer:Any, type:Any) -> Unit
UO.EquipT(layer:Integer, type:Integer) -> Integer
```

## パラメーター

- `layer` — 装備の層。ライン "Rhand" - 右手 (1)、"Lhand" - 左手 (2)。数値も使用できます。認識されたすべての名前がレイヤー テーブルにリストされます。文字列 "1" は数値 1 を置き換えません。不明な文字列名はエラーの原因となります。物自体の実際のレイヤーを選択します。コマンドはその有効なスロットを変更しません。
- `type` — 1 つの graphic アイテム (例: 0x0F51) - 短剣。これは特定の物の serial ではなく、本体 mobile の graphic でもありません。数値または数値 hex 文字列。色が指定されていない場合: 任意の hue が検索されます。検索には、ナップサックのロードされたサブコンテナが再帰的に含まれます。ここでの wildcard のような -1/0xFFFF 検索は、武器の選択には実質的に役に立ちません。レイヤーに一致しない可能性のある最初のものが選択されます。

## 戻り値

結果は引数の型によって異なります。 2 つの正確な Integer (例: 1、0x0F51) は、Equipt フォームを選択し、クライアントが装備アクションを受け入れた場合は Integer 1/TRUE を返し、そうでない場合は 0/FALSE を返します。文字列 layer または type は、一般形式 EquipT を使用し、結果は Unit: 値なし。呼び出しを変数に割り当てません。コマンドの大文字と小文字は形式を変更しません。サーバーの確認を待つフォームはありません。すでに着用しているアイテムはObjAtLayer、GetTypeから確認できます。

## 動作

- 両方の引数が必要です。まず、FindType がバックパック内のアイテムを探し、次に Equip がその適合性をチェックします。検索により、全体的な結果 FindItem/FindCount/GetFoundItems が更新されます。複数の一致がある場合は、検索に適した最初の項目が選択されます。品質、hue、または名前によって個別に選択することはできません。
- クライアントは、wearable フラグ、モノの実際のレイヤー (1..29)、およびそれを解除する機能をチェックします。アイテムをロードする必要があります。サーバーはさらに、着用を許可するかどうかを決定します。受け入れられたローカル要求は成功とは証明されません。
- 項目がない場合、Unit フォームには No item found というメッセージが表示されます。数値形式は 0 を返します。特定のアイテムを色/serialで選択する必要がある場合は、別のFindTypeとEquipを使用してください。 [UO.Equip](API-UO-Equip-ja) は、見つかったアイテムの ID を受け入れます。
- 応答を待っている間は、同時に別のアイテムの転送を開始しないでください。アクションを延々と繰り返すのではなく、レイヤーの変化を確認してください。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. EquipT

一般的な形式では、type を変換し、backpack まで検索し、名前/番号を layer に変換します。

通話は Unit で終了します。結果の bridge.Equip はスクリプトに渡されません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `EquipT`.

#### 2. ExecuteLegacyManualAlias

Integer/Integer フォームは同じ検索を実行し、結果 bridge.Equip を返します。

項目なし - 0;見つかった serial 自体は、このコマンドの結果ではありません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 3. Equip

wearable、アイテムレイヤーを確認し、装備を拾って送ります。

1 は、確認されたサーバー応答ではなく、受け入れられたローカル アクションを意味します。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Equip`.

以下は、待ち時間が制限された完全なカスタム関数です。これはサンプル スクリプトであり、別個の組み込みコマンドではありません。


## 使用例

### レイヤー文字列名でダガーを装備

```vb
SUB Main()
    IF UO.Connected() THEN
        # Rhand - レイヤー 1。 0x0F51 - バックパックの graphic ダガー。
        # 文字列形式は、Unit: call を別の行として返します。
        UO.EquipT("Rhand", 0x0F51)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- Rhand の行は右側のレイヤーを選択します。短剣は荷物を積んだバックパックの中でアクセスできる必要があります。任意の色。引数の数は常に 2 です。

### ハンドル番号フォームの失敗

```vb
SUB Main()
    # 両方の引数 Integer: 結果 1/0 が使用可能です。
    VAR accepted = UO.Equipt(1, 0x0F51)
    IF accepted = FALSE THEN
        UO.Print("Dagger equip request was not accepted")
        RETURN
    END IF
    # サーバーは後で確認を送信する場合があります。
    WAIT(300)
    VAR worn = UO.ObjAtLayer(1)
    IF worn <> 0 AndAlso UO.GetType(worn) = 0x0F51 THEN
        UO.AddObject("equipped_dagger", worn)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 1 - レイヤー、0x0F51 - type。 FALSE は、結果の数値形式についてのみ 0 と同等です。 300 ミリ秒 - 例については少しお待ちください。その後何も表示されないことは、決定的なサーバー障害を証明するものではありません。

### フル機能: 装着して希望の type を待ちます。

```vb
FUNCTION EnsureDagger(timeoutMs)
    VAR worn = UO.ObjAtLayer(1)
    IF worn <> 0 AndAlso UO.GetType(worn) = 0x0F51 THEN
        RETURN TRUE
    END IF
    IF NOT UO.Equipt(1, 0x0F51) THEN
        RETURN FALSE
    END IF
    VAR started = Now()
    WHILE Now() - started < timeoutMs
        WAIT(50)
        worn = UO.ObjAtLayer(1)
        IF worn <> 0 AndAlso UO.GetType(worn) = 0x0F51 THEN
            RETURN TRUE
        END IF
    WEND
    RETURN FALSE
END FUNCTION

SUB Main()
    # timeoutMs=2000 は、最大待機時間をミリ秒単位で設定します。 50 ミリ秒ごとにチェックしても、再装備は送信されません。このカスタム関数の TRUE は、クライアントがレイヤー上で目的の type をすでに認識していることを意味します。これは、Equipt がリクエストを受け入れることを返すよりも強力なチェックです。
    IF UO.Connected() AndAlso NOT EnsureDagger(2000) THEN
        UO.Print("Dagger was not confirmed within the timeout")
    END IF
END SUB
```

**パラメーターと実行の説明:**

- timeoutMs=2000 は、最大待機時間をミリ秒単位で設定します。 50 ミリ秒ごとにチェックしても、再装備は送信されません。このカスタム関数の TRUE は、クライアントがレイヤー上で目的の type をすでに認識していることを意味します。これは、Equipt がリクエストを受け入れることを返すよりも強力なチェックです。

---

[ru](API-UO-EquipT) · [en](API-UO-EquipT-en) · [uk](API-UO-EquipT-uk) · [de](API-UO-EquipT-de) · [fr](API-UO-EquipT-fr) · [it](API-UO-EquipT-it) · [es](API-UO-EquipT-es) · [zh-tw](API-UO-EquipT-zh-tw) · [ja](API-UO-EquipT-ja) · [ko](API-UO-EquipT-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
