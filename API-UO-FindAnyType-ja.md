# UO.FindAnyType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

指定された graphic ボディの 1 つで最も近いロードされた mobile を検索します。特定の種類の生き物を検索するために使用されます。このチームは胸や地面にあるアイテムを探しません。FindType/FindList が必要です。

## 正確な構文

```text
UO.FindAnyType(distance:Any, type:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any, type29:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any, type29:Any, type30:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any, type29:Any, type30:Any, type31:Any) -> Integer
```

## パラメーター

- `distance` — セル内の水平半径: 5 では、距離 0..5 が許可されます。距離は max(abs(dx),abs(dy)) なので、隣接する対角線も 1 になります。デフォルトまたは数値が負の場合、無制限の検索ではなく UO.FindDistance() が使用されます。 0 は同じセル X/Y を残します。ルートの長さではありません。障害物と床はこのパラメータではチェックされません。
- `type` — Graphic 本体 mobile、serial および graphic アイテムではありません。数値 0..65534 または hex 文字列 (例: 0x003B)。複数の値は、OR (数値 5、文字列 "5|6"、または数値/数値文字列のフラット配列) として結合されます。フラット配列と個々の引数を混在させることができます。値の順序に優先順位はありません。数値以外のトークンは除外されます。完全に間違ったマスクでは何も検出されません。ネストされた配列は数値ではないため、無効な要素として無視されます。多次元マスクはサポートされていません。
- `type2` — オプションの追加マスク type; typeと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type3` — オプションの追加マスク type; typeと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type4` — オプションの追加マスク type; typeと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type5` — オプションの追加マスク type; typeと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type6` — オプションの追加マスク type; typeと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type7` — オプションの追加マスク type; typeと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type8` — オプションの追加マスク type; typeと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type9` — オプションの追加マスク type; typeと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type10` — オプションの追加マスク type; typeと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type11` — オプションの追加マスク type; typeと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type12` — オプションの追加マスク type; typeと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type13` — オプションの追加マスク type; typeと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type14` — オプションの追加マスク type; typeと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type15` — オプションの追加マスク type; typeと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type16` — オプションの追加マスク type; typeと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type17` — オプションの追加マスク type; typeと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type18` — オプションの追加マスク type; typeと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type19` — オプションの追加マスク type; typeと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type20` — オプションの追加マスク type; typeと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type21` — オプションの追加マスク type; typeと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type22` — オプションの追加マスク type; typeと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type23` — オプションの追加マスク type; typeと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type24` — オプションの追加マスク type; typeと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type25` — オプションの追加マスク type; typeと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type26` — オプションの追加マスク type; typeと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type27` — オプションの追加マスク type; typeと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type28` — オプションの追加マスク type; typeと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type29` — オプションの追加マスク type; typeと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type30` — オプションの追加マスク type; typeと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `type31` — オプションの追加マスク type; typeと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。

## 戻り値

適切なものがない場合は、選択した mobile または 0 の Integer ～ serial。これは、graphic/type、見つかったオブジェクトの数、または TRUE/FALSE ではなく、ID です。found = TRUE ではなく、IF found <> 0 THEN を使用します。 ID が見つかると、UO.AddObject、UO.Attack、または UO.Follow に渡すことができますが、各ゲーム アクションは個別に呼び出されます。

## 動作

- 検索では、クライアントによって既にダウンロードされている mobiles のみが読み取られます。破壊されたレコードと Ignore は除外されます。呼び出し自体は、target を開いたり、攻撃したり、ターゲットに到達したり、サーバーにリモート オブジェクトを要求したりすることはありません。
- 距離は幾何学的な max(abs(dx),abs(dy)) であり、ルートの長さではありません。近接しているからといって、壁がないことや、別のフロアにアクセスできることは保証されません。返品時に状態が変わる場合がございます。
- ライフ、ステルス、視線は自動的にチェックされません。重要な場合は、GetMobiles を aliveOnly/visibleOnly または独自のチェックとともに使用してください。サーバーの Enemy ステータスは、NPC の対象にはなりません。
- FindItem、FindCount、または GetFoundItems は変更されません。これらのフィールドには、以前の他のコマンドの結果が含まれる場合があります。返された ID を直接使用します。
- 2 から 32 引数まで: distance および 31 は type をマスクします。フラット配列を使用すると、より多くの値を渡すことができます。 type の後の各値は、hue や notoriety ではなく、依然として body/type です。
- このチームには、Z、notoriety、プレーヤーの人種、服装クラスのフィルターがありません。 Self は除外されません。独自の graphic がマスクに含まれており、self が Ignore に含まれていない場合、0 の距離で独自の serial を取得できます。
- 最も近いものを選択します。小さい serial では同じ距離が許可されます。 -1/any/0xFFFF/具象タイプのない空のマスクは 0 になります: このコマンドには少なくとも 1 つの明示的な type が必要です。特定の type wildcard に近いものは無視されます。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. RegisterCompactSearchApi

引数とパラメータ名の正確な数を記録します。

オプションは、同様の名前を持つ別のコマンドのオプションにはなりません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterCompactSearchApi`.

#### 2. FindAnyType

リクエストマスクと制約を準備します。

最初に一致した serial または Integer 0 を返します。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindAnyType`.

#### 3. ParseIntMask

スカラーとフラット マスク要素を整数のセットに変換します。

完全に間違ったマスクは不一致マーカーを受け取ります。ネストされた配列は 0 にはなりません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 4. CombineMask

個々のフラット マスクを単一の値の配列に展開します。

body/hue のペアは構築しません。引数の数は登録によって制限されます。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CombineMask`.

#### 5. GetMobiles

self を含む、ロードされて削除されていない mobiles の serial を返します。

FindAnyType は、Ignore、半径、graphic をチェックし、距離と serial で並べ替えます。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetMobiles`.

この例では、既成のプロシージャと完全なユーザー定義関数を示します。内部 C# メソッドは、BASIC とは別に呼び出されません。


## 使用例

### 希望の種類の最も近い生き物を保存します

```vb
SUB Main()
    # サーバーのクリーチャー本体の 0x003B を graphic に置き換えます。
    VAR creature = UO.FindAnyType(10, 0x003B)
    IF creature <> 0 THEN
        UO.AddObject("creature", creature)
        UO.Print("Distance: " + CStr(UO.GetDistance(creature)))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 0x003B - body、ID ではありません。見つかった特定の mobile の creature ～ ID を返します。チームはZ、健康状態、攻撃性をチェックしません。

### ビューの配列と追加のビュー

```vb
SUB Main()
    DIM bodies[0]
    bodies[0] = 0x003B
    VAR creature = UO.FindAnyType(18, bodies, 0x000C)
    # 後でマスクが変更された場合に、自分自身の ID から保護します。
    IF creature <> 0 AndAlso creature <> ASC(UO.GetSerial("self"), 0) THEN
        UO.AddObject("observed_creature", creature)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- bodiesと別々の0x000Cを組み合わせました。 self が見つかった場合、この例では単純にアクションをスキップします。彼は次の候補者を探しているわけではない。クエリ自体で self を除外するには、対応する GetMobiles フィルターを使用します。

### 最も近い目的のビューまでの距離を返します

```vb
SUB Main()
    VAR distance = DistanceToBody(0x003B, 8)
    # -1 はここではヘルパーであり、FindAnyType のリターンではありません。
    IF distance >= 0 AndAlso distance <= 3 THEN
        UO.Print("Creature is within three cells")
    END IF
END SUB

FUNCTION DistanceToBody(body, radius)
    VAR found = UO.FindAnyType(radius, body)
    IF found = 0 THEN
        RETURN -1
    END IF
    RETURN UO.GetDistance(found)
END FUNCTION
```

**パラメーターと実行の説明:**

- body - graphic、radius - 検索制限 X/Y。アシスタントは距離または独自のコード -1 を返します。 UO.FindAnyType 自体は serial または 0 を返します。

---

[ru](API-UO-FindAnyType) · [en](API-UO-FindAnyType-en) · [uk](API-UO-FindAnyType-uk) · [de](API-UO-FindAnyType-de) · [fr](API-UO-FindAnyType-fr) · [it](API-UO-FindAnyType-it) · [es](API-UO-FindAnyType-es) · [zh-tw](API-UO-FindAnyType-zh-tw) · [ja](API-UO-FindAnyType-ja) · [ko](API-UO-FindAnyType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
