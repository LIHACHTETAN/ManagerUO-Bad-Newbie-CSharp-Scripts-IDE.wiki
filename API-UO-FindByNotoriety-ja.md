# UO.FindByNotoriety

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

指定されたステータス notoriety のいずれかを持つ、最も近い他の文字/NPC を検索します。最初に敵、味方、または観察対象を選択し、それから攻撃するか追跡するかを個別に決定する必要がある場合に便利です。

## 正確な構文

```text
UO.FindByNotoriety(distance:Any, notoriety:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any, notoriety29:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any, notoriety29:Any, notoriety30:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any, notoriety29:Any, notoriety30:Any, notoriety31:Any) -> Integer
```

## パラメーター

- `distance` — セル内の水平半径: 5 では、距離 0..5 が許可されます。距離は max(abs(dx),abs(dy)) なので、隣接する対角線も 1 になります。デフォルトまたは数値が負の場合、無制限の検索ではなく UO.FindDistance() が使用されます。 0 は同じセル X/Y を残します。ルートの長さではありません。障害物と床はこのパラメータではチェックされません。
- `notoriety` — サーバーから受信したキャラクター関係ステータス: 0 - 不明、1 - Innocent、2 - Ally、3 - Gray、4 - Criminal、5 - Enemy、6 - Murderer、7～Invulnerable。数字は 1 つのステータスを意味します。 "5|6" または数値の配列 - 上記のいずれか。服の色やクラスではありません。負の数 (通常は -1)、0xFFFF、"any"、空の文字列、または空の配列は、このフィルターを個別に無効にします。有効な数値のない無効な文字列は誰も見つかりません。ステータスの順序によって優先度が設定されるわけではありません。 5 フィルターは Enemy を選択しますが、NPC/モンスターは自動的には選択されません。実際の値はサーバーによって異なります。複数の値は、OR (数値 5、文字列 "5|6"、または数値/数値文字列のフラット配列) として結合されます。フラット配列と個々の引数を混在させることができます。値の順序に優先順位はありません。数値以外のトークンは除外されます。完全に間違ったマスクでは何も検出されません。ネストされた配列は数値ではないため、無効な要素として無視されます。多次元マスクはサポートされていません。
- `notoriety2` — オプションの追加マスク notoriety; notorietyと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety3` — オプションの追加マスク notoriety; notorietyと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety4` — オプションの追加マスク notoriety; notorietyと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety5` — オプションの追加マスク notoriety; notorietyと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety6` — オプションの追加マスク notoriety; notorietyと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety7` — オプションの追加マスク notoriety; notorietyと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety8` — オプションの追加マスク notoriety; notorietyと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety9` — オプションの追加マスク notoriety; notorietyと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety10` — オプションの追加マスク notoriety; notorietyと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety11` — オプションの追加マスク notoriety; notorietyと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety12` — オプションの追加マスク notoriety; notorietyと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety13` — オプションの追加マスク notoriety; notorietyと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety14` — オプションの追加マスク notoriety; notorietyと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety15` — オプションの追加マスク notoriety; notorietyと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety16` — オプションの追加マスク notoriety; notorietyと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety17` — オプションの追加マスク notoriety; notorietyと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety18` — オプションの追加マスク notoriety; notorietyと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety19` — オプションの追加マスク notoriety; notorietyと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety20` — オプションの追加マスク notoriety; notorietyと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety21` — オプションの追加マスク notoriety; notorietyと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety22` — オプションの追加マスク notoriety; notorietyと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety23` — オプションの追加マスク notoriety; notorietyと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety24` — オプションの追加マスク notoriety; notorietyと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety25` — オプションの追加マスク notoriety; notorietyと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety26` — オプションの追加マスク notoriety; notorietyと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety27` — オプションの追加マスク notoriety; notorietyと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety28` — オプションの追加マスク notoriety; notorietyと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety29` — オプションの追加マスク notoriety; notorietyと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety30` — オプションの追加マスク notoriety; notorietyと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。
- `notoriety31` — オプションの追加マスク notoriety; notorietyと同形状です。 OR を通じて以前のものと結合しますが、個別の半径、hue、Z、または優先度は設定しません。

## 戻り値

適切なものがない場合は、選択した mobile または 0 の Integer ～ serial。これは、graphic/type、見つかったオブジェクトの数、または TRUE/FALSE ではなく、ID です。found = TRUE ではなく、IF found <> 0 THEN を使用します。 ID が見つかると、UO.AddObject、UO.Attack、または UO.Follow に渡すことができますが、各ゲーム アクションは個別に呼び出されます。

## 動作

- 検索では、クライアントによって既にダウンロードされている mobiles のみが読み取られます。破壊されたレコードと Ignore は除外されます。呼び出し自体は、target を開いたり、攻撃したり、ターゲットに到達したり、サーバーにリモート オブジェクトを要求したりすることはありません。
- 距離は幾何学的な max(abs(dx),abs(dy)) であり、ルートの長さではありません。近接しているからといって、壁がないことや、別のフロアにアクセスできることは保証されません。返品時に状態が変わる場合がございます。
- ライフ、ステルス、視線は自動的にチェックされません。重要な場合は、GetMobiles を aliveOnly/visibleOnly または独自のチェックとともに使用してください。サーバーの Enemy ステータスは、NPC の対象にはなりません。
- FindItem、FindCount、または GetFoundItems は変更されません。これらのフィールドには、以前の他のコマンドの結果が含まれる場合があります。返された ID を直接使用します。
- 少なくとも 2 つの引数: distance、notoriety。最大 32: マスクの半径と最大 31。より多くの値を指定するには、フラット配列を 1 つの引数として渡します。フィルタの削除: -1/any/0xFFFF/空の文字列または空の配列を個別に削除します。特定のコードが隣り合ってリストされている場合、それらのコードには制限が適用されます。
- selfを除きます。差分 Z の制限として UO.FindVertical() に準拠します。このコマンドには maxZ パラメータはありません。等しい場合、常に最も近いもの、小さい方の serial が選択されます。 notoriety の後の引数は、nearest や body ではなく、依然として notoriety です。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. RegisterCompactSearchApi

引数とパラメータ名の正確な数を記録します。

オプションは、同様の名前を持つ別のコマンドのオプションにはなりません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterCompactSearchApi`.

#### 2. FindFilteredMobileSerial

リクエストマスクと制約を準備します。

最初に一致した serial または Integer 0 を返します。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindFilteredMobileSerial`.

#### 3. ParseIntMask

スカラーとフラット マスク要素を整数のセットに変換します。

完全に間違ったマスクは不一致マーカーを受け取ります。ネストされた配列は 0 にはなりません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 4. CombineMask

個々の引数と渡されたフラット配列の要素を連結します。

最初の distance はマスクに含まれません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CombineMask`.

#### 5. FilterMobiles

self/Ignore を削除し、距離、Z、および許可されている notoriety をチェックします。

結果は距離、次に serial で並べ替えられます。 FindItem は更新されません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

この例では、既成のプロシージャと完全なユーザー定義関数を示します。内部 C# メソッドは、BASIC とは別に呼び出されません。


## 使用例

### 最も近いターゲットを選択し、その名前を保存します

```vb
SUB Main()
    # 12 は半径で、5|6 は body ではなく、Enemy または Murderer です。
    VAR found = UO.FindByNotoriety(12, "5|6")
    IF found <> 0 THEN
        UO.AddObject("opponent", found)
        UO.Print("Selected: " + UO.GetName(found))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 保存した opponent は後で使用できます。この例では攻撃しません。ターゲットが X/Y に近い場合でも、現在の FindVertical も適用されます。

### 配列からのステータスのリストと別のコード

```vb
SUB Main()
    DIM allowed[0]
    allowed[0] = 5
    VAR found = UO.FindByNotoriety(8, allowed, 6)
    # これは別のゲーム アクションであり、検索の一部ではありません。
    IF found <> 0 AndAlso NOT UO.IsDead(found) THEN
        UO.Attack(found)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- allowed には Enemy が含まれており、別の 6 には Murderer が追加されます。ステータスは優先度によって並べ替えられるのではなく、結合されます。この例では、生きているのが見つかった mobile に対する攻撃をリクエストしています。サーバー ルールによって何が許容されるかが決まります。

### 同じ高さでのフル検索機能

```vb
SUB Main()
    VAR found = FindOpponentAtSameLevel(10)
    IF found <> 0 THEN
        UO.AddObject("same_level", found)
    END IF
END SUB

FUNCTION FindOpponentAtSameLevel(radius)
    # このruntimeの設定を保存し、検索後に復元します。
    VAR previous = UO.FindVertical()
    TRY
        UO.FindVertical(0)
        RETURN UO.FindByNotoriety(radius, "5|6")
    FINALLY
        UO.FindVertical(previous)
    END TRY
END FUNCTION
```

**パラメーターと実行の説明:**

- radius — セル内の X/Y の半径。 FindVertical(0) には同じ Z が必要です。これは床や壁の検査ではありません。この関数は ID/0 を返し、Finally はスクリプトの他の部分の設定を保存します。

---

[ru](API-UO-FindByNotoriety) · [en](API-UO-FindByNotoriety-en) · [uk](API-UO-FindByNotoriety-uk) · [de](API-UO-FindByNotoriety-de) · [fr](API-UO-FindByNotoriety-fr) · [it](API-UO-FindByNotoriety-it) · [es](API-UO-FindByNotoriety-es) · [zh-tw](API-UO-FindByNotoriety-zh-tw) · [ja](API-UO-FindByNotoriety-ja) · [ko](API-UO-FindByNotoriety-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
