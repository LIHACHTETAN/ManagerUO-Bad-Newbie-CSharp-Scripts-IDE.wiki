# UO.Name

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

キャラクターの名前を読み上げます。

## 正確な構文

```text
UO.Name() -> String
```

## パラメーター

引数はありません。

## 戻り値

String はクライアントに知られている名前です。空の文字列は、空/不明な値、またはオブジェクトがないことを意味します。これは serial ではなく、プロファイル パスでもありません。ゲーム名/タイトルは IDE 言語に従って翻訳されていません。

## 動作

- 受信済みのローカルデータを読み込みます。このリクエストは status をオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。
- これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. RegisterCharacterGetterAliases

キャラクターの名前を読み上げます。

登録フォーム:
```text
UO.Name() -> String
```

受信済みのローカルデータを読み込みます。このリクエストは status をオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。

テストされたフラグメント C#:
```csharp
            AddInteger(() => bridge.IsOnline(), "Online", "Connected", "IsOnline");
            AddText(() => bridge.GetName(bridge.Self), "Name", "CharName", "GetName");
            AddText(() => bridge.CharacterTitle, "CharTitle", "CharacterTitle");

            foreach (string name in new[] { "UO.GetResist" })
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `RegisterCharacterGetterAliases`.

#### 2. Dead

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

テストされたフラグメント C#:
```csharp
public int Dead() => Invoke(() => _world.Player?.IsDead == true ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Dead`.

#### 3. IsDead

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

テストされたフラグメント C#:
```csharp
public int IsDead(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsDead == true ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `IsDead`.

#### 4. GetHP

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

テストされたフラグメント C#:
```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetHP`.

#### 5. GetMaxHP

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

テストされたフラグメント C#:
```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetMaxHP`.

#### 6. GetX

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

テストされたフラグメント C#:
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetX`.

#### 7. GetY

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

テストされたフラグメント C#:
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetY`.

#### 8. GetZ

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

テストされたフラグメント C#:
```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetZ`.

#### 9. GetDir

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

テストされたフラグメント C#:
```csharp
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetDir`.

#### 10. GetNotoriety

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

テストされたフラグメント C#:
```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetNotoriety`.

#### 11. Exists

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

テストされたフラグメント C#:
```csharp
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Exists`.

#### 12. Hidden

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

テストされたフラグメント C#:
```csharp
public int Hidden(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsHidden == true ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Hidden`.

#### 13. Poisoned

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

テストされたフラグメント C#:
```csharp
public int Poisoned(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsPoisoned == true ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Poisoned`.

#### 14. GetLocked

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

テストされたフラグメント C#:
```csharp
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetLocked`.

#### 15. Flying

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

テストされたフラグメント C#:
```csharp
public int Flying(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFlying == true ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Flying`.

#### 16. IsMoving

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

テストされたフラグメント C#:
```csharp
public int IsMoving() => Invoke(() => _world.Player != null && (_world.Player.Pathfinder.AutoWalking || _world.Player.Steps.Count > 0) ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `IsMoving`.

#### 17. IsOnline

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

テストされたフラグメント C#:
```csharp
public int IsOnline() => Invoke(() =>
            _world.InGame && NetClient.Socket.IsConnected ? 1 : 0
        );
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `IsOnline`.

#### 18. GetName

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

テストされたフラグメント C#:
```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetName`.

String はクライアントに知られている名前です。空の文字列は、空/不明な値、またはオブジェクトがないことを意味します。これは serial ではなく、プロファイル パスでもありません。ゲーム名/タイトルは IDE 言語に従って翻訳されていません。


## 使用例

### ログイン後にテキストを表示する

```vb
# ログイン後にテキストを表示する
#
# キャラクターの名前を読み上げます。
#
# String はクライアントに知られている名前です。空の文字列は、空または不明な値を意味します。
# オブジェクトの不在。これは serial ではなく、プロファイル パスでもありません。ゲーム名/タイトルは言語によって翻訳されません
# IDE.

SUB Main()
    # パラメータはありません: self を読み取ります。
    # 空の文字列は明示的に処理されます。これはテキスト "0" ではありません。

    VAR text = UO.Name()
    IF text <> '' THEN
        UO.Print(text)
    ELSE
        UO.Print('Text is unavailable')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- パラメータはありません: self を読み取ります。
- 空の文字列は明示的に処理されます。これはテキスト "0" ではありません。

### ログメッセージにテキストを追加する

```vb
# ログメッセージにテキストを追加する
#
# キャラクターの名前を読み上げます。
#
# String はクライアントに知られている名前です。空の文字列は、空または不明な値を意味します。
# オブジェクトの不在。これは serial ではなく、プロファイル パスでもありません。ゲーム名/タイトルは言語によって翻訳されません
# IDE.

SUB Main()
    # 文字が読み取られ、値が行として保存されます。
    # + 演算子は文字列を結合します。この結果には STR は必要ありません。

    VAR text = UO.Name()
    UO.Print('Player имя: ' + text)
END SUB
```

**パラメーターと実行の説明:**

- 文字が読み取られ、値が行として保存されます。
- + 演算子は文字列を結合します。この結果には STR は必要ありません。

### 2枚の写真を比較してください

```vb
# 2枚の写真を比較してください
#
# キャラクターの名前を読み上げます。
#
# String はクライアントに知られている名前です。空の文字列は、空または不明な値を意味します。
# オブジェクトの不在。これは serial ではなく、プロファイル パスでもありません。ゲーム名/タイトルは言語によって翻訳されません
# IDE.

SUB Main()
    # どちらの呼び出しも self を参照します。 WAIT は、一時停止 1000 ミリ秒を設定します。
    # その違いは、データの更新や世界からの離脱を意味する可能性があります。この例では、名前やタイトルは変更されません。

    VAR previous = UO.Name()
    WAIT(1000)
    VAR current = UO.Name()
    IF previous <> current THEN
        UO.Print('Updated text: ' + current)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- どちらの呼び出しも self を参照します。 WAIT は、一時停止 1000 ミリ秒を設定します。
- その違いは、データの更新や世界からの離脱を意味する可能性があります。この例では、名前やタイトルは変更されません。

---

[ru](API-UO-Name) · [en](API-UO-Name-en) · [uk](API-UO-Name-uk) · [de](API-UO-Name-de) · [fr](API-UO-Name-fr) · [it](API-UO-Name-it) · [es](API-UO-Name-es) · [zh-tw](API-UO-Name-zh-tw) · [ja](API-UO-Name-ja) · [ko](API-UO-Name-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
