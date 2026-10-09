# UO.GetNextStepZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

指定された方向の次のステップの推定高さを計算します。

## 正確な構文

```text
UO.GetNextStepZ(CurrX:Any, CurrY:Any, DestX:Any, DestY:Any, WorldNum:Any, CurrZ:Any) -> Integer
```

## パラメーター

- `CurrX` — 初期ワールド X、通常は UO.GetX()。
- `CurrY` — 初期ワールド Y、通常は UO.GetY()。
- `DestX` — 目的地はX。特定のステップを確認するには、隣接するセルを通過します。
- `DestY` — Y 宛先; DestX と組み合わせて、完全なルートではなく 1 つのステップの方向を指定します。
- `WorldNum` — カード/ファセット番号; UO.WorldNum()を使用してください。現在ロードされているカードのみが読み取られます。
- `CurrZ` — 初期の高さ Z、通常は UO.GetZ();幾何学的計算では、-128..127 の範囲を使用します。

## 戻り値

Integer — 次のステップの計算された Z。 0 および負の数は有効な高さです。キャラクターまたは他の0カードが無効化された場合。このメソッドは、合格できない場合でも Z チェック コンポーネントを返します。番号自体は通過を確認するものではありません。フラグと高さを一緒に使用するには、IsWorldCellPassable を使用し、[0]/[1] を読み取ります。

## 動作

- このコマンドはローカル マップを読み取り、移動や target をトリガーしません。マップのサイズ外のセルは、隣接する列のセルに置き換えられません。
- Z、graphic/typeの高さ、hueの色、フラグ、装備レイヤーにより意味が異なります。 Null graphic または Z=0 は有効なデータである可能性があります。結果フォームを確認してください。
- 計算は一歩も進まず、ドアも開きません。ローカルのジオメトリをチェックします。サーバーが実際の動きを拒否する可能性があります。 bridge が Z を返さない場合は、CurrZ が使用されます。

### 内部関数: 呼び出しから結果まで

これは実際の C# クライアント メソッドのチェーンです。内部メソッドの名前は、追加の UO コマンドではありません。実行するコードとすべてのサポート手順を以下に示します。

#### 1. ExecuteClientApiCompatibility

ブランチ GetNextStepZ は 6 つの引数を解析します。接続がない場合、または別のカードが 0 を返します。

CurrX/CurrY/CurrZ/DestX/DestY/WorldNumをCheckWorldStepに転送します。 [0] ではなく [1] を選択します。結果が短い場合は、CurrZ を返します。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. CheckWorldStep

ゲーム ストリーム上では、マップ/Pathfinder を確認し、座標差の符号に基づいて方向を決定し、元の Z を範囲 sbyte に制限します。

CanWalkForQuery は隣接セルと Z を計算します。 [passable、z] を返します。不足しているカード/Pathfinder は [0,CurrZ] を与え、X/Y - [1,CurrZ] と一致します。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `CheckWorldStep`.

#### 3. CanWalkForQuery

自動パスを実行せずに、ローカル ジオメトリ ルールに対して単一の遷移をテストします。

通過可能性を返し、X/Y/Zを参照で変更します。このチェックは、他の人のアクティブなスクリプト ルート フィルターを継承しません。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CanWalkForQuery`.

#### 4. GetChunk2

マップブロックのX/Yとloadフラグを取得します。線形インデックスを計算する前に両方の軸をチェックします。負で大きすぎる座標は null になります。

ロード/再利用された Chunk または null を返します。 load=true の場合、リソースからブロックを読み取ることができます。コールド リーディングには厳密な時間保証がありません。

Исходник проекта: `src/ClassicUO.Client/Game/Map/Map.cs`; функция `GetChunk2`.

読み取りによってキャラクターが移動したり、サーバーにコマンドが送信されたりすることはありません。ジオメトリはリクエスト間で変化します。結果の配列はこの読み取りの結果であり、変更へのサブスクリプションではありません。


## 使用例

### 東側の階段の推定高さを調べる

```vb
# 東側の階段の推定高さを調べる
#
# 指定された方向の次のステップの推定高さを計算します。
#
# Integer — 次のステップの計算された Z。 0 および負の数は有効な高さです。キャラクターまたは他の0カードが無効化された場合。このメソッドは、合格できない場合でも Z チェック
# コンポーネントを返します。番号自体は通過を確認するものではありません。フラグと高さを一緒に使用するには、IsWorldCellPassable を使用し、[0]/[1] を読み取ります。

SUB Main()
    # 6 つのパラメータ: 元の X/Y、隣接 X/Y、マップ、元の Z。 nextZ - TRUE/FALSE ではなく、高さです。

    # 6 つのパラメータ: 元の X/Y、隣接 X/Y、マップ、元の Z。 nextZ - TRUE/FALSE ではなく、高さです。
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z)
    UO.Print('Candidate Z: ' + CStr(nextZ))
END SUB
```

**パラメーターと実行の説明:**

- 6 つのパラメータ: 元の X/Y、隣接 X/Y、マップ、元の Z。 nextZ - TRUE/FALSE ではなく、高さです。

### 地形フラグと高度を合わせて取得する

```vb
# 地形フラグと高度を合わせて取得する
#
# 指定された方向の次のステップの推定高さを計算します。
#
# Integer — 次のステップの計算された Z。 0 および負の数は有効な高さです。キャラクターまたは他の0カードが無効化された場合。このメソッドは、合格できない場合でも Z チェック
# コンポーネントを返します。番号自体は通過を確認するものではありません。フラグと高さを一緒に使用するには、IsWorldCellPassable を使用し、[0]/[1] を読み取ります。

SUB Main()
    # IsWorldCellPassable には、7 つの引数の順序が異なります: CurrX、CurrY、CurrZ、DestX、DestY、DestZ、WorldNum。
    # 論理 1/0 - stepResult[0] のみ。 stepResult[1] と結果の GetNextStepZ は高さのままです。

    # IsWorldCellPassable には、7 つの引数の順序が異なります: CurrX、CurrY、CurrZ、DestX、DestY、DestZ、WorldNum。
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR stepResult = UO.IsWorldCellPassable(x, y, z, x + 1, y, z, UO.WorldNum())
    IF GetArrayLength(stepResult) = 2 THEN
        IF stepResult[0] = TRUE THEN
            UO.Print('Passable, Z: ' + CStr(stepResult[1]))
        ELSE
            UO.Print('Blocked')
        END IF
    END IF
END SUB
```

**パラメーターと実行の説明:**

- IsWorldCellPassable には、7 つの引数の順序が異なります: CurrX、CurrY、CurrZ、DestX、DestY、DestZ、WorldNum。
- 論理 1/0 - stepResult[0] のみ。 stepResult[1] と結果の GetNextStepZ は高さのままです。

### 真の高度とは別にシャットダウン 0

```vb
# 真の高度とは別にシャットダウン 0
#
# 指定された方向の次のステップの推定高さを計算します。
#
# Integer — 次のステップの計算された Z。 0 および負の数は有効な高さです。キャラクターまたは他の0カードが無効化された場合。このメソッドは、合格できない場合でも Z チェック
# コンポーネントを返します。番号自体は通過を確認するものではありません。フラグと高さを一緒に使用するには、IsWorldCellPassable を使用し、[0]/[1] を読み取ります。

SUB Main()
    # 通話は、既知の接続がある場合にのみ行われます。チェックと読み取りの間に接続が失われる可能性があります。 Z=0 はまだ成功コードではありません。

    # 通話は、既知の接続がある場合にのみ行われます。チェックと読み取りの間に接続が失われる可能性があります。 Z=0 はまだ成功コードではありません。
    IF UO.Connected() = TRUE THEN
        VAR x = UO.GetX()
        VAR y = UO.GetY()
        VAR z = UO.GetNextStepZ(x, y, x, y + 1, UO.WorldNum(), UO.GetZ())
        UO.Print('South candidate Z: ' + CStr(z))
    ELSE
        UO.Print('Character disconnected')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 通話は、既知の接続がある場合にのみ行われます。チェックと読み取りの間に接続が失われる可能性があります。 Z=0 はまだ成功コードではありません。

---

[ru](API-UO-GetNextStepZ) · [en](API-UO-GetNextStepZ-en) · [uk](API-UO-GetNextStepZ-uk) · [de](API-UO-GetNextStepZ-de) · [fr](API-UO-GetNextStepZ-fr) · [it](API-UO-GetNextStepZ-it) · [es](API-UO-GetNextStepZ-es) · [zh-tw](API-UO-GetNextStepZ-zh-tw) · [ja](API-UO-GetNextStepZ-ja) · [ko](API-UO-GetNextStepZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
