# UO.CastToObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

待機オブジェクトのターゲットを配置し、名前または番号 ID で呪文を送信します。

## 正確な構文

```text
UO.CastToObject(SpellName:Any, ObjID:Any) -> Any
```

## パラメーター

- `SpellName` — スペースの代わりに underscore を含むスペル名を含む String、または bridge.Cast の場合は数値 ID。
- `ObjID` — Serial オブジェクトまたはサポートされている名前 self/backpack/lasttarget/保存されたオブジェクト。 runtime では、数値文字列と 0x 文字列が許可されます。

## 戻り値

Integer/論理結果 1 - クライアントはリクエスト Cast を受け入れました。 0 - リクエストは拒否されました。呪文の成功はサーバーによって確認されません。

## 動作

- 文字列形式は CastAtTarget を通過します。数値形式では、WaitTargetObject、次に bridge.Cast となります。 Cast が失敗した場合、保留中のターゲットはキャンセルされます。承認されると、ticksSpell が更新されます。
- Bridge は、非正の spellId、接続なし、および無効な文字を拒否します。タイマーはキャストの終了ではなく、送信をマークします。オブジェクトへの影響の結果はサーバーによって異なります。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

待機オブジェクトのターゲットを配置し、名前または番号 ID で呪文を送信します。この段階では、`Cast`、`CancelTarget` が呼び出されます。文字列形式は CastAtTarget を通過します。数値形式では、WaitTargetObject、次に bridge.Cast となります。 Cast が失敗した場合、保留中のターゲットはキャンセルされます。承認されると、ticksSpell が更新されます。 Bridge は、非正の spellId、接続なし、および無効な文字を拒否します。タイマーはキャストの終了ではなく、送信をマークします。オブジェクトへの影響の結果はサーバーによって異なります。

```csharp
case "casttoobject":
                    if (arguments[0].Kind == InjectionValueKind.String)
                        return CastAtTarget(arguments[0], arguments[1]) != 0 ? InjectionValue.True : InjectionValue.False;

                    WaitTargetObject(Arg(1));
                    int castAccepted = bridge.Cast(Arg(0));
                    if (castAccepted != 0)
                    {
                        ticksSpell = Timer();
                        return InjectionValue.True;
                    }

                    bridge.CancelTarget();
                    return InjectionValue.False;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. CastAtTarget

`CastAtTarget` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`Cast` が呼び出されます。

```csharp
return CastAtTarget(arguments[0], arguments[1]) != 0 ? InjectionValue.True : InjectionValue.False;

                    WaitTargetObject(Arg(1));
                    int castAccepted = bridge.Cast(Arg(0));
                    if (castAccepted != 0)
                    {
                        ticksSpell = Timer();
                        return InjectionValue.True;
                    }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `CastAtTarget`.

#### 3. CastAtTarget

`CastAtTarget` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階では、`Cast`、`CancelTarget` が呼び出されます。

```csharp
private int CastAtTarget(InjectionValue spellName, InjectionValue target)
        {
            var spellId = ConvertSpellName((string)spellName);
            if (!spellId.HasValue)
            {
                SystemMessage("Unknown spell name");
                return 0;
            }

            int targetSerial = GetObject(target);
            if (targetSerial <= 0)
            {
                SystemMessage("UO.Cast: invalid target.");
                return 0;
            }

            // The target cursor must be prepared before ClassicUO sends the cast.
            // Fast shards can return the cursor immediately, so queuing it after
            // Cast would intermittently miss the target.
            WaitTargetObject(targetSerial);
            int accepted = bridge.Cast(spellId.Value);
            if (accepted != 0)
                ticksSpell = Timer();
            else
                bridge.CancelTarget();
            return accepted;
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `CastAtTarget`.

#### 4. Timer

`Timer` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int Timer() => (int)Math.Max(0d, Math.Min(int.MaxValue, timeSource.SinceStart.TotalMilliseconds / 100d));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Timer`.

#### 5. WaitTargetObject

`WaitTargetObject` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void WaitTargetObject(string id) => WaitTargetObject(GetObject(id));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `WaitTargetObject`.

#### 6. WaitTargetObject

`WaitTargetObject` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`WaitTargetObject` が呼び出されます。

```csharp
public void WaitTargetObject(int id)
        {
            bridge.WaitTargetObject(id);
            ticksTarget = Timer();
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `WaitTargetObject`.

#### 7. WaitTargetObject

`WaitTargetObject` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void WaitTargetObject(string id1, string id2) => WaitTargetObject(GetObject(id1), GetObject(id2));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `WaitTargetObject`.

#### 8. WaitTargetObject

`WaitTargetObject` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`WaitTargetObject` が呼び出されます。

```csharp
public void WaitTargetObject(int id1, int id2)
        {
            bridge.WaitTargetObject(id1, id2);
            ticksTarget = Timer();
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `WaitTargetObject`.

#### 9. Cast

`Cast` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int Cast(int spellId)
        {
            if (spellId <= 0 || IsOnline() == 0 || Dead() != 0)
                return 0;
            Invoke(() => GameActions.CastSpell(ToClassicUOCastIndex(spellId)));
            return 1;
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Cast`.

#### 10. CancelTarget

`CancelTarget` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`ClearPendingTargets` が呼び出されます。

```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `CancelTarget`.

#### 11. WaitTargetObject

`WaitTargetObject` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`QueueTarget` が呼び出されます。

```csharp
public void WaitTargetObject(int id) => _manager.QueueTarget((uint)id, _cancellationToken);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `WaitTargetObject`.

#### 12. WaitTargetObject

`WaitTargetObject` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`QueueTarget` が呼び出されます。

```csharp
public void WaitTargetObject(int id1, int id2)
        {
            _manager.QueueTarget((uint)id1, _cancellationToken);
            _manager.QueueTarget((uint)id2, _cancellationToken);
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `WaitTargetObject`.

外部コマンドの結果: Integer/論理結果 1 - クライアントはリクエスト Cast を受け入れました。 0 - リクエストは拒否されました。呪文の成功はサーバーによって確認されません。


## 使用例

### 自分へのご褒美

```vb
# 自分へのご褒美
#
# 待機オブジェクトのターゲットを配置し、名前または番号 ID で呪文を送信します。
#
# Integer/論理結果 1 - クライアントはリクエスト Cast を受け入れました。 0 - リクエストは拒否されました。呪文の成功はサーバーによって確認されません。

SUB Main()
    # Heal は、self を次のサーバー カーソルのターゲットにします。

    # Heal は、self を次のサーバー カーソルのターゲットにします。
    VAR accepted = UO.CastToObject('Heal', 'self')
    UO.Print(STR(accepted))
END SUB
```

**パラメーターと実行の説明:**

- Heal は、self を次のサーバー カーソルのターゲットにします。

### 数値 ID

```vb
# 数値 ID
#
# 待機オブジェクトのターゲットを配置し、名前または番号 ID で呪文を送信します。
#
# Integer/論理結果 1 - クライアントはリクエスト Cast を受け入れました。 0 - リクエストは拒否されました。呪文の成功はサーバーによって確認されません。

SUB Main()
    # 数値形式は ID 4 をクライアントに渡します。 1 はリクエストの送信を意味します。

    # 数値形式は ID 4 をクライアントに渡します。 1 はリクエストの送信を意味します。
    VAR accepted = UO.CastToObject(4, UO.Self())
    UO.Print(STR(accepted))
END SUB
```

**パラメーターと実行の説明:**

- 数値形式は ID 4 をクライアントに渡します。 1 はリクエストの送信を意味します。

### 選択したオブジェクトを確認する

```vb
# 選択したオブジェクトを確認する
#
# 待機オブジェクトのターゲットを配置し、名前または番号 ID で呪文を送信します。
#
# Integer/論理結果 1 - クライアントはリクエスト Cast を受け入れました。 0 - リクエストは拒否されました。呪文の成功はサーバーによって確認されません。

SUB Main()
    # ローカルの存在チェックは、欠落している lasttarget の使用を回避するのに役立ちます。

    # ローカルの存在チェックは、欠落している lasttarget の使用を回避するのに役立ちます。
    VAR target = UO.LastTarget()
    IF UO.Exists(target) THEN
        VAR accepted = UO.CastToObject('Greater Heal', target)
        UO.Print(STR(accepted))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- ローカルの存在チェックは、欠落している lasttarget の使用を回避するのに役立ちます。

## Spells / Заклинания

[Spells / Заклинания](Spell-Catalog)

---

[ru](API-UO-CastToObject) · [en](API-UO-CastToObject-en) · [uk](API-UO-CastToObject-uk) · [de](API-UO-CastToObject-de) · [fr](API-UO-CastToObject-fr) · [it](API-UO-CastToObject-it) · [es](API-UO-CastToObject-es) · [zh-tw](API-UO-CastToObject-zh-tw) · [ja](API-UO-CastToObject-ja) · [ko](API-UO-CastToObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
