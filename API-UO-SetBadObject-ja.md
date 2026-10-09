# UO.SetBadObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

次のルートから除外し、graphic および hue によって選択されたロードされたワールド オブジェクトの周囲のセルのパスをクエリします。

## 正確な構文

```text
UO.SetBadObject(ObjType:Any, Color:Any, Radius:Any) -> Unit
```

## パラメーター

- `ObjType` — Graphic/type アイテム、0..65535。 0xFFFF または -1 では、どのタイプでも使用できます。これは特定のインスタンスの serial ではありません。
- `Color` — Hue アイテム、0..65535。 0xFFFF または -1 では任意の色を使用できます。 0 は、正確には hue 0 を意味します。
- `Radius` — セル内の半径。0..255 を含む。 0 は項目セルを除外します。 R は、対角の正方形を含め、周囲の正方形 max(abs(dx),abs(dy)) <= R を除外します。

## 戻り値

Unit - 戻り値はありません。別の回線で電話してください。これは true/false ではなく、ステップ数でもありません。

## 動作

- パラメータは必須です。範囲が不適切な場合、サイレント数値切り捨てではなく、スクリプト エラーが発生します。
- ルールは現在の runtime に蓄積されます。一致ルールが結合されます。最大の半径が 1 つの項目に適用されます。 ClearBadObjectList はこれらのルールをすべて削除します。
- Container=0 でロードされた動的アイテムは、クライアントが利用できるドアを含めて考慮されます。コンテナー内のアイテム、NPC、およびマップ静的情報は、このフィルターでは選択されません。文字には avoidMobiles を使用し、個々のセルには SetBadLocation を使用します。
- MoveXY/NewMoveXY/MoveXYZ/PMove または GetPathArray/GetPathArray3D を開始すると、ルールと項目の位置のスナップショットが作成されます。ワールドとリストをさらに変更しても、このスナップショットは変更されません。新たに起動すると、新しいデータが受信されます。
- フィルターはサーバーに何も送信せず、閉じたコンテナーにコンテンツを強制的にロードしたり、手動の動作を変更したりしません。ルール X/Y には、Z に対する別の制限はありません。
- 通常のクライアント host では、この状態データは manager.GetPersistentState から取得し、同じ世界・プロファイルのスクリプト、チャット、マクロで共有します。単一スクリプト専用ではありません。別プロセスや明示的に独立した InjectionRuntimeState は別状態です。プロファイルの読み込み・消去で置き換わり、保存した serial は現在の世界で確認が必要です。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

次のルートから除外し、graphic および hue によって選択されたロードされたワールド オブジェクトの周囲のセルのパスをクエリします。

登録フォーム:
```text
UO.SetBadObject(ObjType:Any, Color:Any, Radius:Any) -> Unit
```

パラメータは必須です。範囲が不適切な場合、サイレント数値切り捨てではなく、スクリプト エラーが発生します。

テストされたフラグメント C#:
```csharp
case "setbadobject":
                {
                    int type = ResolveType(arguments[0]), hue = Arg(1), radius = Arg(2);
                    if (type < -1 || type > ushort.MaxValue || hue < -1 || hue > ushort.MaxValue || radius < 0 || radius > byte.MaxValue)
                        throw new NativeSubrutineException("UO.SetBadObject requires type/color 0..65535 (or -1) and radius 0..255.");
                    state.BadObjects.Add(type + "," + hue + "," + radius);
                    return InjectionValue.Unit;
                }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. ResolveType

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

ルールは現在の runtime に蓄積されます。一致ルールが結合されます。最大の半径が 1 つの項目に適用されます。 ClearBadObjectList はこれらのルールをすべて削除します。

テストされたフラグメント C#:
```csharp
private int ResolveType(string type) => ResolveType(new InjectionValue(type));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ResolveType`.

#### 3. ResolveType

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

クライアントがアクセスできるドアを含め、Container=0 でロードされた動的アイテムが考慮されます。コンテナー内のアイテム、NPC、およびマップ静的情報は、このフィルターでは選択されません。文字には avoidMobiles を使用し、個々のセルには SetBadLocation を使用します。

テストされたフラグメント C#:
```csharp
private int ResolveType(InjectionValue type)
        {
            if (type.Kind == InjectionValueKind.String && state.Types.TryGet(type.String, out int graphic))
                return graphic;
            return NumberConversions.ToInt(type);
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ResolveType`.

#### 4. ResolveType

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

MoveXY/NewMoveXY/MoveXYZ/PMove または GetPathArray/GetPathArray3D を開始すると、ルールと項目の位置のスナップショットが作成されます。ワールドとリストをさらに変更しても、このスナップショットは変更されません。新たに起動すると、新しいデータが受信されます。

テストされたフラグメント C#:
```csharp
targetTypeValue,
                ResolveType(type),
                NumberConversions.ToInt(x),
                NumberConversions.ToInt(y),
                NumberConversions.ToInt(z)
            );
        }

        public int IsTargeting() => bridge.IsTargeting();

        public void CancelTarget()
        {
            var waitTargetQueue = bridge.GetWaitTargetQueue();
            if (waitTargetQueue.Length > 0 || bridge.IsTargeting() != 0)
            {
                bridge.CancelTarget();
                SystemMessage("Targeting cancelled");
            }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ResolveType`.

#### 5. IsTargeting

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

フィルターはサーバーに何も送信せず、閉じたコンテナーにコンテンツを強制的にロードしたり、手動の動作を変更したりしません。ルール X/Y には、Z に対する別の制限はありません。

テストされたフラグメント C#:
```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `IsTargeting`.

#### 6. GetWaitTargetQueue

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

フィルターはサーバーに何も送信せず、閉じたコンテナーにコンテンツを強制的にロードしたり、手動の動作を変更したりしません。ルール X/Y には、Z に対する別の制限はありません。

テストされたフラグメント C#:
```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetWaitTargetQueue`.

#### 7. CancelTarget

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

フィルターはサーバーに何も送信せず、閉じたコンテナーにコンテンツを強制的にロードしたり、手動の動作を変更したりしません。ルール X/Y には、Z に対する別の制限はありません。

テストされたフラグメント C#:
```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `CancelTarget`.

Unit - 戻り値はありません。別の回線で電話してください。これは true/false ではなく、ステップ数でもありません。


## 使用例

### 特定のタイプのオブジェクトをバイパスする

```vb
# 特定のタイプのオブジェクトをバイパスする
#
# 次のルートから除外し、ロードされたワールド オブジェクトの周囲のセルのパスをクエリします。
# graphic と hue によって選択されました。
#
# Unit - 戻り値はありません。別の回線で電話してください。これは true/false ではなく、数字でもありません
# ステップ。

SUB Main()
    # ObjType=0x398C - 例 graphic: サーバー上の障害物のタイプに置き換えます。 Color=0xFFFF
    # 任意の色を選択します。 Radius=1 は、一致する各アイテムの周囲の正方形 3×3 を削除します。
    # NewMoveXY は、callback を使用せず、timeout=5000 を使用して、正確な X/Y で 5 セル東に徒歩で移動します。
    # さん。 ok=1 は目標を達成することを意味します。 0はバイパスを確認しません。

    UO.SetBadObject(0x398C, 0xFFFF, 1)
    VAR ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), TRUE, 0, FALSE, 0, 5000)
    UO.Print(STR(ok))
END SUB
```

**パラメーターと実行の説明:**

- ObjType=0x398C - 例 graphic: サーバー上の障害物のタイプに置き換えます。 Color=0xFFFF は任意の色を選択します。 Radius=1 は、一致する各アイテムの周囲の正方形 3×3 を削除します。
- NewMoveXY は、callback を使用せず、timeout=5000 ミリ秒を使用して、正確な X/Y で 5 セル東に徒歩で移動します。 ok=1 は目標を達成することを意味します。 0はバイパスを確認しません。

### 移動せずに正確な色でパスを確認する

```vb
# 移動せずに正確な色でパスを確認する
#
# 次のルートから除外し、ロードされたワールド オブジェクトの周囲のセルのパスをクエリします。
# graphic と hue によって選択されました。
#
# Unit - 戻り値はありません。別の回線で電話してください。これは true/false ではなく、数字でもありません
# ステップ。

SUB Main()
    # Color=0x0044 はこの hue のみを選択し、Radius=0 は項目が占有するセルのみを除外します。
    # ClearBadObjectList は、以前のタイプと色のルールを削除します。
    # GetPathArray は、原点を含むレコード [x,y,z] を返します。空の配列とは、
    # 現在の制限ではフルパスがありません。キャラクターはそのまま残ります。

    UO.ClearBadObjectList()
    UO.SetBadObject(0x398C, 0x0044, 0)
    VAR path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), TRUE, 0)
    UO.Print("Path records: " + STR(GetArrayLength(path)))
END SUB
```

**パラメーターと実行の説明:**

- Color=0x0044 はこの hue のみを選択し、Radius=0 は項目が占有しているセルのみを除外します。 ClearBadObjectList は、以前のタイプと色のルールを削除します。
- GetPathArray は、原点を含むレコード [x,y,z] を返します。空の配列は、現在の制約を考慮すると完全なパスが存在しないことを意味します。キャラクターはそのまま残ります。

### 世界中のオブジェクトのセルを一時的に除外します

```vb
# 世界中のオブジェクトのセルを一時的に除外します
#
# 次のルートから除外し、ロードされたワールド オブジェクトの周囲のセルのパスをクエリします。
# graphic と hue によって選択されました。
#
# Unit - 戻り値はありません。別の回線で電話してください。これは true/false ではなく、数字でもありません
# ステップ。

SUB Main()
    # ObjType=-1 および Color=-1 - どちらも wildcard。 Radius=0 はロードされたすべての項目のセルを除外します
    # 世界ではありますが、NPC ではなく、バッグの中身でもありません。
    # クリーンアップは今後のリクエストに適用されます。すでに受信した path は保存されます。これは座標の配列であり、
    # アクティブなルートではありません。

    UO.SetBadObject(-1, -1, 0)
    VAR path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), TRUE, 0)
    UO.ClearBadObjectList()
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**パラメーターと実行の説明:**

- ObjType=-1 および Color=-1 - どちらも wildcard。 Radius=0 は、読み込まれたすべてのワールド アイテムのセルを除外しますが、NPC やバッグの中身は除外しません。
- クリーンアップは今後のリクエストに適用されます。すでに受信した path は保存されます。これは座標の配列であり、アクティブなルートではありません。

---

[ru](API-UO-SetBadObject) · [en](API-UO-SetBadObject-en) · [uk](API-UO-SetBadObject-uk) · [de](API-UO-SetBadObject-de) · [fr](API-UO-SetBadObject-fr) · [it](API-UO-SetBadObject-it) · [es](API-UO-SetBadObject-es) · [zh-tw](API-UO-SetBadObject-zh-tw) · [ja](API-UO-SetBadObject-ja) · [ko](API-UO-SetBadObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
