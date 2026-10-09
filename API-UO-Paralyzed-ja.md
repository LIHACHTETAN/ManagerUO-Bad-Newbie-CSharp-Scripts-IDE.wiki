# UO.Paralyzed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

クライアントが現在把握している mobile の麻痺フラグを読み取ります。

## 正確な構文

```text
UO.Paralyzed() -> Integer
UO.Paralyzed(value:Any) -> Integer
```

## パラメーター

- `value` — 省略可能な mobile の serial/ID。整数、16進文字列、self、lasttarget、ほかの標準オブジェクト別名、または AddObject の名前を指定します。graphic/type ではありません。省略時は self。解決できない別名は 0 になり、ターゲットカーソルは開きません。

## 戻り値

Integer Boolean：読み込み済みの mobile に IsParalyzed がある場合は 1 = TRUE。フラグがない、mobile が不明または削除済み、あるいはアイテムの場合は 0 = FALSE。残り時間ではなく、0 でも移動できるとは限りません。

## 動作

- Paralyzed は麻痺フラグを確認します。Is/Get の各別名、GetParalisa、Frozen、GetLocked も同じフラグを読み取ります。
- ローカルデータの照会です。麻痺を与えたり治したりせず、終了を待つことも、サーバーに更新を要求することもありません。
- この判定では value = TRUE、value = 1、IF value は同じ意味です。TRUE/FALSE に引用符は付けません。戻り値はフラグであり、個数や ID ではありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

クライアントが認識しているキャラクターの麻痺フラグを確認します。

登録フォーム:
```text
UO.Paralyzed() -> Integer
UO.Paralyzed(value:Any) -> Integer
```

Paralyzed を使用して麻痺フラグをテストします。バリアント Is/Get、GetParalisa、Frozen、および GetLocked は同じフラグを読み取ります。

テストされたフラグメント C#:
```csharp
case "paralyzed": return new InjectionValue(bridge.GetLocked(bridge.Self));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. RegisterCharacterGetterAliases

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

このコマンドはローカル データのみを読み取ります。麻痺を適用または解除したり、麻痺が終了するのを待ったり、サーバーに更新リクエストを送信したりすることはありません。

テストされたフラグメント C#:
```csharp
            AddState(serial => bridge.GetLocked(serial),
                "Paralyzed", "IsParalyzed", "GetParalyzed",
                "IsParalysed", "GetParalysed", "GetParalisa",
                "Frozen", "IsFrozen", "GetFrozen");
            AddState(serial => bridge.Flying(serial), "Flying", "IsFlying", "GetFlying");
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `RegisterCharacterGetterAliases`.

#### 3. GetLocked

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

このチェックの結果、条件 value = TRUE、value = 1、および IF value は同等です。 TRUE/FALSE は引用符なしで記述されます。値は数量や ID ではなく、フラグの意味を保持します。

検証済みフラグメント C#:
```csharp
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetLocked`.

#### 4. Dead

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

このチェックの結果、条件 value = TRUE、value = 1、および IF value は同等です。 TRUE/FALSE は引用符なしで記述されます。値は数量や ID ではなく、フラグの意味を保持します。

検証済みフラグメント C#:
```csharp
public int Dead() => Invoke(() => _world.Player?.IsDead == true ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Dead`.

#### 5. IsDead

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

このチェックの結果、条件 value = TRUE、value = 1、および IF value は同等です。 TRUE/FALSE は引用符なしで記述されます。値は数量や ID ではなく、フラグの意味を保持します。

検証済みフラグメント C#:
```csharp
public int IsDead(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsDead == true ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `IsDead`.

#### 6. GetHP

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

このチェックの結果、条件 value = TRUE、value = 1、および IF value は同等です。 TRUE/FALSE は引用符なしで記述されます。値は数量や ID ではなく、フラグの意味を保持します。

検証済みフラグメント C#:
```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetHP`.

#### 7. GetMaxHP

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

このチェックの結果、条件 value = TRUE、value = 1、および IF value は同等です。 TRUE/FALSE は引用符なしで記述されます。値は数量や ID ではなく、フラグの意味を保持します。

検証済みフラグメント C#:
```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetMaxHP`.

#### 8. GetX

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

このチェックの結果、条件 value = TRUE、value = 1、および IF value は同等です。 TRUE/FALSE は引用符なしで記述されます。値は数量や ID ではなく、フラグの意味を保持します。

検証済みフラグメント C#:
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetX`.

#### 9. GetY

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

このチェックの結果、条件 value = TRUE、value = 1、および IF value は同等です。 TRUE/FALSE は引用符なしで記述されます。値は数量や ID ではなく、フラグの意味を保持します。

検証済みフラグメント C#:
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetY`.

#### 10. GetZ

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

このチェックの結果、条件 value = TRUE、value = 1、および IF value は同等です。 TRUE/FALSE は引用符なしで記述されます。値は数量や ID ではなく、フラグの意味を保持します。

検証済みフラグメント C#:
```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetZ`.

#### 11. GetDir

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

このチェックの結果、条件 value = TRUE、value = 1、および IF value は同等です。 TRUE/FALSE は引用符なしで記述されます。値は数量や ID ではなく、フラグの意味を保持します。

検証済みフラグメント C#:
```csharp
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetDir`.

#### 12. GetNotoriety

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

このチェックの結果、条件 value = TRUE、value = 1、および IF value は同等です。 TRUE/FALSE は引用符なしで記述されます。値は数量や ID ではなく、フラグの意味を保持します。

検証済みフラグメント C#:
```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetNotoriety`.

#### 13. Exists

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

このチェックの結果、条件 value = TRUE、value = 1、および IF value は同等です。 TRUE/FALSE は引用符なしで記述されます。値は数量や ID ではなく、フラグの意味を保持します。

検証済みフラグメント C#:
```csharp
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Exists`.

#### 14. Hidden

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

このチェックの結果、条件 value = TRUE、value = 1、および IF value は同等です。 TRUE/FALSE は引用符なしで記述されます。値は数量や ID ではなく、フラグの意味を保持します。

検証済みフラグメント C#:
```csharp
public int Hidden(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsHidden == true ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Hidden`.

#### 15. Poisoned

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

このチェックの結果、条件 value = TRUE、value = 1、および IF value は同等です。 TRUE/FALSE は引用符なしで記述されます。値は数量や ID ではなく、フラグの意味を保持します。

検証済みフラグメント C#:
```csharp
public int Poisoned(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsPoisoned == true ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Poisoned`.

#### 16. Flying

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

このチェックの結果、条件 value = TRUE、value = 1、および IF value は同等です。 TRUE/FALSE は引用符なしで記述されます。値は数量や ID ではなく、フラグの意味を保持します。

検証済みフラグメント C#:
```csharp
public int Flying(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFlying == true ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Flying`.

#### 17. IsMoving

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

このチェックの結果、条件 value = TRUE、value = 1、および IF value は同等です。 TRUE/FALSE は引用符なしで記述されます。値は数量や ID ではなく、フラグの意味を保持します。

検証済みフラグメント C#:
```csharp
public int IsMoving() => Invoke(() => _world.Player != null && (_world.Player.Pathfinder.AutoWalking || _world.Player.Steps.Count > 0) ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `IsMoving`.

#### 18. IsOnline

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

このチェックの結果、条件 value = TRUE、value = 1、および IF value は同等です。 TRUE/FALSE は引用符なしで記述されます。値は数量や ID ではなく、フラグの意味を保持します。

検証済みフラグメント C#:
```csharp
public int IsOnline() => Invoke(() =>
            _world.InGame && NetClient.Socket.IsConnected ? 1 : 0
        );
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `IsOnline`.

#### 19. GetName

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

このチェックの結果、条件 value = TRUE、value = 1、および IF value は同等です。 TRUE/FALSE は引用符なしで記述されます。値は数量や ID ではなく、フラグの意味を保持します。

検証済みフラグメント C#:
```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetName`.

Integer Boolean: 1 = TRUE - ロードされた mobile には IsParalyzed フラグがあります。 0 = FALSE - フ​​ラグなし、mobile が不明、削除されているか、オブジェクトがアイテムです。これは麻痺の時間ではなく、0 の結果で移動できることを保証するものではありません。


## 使用例

### TRUE で自分を確認する

```vb
# TRUE で自分を確認する
#
# クライアントが現在把握している mobile の麻痺フラグを読み取ります。
#
# Integer Boolean：読み込み済みの mobile に IsParalyzed がある場合は 1 = TRUE。フラグがない、mobile
# が不明または削除済み、あるいはアイテムの場合は 0 = FALSE。残り時間ではなく、0 でも移動できるとは限りません。

SUB Main()
    # 空の括弧は self を選びます。state は一回分のフラグを保存し、TRUE は数値定数 1 です。
    # FALSE でも、壁、スタミナ不足など別の移動阻害要因はあり得ます。

    VAR state = UO.Paralyzed()
    IF state = TRUE THEN
        UO.Print('Paralysis flag is set')
    ELSE
        UO.Print('Paralysis flag is absent or unavailable')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 空の括弧は self を選びます。state は一回分のフラグを保存し、TRUE は数値定数 1 です。
- FALSE でも、壁、スタミナ不足など別の移動阻害要因はあり得ます。

### 選択した mobile を確認する

```vb
# 選択した mobile を確認する
#
# クライアントが現在把握している mobile の麻痺フラグを読み取ります。
#
# Integer Boolean：読み込み済みの mobile に IsParalyzed がある場合は 1 = TRUE。フラグがない、mobile
# が不明または削除済み、あるいはアイテムの場合は 0 = FALSE。残り時間ではなく、0 でも移動できるとは限りません。

SUB Main()
    # target は最後のターゲットの serial を16進文字列で保存します。IsNpc はプレイヤーを含む読み込み済みの mobile を確認します。
    # 引数は保存済みの target を指定します。カーソルを開かず、lasttarget も変更しません。

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.Paralyzed(target)
        UO.Print('Selected mobile paralysis 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- target は最後のターゲットの serial を16進文字列で保存します。IsNpc はプレイヤーを含む読み込み済みの mobile を確認します。
- 引数は保存済みの target を指定します。カーソルを開かず、lasttarget も変更しません。

### 上限を設けて麻痺解除を待つ

```vb
# 上限を設けて麻痺解除を待つ
#
# クライアントが現在把握している mobile の麻痺フラグを読み取ります。
#
# Integer Boolean：読み込み済みの mobile に IsParalyzed がある場合は 1 = TRUE。フラグがない、mobile
# が不明または削除済み、あるいはアイテムの場合は 0 = FALSE。残り時間ではなく、0 でも移動できるとは限りません。

SUB Main()
    # 100 ミリ秒の待機を最大10回行います。引数なしの呼び出しごとに self を読み直します。
    # ループ後には self の存在を別に確認します。約1秒と実行時間の観察であり、回復を保証するものではありません。

    VAR attempts = 0
    WHILE UO.Paralyzed() = TRUE AND attempts < 10
        WAIT(100)
        attempts = attempts + 1
    WEND
    IF UO.IsNpc('self') THEN
        IF UO.Paralyzed() = FALSE THEN
            UO.Print('Paralysis flag is clear')
        ELSE
            UO.Print('Still paralyzed')
        END IF
    ELSE
        UO.Print('Self is unavailable')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 100 ミリ秒の待機を最大10回行います。引数なしの呼び出しごとに self を読み直します。
- ループ後には self の存在を別に確認します。約1秒と実行時間の観察であり、回復を保証するものではありません。

---

[ru](API-UO-Paralyzed) · [en](API-UO-Paralyzed-en) · [uk](API-UO-Paralyzed-uk) · [de](API-UO-Paralyzed-de) · [fr](API-UO-Paralyzed-fr) · [it](API-UO-Paralyzed-it) · [es](API-UO-Paralyzed-es) · [zh-tw](API-UO-Paralyzed-zh-tw) · [ja](API-UO-Paralyzed-ja) · [ko](API-UO-Paralyzed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
