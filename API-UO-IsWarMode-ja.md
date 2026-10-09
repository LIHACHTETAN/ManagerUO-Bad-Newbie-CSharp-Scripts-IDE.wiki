# UO.IsWarMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

mobileの戦闘態勢を確認します。

## 正確な構文

```text
UO.IsWarMode(ObjID:Any) -> Integer
```

## パラメーター

- `id` — 特定のオブジェクトの必須 serial/ID: Integer、hex 文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または名前AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しい target を開きません。引数は必須です。あなた自身のために、self を渡してください。
- `ObjID` — 特定のオブジェクトの必須 serial/ID: Integer、hex 文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または名前AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しい target を開きません。引数は必須です。あなた自身のために、self を渡してください。
- `MobID` — 特定のオブジェクトの必須 serial/ID: Integer、hex 文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または名前AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しい target を開きません。引数は必須です。あなた自身のために、self を渡してください。

## 戻り値

Integer 1 - ロードされた mobile には InWarMode 属性があります。 Integer 0 - 属性がありません。オブジェクトは mobile ではありません。不明または削除されています。キャラクターが誰を攻撃しているのか、戦闘モードをオンにしているのかはわかりません。外部モードの読み取りは、サーバーから受信したデータに限定されます。

論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

## 動作

- ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。
- 結果は読書の瞬間を指します。 WAIT または別のアクションの後、オブジェクトとそのフラグが変更される場合があります。
- キャラクターが誰を攻撃しているのか、戦闘モードをオンにしているのかはわかりません。外部モードの読み取りは、サーバーから受信したデータに限定されます。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

mobileの戦闘態勢を確認します。

登録フォーム:
```text
UO.IsWarMode(ObjID:Any) -> Integer
```

ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。

テストされたフラグメント C#:
```csharp
case "iswarmode": return new InjectionValue(arguments.Length > 0 ? bridge.IsWarMode(Arg(0)) : WarMode());
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. WarMode

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

結果は読書の瞬間を指します。 WAIT または別のアクションの後、オブジェクトとそのフラグが変更される場合があります。

テストされたフラグメント C#:
```csharp
public void WarMode(int mode) => bridge.WarMode(mode);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `WarMode`.

#### 3. WarMode

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

キャラクターが誰を攻撃しているのか、戦闘モードをオンにしているのかはわかりません。外部モードの読み取りは、サーバーから受信したデータに限定されます。

テストされたフラグメント C#:
```csharp
public int WarMode() => bridge.WarMode();
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `WarMode`.

#### 4. IsWarMode

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

キャラクターが誰を攻撃しているのか、戦闘モードをオンにしているのかはわかりません。外部モードの読み取りは、サーバーから受信したデータに限定されます。

テストされたフラグメント C#:
```csharp
public int IsWarMode(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.InWarMode == true ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `IsWarMode`.

#### 5. WarMode

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

キャラクターが誰を攻撃しているのか、戦闘モードをオンにしているのかはわかりません。外部モードの読み取りは、サーバーから受信したデータに限定されます。

テストされたフラグメント C#:
```csharp
public void WarMode(int mode) => Invoke(() =>
        {
            if (_world.Player != null && _world.Player.InWarMode != (mode != 0))
            {
                GameActions.ToggleWarMode(_world.Player);
            }
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `WarMode`.

#### 6. WarMode

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

キャラクターが誰を攻撃しているのか、戦闘モードをオンにしているのかはわかりません。外部モードの読み取りは、サーバーから受信したデータに限定されます。

テストされたフラグメント C#:
```csharp
public int WarMode() => Invoke(() => _world.Player?.InWarMode == true ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `WarMode`.

Integer 1 - ロードされた mobile には InWarMode 属性があります。 Integer 0 - 属性がありません。オブジェクトは mobile ではありません。不明または削除されています。キャラクターが誰を攻撃しているのか、戦闘モードをオンにしているのかはわかりません。外部モードの読み取りは、サーバーから受信したデータに限定されます。


## 使用例

### 自分の状態をチェックする

```vb
# 自分の状態をチェックする
#
# mobileの戦闘態勢を確認します。
#
# Integer 1 - ロードされた mobile には InWarMode 属性があります。 Integer 0 - 標識なし、
# オブジェクトは mobile ではなく、不明または削除されています。キャラクターが誰を攻撃しているのかがわかりません
# 戦闘モードをオンにします。外部モードの読み取りは、サーバーから受信したデータに限定されます。

SUB Main()
    # self 引数は明らかにその性格を選択します。 state - 1/0 のみ。
    # キャラクターが誰を攻撃しているのか、戦闘モードをオンにしているのかはわかりません。他人のモードを読む
    # サーバーから受信したデータによって制限されます。

    VAR state = UO.IsWarMode('self')
    IF state THEN
        UO.Print('Combat stance is active')
    ELSE
        UO.Print('Combat stance is inactive')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- self 引数は明らかにその性格を選択します。 state - 1/0 のみ。
- キャラクターが誰を攻撃しているのか、戦闘モードをオンにしているのかはわかりません。外部モードの読み取りは、サーバーから受信したデータに限定されます。

### 選択したmobileを確認してください

```vb
# 選択したmobileを確認してください
#
# mobileの戦闘態勢を確認します。
#
# Integer 1 - ロードされた mobile には InWarMode 属性があります。 Integer 0 - 標識なし、
# オブジェクトは mobile ではなく、不明または削除されています。キャラクターが誰を攻撃しているのかがわかりません
# 戦闘モードをオンにします。外部モードの読み取りは、サーバーから受信したデータに限定されます。

SUB Main()
    # IsNpc はアイテムと不明なオブジェクトを除外します。 target はライブ リンクではなく 1 つの serial を保存します
    # 変化するlasttargetへ。
    # 結果はフィールド InWarMode を参照します。データは受信後にのみ更新されます
    # クライアントによる対応する状態。

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsWarMode(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- IsNpc はアイテムと不明なオブジェクトを除外します。 target は、変化する lasttarget へのライブ リンクではなく、1 つの serial を保存します。
- 結果はフィールド InWarMode を参照します。データは、クライアントが適切な状態を受け取った後にのみ更新されます。

### 一時停止前後の状態を比較する

```vb
# 一時停止前後の状態を比較する
#
# mobileの戦闘態勢を確認します。
#
# Integer 1 - ロードされた mobile には InWarMode 属性があります。 Integer 0 - 標識なし、
# オブジェクトは mobile ではなく、不明または削除されています。キャラクターが誰を攻撃しているのかがわかりません
# 戦闘モードをオンにします。外部モードの読み取りは、サーバーから受信したデータに限定されます。

SUB Main()
    # WAIT(500) — ミリ秒単位で一時停止します。その後、mobile がまだ存在するかどうかが別途確認されます。
    # 2枚の写真を比較してみます。中間の変化が見逃される可能性があり、連続的ではありません
    # サーバーイベントへのサブスクリプション。

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.IsWarMode(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.IsWarMode(target)
            IF before <> after THEN
                UO.Print('Flag changed: ' + STR(before) + ' -> ' + STR(after))
            END IF
        ELSE
            UO.Print('Mobile left the local world')
        END IF
    END IF
END SUB
```

**パラメーターと実行の説明:**

- WAIT(500) — ミリ秒単位で一時停止します。その後、mobile がまだ存在するかどうかが別途確認されます。
- 2枚の写真を比較してみます。中間の変更は見逃される可能性があり、これはサーバー イベントへの継続的なサブスクリプションではありません。

---

[ru](API-UO-IsWarMode) · [en](API-UO-IsWarMode-en) · [uk](API-UO-IsWarMode-uk) · [de](API-UO-IsWarMode-de) · [fr](API-UO-IsWarMode-fr) · [it](API-UO-IsWarMode-it) · [es](API-UO-IsWarMode-es) · [zh-tw](API-UO-IsWarMode-zh-tw) · [ja](API-UO-IsWarMode-ja) · [ko](API-UO-IsWarMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
