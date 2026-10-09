# UO.UseType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

目的の graphic/type の項目を 1 つ検索し、適用します。たとえば、バックパックからポーションを飲んだり、近くのバックパックを開けたり、選択したコンテナからアイテムを使用したりできます。このコマンドはキャラクターの検索や移動を行いません。アイテムにスコープが必要な場合は、ターゲットを別途用意する必要があります。

## 正確な構文

```text
UO.UseType(ObjType:Any, Color:Any) -> Any
UO.UseType(type:Any, color:Any, container:Any) -> Integer
UO.UseType(type:Any, color:Any, container:Any, distance:Any) -> Integer
UO.UseType(type:Any, color:Any, container:Any, distance:Any, nearest:Any) -> Integer
UO.UseType(type:Any, color:Any, container:Any, distance:Any, nearest:Any, maxZ:Any) -> Integer
UO.UseType(type:Integer) -> Integer
UO.UseType(type:Integer, color:Integer) -> Integer
UO.UseType(type:Integer, color:String) -> Integer
UO.UseType(type:String) -> Integer
UO.UseType(type:String, color:Integer) -> Integer
UO.UseType(type:String, color:String) -> Integer
```

## パラメーター

- `type` — Graphic 項目: 数値または hex 文字列。たとえば、0x0F0C は治癒ポーションの一種、0x0E75 はバックパックです。これは serial または body キャラクターではありません。負の数または 0xFFFF では、任意の type が許可されます。意味のあるアクションを行うには、正確な graphic の方が優れています。
- `ObjType` — Graphic 項目: 数値または hex 文字列。たとえば、0x0F0C は治癒ポーションの一種、0x0E75 はバックパックです。これは serial または body キャラクターではありません。負の数または 0xFFFF では、任意の type が許可されます。意味のあるアクションを行うには、正確な graphic の方が優れています。
- `color` — Hue 項目、デフォルトは -1 (任意)。負の数または 0xFFFF を指定すると、フィルターが削除されます。 0は未塗装品を選択します。 notoriety ではなく、文字の色でもありません。
- `Color` — Hue 項目、デフォルトは -1 (任意)。負の数または 0xFFFF を指定すると、フィルターが削除されます。 0は未塗装品を選択します。 notoriety ではなく、文字の色でもありません。
- `container` — デフォルトの -1: バックパックとロードされたサブコンテナ。 "my"も同じ意味です。 "backpack" またはコンテナーの明示的な serial は、再帰的走査のルートを定義します。 ground/"ground"/UO.Ground()、数値 0/1 はワールドのオブジェクトのみを示します。 Self は backpack の同義語ではありません。明示的なバックパックを使用してください。不明または null のオブジェクト エイリアスはバックパックとして解決できます。まず、Exists 経由で転送されたコンテナを確認します。
- `distance` — 最大幾何学的範囲 X/Y。パスの長さではありません。デフォルトまたは負の引数 - FindDistance。 0 は同じセルを意味します。コンテナ内のアイテムの場合、クライアントは所有者までの距離を考慮します。
- `nearest` — デフォルト TRUE: 最も近いものを選択します。等しい場合、小さい方が serial です。 FALSE: ソートせずにトラバースしたときに最初に見つかったもの。アイテムの数や実行モードではありません。
- `maxZ` — ワールドの高さ Z とキャラクターの間の最大絶対差。デフォルトまたは負の引数 - FindVertical。 0 には同じ Z が必要です。バッグ内のアイテムは地面にある外箱の高さ、または所有者キャラクターが使用されます。内部ガンプ座標はワールド座標とみなされません。これは高さのフィルターであり、歩きやすさや視線のチェックではありません。

## 戻り値

Integer - UseObject が呼び出される項目の serial。一致するものがない場合は 0。 ReturnKind Any に登録しても、実際には数値が返されます。これは、TRUE/FALSE またはサーバー使用の確認ではありません。used = TRUE ではなく、used <> 0 を確認してください。効果を成功させるには、ステータス、コンテンツ、またはログを個別にチェックする必要があります。

## 動作

- 1 から 6 引数まで。範囲を設定するには、color および container も指定します。 maxZ を指定するには、6 つの位置をすべて入力します。配列 type、マスク |また、追加の目標はこのコマンドでは受け入れられません。
- Integer/String の通常の形式と拡張形式は CompactUseType を使用します: items、Ignore、距離と高さのみ。コンテナは、すでにロードされているコンテンツを再帰的に走査します。積載コンテナは自動的には開きません。 FindItem/FindCount/GetFoundItems はこのブランチでは更新されません。
- 共有所有者とコンテナーの高さは、各スタックの走査を繰り返すことを避けるために、呼び出しごとに 1 回計算されます。円形または過度に深いコンテナーのチェーン (ルートが見つからない 128 リンク) は、高さの一致として使用されません。
- 2 つの Any の互換性のある共有登録は保持されます。ナップサック経由で FindType を使用して通話を bridge.UseType にルーティングし、Find* を更新し、最初の結果を選択します。予測可能でコンパクトな形式を実現するには、不適切な値型の暗黙的な変換ではなく、Integer/String を使用してください。
- UseObject はキャスト アクションを送信しますが、コマンドは target、回復、飲酒、ウィンドウのオープン、またはサーバーの障害を待機しません。検索範囲はサーバーが許可する使用範囲を拡張するものではありません。
- 一致するものがない場合、コンパクト形式はメッセージを出力し、0 を返します。キャラクター/つながりがない場合、結果は行為の許可とは見なされません。正確な ID には、[UO.UseObject](API-UO-UseObject-ja) を使用します。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. CompactUseType

パラメーターの変換、項目の取得、フィルター type/hue/Ignore/distance/Z の適用を行います。

serial を 1 つ選択し、UseObject を呼び出します。 Find* は入力されません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactUseType`.

#### 2. EnumerateUseTypeItems

ground に対して GetWorldItems を取得するか、リプレイ保護を使用してルートおよびネストされた項目の GetContent をバイパスします。

クライアントデータのみ。 contents は不足しているものを要求しません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `EnumerateUseTypeItems`.

#### 3. ResolveUseTypeWorldHeight

ContainerOf を外側のコンテナまたは mobile に登って、そのワールド Z を読み取ります。

共通ルートは呼び出しごとにキャッシュされます。ループや深すぎるチェーンは許可されません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ResolveUseTypeWorldHeight`.

#### 4. UseType

一般的な互換形式 Any/Any は、backpack からの FindType の最初の結果を適用します。

serial/0 を返し、Find* を更新します。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `UseType`.

この例では、正確な数値引数をコンパクトな形式で使用しています。アイテムの選択とゲーム効果の確認は別の段階です。


## 使用例

### バックパックから回復ポーションを使用する

```vb
SUB Main()
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN
    END IF
    # 唯一のパラメータは type です。どのカラーでも、根幹はバックパックです。
    VAR used = UO.UseType(0x0F0C)
    IF used = 0 THEN
        UO.Print("No matching healing potion in the loaded backpack")
    ELSE
        # used — 回復した体力の量ではなく、使用されたアイテムの ID。
        UO.Print("Potion use requested; check health and the game message")
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 0x0F0C は標準タイプの治癒ポーションの一例です。サーバーは、キャラクターの状態、待ち時間、または独自のルールによりアクションを拒否する場合があります。色と範囲は個別に指定されていません: defaults が適用されます。

### 2マス以内の地面にある最も近いバックパックを開ける

```vb
SUB Main()
    # type, hue, ground, radius, nearest, maxZ.
    VAR bag = UO.UseType(0x0E75, -1, ground, 2, TRUE, 4)
    IF bag <> 0 THEN
        UO.AddObject("nearby_bag", bag)
    ELSE
        UO.Print("No suitable ground backpack within the selected bounds")
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 0x0E75 - type バックパック、-1 - 任意の hue、ground - ワールド オブジェクト。 2 - セル X/Y、TRUE - 最も近い、4 - 差 Z。 bag ～ ID を返します。コンテンツへのアクセスはサーバーによって決定されます。チームはバックパックを拾わない。

### 事前に選択したコンテナからアイテムを使用する

```vb
FUNCTION UseFromNamedSupply(itemType)
    VAR source = ASC(UO.GetSerial("supply"), 0)
    IF source = 0 OrElse NOT UO.Exists(source) THEN
        RETURN 0
    END IF
    # 内容物をロードするには、事前にコンテナを開封する必要があります。
    # 0 - 正確な hue、2 - 半径、FALSE - ソートなし、16 - 公差 Z。
    RETURN UO.UseType(itemType, 0, source, 2, FALSE, 16)
END FUNCTION

SUB Main()
    # 開始する前に、目的のコンテナを選択してゲーム内で開きます。
    VAR source = ASC(UO.GetSerial("lasttarget"), 0)
    IF source = 0 OrElse NOT UO.Exists(source) THEN
        RETURN
    END IF
    UO.AddObject("supply", source)
    VAR used = UseFromNamedSupply(0x0F0C)
    IF used = 0 THEN
        UO.Print("Supply item was not found with these filters")
    END IF
END SUB
```

**パラメーターと実行の説明:**

- itemType - graphic のもの、source - 別の serial コンテナ。ヘルパーは、UseType と同じ serial/0 を返します。拾得物であっても、他人のコンテナやリモートのコンテナからの使用がサーバーによって禁止されている場合があります。

---

[ru](API-UO-UseType) · [en](API-UO-UseType-en) · [uk](API-UO-UseType-uk) · [de](API-UO-UseType-de) · [fr](API-UO-UseType-fr) · [it](API-UO-UseType-it) · [es](API-UO-UseType-es) · [zh-tw](API-UO-UseType-zh-tw) · [ja](API-UO-UseType-ja) · [ko](API-UO-UseType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
