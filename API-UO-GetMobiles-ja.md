# UO.GetMobiles

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

一致するロードされた文字/NPC の ID 配列を取得します。これは、スクリプトが複数のターゲットをチェックする必要がある場合、独自のターゲットを選択する場合、環境を計算する場合、またはアクションの前に独自の条件を追加する必要がある場合に必要です。

## 正確な構文

```text
UO.GetMobiles() -> Any
UO.GetMobiles(distance:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any, includeSelf:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any, includeSelf:Any, aliveOnly:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any, includeSelf:Any, aliveOnly:Any, visibleOnly:Any) -> Any
```

## パラメーター

- `distance` — セル内の水平半径: 5 では、距離 0..5 が許可されます。距離は max(abs(dx),abs(dy)) なので、隣接する対角線も 1 になります。デフォルトまたは数値が負の場合、無制限の検索ではなく UO.FindDistance() が使用されます。 0 は同じセル X/Y を残します。ルートの長さではありません。障害物と床はこのパラメータではチェックされません。
- `notoriety` — サーバーから受信したキャラクター関係ステータス: 0 - 不明、1 - Innocent、2 - Ally、3 - Gray、4 - Criminal、5 - Enemy、6 - Murderer、7～Invulnerable。数字は 1 つのステータスを意味します。 "5|6" または数値の配列 - 上記のいずれか。服の色やクラスではありません。負の数 (通常は -1)、0xFFFF、"any"、空の文字列、または空の配列は、このフィルターを個別に無効にします。有効な数値のない無効な文字列は誰も見つかりません。ステータスの順序によって優先度が設定されるわけではありません。 5 フィルターは Enemy を選択しますが、NPC/モンスターは自動的に選択されません。実際の値はサーバーによって異なります。
- `body` — Graphic キャラクターのボディ/NPC。特定のキャラクターの ID や着用している防具の type ではありません。数値、hex 文字列、"0x0190|0x0191" 文字列、または数値の配列。 0x0190 (400) - 人間の男性。 0x0191 (401) - 人間の女性。マスクは両方の体を結合します。リストには、他の種族、ゴースト、または変身は自動的には含まれません。 【標準ボディ一覧表】(human.md)。負の数 (デフォルトでは -1)、0xFFFF、"any"、空の文字列または空の配列を個別に - 任意の本体。有効な番号のない不明なテキストは空の結果を生成します。
- `maxZ` — 最大 abs (Z ターゲット - キャラクターの Z) を含めた値 (Z ワールド単位)。これはフロアやセルの数 X/Y ではありません。 maxZ=4 と Z プレーヤー 10 は、Z が 6..14 をターゲットにすることを許可します。 0 はまったく同じ高さが必要です。デフォルトでは、負の数の場合、UO.FindVertical() が使用されます。階段上では、Z に相当するターゲットを排除できます。 Z の小さな違いであっても、床へのアクセスのしやすさを証明するものではありません。
- `nearest` — true/1 は配列を最も近いものから最も遠いものに並べ替え、等しい場合は serial によって並べ替えます。 false/0 は、デフォルトでクライアントの順序を保持します。これは追加の半径や 1 つのオブジェクトの選択ではありません。
- `includeSelf` — true/1 では、他のすべてのフィルターと Ignore で許可されている場合に、self を有効にすることができます。 false/0 はデフォルトで self を除外します。含めることは、結果として self の存在を保証するものではありません。
- `aliveOnly` — true/1 は、mobiles と IsDead != 0 を除きます。 false/0 は、デフォルトではこの条件を追加しません。 HP をゼロと比較せず、死体アイテムを検索せず、ターゲットが召喚後に生き続けることを保証しません。
- `visibleOnly` — true/1 には、ClassicUO の現在の状態に従って IsVisible=1 が必要です。 false/0 は、デフォルトでは条件を追加しません。これはロードされたオブジェクトのクライアントに対する可視性であり、壁/視線のチェックではありません。幾何学的チェックのために、座標を含む別の UO.CheckLOS があります。サーバーは依然としてアクションを拒否する可能性があります。

## 戻り値

Array<Integer> - serial mobiles。空の配列は、一致するものが存在しないことを意味します。 targets[0]の前にGetArrayLengthを確認してください。 body/type、合計 HP、1/0 ではありません。引数のない形式でも、FindDistance/FindVertical/Ignore が適用され、self は除外されます。

## 動作

- ローカル検索: すでにダウンロードされている mobiles のみ。 Ignore が考慮されます。 self は、それをサポートするコマンド内の明示的な includeSelf=true を除き、除外されます。コンテナとアイテムは mobiles ではありません。
- 条件が同時に適用されます (AND)。 body/notoriety 内の有効な選択肢は、OR を通じて結合されます。検索では、FindItem、FindCount、および GetFoundItems は変更されません。
- body/notoriety では、有効な数値を持つマスクはまさにこれらを使用します: "any|5" は依然として値 5 に制限します。有効な数値の隣にある空白/無効な要素は無視されます。無制限の場合は、-1を別途転送してください。このルールを classMask に引き継がないでください。不明なクラス名はリスト全体を拒否します。
- チームは世界のエリアを開拓したり、ゴールまで走ったり、ルートの通行可能性を確認したりしません。選択とサーバーの処理の間に、世界の状態が変化する可能性があります。
- true および 1 の送信は、フラグ false および 0 についても同様です。他のゼロ以外の数値も true に変換されますが、8/9 は別個のモードではありません。クリアtrue/falseを使用してください。
- 0..8 位置引数がサポートされています。 classMask と color はこのコマンドには含まれていません。ここでは引数 AttackNearest の順序を引き継がないでください。
- 配列 - スナップショット ID。ターゲットは後で消える可能性があります。検索とアクションの間に待機があった場合は、Exists を再確認してください。単独で攻撃するものはありません。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. CompactGetMobiles

0..8 引数を解析します。 nearest のデフォルトは false です。

パラメータ classMask および color なしでフィルタを渡します。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactGetMobiles`.

#### 2. FilterMobiles

ロードされた mobiles を反復処理し、条件を適用します。

ルートを構築したり、攻撃を送信したりしません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

#### 3. CompactGetMobiles

nearest=true の場合、距離と serial によって並べ替えられ、値 Integer の配列が作成されます。

空の検索では、長さ 0 の配列が返されます。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactGetMobiles`.

これはオブジェクトのローカル リストであり、マップの母集団全体に対するサーバー側のリクエストではありません。


## 使用例

### 最も近い同盟国を選択し、以下を有効にします

```vb
SUB Main()
    VAR radius = 12
    VAR allyStatus = 2    # Ally;サーバーによって割り当てられます。
    VAR anyBody = -1
    VAR maxHeight = 8
    VAR nearestFirst = true
    VAR includeMe = false
    VAR livingOnly = true
    VAR visibleOnly = true
    VAR allies = UO.GetMobiles(radius, allyStatus, anyBody, maxHeight, nearestFirst, includeMe, livingOnly, visibleOnly)
    IF GetArrayLength(allies) = 0 THEN
        RETURN
    END IF
    UO.AddObject("leader", allies[0])
    # 距離 Follow=2 は、radius=12 検索とは別の設定です。
    UO.Follow(allies[0], 2, false)
END SUB
```

**パラメーターと実行の説明:**

- nearestFirst=true は、allies[0] を最も近い同盟国にします。 Follow にはバックグラウンド ウォーキングが含まれます。 UO.Follow(0)が停止します。味方の名前/クラスはこのコマンドによって決定されません。

### 危険なターゲットを数え、その数に基づいてアクションを選択します

```vb
SUB Main()
    # ステータス 5/6、半径 5、任意のボディ、Z から 4 までの差、ソートなし/self。
    VAR enemies = UO.GetMobiles(5, "5|6", -1, 4, false, false, true, true)
    VAR count = GetArrayLength(enemies)
    IF count = 1 THEN
        UO.Attack(enemies[0])
    ELSEIF count > 1 THEN
        # ターゲットが複数ある場合、このシナリオでは攻撃は開始されません。
        UO.Alarm()
    END IF
END SUB
```

**パラメーターと実行の説明:**

- ここでは、nearest=false が適切です。カウンターは重要です。 GetArrayLength は、スタック内の項目の数ではなく、mobiles の数です。 Alarm はジャーナルに通知を出力します。

### 同じセル上のリストとそれ自体を含む高さ

```vb
SUB Main()
    # X/Y と Z の両方を制限し、その後残りの文字をカウントします。
    VAR sameCell = UO.GetMobiles(0, -1, "0x0190|0x0191", 0, false, true, true, false)
    VAR i = 0
    VAR others = 0
    WHILE i < GetArrayLength(sameCell)
        IF sameCell[i] <> UO.GetSerial("self") THEN
            others += 1
        END IF
        i += 1
    WEND
    IF others > 0 THEN
        UO.Alarm()
    END IF
END SUB
```

**パラメーターと実行の説明:**

- distance=0 - 同一の X/Y、maxZ=0 - 同一の Z。 body は graphic の 2 つに制限されます。 includeSelf=true は self を許可しますが、それでも body および aliveOnly に適合する必要があります。この例では、同じ正方形上の他の文字を報告します。

---

[ru](API-UO-GetMobiles) · [en](API-UO-GetMobiles-en) · [uk](API-UO-GetMobiles-uk) · [de](API-UO-GetMobiles-de) · [fr](API-UO-GetMobiles-fr) · [it](API-UO-GetMobiles-it) · [es](API-UO-GetMobiles-es) · [zh-tw](API-UO-GetMobiles-zh-tw) · [ja](API-UO-GetMobiles-ja) · [ko](API-UO-GetMobiles-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
