# UO.FindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ダウンロードしたアイテム、または複数の type/hue にわたる mobiles を検索します。最初の serial を文字列として返し、FindItem、FindCount、および GetFoundItems の順序付けされた結果全体を保存します。

## 正確な構文

```text
UO.FindList(list:Any) -> String
UO.FindList(list:Any, container:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any, nearest:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, includeIgnored:Any) -> String
```

## パラメーター

- `list` — 空ではないセット名 AddFindList。または数値 type のフラット配列。または、 |、カンマ、セミコロン、またはスペースで区切られたタイプの文字列 ("0x0EED|0x0F7A" など)。配列/文字列型は hue を使用します。配列内の [type,hue] ペアはサポートされていません。 hue の場合は、名前付きセットを作成します。エントリの順序によって優先度が決まります。アイテムの Graphic/type は、serial ではなく、body mobile のいずれかです。通常、Integer 0..65535 (0x0EED を含む)。 -1 または 0xFFFF は、検索時に任意の type を意味します。エントリごとに 1 つの値を指定します。いくつかのタイプは個別の呼び出しによって追加されます。
- `container` — デフォルト -1: ルート コンテナがキャラクターであるアイテム (ネストされたバッグや装備を含む)。 "my" = -1。 ground、"ground"、UO.Ground()、数値 0 または 1 はワールドを選択します: 地上のアイテムと mobiles (self を除く)。コンテナー "backpack" または serial >1 は、再帰を行わずに直接コンテンツのみを検索します。オブジェクトのエイリアスは serial に解決されます。エイリアスが間違っていると 0 になる可能性があるので、事前に GetSerial で確認してください。
- `distance` — max(abs(dx),abs(dy)) に従った負でないセルの半径。対角 - 1 つのセル。 ground の検索に影響します。コンテナの直接の内容は距離によって制限されません。デフォルトでは、負の引数を指定すると、UO.FindDistance() が使用されます。 0 - 同じ X/Y。
- `notoriety` — デフォルトは -1、任意のコード。 1 つの数値、文字列 "5|6"、または数値のフラット配列で、許可されるコード mobiles を指定します。このフィルターでは、Items が除外されます。コード: 0 不明、1 innocent、2 ally、3 gray、4 criminal、5 enemy、6 murderer、7 invulnerable;関係の意味はサーバーによって決定されます。特定のコードのない空のマスク/any/-1 は制限されません。 wildcard とコードを混在させる場合、特定のコードには制限が残ります。数値以外のトークンは、有効なトークンの次に無視されます。誤ったトークンだけのマスクでは何も見つかりません。
- `nearest` — デフォルトはFALSEです。 FALSE/0: 書き込み優先順位は最初に list、次に優先順位が低い serial になります。 TRUE/1: 最初に距離、次に録画優先度、次に serial。これは命令であり、追加のフィルターではありません。
- `maxZ` — Z と文字間の許容可能な絶対差。デフォルトでは、または引数が負の場合、UO.FindVertical() が使用されます。 0 は同じ Z のみを許可します。明示的な serial コンテナ >1 の場合、ロードされたコンテナの Z を取得します (何もない場合は、Z のもの)。他のモードの場合 - Z 候補。 gump にあるものの座標はワールドの高さではありません。
- `includeIgnored` — デフォルトでは、特定の runtime の FALSE: Ignore から serial は除外されます。 TRUE/1 はこの検索にのみ含まれ、Ignore はクリアされません。

## 戻り値

String: 最初の結果の hex ～ serial (たとえば、"0x40000011")、または一致するものがない場合は空の文字列 ""。これは、type ではなく ID、数量ではなく Boolean です。result <> "" を確認してください。result = TRUE ではありません。通常の空ではないリクエストでは、FindItem は同じ ID を数値、FindCount() - distinct オブジェクトの数、GetFoundItems() - 数値 serial の配列として保存します。

## 動作

- 1 から 7 までの位置引数。スキップできるのは尾部のみです。 maxZ を指定するには、前述の引数を明示的に渡します。検索はローカルにロードされた状態に基づいて同期的に行われます。つまり、コンテナを開いたり、コンテンツをロードしたり、見通し線や可用性をチェックしたり、攻撃したりしません。
- 各オブジェクトは、複数のルールに一致する場合でも、一度だけ組み込まれます。その優先順位は、最初に一致したエントリです。不明な名前は型文字列として解析されようとします。 type/hue が読み取れない場合、変換エラーが発生します。
- 空でないクエリは、選択前に前の FindItem/FindCount/GetFoundItems をクリアします。一致しないと空の結果が残ります。例外: 空の配列または空の文字列 list は、検索を呼び出す前に "" を返し、以前の結果を保持します。このような呼び出し後の新しい結果として FindCount を考慮しないでください。
- AddFindList/ClearFindList/DeleteFindList の定義を変更しても、すでに見つかったセットは変更されません。この runtime の別の検索により、FindItem と配列全体が置き換えられるため、ネストされた検索の前に GetFoundItems を保存します。
- 定義は、指定されたスクリプト状態 runtime にあります。独立した他の runtime には独自のセットがあります。 IDE ウィンドウを閉じても、これらのルールはクリアされません。これは設定ファイルやグローバル ゲーム オブジェクトのリストではありません。
- AddFindList はエントリを最後に追加します。繰り返しは削除されません。セットを再プロビジョニングするには、まず ClearFindList("name") を呼び出します。定義を変更しても、受信済みの FindItem/FindCount/GetFoundItems はクリアされません。
- レコードにはテキスト フィールドが保存されます。数値リテラル 0x0EED は "3821" として保存され、文字列 "0x0EED" は "0x0EED" として保存されます。検索では両方のオプションが数値に変換され、DeleteFindList は保存されたテキストを正確に比較します。追加時も削除時も同じフォームを使用してください。
- FindList の不明な名前は空の登録セットではありません。エンジンはそれを数値型のリストとして解析しようとします。数値以外の名前を使用すると、変換エラーが発生します。最後のエントリを削除した後、その名前を検索する前に新しいセットを作成してください。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. CompactFindList

名前付きリストを解決するか型を解析し、defaults を置き換えます。コンテナとマスク notoriety を変換します。

個々の配列 type/hue とすべての制限を bridge.FindList に転送します。 serial は hex 文字列に変わります。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactFindList`.

#### 2. ParseIntMask

許可されたコードを収集します。 invalid-only マスクは特別なネガティブ マーカーを受け取ります。

このマーカーは、無制限の検索ではなく、一致がないことを示す必要があります。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 3. FindList

以前の結果をリセットし、type/hue、コンテナ、Ignore、距離、Z、notoriety をチェックします。

ロードされたオブジェクトのみを選択します。 invalid-only マスクはすぐに空の結果を残します。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindList`.

#### 4. MatchesFindContainer

自分のインベントリのルート、地面、および指定されたコンテナの直接の内容を区別します。

半径は ground モードで適用されます。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `MatchesFindContainer`.

#### 5. RegisterFound

ソート後、一致する serial とユニット数を全体結果に書き込みます。

最初の serial は戻り値を指定します。重複したオブジェクトは追加されません。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `RegisterFound`.

以下の BASIC ヘルパーは、結果のセットアップと使用方法を示しています。世界の内部コレクションの走査はクライアント内に残ります。


## 使用例

### 優先度に応じてリソースを選択し、スタックを 1 つ移動します

```vb
SUB BuildLoot()
    # セットのみをクリアすると、再度呼び出されたときに重複が防止されます。
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    VAR item = UO.FindList("loot", ground, 2, -1, FALSE, 5)
    IF item = "" THEN
        RETURN
    END IF
    # count=0: 選択したスタック全体。サーバーは転送の可能性をチェックします。
    VAR accepted = UO.MoveItem(item, 0, "backpack")
    IF accepted = 0 THEN
        UO.Print("Move was not accepted")
    END IF
END SUB
```

**パラメーターと実行の説明:**

- FALSE では、たとえ遠距離であっても、ゴールドが 2 番目の type よりも優先されます。半径 2 および maxZ=5 により候補が制限されます。物を受け取る権利を保証するものではありません。
- これは実際のゲーム アクションです。最初に見つかったオブジェクトのみが転送されます。結果 MoveItem は、サーバーが移動全体を確認したことを意味するものではありません。

### 2 つの notoriety から最も近い mobile を保存します

```vb
SUB Main()
    # 名前付きリストを持たないタイプの文字列、任意の hue。
    VAR target = UO.FindList("0x0190|0x0191", ground, 12, "5|6", TRUE, 10, FALSE)
    IF target <> "" THEN
        UO.AddObject("candidate", target)
        UO.Print("Candidate: " + UO.GetName(target))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 7 つのパラメータ: 2 つの body、ワールド、半径 12、コード 5 または 6、最も近いものから順、差分 Z は 10 以下、無視され除外されます。あるのは選択と保存だけです。攻撃スクリプトは適切な条件を個別にチェックする必要があります。

### 配列から複数の種類の株を数える

```vb
SUB Main()
    DIM types[1]
    types[0] = 0x0EED
    types[1] = 0x0F7A
    VAR first = UO.FindList(types, "backpack")
    VAR total = 0
    IF first <> "" THEN
        VAR items = UO.GetFoundItems()
        FOR EACH item IN items
            # ID -> この特定のスタックの量。
            total += UO.FindCount(item)
        NEXT
    END IF
    IF total < 100 THEN
        UO.Print("Stock below limit: " + CStr(total))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- DIM types[1] は、このエンジンにインデックス 0 および 1 を作成します。スタック数ではなく、2 つのタイプの単位が合計されます。 backpack は直接コンテンツに限定されます。インサートバッグはここには含まれません。

---

[ru](API-UO-FindList) · [en](API-UO-FindList-en) · [uk](API-UO-FindList-uk) · [de](API-UO-FindList-de) · [fr](API-UO-FindList-fr) · [it](API-UO-FindList-it) · [es](API-UO-FindList-es) · [zh-tw](API-UO-FindList-zh-tw) · [ja](API-UO-FindList-ja) · [ko](API-UO-FindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
