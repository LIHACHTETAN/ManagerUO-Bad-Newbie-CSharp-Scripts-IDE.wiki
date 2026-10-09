# UO.AttackNearest

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

適切な戦闘ターゲットを 1 つ選択し、それを攻撃ハンドラーに渡します。フィルターは受け入れられる文字を制限します。カスタム classMask は装備とクラスの優先順位を設定します。nearest — クラス内の選択です。

## 正確な構文

```text
UO.AttackNearest(notoriety:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any, classMask:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any, classMask:Any, aliveOnly:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any, classMask:Any, aliveOnly:Any, visibleOnly:Any) -> Integer
```

## パラメーター

- `notoriety` — サーバーから受信したキャラクター関係ステータス: 0 - 不明、1 - Innocent、2 - Ally、3 - Gray、4 - Criminal、5 - Enemy、6 - Murderer、7～Invulnerable。数字は 1 つのステータスを意味します。 "5|6" または数値の配列 - 上記のいずれか。服の色やクラスではありません。負の数 (通常は -1)、0xFFFF、"any"、空の文字列、または空の配列は、このフィルターを個別に無効にします。有効な数値のない無効な文字列は誰も見つかりません。ステータスの順序によって優先度が設定されるわけではありません。 5 フィルターは Enemy を選択しますが、NPC/モンスターは自動的に選択されません。実際の値はサーバーによって異なります。
- `distance` — セル内の水平半径: 5 では、距離 0..5 が許可されます。距離は max(abs(dx),abs(dy)) なので、隣接する対角線も 1 になります。デフォルトまたは数値が負の場合、無制限の検索ではなく UO.FindDistance() が使用されます。 0 は同じセル X/Y を残します。ルートの長さではありません。障害物と床はこのパラメータではチェックされません。
- `body` — Graphic キャラクターのボディ/NPC。特定のキャラクターの ID や着用している防具の type ではありません。数値、hex 文字列、"0x0190|0x0191" 文字列、または数値の配列。 0x0190 (400) - 人間の男性。 0x0191 (401) - 人間の女性。マスクは両方の体を結合します。リストには、他の種族、ゴースト、または変身は自動的には含まれません。 【標準ボディ一覧表】(human.md)。負の数 (デフォルトでは -1)、0xFFFF、"any"、空の文字列または空の配列を個別に - 任意の本体。有効な番号のない不明なテキストは空の結果を生成します。
- `maxZ` — 最大 abs (Z ターゲット - キャラクターの Z) を含めた値 (Z ワールド単位)。これはフロアやセルの数 X/Y ではありません。 maxZ=4 と Z プレーヤー 10 は、Z が 6..14 をターゲットにすることを許可します。 0 はまったく同じ高さが必要です。デフォルトでは、負の数の場合、UO.FindVertical() が使用されます。階段上では、Z に相当するターゲットを排除できます。 Z の小さな違いであっても、床へのアクセスのしやすさを証明するものではありません。
- `nearest` — true/1 のデフォルトは、最も近い一致する文字です。等しい距離は、小さい serial によって許可されます。 false/0 は、クライアント リストの順序で最初の適切なオブジェクトを保存します。最も遠いオブジェクトは選択しません。 classMask では、クラスの優先順位が最初に適用され、次にクラス内の距離が適用されます。
- `color` — mobile 自体の Hue: Integer または数値/hex 文字列。負の数 (デフォルトでは -1) および 0xFFFF - 任意の hue。 0 は正確には hue 0 であり、値ではありません。 notoriety ストリップの色や衣服の色合いではありません。このパラメータは、着用されているアイテムの色をチェックしません。
- `classMask` — 同じスクリプト runtime 内の UO.SetClassMask によって事前定義されたルールの名前。たとえば、「DTMH|hunter|spare」 - 左から右の優先順位。文字列の配列も許可されます。名前は何でもよく、大文字と小文字は重要ではありません。行区切り文字: |、カンマ、または ;。リスト内の不明な名前/空の要素は、選択全体の選択を解除します。結果は 0、攻撃はありません。これは数値ビットマスクではありません。7 は 3 つのクラスを意味しません。引数が欠落している場合、-1、"-1"、"any"、"all"、または空の文字列を指定すると、クラス フィルターが個別に無効になります。 Mage/Tank/Archer は組み込まれていません。そのようなルールを登録しないと、一致はありません。
- `aliveOnly` — true/1 は、mobiles と IsDead != 0 を除きます。 false/0 は、デフォルトではこの条件を追加しません。 HP をゼロと比較せず、死体アイテムを検索せず、ターゲットが召喚後に生き続けることを保証しません。
- `visibleOnly` — true/1 には、ClassicUO の現在の状態に従って IsVisible=1 が必要です。 false/0 は、デフォルトでは条件を追加しません。これはロードされたオブジェクトのクライアントに対する可視性であり、壁/視線のチェックではありません。幾何学的チェックのために、座標を含む別の UO.CheckLOS があります。サーバーは依然としてアクションを拒否する可能性があります。

## 戻り値

Integer - 選択された mobile の serial、または適切なターゲットがない場合、または classMask が無効な場合は 0。これは、1/0フラグでも、body/typeでも、距離や打撃の確認でもありません。 enemy <> 0 をチェックしてください。 enemy = true は ID と 1 を比較しますが、ここでは正しくありません。 ID がゼロ以外の場合でも、ClassicUO ハンドラーは Innocent 攻撃の確認を表示できます。サーバーがアクションを拒否する場合があります。

## 動作

- ローカル検索: すでにダウンロードされている mobiles のみ。 Ignore が考慮されます。 self は、それをサポートするコマンド内の明示的な includeSelf=true を除き、除外されます。コンテナとアイテムは mobiles ではありません。
- 条件が同時に適用されます (AND)。 body/notoriety 内の有効な選択肢は、OR を通じて結合されます。検索では、FindItem、FindCount、および GetFoundItems は変更されません。
- body/notoriety では、有効な数値を持つマスクはまさにこれらを使用します: "any|5" は依然として値 5 に制限します。有効な数値の隣にある空白/無効な要素は無視されます。無制限の場合は、-1を別途転送してください。このルールを classMask に引き継がないでください。不明なクラス名はリスト全体を拒否します。
- チームは世界のエリアを開拓したり、ゴールまで走ったり、ルートの通行可能性を確認したりしません。選択とサーバーの処理の間に、世界の状態が変化する可能性があります。
- true および 1 の送信は、フラグ false および 0 についても同様です。他のゼロ以外の数値も true に変換されますが、8/9 は別個のモードではありません。クリアtrue/falseを使用してください。
- この名前はカスタム ラベルであり、サーバーの職業ではありません。ルールには、DTMH、my_group、またはその他の単語を付けることができます。エンジンはキャラクター名によってサーバー上のスキル/クラスを決定しません。
- required では、1 つの type またはフラット配列はリストの少なくとも 1 つを意味します。グループの配列は、各グループから少なくとも 1 つのものが必要であることを意味します。たとえば、[革、杖] には革と杖が必要です。これは代替案のセットであり、リストされているワードローブ全体を着用する必要があるわけではありません。
- forbidden から装備されているアイテムは、たとえ required が完了していても、このルールからそのキャラクターを除外します。レザーと禁止の chain はレザー ルールを通過しません。他のルールも引き続きテストされます。
- バックパック 21 を除き、レイヤー 1..24 に着用されているロード済みアイテムのみが考慮されます。バックパック/チェスト、マウント 25、ストア 26..28、バンク 29 の内容は衣類とみなされません。 graphic/type を比較します。 serial、名前、および hue のものはここでは使用されません。
- 適切な機器がロードされていないと、リストは一致しません。サーバーが機器をまだ送信していない場合、ローカル データに禁止項目が存在しないことは、サーバー上に禁止項目が存在しないことを証明するものではありません。クライアントは隠されたデータを推測しません。
- ルールは、その関数と Include を含む 1 つの runtime スクリプトに属します。他の独立した起動には転送されず、プロファイルにも保存されません。再起動する場合は、一般的な設定手順などで再定義してください。 SetClassMask を繰り返すと、新しいデータが完全に検証された後にのみ、ルールが同じ名前で置き換えられます。
- 配列は登録時にコピーされます。元の配列を変更してもルールは変更されません。SetClassMask を繰り返します。複数の一致ルールは、classMask の名前の順序によって解決されます。標準のサーバー服装テーブルはありません。
- 1..9 位置引数がサポートされています。尾部はスキップできます。 classMask を指定するには、最初の 6 つの引数を渡す必要があります。各位置の意味を確認するには、名前付き VAR を使用します。
- ターゲットを 1 つ選択し、攻撃を 1 回送信します。これは自動戦闘サイクルではありません。 classMaskが無い場合、装備フィルタやアイテムの読み込みは行われません。
- 最初に一般的なフィルター、次に左から右に優先順位、次に nearest です。 nearest=false はクラスの優先順位を保持しますが、最初に一致したクラス内では、クライアントのリストの最初の mobile が選択されます。
- 名前/タイトル内の部分文字列を検索するという古い試みは、機器ルールに置き換えられました。このようなスクリプトを明示的な SetClassMask に移動します。キャラクターの名前は、彼を特定のクラスとして識別しなくなりました。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. CompactAttackNearest

9 つの位置値とそのデフォルト値を解析します。

独自の戦闘サイクルを作成しません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactAttackNearest`.

#### 2. TryResolveClassRules

すべての名前をルール スナップショットに一度解決します。不明な名前はリスト全体を拒否します。

空のフィルターや名前 mobile による検索による置換はできません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `TryResolveClassRules`.

#### 3. FilterMobiles

self/Ignore を除く。 distance、notoriety、body、maxZ、color、aliveOnly、visibleOnlyをチェックします。

フィルタはクラスの優先度まで適用されます。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

#### 4. GetWornTypes

ゲーム ストリーム上で、1 回の呼び出しで、着用アイテムの graphic を削除します。

世界中のすべてのアイテムではなく、1 つの mobile の装備を通過します。サーバーに何も要求しません。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetWornTypes`.

#### 5. SelectClassCandidate

候補を 1 回通過します: 低いクラス番号、次に距離、serial。

リストを完全に並べ替える必要はありません。 nearest=false の場合、クラス内の最初のものが保存されます。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `SelectClassCandidate`.

#### 6. Attack

潜在的な犯罪攻撃の日常的な確認を含めて、GameActions.Attack を呼び出します。

返された ID は、攻撃の成功ではなく、ターゲットの選択を意味します。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Attack`.

料金は、ロードされた候補者の数、持ち物、ルールによって異なります。新しいスレッド、待機、機器のネットワーク ポーリングはありません。


## 使用例

### 5 つのセル内の最も近い Enemy: 短縮形

```vb
SUB Main()
    # 5 = Enemy by notoriety; 2 番目の 5 = 半径、これらは異なるパラメータです。
    VAR enemy = UO.AttackNearest(5, 5)
    IF enemy = 0 THEN
        # この場合、攻撃はありませんでした。
        RETURN
    END IF
    # 次のスクリプト アクションのために、すでに選択されているターゲットの ID を記憶します。
    UO.AddObject("combat_target", enemy)
END SUB
```

**パラメーターと実行の説明:**

- body=-1、maxZ=FindVertical()、nearest=true、color=-1、classMaskは無効、aliveOnly=false、visibleOnly=false。死亡者を確実に除外するには、以下の完全なフォームを使用してください。

### 指定されたボディと同じ高さのみ: クラスのないすべてのフラグ

```vb
SUB Main()
    # 各変数は、以下の 1 つの呼び出し位置に対応します。
    VAR status = "5|6"          # Enemy または Murderer。5 番目/6 番目のアイテムではありません。
    VAR radius = 8              # 半径 8 セル、遅延なし。
    VAR bodies = "0x0190|0x0191" # これら 2 つの body のみ。装甲タイプではありません。
    VAR heightTolerance = 0     # ターゲットの Z はプレーヤーの Z と一致する必要があります。
    VAR chooseNearest = true    # 最も近いフィルタリング済み。
    VAR bodyHue = -1            # Hue ボディには制限がありません。 0 は hue 0 を意味します。
    VAR equipmentClasses = -1   # 服装・クラス優先フィルターなし。
    VAR requireAlive = true
    VAR requireVisible = true
    VAR enemy = UO.AttackNearest(status, radius, bodies, heightTolerance, chooseNearest, bodyHue, equipmentClasses, requireAlive, requireVisible)
    IF enemy <> 0 THEN
        UO.AddObject("enemy_same_height", enemy)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- maxZ=0 は厳密な高さの比較に役立ちますが、段差でターゲットが切断される可能性があります。 visibleOnly は壁をチェックしません。 9 つの引数はすべて署名されています。 true ではなく、ID を返します。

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

### nearest=false: リストの一番奥ではなく、リストの最初にあります

```vb
SUB Main()
    # 距離による順序は必要ありません。私たちは生きていて目に見えるEnemyを要求します。
    VAR sortByDistance = false
    VAR target = UO.AttackNearest(5, 10, -1, 4, sortByDistance, -1, -1, true, true)
    IF target = 0 THEN
        RETURN
    END IF
    UO.AddObject("current_enemy", target)
END SUB
```

**パラメーターと実行の説明:**

- 10 - 半径、4 - 許容差 Z、フラグ後の -1 は両方とも color と classMask を無効にします。ワールド更新間のクライアント リストの順序は保証されません。予測可能な近接性を得るには、true を使用します。

### カスタムグループの並べ替え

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

    # 同じ服ですが、今では DTMH よりもハンターの方が重要です。
    VAR priority = "охотник|DTMH|тяжёлый"
    VAR enemy = UO.AttackNearest(5, 12, -1, 8, true, -1, priority, true, true)
    IF enemy <> 0 THEN
        UO.AddObject("priority_enemy", enemy)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 変更されるのはラベルの順序のみです。新しい衣類テーブルや名前をクライアントに追加する必要はありません。 fallback の重さを禁止するには、priority から削除します。

---

[ru](API-UO-AttackNearest) · [en](API-UO-AttackNearest-en) · [uk](API-UO-AttackNearest-uk) · [de](API-UO-AttackNearest-de) · [fr](API-UO-AttackNearest-fr) · [it](API-UO-AttackNearest-it) · [es](API-UO-AttackNearest-es) · [zh-tw](API-UO-AttackNearest-zh-tw) · [ja](API-UO-AttackNearest-ja) · [ko](API-UO-AttackNearest-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
