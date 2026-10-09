# UO.MoveItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

すべての適切なアイテムをあるコンテナから別のコンテナまたは地面に直接移します。項目は graphic および hue によって選択されます。各スタックは完全に転送されます。これは物を運ぶことであり、キャラクターが歩くことではなく、MassMove のインタラクティブな組み込みでもありません。

## 正確な構文

```text
UO.MoveItems(Container:Any, ItemsType:Any, ItemsColor:Any, MoveIntoID:Any, X:Any, Y:Any, Z:Any, DelayMS:Any) -> Any
```

## パラメーター

- `Container` — 元のコンテナーの Serial (backpack、"backpack"、名前 AddObject、または hex-ID など)。コンテンツはすでにダウンロードされている必要があります。 0 は有効なソースではありません。 ground はキャラクターの周囲のものを選択しません。バックパックの場合は、self ではなく、backpack を指定してください。
- `ItemsType` — アイテムの Graphic (例: 0x0EED - ゴールド)。 ID のものではなく、mobile の本体でもありません。負の数または 0xFFFF - すべてのタイプ。配列/型マスクは受け入れられません。
- `ItemsColor` — Hueのこと。 -1 (または別の負の数) および 0xFFFF - 任意。 0 - hue 0 のみ。 serialでもnotorietyでもありません。
- `MoveIntoID` — 宛先コンテナまたはオブジェクトのエイリアスの Serial。バックパック用 - backpack。土地の場合 - 番号 0 (または ground/"ground"/UO.Ground())。送信元と宛先は異なっていなければなりません。このコマンドの -1 は、backpack の短縮形ではありません。 Self - serial mobile、バックパックは自動的に交換されません。
- `X` — コンテナがゼロ以外の場合、位置はガンプの内側になります。 -1、-1 配置はサーバーに任せます。地上では、世界座標は 0..65535 であり、両方とも必須であり、負ではありません。ゲーム世界の画面ピクセルでも、ルートの終点でもありません。
- `Y` — コンテナがゼロ以外の場合、位置はガンプの内側になります。 -1、-1 配置はサーバーに任せます。地上では、世界座標は 0..65535 であり、両方とも必須であり、負ではありません。ゲーム世界の画面ピクセルでも、ルートの終点でもありません。
- `Z` — 地面に置いたときの世界の高さ。サイトの実際の高度を使用します (プロトコル範囲 -128..127)。コンテナの例では、0が示されています。これは機器レイヤのインデックスではありません。
- `DelayMS` — 受け付けられたリクエスト間の遅延 (ミリ秒単位)。実際には、max(GrabDelay, max(0, DelayMS));最後の転送が送信された後も待機が発生します。 350 は 350 項目を意味するものではなく、350 ミリ秒以内の確認を保証するものでもありません。

## 戻り値

少なくとも 1 つの転送リクエストが受け入れられた場合、Any 登録は実際には Integer 1/TRUE を返し、それ以外の場合は 0/FALSE を返します。これはアイテムの数ではなく、すべての一致が引き継がれることを保証するものでもありません。サーバーが応答したら、内容を確認します。緊急キャンセルは手順を中断するため、FALSE を返す必要はありません。

## 動作

- 8 つの引数はすべて必須です。元のコンテナの直接の子のリストが一度作成されます。再帰的な走査はありません。バッグがリストに追加されると、開梱されるのではなく、その内容とともに 1 つのアイテムとして移動されます。
- 各一致の現在のスタック全体を取得します。アイテムまたはユニットの数の制限は、このコマンドでは設定されません。このようなシナリオについては、[UO.MassMove](API-UO-MassMove-ja) を参照してください。 Ignore は、このサンプルの追加フィルターとしては使用されません。
- 各アクションの前に、アイテムがまだ元のコンテナ内にあるかどうかが再チェックされます。コンテナ自体/子孫内でコンテナをネストすることが禁止されており、アイテムが利用できない場合はスキップされる可能性があります。キューはトランザクションではありません。すでに送信されたアクションはロールバックされません。
- source=0 の場合、同一の source/destination、または負の X/Y を持つグランドは 0 を返し、エラーを報告します。サーバーは解像度、範囲、容量、および最終結果を決定します。物を持ち上げた状態で他の作業を同時に行わないでください。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. ExecuteClientApiCompatibility

ブランチ内で、MoveItems は 8 つの引数を変換し、bridge.MoveItems を呼び出します。

スクリプト自体はルートを構築したり、歩いたりしません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. MoveContainerItems

type/hue によって直接コンテンツを選択します。利用可能なアイテムごとに転送を要求し、遅延を許容します。

選択および送信されたアイテムをカウントします。外向き MoveItems は、Sent > 0 のみを 1/0 として返します。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `MoveContainerItems`.

#### 3. TryMoveItemRequest

アイテム/割り当てをチェックし、スタック全体を取得して、DropItem を送信します。

座標は、コンテナが serial であるか ground=0 であるかによって異なります。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `TryMoveItemRequest`.

例では、既存のコンテナと明示的な座標を指定します。最終的なコンテンツはサーバーの更新によって確認されます。


## 使用例

### 選択した宝箱からゴールドを集めてバックパックに入れます

```vb
SUB Main()
    # あらかじめオリジナルチェストを開いてtargetを選択してください。
    VAR source = ASC(UO.GetSerial("lasttarget"), 0)
    IF source = 0 OrElse source = backpack OrElse NOT UO.Exists(source) THEN
        RETURN
    END IF
    # source, gold type, any hue, backpack, auto X/Y, Z, delay ms.
    VAR sent = UO.MoveItems(source, 0x0EED, -1, backpack, -1, -1, 0, 350)
    IF sent = FALSE THEN
        UO.Print("No gold transfer request was accepted")
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 0x0EED - type ゴールド; -1 ～ ItemsColor - 任意の hue。 backpack 以降の -1、-1 は、地上ではなくガンプ内の自動位置です。 350 ms - GrabDelay を考慮した、必要な最小遅延。まっすぐに積み重ねられた金はすべて丸ごと取り出されます。

### 包帯を胸ガンパの指定された位置に置きます。

```vb
SUB Main()
    # 開始する前に、目的のチェストを開いてtargetを選択します。
    VAR destination = ASC(UO.GetSerial("lasttarget"), 0)
    IF destination = 0 OrElse destination = backpack OrElse NOT UO.Exists(destination) THEN
        RETURN
    END IF
    # 30、40 - destination ウィンドウ内の座標。
    VAR sent = UO.MoveItems(backpack, 0x0E21, -1, destination, 30, 40, 0, 350)
    IF sent <> 0 THEN
        UO.Print("Transfer requested; verify the destination contents")
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 0x0E21 - 包帯、人体ではありません。 backpack - ソース、destination - serial チェスト。すべての一致は 1 つのポイント 30、40 に送信されます。サーバーはスタックをマージしたり、位置を調整したりできます。

### 選択した type のすべてのストレート スタックを地面に並べて配置します

```vb
FUNCTION DropTypeBesideMe(itemType)
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN FALSE
    END IF
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    # 0 - 地球。 X/Y/Z は世界の座標であり、ガンプではありません。
    RETURN UO.MoveItems(backpack, itemType, -1, 0, x, y, z, 350)
END FUNCTION

SUB Main()
    # 例はゴールドをレイアウトします。始める前にフリーセルを確認してください X+1/Y.
    IF NOT DropTypeBesideMe(0x0EED) THEN
        UO.Print("No ground drop request was accepted")
    END IF
END SUB
```

**パラメーターと実行の説明:**

- itemType 数量ではなく種類を指定します。そのストレートスタックはすべてバックパックに入れて持ち運ばれます。 X+1/Y/Z - 同じ高さにある隣接点の例: 斜面/壁の場合は、正しい座標を選択します。 0 任命は世界体制にとって必須である。 TRUE リリースされたバックパックについてではなく、受け入れられたリクエストについてのみ話します。

---

[ru](API-UO-MoveItems) · [en](API-UO-MoveItems-en) · [uk](API-UO-MoveItems-uk) · [de](API-UO-MoveItems-de) · [fr](API-UO-MoveItems-fr) · [it](API-UO-MoveItems-it) · [es](API-UO-MoveItems-es) · [zh-tw](API-UO-MoveItems-zh-tw) · [ja](API-UO-MoveItems-ja) · [ko](API-UO-MoveItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
