# UO.GetDistance

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

最大差 X/Y に基づいてセル内の距離を測定します。これは経路探索を行わない幾何学的推定です。

## 正確な構文

```text
UO.GetDistance(ObjID:Any) -> Any
UO.GetDistance(id1:Any, x2:Any, y2:Any) -> Integer
UO.GetDistance(id:Integer) -> Integer
UO.GetDistance(id:String) -> Integer
UO.GetDistance(x1:Integer, y1:Integer, x2:Integer, y2:Integer) -> Integer
UO.GetDistance(x:Integer, y:Integer) -> Integer
```

## パラメーター

- `id` — 1 つの引数: serial またはロードされたオブジェクトのエイリアス、取得したい距離。
- `ObjID` — 1 つの引数: serial またはロードされたオブジェクトのエイリアス、取得したい距離。
- `x` — 2 つの引数: 世界の目的地。始まりはGetX(self)、GetY(self)です。
- `y` — 2 つの引数: 世界の目的地。始まりはGetX(self)、GetY(self)です。
- `id1` — 3 つの引数を持つ形式 - serial/座標が原点となるオブジェクトのエイリアス。
- `x1` — 4 つの引数形式では、原点の座標。このフォームにはオブジェクトは必要ありません。
- `y1` — 4 つの引数形式では、原点の座標。このフォームにはオブジェクトは必要ありません。
- `x2` — 引数が 3 つまたは 4 つあるフォームでは、終了位置が座標になります。 2 番目のオブジェクトの serial と混同しないでください。
- `y2` — 引数が 3 つまたは 4 つあるフォームでは、終了位置が座標になります。 2 番目のオブジェクトの serial と混同しないでください。

## 戻り値

Integer - max(abs(x2-x1)、abs(y2-y1)): 隣接するセルまでの水平、垂直、対角の距離は 1 です。 Zの高さと障害物は考慮されていません。未知の serial の場合、1 引数形式は 0 を返します。文字が存在しない既存のオブジェクトの場合 - 65535。不明な id1 の場合、3 引数形式では (0,0) が使用されるため、最初に Exists(id1) を確認します。

## 動作

- 単一オブジェクト フォームでは、現在の範囲中心 World.RangeSize と移動モブのステップ キューの最後の位置が使用されます。走行中はGetX/GetYによる計算結果と異なる場合があります。
- 座標フォームは渡された数値を使用して機能します。ゲーム座標の場合は、0..65535 の範囲を使用します。 Integer の極値とデルタ オーバーフローはサポートされていない座標です。
- チームは目標が達成可能であることを約束しません。移動するには、MoveXY/NewMoveXY とその結果の確認が必要です。壁があると実際のパスが長くなる可能性があります。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. GetDistance

最大差 X/Y に基づいてセル内の距離を測定します。これは経路探索を行わない幾何学的推定です。単一オブジェクト フォームでは、現在の範囲中心 World.RangeSize と移動モブのステップ キューの最後の位置が使用されます。走行中はGetX/GetYによる計算結果と異なる場合があります。座標フォームは渡された数値を使用して機能します。ゲーム座標の場合は、0..65535 の範囲を使用します。極値Integerおよび差分オーバーフローの座標はサポートされていません。チームは目標が達成可能であることを約束しません。移動するには、MoveXY/NewMoveXY とその結果を確認する必要があります。壁があると実際のパスが長くなる可能性があります。

```csharp
public int GetDistance(string id) => GetDistance(GetObject(id));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetDistance`.

#### 2. GetDistance

`GetDistance` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`GetDistance` が呼び出されます。

```csharp
public int GetDistance(int id) => bridge.GetDistance(id);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetDistance`.

#### 3. GetDistance

`GetDistance` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階では、`GetX`、`GetY` が呼び出されます。

```csharp
public int GetDistance(int x, int y) => GetDistance(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), x, y);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetDistance`.

#### 4. GetDistance

`GetDistance` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetDistance(int x1, int y1, int x2, int y2)
        {
            int dx = Math.Abs(x1 - x2);
            int dy = Math.Abs(y1 - y2);

            return Math.Max(dx, dy);
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetDistance`.

#### 5. GetDistance

`GetDistance` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階では、`GetX`、`GetY` が呼び出されます。

```csharp
public int GetDistance(InjectionValue id1, InjectionValue x2, InjectionValue y2)
        {
            var obj1 = GetObject(id1);
            int x1 = bridge.GetX(obj1);
            int y1 = bridge.GetY(obj1);

            return GetDistance(x1, y1, NumberConversions.ToInt(x2), NumberConversions.ToInt(y2));
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetDistance`.

#### 6. GetDistance

`GetDistance` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階では、`GetHP`、`GetMaxHP`、`GetNotoriety` が呼び出されます。

```csharp
return GetDistance(x1, y1, NumberConversions.ToInt(x2), NumberConversions.ToInt(y2));
        }

        public int GetHP() => GetHP("self");
        public int GetHP(string id) => GetHP(GetObject(id));
        public int GetHP(int id) => bridge.GetHP(id);

        public int GetMaxHP() => GetMaxHP("self");
        public int GetMaxHP(string id) => GetMaxHP(GetObject(id));
        public int GetMaxHP(int id) => bridge.GetMaxHP(id);

        public int GetNotoriety(string id) => GetNotoriety(GetObject(id));
        public int GetNotoriety(int id) => bridge.GetNotoriety(id);

        private string GetInfo(string arg)
        {
            if (arg.Equals("character", StringComparison.Ordinal))
                return GetName("self");
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetDistance`.

#### 7. ExecuteClientApiCompatibility

`ExecuteClientApiCompatibility` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`GetDistance` が呼び出されます。

```csharp
case "getdistance": return new InjectionValue(bridge.GetDistance(Arg(0)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 8. GetDistance

`GetDistance` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetDistance(int id) => WithEntity(id, e => e.Distance);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetDistance`.

#### 9. GetX

`GetX` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetX`.

#### 10. GetY

`GetY` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetY`.

#### 11. GetHP

`GetHP` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetHP`.

#### 12. GetMaxHP

`GetMaxHP` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetMaxHP`.

#### 13. GetNotoriety

`GetNotoriety` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`Get` が呼び出されます。

```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetNotoriety`.

外部コマンドの結果: Integer - max(abs(x2-x1), abs(y2-y1)): 隣接するセルまでの水平方向、垂直方向、および対角線の距離は 1 です。 Zの高さと障害物は考慮されていません。未知の serial の場合、1 引数形式は 0 を返します。文字が存在しない既存のオブジェクトの場合 - 65535。不明な id1 の場合、3 引数形式では (0,0) が使用されるため、最初に Exists(id1) を確認します。


## 使用例

### ターゲットまでの範囲を確認する

```vb
# ターゲットまでの範囲を確認する
#
# 最大差 X/Y に基づいてセル内の距離を測定します。これは経路探索を行わない幾何学的推定です。
#
# Integer - max(abs(x2-x1)、abs(y2-y1)): 隣接するセルまでの水平、垂直、対角の距離は 1 です。 Zの高さと障害物は考慮されていません。未知の
# serial の場合、1 引数形式は 0 を返します。文字が存在しない既存のオブジェクトの場合 - 65535。不明な id1 の場合、3 引数形式では (0,0)
# が使用されるため、最初に Exists(id1) を確認します。

SUB Main()
    # target - type ではなく、serial。 Exists チェックは、未知のオブジェクトのゼロが近くのターゲットと間違われるのを防ぎます。
    # distance<=2 範囲をチェックします X/Y。視認性と通過性は個別にチェックされます。

    # target - type ではなく、serial。 Exists チェックは、未知のオブジェクトのゼロが近くのターゲットと間違われるのを防ぎます。
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        VAR distance = UO.GetDistance(target)
        IF distance <= 2 THEN
            UO.Print('Target is within two tiles')
        END IF
    END IF
END SUB
```

**パラメーターと実行の説明:**

- target - type ではなく、serial。 Exists チェックは、未知のオブジェクトのゼロが近くのターゲットと間違われるのを防ぎます。
- distance<=2 範囲をチェックします X/Y。視認性と通過性は個別にチェックされます。

### 2 点間の距離

```vb
# 2 点間の距離
#
# 最大差 X/Y に基づいてセル内の距離を測定します。これは経路探索を行わない幾何学的推定です。
#
# Integer - max(abs(x2-x1)、abs(y2-y1)): 隣接するセルまでの水平、垂直、対角の距離は 1 です。 Zの高さと障害物は考慮されていません。未知の
# serial の場合、1 引数形式は 0 を返します。文字が存在しない既存のオブジェクトの場合 - 65535。不明な id1 の場合、3 引数形式では (0,0)
# が使用されるため、最初に Exists(id1) を確認します。

SUB Main()
    # x1=100、y1=200、x2=103、y2=204。違いは3と4です。
    # 結果は、7 やユークリッド 5 ではなく、4 になります。

    # x1=100、y1=200、x2=103、y2=204。違いは3と4です。
    VAR distance = UO.GetDistance(100, 200, 103, 204)
    UO.Print(STR(distance))
END SUB
```

**パラメーターと実行の説明:**

- x1=100、y1=200、x2=103、y2=204。違いは3と4です。
- 結果は、7 やユークリッド 5 ではなく、4 になります。

### オブジェクトとキャラクターから始める

```vb
# オブジェクトとキャラクターから始める
#
# 最大差 X/Y に基づいてセル内の距離を測定します。これは経路探索を行わない幾何学的推定です。
#
# Integer - max(abs(x2-x1)、abs(y2-y1)): 隣接するセルまでの水平、垂直、対角の距離は 1 です。 Zの高さと障害物は考慮されていません。未知の
# serial の場合、1 引数形式は 0 を返します。文字が存在しない既存のオブジェクトの場合 - 65535。不明な id1 の場合、3 引数形式では (0,0)
# が使用されるため、最初に Exists(id1) を確認します。

SUB Main()
    # 2 つの引数 x/y は、self の現在位置を使用します。 3 つの引数 id1/x2/y2 を使用すると、開始オブジェクトを明示的に指定できます。
    # 位置が一定の場合、両方の量は 3 に等しくなります。座標はマップの境界内にとどまる必要があります。

    # 2 つの引数 x/y は、self の現在位置を使用します。 3 つの引数 id1/x2/y2 を使用すると、開始オブジェクトを明示的に指定できます。
    VAR x = UO.GetX() + 3
    VAR y = UO.GetY() + 1
    VAR fromSelf = UO.GetDistance(x, y)
    VAR fromObject = UO.GetDistance('self', x, y)
    UO.Print(STR(fromSelf) + ' / ' + STR(fromObject))
END SUB
```

**パラメーターと実行の説明:**

- 2 つの引数 x/y は、self の現在位置を使用します。 3 つの引数 id1/x2/y2 を使用すると、開始オブジェクトを明示的に指定できます。
- 位置が一定の場合、両方の量は 3 に等しくなります。座標はマップの境界内にとどまる必要があります。

---

[ru](API-UO-GetDistance) · [en](API-UO-GetDistance-en) · [uk](API-UO-GetDistance-uk) · [de](API-UO-GetDistance-de) · [fr](API-UO-GetDistance-fr) · [it](API-UO-GetDistance-it) · [es](API-UO-GetDistance-es) · [zh-tw](API-UO-GetDistance-zh-tw) · [ja](API-UO-GetDistance-ja) · [ko](API-UO-GetDistance-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
