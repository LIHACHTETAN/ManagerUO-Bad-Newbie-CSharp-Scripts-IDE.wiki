# UO.FindMan

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

notoriety、距離、高さ、体、hue によって 1 つの serial を検索します。自動攻撃を行わずにターゲットを事前に選択するために使用されます。

## 正確な構文

```text
UO.FindMan() -> Unit
UO.FindMan(notoriety:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any, body:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any, body:Any, color:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any, body:Any, color:Any, includeSelf:Any) -> Any
```

## パラメーター

- `notoriety` — サーバーから受信したキャラクター関係ステータス: 0 - 不明、1 - Innocent、2 - Ally、3 - Gray、4 - Criminal、5 - Enemy、6 - Murderer、7～Invulnerable。数字は 1 つのステータスを意味します。 "5|6" または数値の配列 - 上記のいずれか。服の色やクラスではありません。負の数 (通常は -1)、0xFFFF、"any"、空の文字列、または空の配列は、このフィルターを個別に無効にします。有効な数値のない無効な文字列は誰も見つかりません。ステータスの順序によって優先度が設定されるわけではありません。 5 フィルターは Enemy を選択しますが、NPC/モンスターは自動的に選択されません。実際の値はサーバーによって異なります。
- `distance` — セル内の水平半径: 5 では、距離 0..5 が許可されます。距離は max(abs(dx),abs(dy)) なので、隣接する対角線も 1 になります。デフォルトまたは数値が負の場合、無制限の検索ではなく UO.FindDistance() が使用されます。 0 は同じセル X/Y を残します。ルートの長さではありません。障害物と床はこのパラメータではチェックされません。
- `nearest` — デフォルトでは、true/1 - 最も近く、距離が等しい場合は、小さい serial。 false/0 はクライアントのリストの最初にありますが、一番遠いわけではありません。
- `maxZ` — 最大 abs (Z ターゲット - キャラクターの Z) を含めた値 (Z ワールド単位)。これはフロアやセルの数 X/Y ではありません。 maxZ=4 と Z プレーヤー 10 は、Z が 6..14 をターゲットにすることを許可します。 0 はまったく同じ高さが必要です。デフォルトでは、負の数の場合、UO.FindVertical() が使用されます。階段上では、Z に相当するターゲットを排除できます。 Z の小さな違いであっても、床へのアクセスのしやすさを証明するものではありません。
- `body` — Graphic キャラクターのボディ/NPC。特定のキャラクターの ID や着用している防具の type ではありません。数値、hex 文字列、"0x0190|0x0191" 文字列、または数値の配列。 0x0190 (400) - 人間の男性。 0x0191 (401) - 人間の女性。マスクは両方の体を結合します。リストには、他の種族、ゴースト、または変身は自動的には含まれません。 【標準ボディ一覧表】(human.md)。負の数 (デフォルトでは -1)、0xFFFF、"any"、空の文字列または空の配列を個別に - 任意の本体。有効な番号のない不明なテキストは空の結果を生成します。
- `color` — mobile 自体の Hue: Integer または数値/hex 文字列。負の数 (デフォルトでは -1) および 0xFFFF - 任意の hue。 0 は正確には hue 0 であり、値ではありません。 notoriety ストリップの色や衣服の色合いではありません。このパラメータは、着用されているアイテムの色をチェックしません。
- `includeSelf` — true/1 は、他のフィルターが満たされる場合に self を許可します。 false/0 はデフォルトで除外されます。 Ignore は self にも適用されます。

## 戻り値

Integer serial、または結果なしの 0。 id <> 0 をチェックしてください。これは Boolean ではなく、数量でもありません。 FindItem/FindCount/GetFoundItemsを変更せず、攻撃を開始しません。

## 動作

- ローカル検索: すでにダウンロードされている mobiles のみ。 Ignore が考慮されます。 self は、それをサポートするコマンド内の明示的な includeSelf=true を除き、除外されます。コンテナとアイテムは mobiles ではありません。
- 条件が同時に適用されます (AND)。 body/notoriety 内の有効な選択肢は、OR を通じて結合されます。検索では、FindItem、FindCount、および GetFoundItems は変更されません。
- body/notoriety では、有効な数値を持つマスクはまさにこれらを使用します: "any|5" は依然として値 5 に制限します。有効な数値の隣にある空白/無効な要素は無視されます。無制限の場合は、-1を別途転送してください。このルールを classMask に引き継がないでください。不明なクラス名はリスト全体を拒否します。
- チームは世界のエリアを開拓したり、ゴールまで走ったり、ルートの通行可能性を確認したりしません。選択とサーバーの処理の間に、世界の状態が変化する可能性があります。
- true および 1 の送信は、フラグ false および 0 についても同様です。他のゼロ以外の数値も true に変換されますが、8/9 は別個のモードではありません。クリアtrue/falseを使用してください。
- 正確な順序: notoriety、distance、nearest、maxZ、body、color、includeSelf。 AttackNearest、GetMobilesとは異なります。
- classMask、aliveOnly、または visibleOnly パラメーターはありません。必要に応じて、見つかった ID を個別に確認してください。すべての生きている/表示されているものの中から選択するには、GetMobiles を使用して、最も近い死んだものが残りを隠さないようにします。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. CompactFindMan

1..7 引数を解析します。

FilterMobiles を介して一般的なフィルターを適用します。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactFindMan`.

#### 2. FilterMobiles

一致する mobiles を返します。

nearest=true の場合、距離と serial で並べ替えます。 FirstOrDefault は ID/0 を返します。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

検索には攻撃の副作用はありません。


## 使用例

### 最も近い味方を見つけて救う

```vb
SUB Main()
    # 検索は何も攻撃しません。次のアクションのために結果を保存します。
    VAR ally = UO.FindMan(2, 12)
    IF ally = 0 THEN
        RETURN
    END IF
    UO.AddObject("ally_nearby", ally)
END SUB
```

**パラメーターと実行の説明:**

- 2 - Ally、12 - 半径。残り: nearest=true、maxZ=FindVertical()、body/hue、selfは除外されます。チームはターゲットを救うだけで、攻撃はしません。

### 次に進む前に各条件を指定してください

```vb
SUB Main()
    # ここでは、nearest が 3 番目になります。順序は AttackNearest とは異なります。
    VAR status = 5
    VAR radius = 8
    VAR nearest = true
    VAR height = 4
    VAR bodies = "0x0190|0x0191"
    VAR bodyHue = -1
    VAR includeMe = false
    VAR enemy = UO.FindMan(status, radius, nearest, height, bodies, bodyHue, includeMe)
    IF enemy <> 0 THEN
        IF UO.IsDead(enemy) = 0 THEN
            UO.Attack(enemy)
        END IF
    END IF
END SUB
```

**パラメーターと実行の説明:**

- IsDeadは別途確認しました。 body はボディを指定します。 bodyHue=-1 は hue に限定しません。このチームは服装で分類していません。

### 特定の hue を持つ最初の mobile を検索します

```vb
SUB Main()
    VAR chosenHue = 0x0455 # 例 hue ボディ;希望の値に置き換えます。
    VAR mobile = UO.FindMan(-1, 10, false, 8, -1, chosenHue, false)
    IF mobile = 0 THEN
        RETURN
    END IF
    # 検査/さらなるスクリプトのために保存しますが、攻撃はありません。
    UO.AddObject("body_hue_match", mobile)
END SUB
```

**パラメーターと実行の説明:**

- 最初の -1 は notoriety を無効にし、2 番目の -1 は body を無効にします。 3 番目の位置の false は並べ替えをオフにします。最後の false には self が含まれません。 Hueの服装は未チェックです。

---

[ru](API-UO-FindMan) · [en](API-UO-FindMan-en) · [uk](API-UO-FindMan-uk) · [de](API-UO-FindMan-de) · [fr](API-UO-FindMan-fr) · [it](API-UO-FindMan-it) · [es](API-UO-FindMan-es) · [zh-tw](API-UO-FindMan-zh-tw) · [ja](API-UO-FindMan-ja) · [ko](API-UO-FindMan-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
