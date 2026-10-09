# UO.TargetID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

現在のターゲット カーソルの ID を読み取ります。

## 正確な構文

```text
UO.TargetID() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Integer は、カーソルの ID の 32 ビットであり、最後のオブジェクトの serial ではありません。カーソルがない場合は、0 が返されます。最上位ビットが設定されている場合、Integer は負になります。 Int2Hex はビットを保存します。実際の cursorID=0 およびローカル スコープでは、0 を与えることもできます。アクティビティについては TargetPresent を確認してください。このクライアントでは、ゼロ ID の特別な非ゼロ置換は使用されません。

## 動作

- LastTarget/GetSerial("lasttarget") は選択されたオブジェクトを指し、TargetID はターゲット リクエストを指します。これらの値を相互に置き換えることはできません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

現在のターゲット カーソルの ID を読み取ります。

登録フォーム:
```text
UO.TargetID() -> Any
```

LastTarget/GetSerial("lasttarget") は選択されたオブジェクトを指し、TargetID はターゲット リクエストを指します。これらの値を相互に置き換えることはできません。

テストされたフラグメント C#:
```csharp
case "targetid": return new InjectionValue(bridge.GetTargetCursorId());
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. GetTargetCursorId

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

LastTarget/GetSerial("lasttarget") は選択されたオブジェクトを指し、TargetID はターゲット リクエストを指します。これらの値を相互に置き換えることはできません。

テストされたフラグメント C#:
```csharp
public int GetTargetCursorId() => Invoke(() => unchecked((int)_world.TargetManager.CurrentCursorId));
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetTargetCursorId`.

Integer は、カーソルの ID の 32 ビットであり、最後のオブジェクトの serial ではありません。カーソルがない場合は、0 が返されます。最上位ビットが設定されている場合、Integer は負になります。 Int2Hex はビットを保存します。実際の cursorID=0 およびローカル スコープでは、0 を与えることもできます。アクティビティについては TargetPresent を確認してください。このクライアントでは、ゼロ ID の特別な非ゼロ置換は使用されません。


## 使用例

### アクティブ カーソルの ID を出力します。

```vb
# アクティブ カーソルの ID を出力します。
#
# 現在のターゲット カーソルの ID を読み取ります。
#
# Integer は、最後のオブジェクトの serial ではなく、カーソルの ID の 32 ビットです。カーソルがない場合
# 0 が戻ります。最上位ビットが設定されている場合、Integer は負になります。 Int2Hex はビットを保存します。
# 実際の cursorID=0 とローカル サイトでは 0 も得られます。TargetPresent を確認してください。
# 活動の決定。このクライアントでは、ゼロ ID の特殊な非ゼロ置換は使用できません。
# 使用されています。

SUB Main()
    # 議論はありません。
    # Int2Hex を使用すると、最上位ビットを含む ID のすべてのビットを表示できます。

    IF UO.TargetPresent() THEN
        UO.Print(UO.Int2Hex(UO.TargetID()))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 議論はありません。
- Int2Hex を使用すると、最上位ビットを含む ID のすべてのビットを表示できます。

### 2 種類の ID を区別する

```vb
# 2 種類の ID を区別する
#
# 現在のターゲット カーソルの ID を読み取ります。
#
# Integer は、最後のオブジェクトの serial ではなく、カーソルの ID の 32 ビットです。カーソルがない場合
# 0 が戻ります。最上位ビットが設定されている場合、Integer は負になります。 Int2Hex はビットを保存します。
# 実際の cursorID=0 とローカル サイトでは 0 も得られます。TargetPresent を確認してください。
# 活動の決定。このクライアントでは、ゼロ ID の特殊な非ゼロ置換は使用できません。
# 使用されています。

SUB Main()
    # cursor - ID サイト、object - serial オブジェクト。
    # TargetToObject では、cursor ではなく、object が送信されます。

    VAR cursor = UO.TargetID()
    VAR object = UO.GetSerial('lasttarget')
    UO.Print('Cursor: ' + UO.Int2Hex(cursor))
    UO.Print('Object: ' + object)
END SUB
```

**パラメーターと実行の説明:**

- cursor - ID サイト、object - serial オブジェクト。
- TargetToObject では、cursor ではなく、object が送信されます。

### 待ってから確認してください

```vb
# 待ってから確認してください
#
# 現在のターゲット カーソルの ID を読み取ります。
#
# Integer は、最後のオブジェクトの serial ではなく、カーソルの ID の 32 ビットです。カーソルがない場合
# 0 が戻ります。最上位ビットが設定されている場合、Integer は負になります。 Int2Hex はビットを保存します。
# 実際の cursorID=0 とローカル サイトでは 0 も得られます。TargetPresent を確認してください。
# 活動の決定。このクライアントでは、ゼロ ID の特殊な非ゼロ置換は使用できません。
# 使用されています。

SUB Main()
    # 1000 — ミリ秒単位の待機タイムアウト。
    # 発生の兆候は結果 WaitForTarget です。これについては、cursor の符号はチェックされません。

    IF UO.WaitForTarget(1000) THEN
        VAR cursor = UO.TargetID()
        UO.Print('Request: ' + UO.Int2Hex(cursor))
    ELSE
        UO.Print('No cursor arrived')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 1000 — ミリ秒単位の待機タイムアウト。
- 発生の兆候は結果 WaitForTarget です。これについては、cursor の符号はチェックされません。

---

[ru](API-UO-TargetID) · [en](API-UO-TargetID-en) · [uk](API-UO-TargetID-uk) · [de](API-UO-TargetID-de) · [fr](API-UO-TargetID-fr) · [it](API-UO-TargetID-it) · [es](API-UO-TargetID-es) · [zh-tw](API-UO-TargetID-zh-tw) · [ja](API-UO-TargetID-ja) · [ko](API-UO-TargetID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
