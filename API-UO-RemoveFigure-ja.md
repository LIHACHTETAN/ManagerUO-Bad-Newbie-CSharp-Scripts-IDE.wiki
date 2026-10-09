# UO.RemoveFigure

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ローカルマップ図をIDで削除します。

## 正確な構文

```text
UO.RemoveFigure(FigureID:Any) -> Any
```

## パラメーター

- `FigureID` — Integer ID、AddFigure によって返されます。これは serial アイテムでも、ID gump アイテムでもありません。

## 戻り値

Integer — bridge.RemoveMapFigure の結果: 遠くにある人物の存在に基づく 1/0。 Runtime レコードは、bridge の結果に関係なく削除されます。

## 動作

- 最初に bridge.RemoveMapFigure を呼び出し、次に state.MapFigures.Remove(id) を呼び出して、bridge の結果を返します。不明な ID はシェイプを作成せず、サーバー アクションをトリガーしません。
- 地図上のローカルな人物は世界の対象ではありません。他の形状とサーバーのジオメトリは変更されません。
- WorldMapGump はプロセス内の static 辞書に図形を保存します。同じ世界・プロファイルのスクリプト、チャット、マクロは GetPersistentState と ID カウンターを共有し、別の Manager プロセスは図形を共有しません。World.Clear/YokoScripts.Clear やプロファイル状態の読み込みは辞書を消去・復元せず、UserStatics だけを復元します。同じプロセスの世界・プロファイル切り替え後も worldNum に従って図形が残り、新状態が既存 ID を再利用する場合があります。ClearFigures は図形と現在の状態記録を消去します。成功はデータ保存・削除で、表示確認ではありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

ローカルマップ図をIDで削除します。

最初に bridge.RemoveMapFigure を呼び出し、次に state.MapFigures.Remove(id) を呼び出して、bridge の結果を返します。不明な ID はシェイプを作成せず、サーバー アクションをトリガーしません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. RemoveMapFigure

最初に bridge.RemoveMapFigure を呼び出し、次に state.MapFigures.Remove(id) を呼び出して、bridge の結果を返します。不明な ID はシェイプを作成せず、サーバー アクションをトリガーしません。

Integer — bridge.RemoveMapFigure の結果: 遠くにある人物の存在に基づく 1/0。 Runtime レコードは、bridge の結果に関係なく削除されます。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `RemoveMapFigure`.

#### 3. GetPersistentState

WorldMapGump はプロセス内の static 辞書に図形を保存します。同じ世界・プロファイルのスクリプト、チャット、マクロは GetPersistentState と ID カウンターを共有し、別の Manager プロセスは図形を共有しません。World.Clear/YokoScripts.Clear やプロファイル状態の読み込みは辞書を消去・復元せず、UserStatics だけを復元します。同じプロセスの世界・プロファイル切り替え後も worldNum に従って図形が残り、新状態が既存 ID を再利用する場合があります。ClearFigures は図形と現在の状態記録を消去します。成功はデータ保存・削除で、表示確認ではありません。

WorldMapGump はプロセス内の static 辞書に図形を保存します。同じ世界・プロファイルのスクリプト、チャット、マクロは GetPersistentState と ID カウンターを共有し、別の Manager プロセスは図形を共有しません。World.Clear/YokoScripts.Clear やプロファイル状態の読み込みは辞書を消去・復元せず、UserStatics だけを復元します。同じプロセスの世界・プロファイル切り替え後も worldNum に従って図形が残り、新状態が既存 ID を再利用する場合があります。ClearFigures は図形と現在の状態記録を消去します。成功はデータ保存・削除で、表示確認ではありません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 機能 `GetPersistentState`.

地図上のローカルな人物は世界の対象ではありません。他の形状とサーバーのジオメトリは変更されません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# ローカルマップ図をIDで削除します。
#
# Integer — bridge.RemoveMapFigure の結果: 遠くにある人物の存在に基づく 1/0。 Runtime レコード
# bridge の結果に関係なく削除されます。

Sub Main()
    # ローカルマップ図をIDで削除します。

    # ローカルマップ図をIDで削除します。
    UO.Print(UO.RemoveFigure(1))
End Sub
```

**パラメーターと実行の説明:**

- ローカルマップ図をIDで削除します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# ローカルマップ図をIDで削除します。
#
# Integer — bridge.RemoveMapFigure の結果: 遠くにある人物の存在に基づく 1/0。 Runtime レコード
# bridge の結果に関係なく削除されます。

Sub Main()
    # 最初に bridge.RemoveMapFigure を呼び出し、次に state.MapFigures.Remove(id) を呼び出してから戻ります
    # bridge - 結果。不明な ID はシェイプを作成せず、サーバー アクションをトリガーしません。

    # 最初に bridge.RemoveMapFigure を呼び出し、次に state.MapFigures.Remove(id) を呼び出して、bridge の結果を返します。不明な ID はシェイプを作成せず、サーバー アクションをトリガーしません。
    Dim figure(10)
    figure[0] = 0
    figure[1] = 0
    figure[2] = UO.GetX()
    figure[3] = UO.GetY()
    figure[4] = UO.GetX() + 1
    figure[5] = UO.GetY() + 1
    figure[6] = 0
    figure[7] = 0
    figure[8] = 0
    figure[9] = UO.WorldNum()
    figure[10] = "Example"
    Dim id = UO.AddFigure(figure)
    If id > 0 Then
        UO.Print(UO.RemoveFigure(id))
    End If
End Sub
```

**パラメーターと実行の説明:**

- 最初に bridge.RemoveMapFigure を呼び出し、次に state.MapFigures.Remove(id) を呼び出して、bridge の結果を返します。不明な ID はシェイプを作成せず、サーバー アクションをトリガーしません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# ローカルマップ図をIDで削除します。
#
# Integer — bridge.RemoveMapFigure の結果: 遠くにある人物の存在に基づく 1/0。 Runtime レコード
# bridge の結果に関係なく削除されます。

Sub Main()
    # 地図上のローカルな人物は世界の対象ではありません。他の形状とサーバーのジオメトリはサポートされません。
    # 変化しています。

    # 地図上のローカルな人物は世界の対象ではありません。他の形状とサーバーのジオメトリは変更されません。
    Dim id = 1
    Dim first = UO.RemoveFigure(id)
    Dim second = UO.RemoveFigure(id)
    UO.Print(STR(first) & " " & STR(second))
End Sub
```

**パラメーターと実行の説明:**

- 地図上のローカルな人物は世界の対象ではありません。他の形状とサーバーのジオメトリは変更されません。

---

[ru](API-UO-RemoveFigure) · [en](API-UO-RemoveFigure-en) · [uk](API-UO-RemoveFigure-uk) · [de](API-UO-RemoveFigure-de) · [fr](API-UO-RemoveFigure-fr) · [it](API-UO-RemoveFigure-it) · [es](API-UO-RemoveFigure-es) · [zh-tw](API-UO-RemoveFigure-zh-tw) · [ja](API-UO-RemoveFigure-ja) · [ko](API-UO-RemoveFigure-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
