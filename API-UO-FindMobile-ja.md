# UO.FindMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ジョイント文字列フィルターを使用して、ロードされた最も近い 1 つのキャラクター/クリーチャーを検索します。プレイヤー本人は対象外となります。

## 正確な構文

```text
UO.FindMobile() -> Integer
UO.FindMobile(stateFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any, verticalFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any, verticalFilter:Any, directionFilter:Any, kindFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any, verticalFilter:Any, directionOrKind:Any) -> Integer
```

## パラメーター

- `stateFilter` — 通常は all / alive / dead。オプション。実装内のすべての引数はフィルター文字列であるため、1 つの引数で複数の単語を組み合わせることができます。
- `rangeFilter` — 通常、all / near (0..4) / medium (5..9) / far (10 から合計半径まで)。この位置では数値半径は受け入れられません。一般的な制限は UO.FindDistance(value) を通じて変更されます。
- `verticalFilter` — all / above / below。 above: candidate.Z > self.Z、below: candidate.Z < self.Z。これは下限や数値公差 Z ではありません。
- `directionOrKind` — 4 つの引数を持つフォームの 4 番目の位置: all、north/south/east/west または human/npc/mob。複合文字列も可能です。
- `directionFilter` — 5 つの引数を持つフォームの 4 番目の位置: all または比較 X/Y north/south/east/west。これは self を基準とした相対的な位置であり、ビューの方向ではありません。
- `kindFilter` — 5位：all / human / npc / mob。 human には、男性と女性のボディが含まれています。0x0190 - 男性 - 人間、0x0191 - 女性 - 人間、および標準のエルフ/ガーゴイルおよびゴーストのボディです。完全なリスト: [human](API-human)。 npc - IsNpc および human; mob - IsNpc であり、human ではありません。 monster および female という単語は使用できません。

## 戻り値

Integer: 1 つの mobile の serial、または一致しない場合は 0。これは数量でも配列でも、type でも Boolean でもありません。 found <> 0 をチェックすると、結果が存在することを意味します。比較 found = TRUE は、ID と 1 を比較しますが、ここでは正しくありません。

## 動作

- UO.FindMobile: 0 ～ 5 引数に適用されます。欠落している末尾の引数は all です。各引数には、スペース、タブ、カンマ、セミコロン、| で区切られた 1 つの単語または複数の単語を含めることができます。または+。すべての条件は AND を通じて結合されます。記号 |ここではORという意味ではありません。
- 検索では、ロードされた mobiles のみが参照され、self は除外され、距離が max(1, UO.FindDistance()) に制限されます。距離はルール max(abs(dx), abs(dy)) に従って測定されます。対角線上の正方形は 1 つとしてカウントされます。移動するオブジェクトの場合、距離にはステップのキューが考慮され、X/Y/Z の比較により現在の座標が読み取られます。
- 適切なものの中から最も近いものが選択されます。等距離 - 小さいserial。 true/false、カウントまたは配列ではなく、Integer serial または 0 を返します。
- UO.FindMobile は、FindItem/FindCount/GetFoundItems を変更せず、Ignore および UO.FindVertical を適用せず、可視性、通行可能性、視線をチェックしません。移動したり、target を選択したり、リモート オブジェクトをロードしたりすることはありません。
- 数値の半径/Z/方向、単語 monster、northeast、northwest、southeast、southwest はフィルターではありません。未知の単語があると、候補をチェックするときにエラーが発生します。候補者がいない場合、このセクションは実行されない可能性があります。対角領域の場合は、north east などを組み合わせます。数値的な検証には、見つかったオブジェクトのプロパティまたは UO.GetMobiles() を使用します。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. AddFilterValue

括弧なしで bare 名を読み取るレジスタ。

名前を小文字で書いた String を返します。これはセレクター文字列であり、実行するプロシージャではありません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `AddFilterValue`.

#### 2. FindMobile

欠落している引数を値 all で補完します。リスト mobiles、座標 self および FindDistance を取得します。

self と水平境界を越える候補を排除します。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindMobile`.

#### 3. ExpandMobileFilters

サポートされている区切り文字を使用して文字列を分割します。

空の文字列は all に置き換えられます。 1 つの候補をテストするための一連の単語を返します。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExpandMobileFilters`.

#### 4. MatchesMobileFilters

コンディション、距離、Z、X/Y、ボディタイプを確認します。

各候補者はすべての単語を満たさなければなりません。 above/below は厳密に高さを比較しますが、near/medium/far には固定の境界があります。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `MatchesMobileFilters`.

#### 5. FindMobile

FindMobile は、標準の距離による LINQ と ThenBy による serial の並べ替えを使用します。

FirstOrDefault は最初の serial を取得します。空のサンプルでは、​​Integer 0 が得られます。これらは標準の C# 操作であり、BASIC コマンドではありません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindMobile`.

検索シーケンスは、以下の完全な FindAndDescribe ヘルパーで確認できます。これは実際のコマンドのカスタム ラッパーであり、すべての内部メソッドへのアクセスを保証するものではありません。


## 使用例

### 検索して結果を確認する

```vb
SUB Main()
    # オブジェクトの高さは厳密にキャラクターの Z より大きくなります。 Z と同等は適切ではありません。
    VAR found = UO.FindMobile(all, all, above)
    IF found = 0 THEN
        UO.Print("No matching mobile")
        RETURN
    END IF
    # found は ID であり、graphic/type ではなく、ブール値でもありません。
    UO.Print("ID: " + CStr(found) + " | Name: " + UO.GetName(found))
    UO.Print("Z: " + CStr(UO.GetZ(found)) + " | Self Z: " + CStr(UO.GetZ(self)))
END SUB
```

**パラメーターと実行の説明:**

- all、all、above によって送信: オブジェクトの高さはキャラクターの Z よりも厳密に大きくなります。 Z と同等は適切ではありません。
- 0 は、プロパティが読み取られる前に処理されます。 Print は、ID、名前、身長を示します。ゲームアクションはトリガーされません。

### 条件と時間範囲を組み合わせる

```vb
SUB Main()
    # FindMobile に共通の半径。スクリプト設定を保存します。
    VAR previous = UO.FindDistance()
    TRY
        UO.FindDistance(18)
        VAR found = UO.FindMobile(alive, near, all, all, mob)
        IF found <> 0 THEN
            UO.Print("Match: " + CStr(found))
            UO.Print("Distance: " + CStr(UO.GetDistance(found)))
        ELSE
            UO.Print("No match in the loaded area")
        END IF
    FINALLY
        UO.FindDistance(previous)
    END TRY
END SUB
```

**パラメーターと実行の説明:**

- 18 - 外部制限。 alive、near、all、all、mobは同時条件を設定します。 near は、10 から 4、medium ～ 5..9、far までの範囲のままです。
- Finally は、正常に完了した場合、またはエラーが処理された場合に、以前の半径を返します。このスクリプトはワールドの読み込みを拡張しません。

### 複合フィルターの充実した機能

```vb
SUB Main()
    # スペースは、AND を通じて条件を結合します。
    VAR id = FindAndDescribe("north east")
    UO.Print("Returned ID: " + CStr(id))
END SUB

FUNCTION FindAndDescribe(filters)
    # filters は文字列です (例: "north east")。
    VAR id = UO.FindMobile(filters)
    IF id = 0 THEN
        UO.Print("Nothing matched: " + filters)
        RETURN 0
    END IF
    UO.Print(UO.GetName(id) + " | " + CStr(id))
    RETURN id
END FUNCTION
```

**パラメーターと実行の説明:**

- 文字列 "north east" が helper に送信されます。これらは 1 つのリクエストの複数の条件であり、異なる目標を順番に検索するものではありません。
- FindAndDescribe は完全に宣言されています。 target や文字を変更せずに、ID/0 を返します。

### 生き物を見つけて正確な距離を個別に確認する

```vb
SUB Main()
    # このチャレンジでは、最も近い生きている非人間 NPC を検索します。
    VAR found = UO.FindMobile(alive, all, all, all, mob)
    IF found = 0 THEN
        UO.Print("No loaded creature")
        RETURN
    END IF
    # 数値 2 は条件 BASIC であり、文字列フィルター FindMobile ではありません。
    IF UO.GetDistance(found) <= 2 THEN
        UO.Print("Creature within two tiles: " + CStr(found))
    ELSE
        UO.Print("Nearest creature is farther away")
    END IF
END SUB
```

**パラメーターと実行の説明:**

- alive/all/all/all/mob - サポートされている 5 つのポジション。距離 2 は、最も近い結果が得られた後にチェックされます。
- このようなスクリプトは、クリーチャーへのパスをチェックせず、移動を開始しません。

---

[ru](API-UO-FindMobile) · [en](API-UO-FindMobile-en) · [uk](API-UO-FindMobile-uk) · [de](API-UO-FindMobile-de) · [fr](API-UO-FindMobile-fr) · [it](API-UO-FindMobile-it) · [es](API-UO-FindMobile-es) · [zh-tw](API-UO-FindMobile-zh-tw) · [ja](API-UO-FindMobile-ja) · [ko](API-UO-FindMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
