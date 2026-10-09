# UO.SetBadLocation

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

次のルート MoveXY、NewMoveXY、MoveXYZ、PMove の禁止セルのリストに X/Y を追加し、GetPathArray/GetPathArray3D を要求します。

## 正確な構文

```text
UO.SetBadLocation(X:Any, Y:Any) -> Unit
```

## パラメーター

- `X` — ワールド X 除外セル。
- `Y` — ワールド Y 除外セル。

## 戻り値

Unit - 戻り値はありません。別の回線で電話してください。これは true/false ではなく、ステップ数でもありません。

## 動作

- キーは、カードなしの X/Y と Z で構成されます。座標は 0..65535 内の整数である必要があります。範囲外になるとスクリプト エラーが発生します。
- 呼び出し元スクリプトの runtime には禁止事項が適用されます。新しいルートまたはリクエストは、そのスナップショットを受け取ります。すでに実行中のルートは、内部の再計算を含むスナップショットを保存します。リストを変更したら、新しいルートを開始します。
- これはマップの変更ではありません。通常の手動移動や他の runtime のルートはこの禁止を受けません。禁止マークが付いている場合でも、元の広場から離れることができます。
- 通常のクライアント host では、この状態データは manager.GetPersistentState から取得し、同じ世界・プロファイルのスクリプト、チャット、マクロで共有します。単一スクリプト専用ではありません。別プロセスや明示的に独立した InjectionRuntimeState は別状態です。プロファイルの読み込み・消去で置き換わり、保存した serial は現在の世界で確認が必要です。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

次のルート MoveXY、NewMoveXY、MoveXYZ、PMove の禁止セルのリストに X/Y を追加し、GetPathArray/GetPathArray3D を要求します。

登録フォーム:
```text
UO.SetBadLocation(X:Any, Y:Any) -> Unit
```

キーは、カードなしの X/Y と Z で構成されます。座標は 0..65535 内の整数である必要があります。範囲外になるとスクリプト エラーが発生します。

テストされたフラグメント C#:
```csharp
case "setbadlocation":
                {
                    int x = Arg(0), y = Arg(1);
                    if (x < 0 || x > ushort.MaxValue || y < 0 || y > ushort.MaxValue)
                        throw new NativeSubrutineException("UO.SetBadLocation requires world X/Y in 0..65535.");
                    state.BadLocations.Add(x + "," + y);
                    return InjectionValue.Unit;
                }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

Unit - 戻り値はありません。別の回線で電話してください。これは true/false ではなく、ステップ数でもありません。


## 使用例

### 隣接するセルを計算から除外する

```vb
# 隣接するセルを計算から除外する
#
# 次のルートの禁止セルのリストに X/Y を追加します MoveXY、NewMoveXY、MoveXYZ、
# PMove および GetPathArray/GetPathArray3D をリクエストします。
#
# Unit - 戻り値はありません。別の回線で電話してください。これは true/false ではなく、数字でもありません
# ステップ。

SUB Main()
    # X/Y - キャラクターの東のセル。
    # トラバースが可能な場合は、別のフルパスが返されます。キャラクターは動きません。

    UO.SetBadLocation(UO.GetX() + 1, UO.GetY())
    VAR path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), TRUE, 0)
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**パラメーターと実行の説明:**

- X/Y - キャラクターの東のセル。
- トラバースが可能な場合は、別のフルパスが返されます。キャラクターは動きません。

### 2 つのセルを追加する

```vb
# 2 つのセルを追加する
#
# 次のルートの禁止セルのリストに X/Y を追加します MoveXY、NewMoveXY、MoveXYZ、
# PMove および GetPathArray/GetPathArray3D をリクエストします。
#
# Unit - 戻り値はありません。別の回線で電話してください。これは true/false ではなく、数字でもありません
# ステップ。

SUB Main()
    # 呼び出しごとに、X/Y のペアが 1 つ追加されます。
    # ペアを繰り返しても、2 番目の個別の禁止は作成されません。 Z はパラメータではありません。

    UO.SetBadLocation(1445, 1690)
    UO.SetBadLocation(1445, 1691)
END SUB
```

**パラメーターと実行の説明:**

- 呼び出しごとに、X/Y のペアが 1 つ追加されます。
- ペアを繰り返しても、2 番目の個別の禁止は作成されません。 Z はパラメータではありません。

### 新しいルートの前にアプリケーション禁止を解除する

```vb
# 新しいルートの前にアプリケーション禁止を解除する
#
# 次のルートの禁止セルのリストに X/Y を追加します MoveXY、NewMoveXY、MoveXYZ、
# PMove および GetPathArray/GetPathArray3D をリクエストします。
#
# Unit - 戻り値はありません。別の回線で電話してください。これは true/false ではなく、数字でもありません
# ステップ。

SUB Main()
    # ClearBadLocationList は、保存されているすべてのペアを削除します。
    # 自然マップの障害物も引き続き考慮されます。

    UO.ClearBadLocationList()
    VAR path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), TRUE, 0)
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**パラメーターと実行の説明:**

- ClearBadLocationList は、保存されているすべてのペアを削除します。
- 自然マップの障害物も引き続き考慮されます。

---

[ru](API-UO-SetBadLocation) · [en](API-UO-SetBadLocation-en) · [uk](API-UO-SetBadLocation-uk) · [de](API-UO-SetBadLocation-de) · [fr](API-UO-SetBadLocation-fr) · [it](API-UO-SetBadLocation-it) · [es](API-UO-SetBadLocation-es) · [zh-tw](API-UO-SetBadLocation-zh-tw) · [ja](API-UO-SetBadLocation-ja) · [ko](API-UO-SetBadLocation-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
