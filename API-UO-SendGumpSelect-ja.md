# UO.SendGumpSelect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

選択したサーバーガンプに ButtonID を送信します。

## 正確な構文

```text
UO.SendGumpSelect(gumpIndex:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any, timeout:Any) -> Integer
UO.SendGumpSelect(triggerId:Integer) -> Integer
UO.SendGumpSelect(triggerId:String) -> Integer
```

## パラメーター

- `triggerId` — Integer または数値文字列 - サーバー ButtonID。 0 は通常、クローズ/失敗を意味しますが、正確なアクションはサーバーによって決定されます。ツリー内に表示される ButtonID は必要ありません。
- `gumpIndex` — 必須 Integer は、0 から GetGumpsCount()-1 までのアクティブ サーバー ガンプのインデックスです。これはGumpID/serialではありません。リスト外の負の数値とインデックスは無効です。ウィンドウを開いたり、閉じたり、並べ替えたりすると、インデックスが変更される可能性があります。続行する前に、GetGumpID/GetGumpSerial を確認してください。 2 つの引数形式 (gumpIndex、triggerId) でのみ使用されます。
- `serial` — 3/4 引数からの形式 - 数値 32 ビット serial。 0 または -1 は、serial フィルターを無効にします。最上位ビットを持つ負の数値を含む残りの数値は正確に比較されます。
- `gumpId` — 3/4 引数からの形式 - 数値 32 ビット GumpID。 0 または -1 は、GumpID フィルターを無効にします。 Hex 文字列が許可されます。ここでは、AddObject という名前は許可されません。
- `timeout` — オプションの 4 番目の引数。一致する ID ペアを待機する Integer ミリ秒。デフォルトでは、0 は 1 回の即時試行です。マイナスは0に限定されます。再テスト間隔 20 ミリ秒。

## 戻り値

Integer - 1、ライブサーバーガンプが見つかり、応答が呼び出された場合。タイムアウトが経過する前にウィンドウが見つからなかった場合は、0。選択された ID を返さず、サーバーによる結果の確認を待ちません。

## 動作

- アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。呼び出しが異なれば、リストの異なる状態が表示される場合があります。
- 1 つの引数は、このスクリプトによって以前に選択されたガンプを選択します。閉じられている/選択されていない場合 - 現在のリストの最後の要素。 2 つの引数は厳密なインデックスを指定します。 3/4 - フィルター付きの ID のペア。
- 応答の選択と呼び出しは、1 つのゲーム スレッド リクエストで発生します。待機はプロシージャを停止することでキャンセルされます。サーバーの直接応答とページ変更を混同しないでください。SwitchPage ボタンには NumGumpButton が必要です。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. SendGumpSelect

選択したサーバーガンプに ButtonID を送信します。

登録フォーム:
```text
UO.SendGumpSelect(triggerId:Integer) -> Integer
UO.SendGumpSelect(triggerId:String) -> Integer
UO.SendGumpSelect(gumpIndex:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any, timeout:Any) -> Integer
```

アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。呼び出しが異なれば、リストの異なる状態が表示される場合があります。

テストされたフラグメント C#:
```csharp
public int SendGumpSelect(string triggerId) => SendGumpSelect(NumberConversions.ToInt(triggerId));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `SendGumpSelect`.

#### 2. SendGumpSelect

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

1 つの引数は、このスクリプトによって以前に選択されたガンプを選択します。閉じられている/選択されていない場合 - 現在のリストの最後の要素。 2 つの引数は厳密なインデックスを指定します。 3/4 - フィルター付きの ID のペア。

テストされたフラグメント C#:
```csharp
public int SendGumpSelect(int triggerId) => bridge.SendGumpSelect(triggerId);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `SendGumpSelect`.

#### 3. SendGumpSelect

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

応答の選択と呼び出しは、1 つのゲーム スレッド リクエストで発生します。待機はプロシージャを停止することでキャンセルされます。サーバーの直接応答とページ変更を混同しないでください。SwitchPage ボタンには NumGumpButton が必要です。

テストされたフラグメント C#:
```csharp
public int SendGumpSelect(InjectionValue gumpIndex, InjectionValue triggerId)
            => bridge.SendGumpSelect(NumberConversions.ToInt(gumpIndex), NumberConversions.ToInt(triggerId));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `SendGumpSelect`.

#### 4. SendGumpSelect

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

応答の選択と呼び出しは、1 つのゲーム スレッド リクエストで発生します。待機はプロシージャを停止することでキャンセルされます。サーバーの直接応答とページ変更を混同しないでください。SwitchPage ボタンには NumGumpButton が必要です。

テストされたフラグメント C#:
```csharp
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId)
            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId), NumberConversions.ToInt(triggerId));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `SendGumpSelect`.

#### 5. SendGumpSelect

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

応答の選択と呼び出しは、1 つのゲーム スレッド リクエストで発生します。待機はプロシージャを停止することでキャンセルされます。サーバーの直接応答とページ変更を混同しないでください。SwitchPage ボタンには NumGumpButton が必要です。

テストされたフラグメント C#:
```csharp
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId, InjectionValue timeout)
            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId),
                NumberConversions.ToInt(triggerId), Math.Max(0, NumberConversions.ToInt(timeout)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `SendGumpSelect`.

#### 6. SendGumpSelect

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

応答の選択と呼び出しは、1 つのゲーム スレッド リクエストで発生します。待機はプロシージャを停止することでキャンセルされます。サーバーの直接応答とページ変更を混同しないでください。SwitchPage ボタンには NumGumpButton が必要です。

テストされたフラグメント C#:
```csharp
public int SendGumpSelect(int triggerId) => Invoke(() =>
        {
            Gump gump = _selectedServerGump != null && !_selectedServerGump.IsDisposed
                ? _selectedServerGump : ServerGumpsUnsafe().LastOrDefault();
            return SendGumpButtonUnsafe(gump, triggerId, "no active server gump");
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `SendGumpSelect`.

#### 7. SendGumpSelect

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

応答の選択と呼び出しは、1 つのゲーム スレッド リクエストで発生します。待機はプロシージャを停止することでキャンセルされます。サーバーの直接応答とページ変更を混同しないでください。SwitchPage ボタンには NumGumpButton が必要です。

テストされたフラグメント C#:
```csharp
public int SendGumpSelect(int gumpIndex, int triggerId) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(gumpIndex);
            return SendGumpButtonUnsafe(gump, triggerId, $"gump index {gumpIndex} was not found");
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `SendGumpSelect`.

#### 8. SendGumpSelect

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

応答の選択と呼び出しは、1 つのゲーム スレッド リクエストで発生します。待機はプロシージャを停止することでキャンセルされます。サーバーの直接応答とページ変更を混同しないでください。SwitchPage ボタンには NumGumpButton が必要です。

テストされたフラグメント C#:
```csharp
public int SendGumpSelect(int serial, int gumpId, int triggerId)
            => SendGumpSelect(serial, gumpId, triggerId, 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `SendGumpSelect`.

#### 9. SendGumpSelect

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

応答の選択と呼び出しは、1 つのゲーム スレッド リクエストで発生します。待機はプロシージャを停止することでキャンセルされます。サーバーの直接応答とページ変更を混同しないでください。SwitchPage ボタンには NumGumpButton が必要です。

テストされたフラグメント C#:
```csharp
public int SendGumpSelect(int serial, int gumpId, int triggerId, int timeoutMs)
        {
            DateTime deadline = DateTime.UtcNow.AddMilliseconds(Math.Max(0, timeoutMs));
            do
            {
                int sent = Invoke(() => SendGumpButtonUnsafe(ServerGumpsUnsafe().LastOrDefault(item =>
                    (serial is 0 or -1 || item.LocalSerial == unchecked((uint)serial))
                    && (gumpId is 0 or -1 || item.ServerSerial == unchecked((uint)gumpId))), triggerId, string.Empty));
                if (sent != 0)
                    return sent;
                if (DateTime.UtcNow >= deadline)
                    break;
                Wait(20);
            }
            while (true);

            Error($"UO.SendGumpSelect: gump serial=0x{serial:X8}, id=0x{gumpId:X8} was not found");
            return 0;
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `SendGumpSelect`.

Integer - 1、ライブサーバーガンプが見つかり、応答が呼び出された場合。タイムアウトが経過する前にウィンドウが見つからなかった場合は、0。選択された ID を返さず、サーバーによる結果の確認を待ちません。


## 使用例

### 選択したウィンドウに返信する

```vb
# 選択したウィンドウに返信する
#
# 選択したサーバーガンプに ButtonID を送信します。
#
# Integer - 1、ライブサーバーガンプが見つかり、応答が呼び出された場合。ウィンドウが見つからない場合は 0
# 待機時間が切れる前に。選択された ID を返さず、サーバーによる結果の確認を待ちません。

SUB Main()
    # SelectGump はタイプ/serial 0x12345678 を選択するか、不在を報告します。 100 - ButtonID。
    # 選択したウィンドウがなくなった場合、1 引数のフォームは最後に使用可能なウィンドウを使用します。のために
    # 厳密な識別を行うには、ID を 2 つ含むフォームを使用します。

    UO.SelectGump(0x12345678)
    VAR sent = UO.SendGumpSelect(100)
    UO.Print(STR(sent))
END SUB
```

**パラメーターと実行の説明:**

- SelectGump はタイプ/serial 0x12345678 を選択するか、不在を報告します。 100 - ButtonID。
- 選択したウィンドウがなくなった場合、1 引数のフォームは最後に使用可能なウィンドウを使用します。厳密な識別を行うには、2 つの ID を含むフォームを使用します。

### リストの最初の項目に返信する

```vb
# リストの最初の項目に返信する
#
# 選択したサーバーガンプに ButtonID を送信します。
#
# Integer - 1、ライブサーバーガンプが見つかり、応答が呼び出された場合。ウィンドウが見つからない場合は 0
# 待機時間が切れる前に。選択された ID を返さず、サーバーによる結果の確認を待ちません。

SUB Main()
    # 0 - インデックス、100 - ButtonID。これは、serial=0 ではなく、GumpID=100 でもありません。

    VAR sent = UO.SendGumpSelect(0, 100)
    IF sent = 0 THEN
        UO.Print('No gump at index zero')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 0 - インデックス、100 - ButtonID。これは、serial=0 ではなく、GumpID=100 でもありません。

### 写真の窓に具体的に返信する

```vb
# 写真の窓に具体的に返信する
#
# 選択したサーバーガンプに ButtonID を送信します。
#
# Integer - 1、ライブサーバーガンプが見つかり、応答が呼び出された場合。ウィンドウが見つからない場合は 0
# 待機時間が切れる前に。選択された ID を返さず、サーバーによる結果の確認を待ちません。

SUB Main()
    # info[0] - serial、info[1] - GumpID、100 - ButtonID。インデックスを変更しても応答はリダイレクトされません
    # 別のタイプ/所有者に。
    # 値 0/-1 を持つ Serial/GumpID は、制限のないフィルターです。同一のペアは存在しません
    # 再オープンされたインスタンスを区別します。

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR sent = UO.SendGumpSelect(info[0], info[1], 100)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- info[0] - serial、info[1] - GumpID、100 - ButtonID。インデックスを変更しても、応答は別のタイプ/所有者にリダイレクトされません。
- 値 0/-1 を持つ Serial/GumpID は、制限のないフィルターです。同一のペアは、再オープンされたインスタンスを区別しません。

### 特定のタイプを期待する

```vb
# 特定のタイプを期待する
#
# 選択したサーバーガンプに ButtonID を送信します。
#
# Integer - 1、ライブサーバーガンプが見つかり、応答が呼び出された場合。ウィンドウが見つからない場合は 0
# 待機時間が切れる前に。選択された ID を返さず、サーバーによる結果の確認を待ちません。

SUB Main()
    # 0 は serial フィルターを無効にします。 0x87654321 — 最上位ビットを含む正確な ID。 100 - ボタン; 2000 —
    # 最大待機時間 (ミリ秒)。無条件の wildcard としては使用されません。

    VAR sent = UO.SendGumpSelect(0, 0x87654321, 100, 2000)
    UO.Print(STR(sent))
END SUB
```

**パラメーターと実行の説明:**

- 0 はフィルター serial を無効にします。 0x87654321 - 最上位ビットを含む正確な ID。 100 - ボタン; 2000 — 最大待機時間 (ミリ秒)。無条件の wildcard としては使用されません。

---

[ru](API-UO-SendGumpSelect) · [en](API-UO-SendGumpSelect-en) · [uk](API-UO-SendGumpSelect-uk) · [de](API-UO-SendGumpSelect-de) · [fr](API-UO-SendGumpSelect-fr) · [it](API-UO-SendGumpSelect-it) · [es](API-UO-SendGumpSelect-es) · [zh-tw](API-UO-SendGumpSelect-zh-tw) · [ja](API-UO-SendGumpSelect-ja) · [ko](API-UO-SendGumpSelect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
