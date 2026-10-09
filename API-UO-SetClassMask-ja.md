# UO.SetClassMask

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

classMask のカスタム機器クラスを作成または UO.AttackNearest に置き換えます。名前と graphic/type のものを選択します。組み込みの役職は必要ありません。

## 正確な構文

```text
UO.SetClassMask(name:Any, required:Any) -> Integer
UO.SetClassMask(name:Any, required:Any, forbidden:Any) -> Integer
```

## パラメーター

- `name` — 自分の名前を含む空でない文字列 (例: "DTMH"、「my_group", "archer_with_shield」)。大文字と小文字は重要ではありません。端の周囲のスペースは削除されます。 | 、;禁止: これらは優先順位の区切り文字です。 any/all/-1 は、フィルターを無効にするために予約されています。
- `required` — 1 つの type、代替のフラット配列または必須グループの配列。各グループは type またはフラット配列です。各グループから少なくとも 1 つは必要です。空の必須グループは許可されません。各 type は、Integer/数値/hex 文字列 1..65534 です。グループの配列よりも深くネストすることはできません。これは graphic のものであり、serial や body のキャラクターではありません。
- `forbidden` — オプションの type または不正な型のフラット配列。デフォルトでは、禁止されている項目はありません。空の配列も許可されます。そのようなアイテムを着用している場合はルールに適合しません。同じ境界 1..65534; -1/any はここでは受け付けられません。必須グループに代わるすべての選択肢を完全に禁止することは不可能です。

## 戻り値

Integer 1 - ルールはチェックされ、記録されました。無効なタイプ/名前/空の必須グループ/不一致により、TRY/CATCH によって捕捉される可能性のあるスクリプト エラーが発生します。以前のルールが残ります。 serial または見つかった文字を返さず、攻撃を開始しません。

## 動作

- この名前はカスタム ラベルであり、サーバーの職業ではありません。ルールには、DTMH、my_group、またはその他の単語を付けることができます。エンジンはキャラクター名によってサーバー上のスキル/クラスを決定しません。
- required では、1 つの type またはフラット配列はリストの少なくとも 1 つを意味します。グループの配列は、各グループから少なくとも 1 つのものが必要であることを意味します。たとえば、[革、杖] には革と杖が必要です。これは代替案のセットであり、リストされているワードローブ全体を着用する必要があるわけではありません。
- forbidden から装備されているアイテムは、たとえ required が完了していても、このルールからそのキャラクターを除外します。レザーと禁止の chain はレザー ルールを通過しません。他のルールも引き続きテストされます。
- バックパック 21 を除き、レイヤー 1..24 に着用されているロード済みアイテムのみが考慮されます。バックパック/チェスト、マウント 25、ストア 26..28、バンク 29 の内容は衣類とみなされません。 graphic/type を比較します。 serial、名前、および hue のものはここでは使用されません。
- 適切な機器がロードされていないと、リストは一致しません。サーバーが機器をまだ送信していない場合、ローカル データに禁止項目が存在しないことは、サーバー上に禁止項目が存在しないことを証明するものではありません。クライアントは隠されたデータを推測しません。
- ルールは、その関数と Include を含む 1 つの runtime スクリプトに属します。他の独立した起動には転送されず、プロファイルにも保存されません。再起動する場合は、一般的な設定手順などで再定義してください。 SetClassMask を繰り返すと、新しいデータが完全に検証された後にのみ、ルールが同じ名前で置き換えられます。
- 配列は登録時にコピーされます。元の配列を変更してもルールは変更されません。SetClassMask を繰り返します。複数の一致ルールは、classMask の名前の順序によって解決されます。標準のサーバー服装テーブルはありません。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. ReadClassName

名前と予約された区切り文字をチェックします。

固定された職業の辞書はありません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `ReadClassName`.

#### 2. ReadEquipmentGroup

タイプをチェックし、個別のセット graphic を作成します。

スクリプト配列は、呼び出された後にルールを変更しません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `ReadEquipmentGroup`.

#### 3. SetClassMask

不整合をチェックし、辞書ロックの下でルールをアトミックに置き換えます。

1 を返します。エラーが発生した場合、代替品はありません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `SetClassMask`.

ルールは、ネットワーク パケットや記録プロファイル設定なしで、InjectionApiUO インスタンスに保存されます。


## 使用例

### DTMH: chain を使用しない自分のスキン

```vb
FUNCTION Gear(ParamArray values())
    # ゲーム内で検索せずに、渡された値の配列を返します。
    RETURN values
END FUNCTION

SUB Main()
    VAR myLeather = Gear(0x13C4, 0x13C7)
    VAR forbiddenChain = Gear(0x13BF, 0x13C0)
    # リストされている革製品のいずれか 1 つ。禁止の対象となるchainは1つもありません。
    UO.SetClassMask("DTMH", myLeather, forbiddenChain)
    VAR enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "DTMH", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("leather_enemy", enemy)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- DTMH - あなたの名前だけ。 myLeather/forbiddenChain の値は例です。サーバーの実際の graphic に置き換え/補足してください。フラット リストとは、完全なセットではなく、OR を意味します。

### 名前、持ち物、攻撃順序

```vb
FUNCTION Gear(ParamArray values())
    # ゲーム内で検索せずに、渡された値の配列を返します。
    RETURN values
END FUNCTION

SUB Main()
    # およそ graphic/type。 Info/GetTypeを使用してアイテムを確認してください。
    # リストには許可するタイプのみが含まれており、これらは serial 項目ではありません。
    VAR leather = Gear(0x13C4, 0x13C7)
    VAR staves = Gear(0x0DF0, 0x0E81)
    VAR chain = Gear(0x13BF, 0x13C0)
    VAR plate = Gear(0x1415, 0x1411)
    VAR bows = Gear(0x13B2, 0x0F50)
    # DTMH: leather から 1 つのアイテムと staves から 1 つのアイテム。 chainは禁止されています。
    UO.SetClassMask("DTMH", Gear(leather, staves), chain)
    # ハンター: bows から 1 つのアイテム。その他のことは制限しません。
    UO.SetClassMask("охотник", bows)
    # 重い: 少なくとも 1 つの記載されているプレートの物。
    UO.SetClassMask("тяжёлый", plate)

    VAR notoriety = "5|6"     # Enemy または Murderer。
    VAR distance = 12         # 最大 12 セル (X/Y を含む)。
    VAR body = -1             # human だけでなく、あらゆるボディ。
    VAR maxZ = 8              # 高さの差は 8 単位 Z を超えません。
    VAR nearest = true        # 最も近い INSIDE の最初に利用可能なクラス。
    VAR color = -1            # hue のボディ、hue の服はフィルタリングされません。
    VAR classMask = "DTMH|тяжёлый|охотник"
    VAR aliveOnly = true      # 死んだmobilesを排除しました。
    VAR visibleOnly = true    # クライアントに表示されます。これはCheckLOSではありません。
    VAR enemy = UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly, visibleOnly)
    IF enemy = 0 THEN
        UO.Print("No matching enemy; no attack sent")
        RETURN
    END IF
    # AttackNearest はすでにターゲットを攻撃ハンドラーに送信しています。 2 番目の Attack は必要ありません。
    UO.AddObject("selected_enemy", enemy)
END SUB
```

**パラメーターと実行の説明:**

- DTMH が最初に選択されます。適切なDTMHがない場合のみ - 重い、その後ハンター。 10 セル上の DTMH は、2 セル上のヘビーよりも優先されます。順序を逆にするには、classMask の行を変更します。 2 つの DTMH のうち、最も近いものが選択されます。
- Gear は、完全に縮小されたユーザー機能 BASIC であり、別個のコマンド UO ではありません。 Gear(leather, staves) の 2 つの配列は、2 つの必要なグループを形成します。 leather にタイプを追加すると、選択肢が広がります。革製品を2つ着用する必要はありません。

### DIM を介した必要なタイプの完全なセット

```vb
SUB Main()
    # 2 つの異なるグループ: リストされている両方のタイプを着用する必要があります。
    DIM required[1]
    DIM torso[0]
    DIM weapon[0]
    torso[0] = 0x13C4
    weapon[0] = 0x0DF0
    required[0] = torso
    required[1] = weapon
    UO.SetClassMask("мой_комплект", required)
    # バックパックの中のものは適切ではありません。 Hue のことは考慮されていません。
    VAR enemy = UO.AttackNearest(5, 6, -1, 4, true, -1, "мой_комплект", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("outfit_enemy", enemy)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- DIM required[1] は、インデックス 0 および 1 を持つ 2 つの要素を作成します。 2 つのネストされたグループには、torso と weapon が必要です。フラット [torsoType,weaponType] は、torso または weapon を意味します。

### 次の攻撃の前にルールで着替える

```vb
SUB Main()
    DIM allowed[0]
    allowed[0] = 0x13B2
    UO.SetClassMask("приоритетный", allowed)
    # 次に、別の graphic を探します。配列を変更するだけでは十分ではありません。
    allowed[0] = 0x0F50
    UO.SetClassMask("приоритетный", allowed)
    VAR enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "приоритетный", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("updated_outfit", enemy)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 再登録すると、ルールのコピーが置き換えられます。古い名前がそのまま残るため、優先行を書き換える必要はありません。

---

[ru](API-UO-SetClassMask) · [en](API-UO-SetClassMask-en) · [uk](API-UO-SetClassMask-uk) · [de](API-UO-SetClassMask-de) · [fr](API-UO-SetClassMask-fr) · [it](API-UO-SetClassMask-it) · [es](API-UO-SetClassMask-es) · [zh-tw](API-UO-SetClassMask-zh-tw) · [ja](API-UO-SetClassMask-ja) · [ko](API-UO-SetClassMask-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
