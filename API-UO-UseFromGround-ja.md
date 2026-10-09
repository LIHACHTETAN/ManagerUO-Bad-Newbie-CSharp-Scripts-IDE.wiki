# UO.UseFromGround

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

地上/世界で指定された graphic のオブジェクトを検索し、即座にその適用を引き起こします。通常、バックパックを開けるなど、近くにある物体に使用されます。この runtime の重要な機能: 検索は FindType に基づいており、body などの mobile も見つけることができます。これは厳密には item ～ only のサンプルではありません。明示的な半径と最も近い選択を持つ項目の場合は、UseType(..., ground, ...) を使用します。

## 正確な構文

```text
UO.UseFromGround(type:Any) -> Integer
UO.UseFromGround(type:Any, color:Any) -> Integer
```

## パラメーター

- `type` — 必須 graphic。たとえば、0x0E75 はバックパックです。数値または数値の hex 文字列。負の数/0xFFFF - 任意の graphic。 0x0190 (男性) や 0x0191 (女性) などのボディ値は mobile を選択できます。 type アイテムの代わりに使用しないでください。このフォームでは2種類を同時に送信することはできません。
- `color` — オプションの hue、デフォルトは -1 (任意)。負の数/0xFFFF - 任意、0 - hue 0 のみ。他のパラメータはありません。container、distance、nearest、および maxZ はこのコマンドに追加されません。

## 戻り値

Integer - 最初に見つかったオブジェクトの serial は、UseObject または 0 に渡されます。これはオブジェクトの数ではなく、graphic や TRUE/FALSE でもありません。オブジェクトは見つかったかもしれませんが、サーバーがその使用を許可していない可能性があります。 id <> 0 と個別に期待されるゲーム効果を確認してください。

## 動作

- 現在の FindDistance および FindVertical を使用し、Ignore を考慮します。検索コンテナは ground として固定され、ネストされたコンテンツは走査されません。 Mobiles には self は含まれません。寿命/可視性/notoriety には個別の制限はありません。
- すべての検索一致で FindItem/FindCount/GetFoundItems を更新しますが、最初の結果のみが適用されます。最も近いものは保証されません。ワールドアイテムはmobilesの前にチェックされます。
- バックパック内のアイテムを拾うことはなく、キャラクターを移動させず、サーバーの応答や target の終了を待ちません。一致するものがない場合は、メッセージを出力します。何もせずに検索するには、[UO.FindType](API-UO-FindType-ja) を使用します。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. UseFromGround

type、color、ground=1、default range、recursive=falseをbridge.FindTypeに転送します。

ゼロ以外の場合、serial は UseObject を呼び出し、この serial を返します。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `UseFromGround`.

#### 2. FindType

Find* をリセットし、ワールド オブジェクトを巡回してから、同じフィルターを使用して mobiles を巡回します。

すべての一致をログに記録し、最初の ID を返します。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindType`.

次のヘルパーは、検索設定を一時的に変更し、Finally に復元します。


## 使用例

### 寝かせたスタンダードタイプのバックパックを開く

```vb
# 寝かせたスタンダードタイプのバックパックを開く
#
# 地上/世界で指定された graphic のオブジェクトを検索し、即座にその適用を引き起こします。通常
# バックパックを開けるなど、近くの物体に使用されます。重要な機能
# この runtime: 検索は FindType に基づいており、この body で mobile を見つけることもできます。それは違います
# 厳密には item ～ only のサンプルです。明示的な半径と最も近い選択範囲を持つアイテムの場合は、次を使用します。
# UseType(..., ground, ...).
#
# Integer - 最初に見つかったオブジェクトの serial は、UseObject または 0 に渡されます。これは数字ではありません
# オブジェクト、graphic や TRUE/FALSE ではありません。オブジェクトは見つかるかもしれませんが、サーバーがそれを拒否する可能性があります
# アプリケーション。 id <> 0 と個別に期待されるゲーム効果を確認してください。

SUB Main()
    # typeのみ。任意の hue。現行のFindDistance/FindVerticalを使用します。 bag - ID 最初
    # 結果であり、必ずしも最も近いものであるとは限りません。コンテンツはサーバーが許可した場合にのみ開きます。

    VAR bag = UO.UseFromGround(0x0E75)
    IF bag <> 0 THEN
        UO.AddObject("ground_bag", bag)
    ELSE
        UO.Print("No loaded ground backpack matches the search settings")
    END IF
END SUB
```

**パラメーターと実行の説明:**

- typeのみ。任意の hue。現行のFindDistance/FindVerticalを使用します。最初の結果の bag ～ ID ですが、必ずしも最も近いとは限りません。コンテンツはサーバーが許可した場合にのみ開きます。

### 希望の色のバックパックを同じ高さの隣に置きます

```vb
SUB Main()
    VAR oldDistance = UO.FindDistance()
    VAR oldZ = UO.FindVertical()
    TRY
        UO.FindDistance(2)
        UO.FindVertical(0)
        # 0x0044 は特定の hue であり、量や距離ではありません。
        VAR bag = UO.UseFromGround(0x0E75, 0x0044)
        IF bag <> 0 THEN
            UO.AddObject("colored_ground_bag", bag)
        END IF
    FINALLY
        UO.FindDistance(oldDistance)
        UO.FindVertical(oldZ)
    END TRY
END SUB
```

**パラメーターと実行の説明:**

- 検索は、2 つのセルと同じ Z に限定されます。色 0x0044 は例として示されています。これを商品の hue に置き換えてください。エラーが発生しても設定は復元されます。

### 明示的な検索範囲を使用した完全な関数

```vb
FUNCTION OpenGroundBagWithin(radius)
    VAR previous = UO.FindDistance()
    TRY
        UO.FindDistance(radius)
        RETURN UO.UseFromGround(0x0E75, -1)
    FINALLY
        UO.FindDistance(previous)
    END TRY
END FUNCTION

SUB Main()
    VAR selected = OpenGroundBagWithin(2)
    IF selected <> 0 THEN
        # 見た後は、別のコンテナではなく、このバックパックの窓を取り外してください。
        WAIT(3000)
        UO.CloseClientUIWindow(3, selected)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- radius は、3 番目の引数 UseFromGround ではなく、FindDistance を指定します。 3000 ms - 開くことの確認ではなく、例を表示する時間。ウィンドウタイプ 3 - コンテナ。この検索結果は Find* に残ります。

---

[ru](API-UO-UseFromGround) · [en](API-UO-UseFromGround-en) · [uk](API-UO-UseFromGround-uk) · [de](API-UO-UseFromGround-de) · [fr](API-UO-UseFromGround-fr) · [it](API-UO-UseFromGround-it) · [es](API-UO-UseFromGround-es) · [zh-tw](API-UO-UseFromGround-zh-tw) · [ja](API-UO-UseFromGround-ja) · [ko](API-UO-UseFromGround-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
