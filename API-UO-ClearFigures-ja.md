# UO.ClearFigures

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

すべてのカスタム マップ形状とその runtime エントリを削除します。

## 正確な構文

```text
UO.ClearFigures() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 戻り値はありません。

## 動作

- WorldMapGump.ClearYokoMapFiguresとstate.MapFiguresをクリアします。ベースマップとUserStaticsは変更されません。
- ClearYokoMapFigures はプロセス内の静的コレクション WorldMapGump をクリアし、その後コマンドは MapFigures の runtime state をクリアします。このクリーンアップの範囲は、呼び出し元のスクリプトの名前だけでなく、クライアント コレクション全体によって決まります。
- 通常のユーザー地図マーカー（userMarkers.usr）は保持されます。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

すべてのカスタム マップ形状とその runtime エントリを削除します。この段階で、`ClearMapFigures` が呼び出されます。 `MapFigures` のステータスが読み取られるか変更されます。 WorldMapGump.ClearYokoMapFigures と state.MapFigures をクリーニングします。ベースマップとUserStaticsは変更されません。 通常のユーザー地図マーカー（userMarkers.usr）は保持されます。

```csharp
case "clearfigures":
                    bridge.ClearMapFigures();
                    state.MapFigures.Clear();
                    return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. ClearMapFigures

`ClearMapFigures` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void ClearMapFigures() => Invoke(WorldMapGump.ClearYokoMapFigures);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `ClearMapFigures`.

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### クリア状態

```vb
# クリア状態
#
# すべてのカスタム マップ形状とその runtime エントリを削除します。
#
# Unit - 戻り値はありません。

SUB Main()
    # すべてのカスタム マップ形状とその runtime エントリを削除します。

    # すべてのカスタム マップ形状とその runtime エントリを削除します。
    UO.ClearFigures()
END SUB
```

**パラメーターと実行の説明:**

- すべてのカスタム マップ形状とその runtime エントリを削除します。

### セットアップ後クリア

```vb
# セットアップ後クリア
#
# すべてのカスタム マップ形状とその runtime エントリを削除します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 現在のマップのローカル形状を作成してから、すべてのカスタム形状を削除します。

    # 現在のマップのローカル形状を作成してから、すべてのカスタム形状を削除します。
    DIM figure(9)
    figure[0] = 0
    figure[1] = 0
    figure[2] = UO.GetX()
    figure[3] = UO.GetY()
    figure[4] = figure[2] + 1
    figure[5] = figure[3] + 1
    figure[6] = 0
    figure[7] = 0
    figure[8] = 0
    figure[9] = UO.WorldNum()
    VAR figureId = UO.AddFigure(figure)
    UO.ClearFigures()
END SUB
```

**パラメーターと実行の説明:**

- 現在のマップのローカル形状を作成してから、すべてのカスタム形状を削除します。

### 再洗浄

```vb
# 再洗浄
#
# すべてのカスタム マップ形状とその runtime エントリを削除します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 空のセットをクリアすることは許容され、新しい設定は作成されません。

    # 空のセットをクリアすることは許容され、新しい設定は作成されません。
    UO.ClearFigures()
    UO.ClearFigures()
END SUB
```

**パラメーターと実行の説明:**

- 空のセットをクリアすることは許容され、新しい設定は作成されません。

---

[ru](API-UO-ClearFigures) · [en](API-UO-ClearFigures-en) · [uk](API-UO-ClearFigures-uk) · [de](API-UO-ClearFigures-de) · [fr](API-UO-ClearFigures-fr) · [it](API-UO-ClearFigures-it) · [es](API-UO-ClearFigures-es) · [zh-tw](API-UO-ClearFigures-zh-tw) · [ja](API-UO-ClearFigures-ja) · [ko](API-UO-ClearFigures-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
