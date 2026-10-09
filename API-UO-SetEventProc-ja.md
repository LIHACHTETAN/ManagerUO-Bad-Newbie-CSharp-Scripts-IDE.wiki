# UO.SetEventProc

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

監視された状態が変化したときにクライアントが実行するプロシージャを割り当てます。たとえば、健康が失われたとき、マナが変化したとき、または新しい mobile が表示されたときです。反応をメインサイクルから分離できます。登録自体は何もトリガーしません。メイン スクリプトは、エンジンが状態を比較するために UO.Wait を実行し続ける必要があります。

## 正確な構文

```text
UO.SetEventProc(Eventname:Any, Procname:Any) -> Unit
```

## パラメーター

- `Eventname` — 5 つの名前のいずれかの文字列: ChangeHitPoints、ChangeMana、ChangeStamina、Death、SeeNewPlayer。大文字と小文字は重要ではありません。接頭辞 ev を使用できます (例: evChangeMana)。端の周りの空白が削除されます。イベントの数値カタログはありません。任意の名前では新しいイベントは作成されません。
- `Procname` — この文字列は、ロードされたアクセス可能なプロシージャ SUB の名前であり、必要な引数はありません (例: "OnHealthChanged")。括弧付きの呼び出しではなく、名前が渡されます。空行または空白行は、このサブスクリプションを解除します。有効な互換性のあるプレフィックス "exec " および "_exec " は削除されます。シンプルな名前が望ましいです。プロシージャは、Private ではなく、ロードされたスクリプト内に存在し、テストに正常に合格する必要があります。

## 戻り値

Unit - 値なし。 VAR result = なし、および True/1 との比較なしで、別の行として呼び出します。登録を完了しても、ハンドラーが見つかったこと、開始されたこと、またはサーバーがアクションを実行したことは確認されません。プロシージャ名がイベントで見つからない場合、呼び出しは発生しません。

## 動作

- 両方の引数が必要です。サブスクリプションは繰り返し行われます。新たに検出された変更により、新たな起動が試行されます。 1 つの実行中のスクリプトでは、1 つの正規化されたイベント名に 1 つのハンドラーが割り当てられます。再登録するとそれが置き換えられ、最初のスナップショットが更新されます。 SetEventProc(event, "") は同じスクリプトでサブスクライブを解除します。 1 回限りの反応の場合は、SetEvent(event、True、False、"Handler") を使用します。
- ChangeHitPoints は、現在の HP self を前のスナップショットと比較します。健康を失ったときと回復したときの両方でトリガーされます。 ChangeMana と ChangeStamina は両方向で同様に反応します。それはダメージ、マナ消費、疲労だけではありません。
- Death は、生存状態から死亡状態に移行するときにトリガーされます。すでに死亡したキャラクターを登録しても、ハンドラーはすぐには呼び出されません。復活後に再び死ぬと、再びトリガーされる可能性があります。
- SeeNewPlayer は、0 と self を除く、ロードされた mobiles のセットを比較します。この名前は、実際のプレイヤーをテストすることを意味するものではありません。これには、NPC とクリーチャーが含まれます。チェックごとに 1 つ以上の新しい serial により、起動が 1 回試行されます。ロードされたセットから離脱した mobile が戻ってくることも、新たな登場と考えることができます。 ID はハンドラーに渡されません。必要なオブジェクトは個別に見つける必要があります。
- UO.Wait は待機を最大 25 ミリ秒の間隔に分割し、それぞれの間隔後にイベントをチェックします。 Wait(0) もチェックを実行します。これは、すべてのネットワーク パケットをインターセプトするのではなく、利用可能な状態をポーリングします。チェック間の高速な変更や戻りが見逃される可能性があります。 UO.Wait のない計算サイクル、または Main の完了後の計算サイクルでは、常時監視は行われません。
- ハンドラーは、待機中の Main とは別に、プロシージャ マネージャーを通じて起動されます。同期的に完了したり、ローカルの VAR を共有したりすることは期待しないでください。すでに実行中のプロシージャを再起動し、重複するプロシージャを禁止するようにプロシージャを設定すると、起動がブロックされる可能性があります。ハンドラーは短くしてください。並列プロシージャの禁止が有効な場合、メインループで直接ステータスを確認します。
- サブスクリプションとは、実行中のスクリプトのインスタンスを指します。作成者である Main で実行してください。別個に起動されたハンドラー内の同じ名前のコマンドは、自身のサブスクリプションを変更します。登録を解除しても、すでに実行中のハンドラーは停止されません。通常の出力または処理可能なエラーには TRY/FINALLY を使用します。強制停止は、このスクリプトのそれ以降のポーリングも停止します。
- 不明な空ではないイベント名は、登録時にシステム メッセージとともに拒否されます。空の名前は何もしません。ハンドラーの存在は、トリガーされた場合にのみチェックされます。 SubExists と IDE のスクリプトをチェックすることで、名前のエラーを事前に検出することをお勧めします。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. ExecuteClientApiCompatibility

空の Procname は、SetEvent 経由のトリップを引き起こします。空でない場合は、定期的なサブスクリプションが有効になります。

Unit を返し、登録中にハンドラーを呼び出しません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. SetEvent

名前を正規化し、CaptureLegacyEventSnapshot 経由で初期スナップショットを保存します。

サポートされていないイベントはアクティブのままではありません。新しいハンドラーは、この名前の古いハンドラーを置き換えます。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SetEvent`.

#### 3. CaptureLegacyEventSnapshot

HP、mana、stamina、dead、およびロードされた mobiles (self と 0 を除く) を読み取ります。

その後の変更を検出するために初期値を作成します。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CaptureLegacyEventSnapshot`.

#### 4. WaitWithEvents

待機を最大 25 ミリ秒の間隔に分割します。各呼び出し後、DispatchLegacyEvents;ゼロ待機でもチェックが実行されます。

このスクリプトにより、クライアントは状態を更新し、キャンセルを処理できるようになります。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WaitWithEvents`.

#### 5. DispatchLegacyEvents

新しいイメージを前のイメージと比較します。新しい mobiles のグループの場合、新しい serial 1 つで十分です。スナップショットを更新し、プロシージャの存在を確認します。

変化が検出されると、bridge.Exec(handler)を呼び出します。イベントパラメータは渡されません。定期購読は残ります。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `DispatchLegacyEvents`.

#### 6. Exec

ロードされたプロシージャを見つけてマネージャーに渡します。

プロシージャが見つからない場合、起動は行われません。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Exec`.

#### 7. RunProcedure

可用性、オプション、キャンセル、同時起動制限を確認します。

非同期で起動します。 Unit は、ハンドラーが完了したことを確認するものではありません。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; функция `RunProcedure`.

以下は、ハンドラーの完全な本体、観察時間、およびクリーンアップを含むスタンドアロン スクリプトです。サンプル全体を 1 つアップロードします。ハンドラはプロシージャ リスト IDE に表示される必要があります。


## 使用例

### 10 秒間、ヘルスの変化を監視します

```vb
SUB OnHealthChanged()
    # 別途実施。 HP を再度読み取りますが、引数は受け取られません。
    VAR hp = UO.HP()
    IF hp < 40 THEN
        UO.Print("Low health: " + CStr(hp) + ". Check healing or retreat.")
    ELSE
        UO.Print("Health changed: " + CStr(hp))
    END IF
END SUB

SUB Main()
    # ハンドラー内の 40 は、イベント パラメーターではなく、選択したしきい値です。
    UO.SetEventProc("ChangeHitPoints", "OnHealthChanged")
    TRY
        # 40 * 250 ミリ秒 = 10 観測秒数。
        FOR tick = 1 TO 40
            UO.Wait(250)
        NEXT
    FINALLY
        UO.SetEventProc("ChangeHitPoints", "")
    END TRY
END SUB
```

**パラメーターと実行の説明:**

- ChangeHitPoints は自分のキャラクターの HP を監視します。 OnHealthChanged - 同じアップロードされたファイル内の Main の下/上に SUB という名前を付けます。 UO.Wait はイベントを提供します。 2 番目の引数を空にすると、繰り返しが無効になります。
- ハンドラーは警告のみを行い、自動的に治療を選択しません。 HP 60 → 50 → 70 に変更すると、2 つの反応が実行されます。これはヒットカウンターではありません。

### 準備中にマナとスタミナを監視する

```vb
SUB OnManaChanged()
    # スクリプト独自のしきい値は、キャストの可能性を保証するものではありません。
    IF UO.Mana() < 20 THEN
        UO.Print("Mana below 20: postpone expensive spells")
    END IF
END SUB

SUB OnStaminaChanged()
    IF UO.Stamina() < 10 THEN
        UO.Print("Stamina below 10: consider a movement break")
    END IF
END SUB

SUB Main()
    UO.SetEventProc("evChangeMana", "OnManaChanged")
    UO.SetEventProc("ChangeStamina", "OnStaminaChanged")
    TRY
        FOR tick = 1 TO 20
            UO.Wait(250)
        NEXT
    FINALLY
        # 同じ Main から両方のサブスクリプションを削除します。
        UO.SetEventProc("ChangeMana", "")
        UO.SetEventProc("ChangeStamina", "")
    END TRY
END SUB
```

**パラメーターと実行の説明:**

- evChangeMana と ChangeMana は 1 つのイベントです。同じ名前の下に 2 つのハンドラーではなく、2 つの独立したサブスクリプションと 2 つの異なるハンドラーがあります。しきい値 20 および 10 は変更できます。
- 待機は 5 秒続きます。リソースの回復も検出されますが、値がすでにしきい値を超えている場合、IF は警告を発行しません。

### 新しい mobiles に注目し、監視をオフにします

```vb
SUB OnMobileAppeared()
    # これは必ずしもプレイヤーである必要はなく、必ずしも対戦相手である必要もありません。
    # 現在のリストを取得します。新しいものだけを集めたリストではありません。
    VAR mobiles = UO.GetMobiles()
    UO.Print("Loaded mobiles now: " + CStr(GetArrayLength(mobiles)))
END SUB

SUB Main()
    UO.SetEventProc("SeeNewPlayer", "OnMobileAppeared")
    TRY
        UO.Wait(5000)
    FINALLY
        UO.SetEventProc("SeeNewPlayer", "")
    END TRY
    # もう 1 秒待ちます。このサブスクリプションはハンドラーを実行しなくなりました。
    UO.Wait(1000)
END SUB
```

**パラメーターと実行の説明:**

- SeeNewPlayer は、ロードされたセット mobiles (NPC を含む) 内の serial の出現を検出します。一度に5体のクリーチャーをロードしても、5回の召喚が保証されるわけではありません。
- GetMobiles() - イベントからの ID ではなく、現在のセットを個別に読み取ります。敵を選択するには、明示的な条件が必要です。この例は意図的に誰かを攻撃しているわけではありません。

---

[ru](API-UO-SetEventProc) · [en](API-UO-SetEventProc-en) · [uk](API-UO-SetEventProc-uk) · [de](API-UO-SetEventProc-de) · [fr](API-UO-SetEventProc-fr) · [it](API-UO-SetEventProc-it) · [es](API-UO-SetEventProc-es) · [zh-tw](API-UO-SetEventProc-zh-tw) · [ja](API-UO-SetEventProc-ja) · [ko](API-UO-SetEventProc-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
