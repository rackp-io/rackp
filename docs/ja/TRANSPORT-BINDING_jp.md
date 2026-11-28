# RACKP HTTPトランスポートバインディング

> この文書は英語版 [TRANSPORT-BINDING.md](../TRANSPORT-BINDING.md) の参考訳です。作成者の母語である日本語で内容を把握しやすくするために提供しています。内容に差異がある場合は、正本である英語版が優先します。

**ステータス: Baseline——[RFC-0001 Section 6](RFC-0001_jp.md#6-メッセージスキーマ)（メッセージ配達）から参照。** 関与する全エンドポイントが合意する場合は代替トランスポートを使用できますが（MAY）、当該トランスポートの形式による検証可能な受領確認は維持されなければなりません（STD-031）。

本文書は、RACKPプロトコルメッセージのHTTPによる基準バインディングを定義します：
[RFC-0001 Section 6](RFC-0001_jp.md#6-メッセージスキーマ)で定義されたメッセージを
HTTPでどう運ぶか、RFC-0001が配達確認として扱う「受領応答」の具体形、そして
送信者・受信者が依拠できるリトライおよび冪等性の規約です。

プロトコル自体はトランスポート非依存です。本バインディングは、独立した2つの実装が
二者間の取り決めなしに相互運用できるようにするために存在します。関与する全エンド
ポイントが合意する場合、別のトランスポートを使用してもかまいません（MAY）。
メッセージの意味論——誰が・何を・誰に・いつ送るか——は引き続きRFC-0001/RFC-0002
のみが定義します。本文書が追加するメッセージ型は配達レシートのみであり、
プロトコルの挙動には何も追加しません。

---

## 1. 共通規約

- **エンドポイント＝1つのURL。** すべての受信者（Refereeの`endpoint`、Keeperの
  `keeper_endpoint`／`actor_keeper_endpoint`）は、プロトコルフィールドで運ばれる
  とおりの単一の不透明なURLです。本バインディングはその配下にパス構造を定義しません。
- **すべてのメッセージは `POST {endpoint}`。** リクエストボディはちょうど1つの
  プロトコルメッセージ（`type`フィールドを持つJSONオブジェクト）です。受信者は
  `type`でディスパッチします。`GET {endpoint}` は、公開プロファイルが存在する場合
  （RefereeならREFEREE_PROFILE）はそれを返すべきであり（SHOULD）、それ以外は
  最低限`receiver_id`と`public_key`を含む機能概要を返さなければなりません
  （MUST。STD-034）——これは受信者の`DELIVERY_RECEIPT`署名（Section 2）を検証
  するのと同じEd25519鍵です。Keeperには自身のプロファイルメッセージが存在しない
  ため、この鍵を公開する唯一のチャネルがこれです。これがなければ、鍵を帯域外で
  入手していない当事者にとってレシートの署名は検証不能です。
- **TLSは必須**（`https` URL）。平文`http`はTESTNETに限り受理してよい（MAY）。
- **`Content-Type: application/json; charset=utf-8`**（リクエスト・レスポンス共通）。
  ボディにUTF-8 BOMを含めてはならない（MUST NOT。RFC 8259）。
- 受信者は、受信メッセージを公開JSONスキーマで検証すべきであり（SHOULD）、
  リクエストサイズ上限を設けるべきです（SHOULD。RFC-0002 Section 3
  「ペイロードの無制限入力」参照）。

## 2. 受領応答（配達レシート）

RFC-0001 Section 6（メッセージ配達）は受信者の受領応答をプロトコルの配達確認と
位置づけ、STD-022はActorの応答期限をそこから起算します。したがって受領応答は
証拠価値を持つため、定義された形を与えます。

受理時、受信者は `200 OK` で以下を返さなければなりません（MUST）：

```json
{
  "type": "DELIVERY_RECEIPT",
  "received_at": "2026-06-12T04:05:06Z",
  "message_hash": "<受信メッセージのJCS正規化に対するSHA-256（16進）>",
  "receiver_id": "<受信者のterminal_id>",
  "signature": "<signatureを除く正規化ボディへのEd25519署名、Base64url>"
}
```

- `received_at` は**受信者の時計**であり、RFC-0001が配達受領から起算するすべての
  期限（STD-022）において正となります。送信者が自身の時計で代替してはなりません
  （MUST NOT）。
- `message_hash` はレシートを特定の1メッセージに束縛し、STD-030がRefereeに記録を
  義務付ける配達試行の証拠としてレシートを使用可能にします：署名付きレシートは
  「何が・いつ・誰に」受理されたかを証明します。
- `signature` は**必須**です（REQUIRED）。レシートはプロトコルにおける送達証明
  そのものであり、署名がなければ「受信者が`received_at`に受理した」は送信者自身の
  主張と区別できず、配達確認の上に築いた証拠の連鎖（STD-022・STD-030）は自己申告に
  退化します。このコストは意図的に受け入れます：すべての受信者は既にEd25519の
  検証を実装しており、エスクローの資金管理を信頼される運用者が署名鍵1本を管理
  できないことはありません。検証者は受信者の公開鍵を、その公開プロファイル
  （`REFEREE_PROFILE`）から、あるいはKeeperの場合は`GET {endpoint}`
  （Section 1、STD-034）から入手します。レシートの署名を独立に検証できない
  ことは、そのレシートが確認する配達自体を無効にするものではありません——
  そのレシートが単体で後の証拠として使えなくなる、というだけです。

レシートは受領と保管の確認であり、メッセージの主張内容への同意・有効性の承認・
いかなるプロトコル上の帰結の確認でもありません。プロトコル上の帰結が存在する場合、
それは以下に定義する内包`response`メッセージによって表現され、レシート自体が
表現することは決してありません。

**クエリ型メッセージ：応答の内包。** 一部のメッセージは、RFC-0001が即時の応答
メッセージを定義するリクエストです（`VERIFICATION_QUERY` → `VERIFICATION_RESULT`、
`ANCHOR_CHAIN_QUERY` → `ANCHOR_CHAIN_RESULT`、
`REFEREE_STATS_QUERY` → `REFEREE_STATS_RESULT`、`FEE_STATUS_QUERY` →
`FEE_STATUS_RESULT`、`REFEREE_DISCOVERY_REQUEST` → `REFEREE_DISCOVERY_RESULT`、
`FEE_CLAIM` → `FEE_CLAIM_RESULT`、`FEE_REFUND_CLAIM` → `FEE_REFUND_RESULT`）。
本バインディングにおいて、受信者はその応答メッセージをレシートの`response`
フィールドに載せて返さなければなりません（MUST）：

```json
{
  "type": "DELIVERY_RECEIPT",
  "received_at": "2026-06-12T04:05:06Z",
  "message_hash": "<受信メッセージのJCS正規化に対するSHA-256（16進）>",
  "receiver_id": "<受信者のterminal_id>",
  "response": { "type": "VERIFICATION_RESULT", "...": "..." },
  "signature": "<signatureを除く正規化ボディへのEd25519署名、Base64url>"
}
```

- 内包されるのはRFC-0001が定義する応答メッセージそのものであり、レシートに載る
  ことでその意味論が変わることはありません。
- `signature`は`response`を含む正規化レシートボディを覆います。これにより内包
  応答は、自身に署名フィールドを持たないまま、レシートの証拠能力を獲得します
  ——応答系メッセージのスキーマは署名を定義せず、その証明は本バインディングが
  供給します。
- 同期内包が必須なのは、ActorとClaimantの端末がプロトコル用エンドポイントを
  公開しないためです（RFC-0001 Section 6 メッセージ配達）：`FEE_REFUND_CLAIM`の
  ような当事者起点のリクエストでは、後送の応答に帰り道が存在しません。応答を
  同期的に生成できない受信者は、これらのメッセージに素のレシートを返しては
  なりません（MUST NOT）——`5xx`（不達）で失敗させ、送信者がリトライします。
- `DELIVERY_REJECTION`（Section 3）はリクエスト自体の受領を拒むものであり、
  `response`を運びません。プロトコルレベルの否定的回答——例：`status: "REJECTED"`
  の`FEE_CLAIM_RESULT`——は、応答を内包した配達の成功であって、トランスポート
  上の拒否ではありません。

受理したメッセージに受領確認を発行する義務それ自体は行動規範（STD-031）であり、
他の規範と同様に査定対象となります。本文書はそのHTTPにおける形式を定義するものです。

## 3. 拒否とエラー

| HTTPステータス | 意味 | ボディ |
|---|---|---|
| `400` | ボディが不正なJSON、またはスキーマ検証失敗 | `DELIVERY_REJECTION` |
| `401` | 署名検証失敗、または未知の`terminal_id` | `DELIVERY_REJECTION` |
| `409` | プロトコル状態の競合（例：非単調な`sequence_number`） | `DELIVERY_REJECTION` |
| `422` | 整形式だがプロトコル規則により拒否（例：未知の`incident_id`） | `DELIVERY_REJECTION` |
| `5xx`／タイムアウト | **不達。** 確認は存在せず、送信者はリトライする。 | — |

```json
{
  "type": "DELIVERY_REJECTION",
  "reason": "SIGNATURE_INVALID",
  "detail": "任意の人間可読な説明",
  "received_at": "2026-06-12T04:05:06Z"
}
```

`reason` の値：`MALFORMED`・`SCHEMA_VIOLATION`・`SIGNATURE_INVALID`・
`UNKNOWN_TERMINAL`・`SEQUENCE_CONFLICT`・`PROTOCOL_REJECTED`・`TOO_LARGE`。
4xxの拒否は確定的な回答であり、配達失敗ではありません：拒否を受けた同一メッセージを
盲目的に再送してはなりません（MUST NOT。修正したメッセージは新しいメッセージです）。

## 4. リトライと冪等性

- タイムアウトまたは`5xx`の場合、送信者は**同一のメッセージバイト列**（同一の
  `signature`）を指数バックオフで再送すべきです（SHOULD）。基準値：初回リトライは
  1分後、係数2、試行間隔の上限1時間、当該メッセージに関係するプロトコル期限が
  経過するまで継続（例：`ACTOR_NOTIFICATION`に対するSTD-022の再試行義務）。
- 受信者は、同一メッセージ——同一の`message_hash`——の再配達を冪等として扱わなければ
  なりません（MUST）：元の受領確認——内包`response`があればそれも含め、再計算せず
  発行時のままのレシート、または拒否——を再返答し、状態変更を二重適用しない。
  エスクロー操作・アンカー追記・タイマー遷移を二重適用してはなりません（MUST NOT）。
- 各試行のエンドポイント・時刻・結果は、RFC-0001が要求する場面（STD-030）において
  送信者の配達試行記録に属します。

## 5. スコープ外

- **当事者による自身のKeeperの私書箱アクセス**（ポーリングかプッシュか、およびその
  認証）：RFC-0001 Section 6のとおり商業的・実装上の事項です。本バインディングが
  扱うのは私書箱への配達**まで**——当事者宛メッセージを当事者のKeeperエンドポイント
  にPOSTし、Keeperのレシートで確認されるところまで——です。
- エンドポイントのディスカバリとレジストリ（RFC-0001 Section 6.18、RFC-0002 Section 3）。
- 決済レールおよび資金の移動（RFC-0002 Section 1.6）。

## 6. 適合性

HTTPの実装が本バインディングに適合するのは、(a) 公開エンドポイントへのPOSTで
プロトコルメッセージを受理し、(b) 定義どおりの`DELIVERY_RECEIPT`／
`DELIVERY_REJECTION`を返し、(c) 冪等性規則を守る場合です。機械可読な定義は
[`schemas/delivery_receipt.json`](../../schemas/delivery_receipt.json)および
[`schemas/delivery_rejection.json`](../../schemas/delivery_rejection.json)、
レシート発行義務そのものはSTD-031として規範化されています。
