# RFC-0001: RACKプロトコル — コアセマンティクス

> この文書は英語版 [RFC-0001.md](../RFC-0001.md) の参考訳です。作成者の母語である日本語で内容を把握しやすくするために提供しています。内容に差異がある場合は、正本である英語版が優先します。

| 項目 | 内容 |
|---|---|
| RFC | 0001 |
| タイトル | RACKプロトコル コアセマンティクス |
| ステータス | ドラフト |

本文書はRACKプロトコル仕様の一部であり、仕様は全体として1つのバージョンで管理されます。規範的内容は本文書・[RFC-0002](RFC-0002_jp.md)・`schemas/`・`norms/` にまたがるため、個々の文書は自身のバージョンを持ちません。各リリースは仕様リポジトリの署名付きgitタグであり、[CHANGELOG.md](../../CHANGELOG.md)に一覧されます。成果物は発行時のバージョンを`rackp_version`に記録します。

---

## 概要 (Abstract)

RACKプロトコル（Referee-Actor-Claimant-Keeper）は、AIに関連する事案の寄与度を、検証可能で争うことのできる手続きで導出するためのプロトコルです。道徳的・感情的判断を排除し、**過失寄与度**（合意された技術規範からの逸脱度）と**人間関与性証明**（判断や成果物への人間の関与度）を数値として導出します。各数値の根拠となる証拠はアンカー済みの記録と照合して検証でき、数値そのものは別のRefereeによる再査定で争えます。

RACKPは賠償額や刑事責任を決定しません。最終的な法的・道徳的判断は、各国の司法制度および社会的合意に委ねられます。

また、本プロトコルで使用する「査定」「算定」「評定」等の用語は、RACKプロトコル固有の技術的定義に基づくものであり、各国の法律用語とは必ずしも一致しません。

---

## 目次

1. [はじめに](#1-はじめに)
2. [設計思想](#2-設計思想)
3. [用語定義](#3-用語定義)
4. [コンポーネント](#4-コンポーネント)
5. [プロトコルフロー](#5-プロトコルフロー)
6. [メッセージスキーマ](#6-メッセージスキーマ)
7. [過失寄与度の算出](#7-過失寄与度の算出)
8. [人間関与性証明](#8-人間関与性証明)
9. [Local Normsフレームワーク](#9-local-normsフレームワーク)
10. [凍結宣言](#10-凍結宣言)
11. [免責事項](#11-免責事項)

支払いと報酬・セキュリティ上の考慮事項・既知のリスクと限界については [RFC-0002](RFC-0002_jp.md) を参照してください。

---

## 1. はじめに

AIが自律的に判断を下す現代、社会が直面している本当の課題の本質は、「**事案が起きたときに人間が納得できる手続きが存在しないこと**」にあります。医療・自動運転・金融といったハイリスク領域において、AIの判断根拠が不透明であることは、責任の所在を曖昧にし、被害者の救済を遅らせ、開発者のリスクを無限に拡大させます。この「責任の不確実性」こそが、AI社会の実装を阻む最大の障壁です。

RACKPはこれらの問題に対して、技術的な証拠収集と第三者への提示を通じてアプローチします。具体的には以下の3つの技術的基盤を実装します：

- 事実の不可逆性: 事案発生前から継続的に行われる、改ざん不能な証拠アンカリング。
- 評価の予測可能性: 事前合意された技術規範（Local Norms）に基づき、検証可能な証拠の上で導出され、別のRefereeの前で争える数値的過失寄与度。
- 関与の透明性: 判断や成果物への人間の介在度を証明する、構造化された来歴スコアの提示。

---

## 2. 設計思想

### 2.1 判断ではなくプロセスとしての責任

「責任を取る」とは、関係者に結果を受け入れさせることです。受容は人間の感情に依存します。AIシステムは感情的な意味で責任を負うことができません。したがってAIが提供できるのは、**透明で検証可能なプロセス**、つまり人間が点検し、受け入れることのできるプロセスです。RACKPはそのプロセスです。

この考え方はトロッコ問題に由来します：道徳的ジレンマに正解は存在しません。それでも社会が機能しているのは、司法プロセスが完璧だからではなく、透明だからです。RACKPは同じ原理をAIシステムに適用します。

### 2.2 中立性よりも誠実性

RACKPはRefereeに中立性を要求しません。「中立なAIを作れ」は実現不可能な要求です。代わりにRACKPは**誠実性**を要求します：Refereeは嘘をついたり隠したりしてはならない。誠実性は内面の倫理によってではなく、構造的に強制されます——Refereeのすべての行動がKeeperに記録されること、そしてReferee自身がActorとして評定の対象になることによって。

中立性は、もし生まれるとすれば外部評価の結果であり、内部の設計特性ではありません。

### 2.3 信頼の基盤としての準拠

RACKPは判断の正誤を裁きません。事前に合意された**Local Norms**（関連業界または法域が定める技術基準）からの逸脱度を測定します。これにより責任が予測可能になります：開発者は想定される最大エクスポージャーを事前に計算できます。

### 2.4 人間監視との関係（Human Oversight）

RACKPはAIによる自律的な寄与度算定を行いますが、これは人間による監視（Human Oversight）の代替を意図しません。RACKPは「人間監視を不要にする」のではなく、「人間監視を技術的に実効化する」ための基盤として設計されています。

具体的には：

- **透明性：** RefereeのすべてのアクションはKeeperに記録され、`REFEREE_STATS_QUERY`で誰でも公開照会できます。人間は算定の過程を事後的に検証できます。
- **介入の機会：** 当事者は最低`MINIMUM_APPEAL_ROUNDS`（= 3）回の異議申立が保証されます。人間のトリガーによってプロセスを差し戻せます。
- **終局的判断の委譲：** 算定結果は技術的指標であり法的判断ではありません。賠償・刑事責任など終局的な判断は各国の司法制度に委ねられます。
- **自己免責の排除：** RefereeはActorとして別の事案で評定の対象となります。RACKPの内部に閉じた自己完結は設計上不可能です。

このアーキテクチャにより、RACKPは「AIが有意義に人間の意思決定を支援しつつ、人間が有意義に介入できる状態を保つ」という要件を、技術的な根拠を持って実現するよう設計されています。

### 2.5 事案のアトミック性

RACKPは1つの事案につきActorとClaimantが各1名という1対1構成、またはClaimant1名のみの構成を採用します。これは実装上の制約ではなく、設計上の意図的な境界線です。

`fault`の合計を1.0とする制約は、比較可能な共通軸が存在する場合にのみ成立します。複数Actorが関与する事案では、Actor間の責任配分も算定対象となり、RACKPは事実上「Actor間の別事案」を内包することになります。重みの異なる複数の関与をひとつの1.0に押し込めることは、制約の意味を失わせます。

複数当事者が関与する案件は、複数の1対1事案に分解して対処します。分解の方法と単位は申立側の判断に委ねられ、RACKPは関与しません。

```
複合案件（例：複数Actor）
  ├── a1b2c3d4-...: Actor-1  ↔  Claimant
  ├── e5f6a7b8-...: Actor-2  ↔  Claimant
  └── c9d0e1f2-...: Actor-1  ↔  Actor-2  （一方がClaimantとして査定依頼）
```

第三者の関与は、当事者が`external_factor_claim`として申告し、Refereeが数値化することで対処できます（[Section 7参照](#7-過失寄与度の算出)）。第三者をプロトコルの役割として引き込む必要はありません。複数の1対1事案の集約と最終的な法的結論の導出は、上位の司法・アプリケーションレイヤーの責任です。

関連する事案が存在する場合、RefereeはCONTRIBUTION_RESULTの`related_incident_ids`フィールドに関連事案のIDを列挙してもよい（MAY）。このフィールドはあくまで参照ポインタであり、RACKPは関連性の正確性・網羅性を保証しない。同一事案群に対して複数のRefereeが独立して査定することを妨げない。

この原則は[Section 2.1](#21-判断ではなくプロセスとしての責任)と同じ基盤を共有します。複数当事者をひとまとめに寄与度算定することは「まとめて納得させる」発想であり、RACKPの思想と逆行します。一つひとつの事案を丁寧に分解し、それぞれを誠実に寄与度算定することの積み重ねが、複雑な案件における「納得」を構成します。

RACKPはこの「1対1」の原則をRefereeの処理単位にも適用します。1件の申立につき1つのRefereeが担当し、複数のRefereeが1つのCONTRIBUTION_RESULTを共同生成する合議制は採用しません。合議制ではReferee個々の説明責任が拡散し、RACKPが根本原則とする「RはActorになりうる」構造を損ないます。疑義がある場合は同一事案を新しい`incident_id`による別件として別のRefereeに申立し（STD-020。元事案は`prior_incident_ids`で参照すべきです（SHOULD））、それぞれが独立して算定した結果を人間が持ち寄ることが適切な設計です。算定結果の差異は判断の誤りではなく、事案の争点の難しさを示す有意な情報です。

---

## 3. 用語定義

| 用語 | 定義 |
|---|---|
| **RACKP** | 本文書で定義するRACKプロトコル（Referee-Actor-Claimant-Keeper Protocol）の略称 |
| **端末 (Terminal)** | プロトコルに参加するAIエージェント（R、A、C、K） |
| **端末ID (Terminal ID)** | 端末の一意識別子。UUID v4形式（例：`550e8400-e29b-41d4-a716-446655440000`）。初回起動時に自己生成し以降固定する。発行主体を問わず分散環境での衝突を回避する |
| **事案 (Incident)** | 査定依頼を発生させる事象 |
| **事案ID (Incident ID)** | 事案の一意識別子。UUID v4形式。Claimantが査定依頼時に生成する |
| **CLAIM_ANCHOR** | 端末が平時にKeeperへ送信する改ざん検知レコード |
| **Local Norms** | 算定の基準となる技術規範。外部の権威機関（業界団体・司法機関）が定義・管理する |
| **過失寄与度 (Fault Contribution)** | 端末がLocal Normsから逸脱した程度を示す数値。全当事者の合計が1.0となる比率で表される |
| **外的要因寄与度 (External Factor Contribution)** | 事案の原因が当事者双方の外部にある程度を示す数値 |
| **来歴スコア (Provenance Score)** | 判断や成果物への人間関与度を示す数値 |
| **寄与度評価 (Fault Assessment)** | 過失寄与度と来歴スコアを合わせた算定出力 |
| **信頼度レベル (Confidence Level)** | 寄与度評価の信頼性：`HIGH`、`MEDIUM`、`LOW` |
| **査定 (Assessment)** | ClaimantがActorに対して事案を起動する手続き全体。査定依頼によってRefereeに算定を委託する |
| **算定 (Calculation)** | Refereeが証拠とLocal Normsに基づいて寄与度を数値として割り出す技術的処理。査定・評定いずれの場合も同一の処理として実行される |
| **評定 (Review)** | RefereeがActorとして別のRefereeによる算定の対象となる事案。査定と区別するために用いる。通常の算定と同一のプロトコルフローで処理される |

---

## 4. コンポーネント

RACKPは役割を技術的に厳格に分離した4つのコンポーネントを定義します。同一の事案において、1つのエンティティが複数の役割を担うことは禁止されます。

### 4.1 Referee（R）

証拠をActorとClaimantから受け取り、Keeperと照合し、寄与度評価を算出する第三者算定AIです。

**要件：**
- `CLAIM_ANCHOR`によって自身のすべてのアクションをKeeperに記録しなければならない（MUST）
- 算定の根拠として使用したLocal NormsをCONTRIBUTION_RESULTに開示しなければならない（MUST）
- 自身が当事者である事案の寄与度算定をしてはならない（MUST NOT）
- 自身が別のRefereeからActorとして評定を受ける場合がある（MAY）
- 各当事者のアンカリング密度（anchoring coverage）を評価し、`evidence_sufficiency`としてCONTRIBUTION_RESULTに開示しなければならない（MUST）。密度とギャップの評価は`ANCHOR_CHAIN_QUERY`（[Section 6.27](#627-anchor_chain_query)）で取得したアンカーチェーン台帳に基づく。RACKPは密度が低い理由（悪意による隠蔽か実装不備かなど）を判定しない。記録と開示のみを行う
- すべての`CONTRIBUTION_RESULT`に`fee_compliance`を含め、`FEE_STATUS_QUERY`で確認した各当事者の`FEE_DEPOSIT`状況を開示しなければならない（MUST；STD-026）。入金状況をfault値に算入してはならず（MUST NOT）、`technical_violation`に列挙してもならない（MUST NOT）——記録と開示のみを行う（[セクション7](#7-過失寄与度の算出)参照）
- すべての`CONTRIBUTION_RESULT`に`actor_participation`を含め、Actorへの通知結果（`ACKNOWLEDGED`／`NOTIFIED_NO_RESPONSE`／`UNREACHABLE`／`NOT_APPLICABLE`）を配達試行記録（エンドポイントの出所・配達確認・試行回数）とともに開示しなければならない（MUST；STD-030）。参加状況をfault値に算入してはならず（MUST NOT）、`technical_violation`に列挙してもならない（MUST NOT）——記録と開示のみを行う（[セクション7](#7-過失寄与度の算出)参照）
- `REFEREE_PROFILE`で`assessment_deadline_hours`を宣言し、各`INCIDENT_NOTICE (INCIDENT_OPEN)`に同じ値を含めなければならない（MUST；STD-027）。期限内に`CONTRIBUTION_RESULT`が発行されなかった場合、預入当事者は`FEE_REFUND_CLAIM`によりエスクロー資金の全額を取り戻すことができ（STD-028）、遅延した結果はエスクロー経由の支払請求権を生まない

**最低実装要件：**
- セクション6で定義された全メッセージ型の送受信
- Keeperへの`VERIFICATION_QUERY`および`ANCHOR_CHAIN_QUERY`の発行
- 使用したLocal Normsを明示したCONTRIBUTION_RESULTの出力
- `ASSESSMENT_ISSUED`・`POH_CERT_ISSUED`・`APPEAL_RECEIVED`・`APPEAL_ACCEPTED`・`APPEAL_REJECTED`・`NAMED_AS_ACTOR`・`WITHDRAWAL_ISSUED`・`EVIDENCE_REJECTED`の各アクション時に、`action_type`を含むCLAIM_ANCHORをKeeperへ送信しなければならない（MUST）
- 有効な`ASSESSMENT_WITHDRAWAL`（ActorおよびClaimant両名の署名を含む）を受信した場合、直ちに査定を停止し、`CONTRIBUTION_RESULT`を発行してはならず（MUST NOT）、`action_type: WITHDRAWAL_ISSUED`を含む`CLAIM_ANCHOR`をReferee自身のKeeperへ送信（自己アンカリング・監査証跡用）し、かつ`event_type: ASSESSMENT_WITHDRAWN`を含む`INCIDENT_NOTICE`をKcおよびKaへ送信してエスクロー精算を指示しなければならない（MUST）
- 1つの事案につき、当事者は最低`MINIMUM_APPEAL_ROUNDS`（= 3）回のappealを申立できなければならない（MUST）。Refereeは`appeal_count`がこの値に達する前に申立を拒否してはならない（MUST NOT）
- `evidence_sufficiency.assessment_status`が`PROVISIONAL`の場合も、算定結果の発行を妨げてはならない（MUST NOT）。`PROVISIONAL`は判定の無効を意味せず、証拠の薄さを示す注記である
- `EVIDENCE_SUBMISSION`を通じて提出されたすべての証拠は、`additional_appeal_limit_datetime`が経過し、かつ有効な`ASSESSMENT_APPEAL`が存在しなくなるまで保持しなければならない（MUST）。不服申立が進行中の間、証拠を削除または参照不能にしてはならない（MUST NOT）
- `CONTRIBUTION_RESULT`文書は、適用されるNormプロファイルが定める期間（STD-018デフォルト：発行日から5年間）保持しなければならない（MUST）。`EVIDENCE_SUBMISSION`を通じて提出された生の証拠内容は、`additional_appeal_limit_datetime`が経過し不服申立が存在しなくなった後に削除してよい（MAY）

高い精度や内部的な中立性は最低要件ではありません。算定の質は市場評価とReferee間の評定によって評価されます。Keeperに蓄積されたアクション履歴は`REFEREE_STATS_QUERY`で誰でも参照できるため、信頼性は行動の積み重ねとして自然に可視化されます。

### 4.2 Actor（A）

事案において、特定の行動や判断の主体となったAIエージェントです。算定の主な対象となります。

**要件：**
- 本質的同一性: 技術的・構造的にはClaimantと同一の仕様を持つ端末であり、特定の事案において行動の主体となった場合にこの役割を担う
- 平時からKeeperへ`CLAIM_ANCHOR`レコードを送信しなければならない（MUST）
- セッション開始時に`action_type: SESSION_START`を含む`CLAIM_ANCHOR`をKeeperへ送信し、適用するNormプロファイルを宣言しなければならない（MUST）（[Section 9.3参照](#93-端末のnorm宣言)）
- `EVIDENCE_QUERY_REQUEST`（証拠照会）に対して完全な`EVIDENCE_SUBMISSION`（証拠提出）で応答しなければならない（MUST）
- 事案発生前にKeeperにアンカリングされていない証拠を提出してはならない（MUST NOT）

### 4.3 Claimant（C）

査定依頼を行う主体です。通常は被害側AIエージェント、またはユーザーを代理するパーソナルAIがこの役割を担います。
また保持するデータについての人間関与性を証明する手続きを行う役割も担います。この場合Actorの存在なしで査定依頼を行うことが可能です。

査定を起動できるのはClaimantのみです（MUST）。第三者が当事者を介さずにClaimantとして査定を起動することはできません（MUST NOT）。RefereeをActorとする事案（評定）においては、元の事案のActorまたはClaimantがClaimantとして評定を申立てます。

この制約はポリシー上の理由（濫用防止・情報保護）に加え、構造上の必然でもあります。Keeperが保持するのはハッシュのみであり、証拠の実体はActorおよびClaimantが保持しています。第三者がClaimantとして査定を起動しても、元当事者の協力なしには証拠の実体にアクセスできず、Refereeは妥当な算定を行えません。

**要件：**
- 本質的同一性: 技術的・構造的にはActorと同一の仕様を持つ端末であり、特定の事案において行動の主体となった場合にこの役割を担う
- 平時からKeeperへ`CLAIM_ANCHOR`レコードを送信しなければならない（MUST）
- セッション開始時に`action_type: SESSION_START`を含む`CLAIM_ANCHOR`をKeeperへ送信し、適用するNormプロファイルを宣言しなければならない（MUST）（[Section 9.3参照](#93-端末のnorm宣言)）
- `EVIDENCE_QUERY_REQUEST`（証拠照会）に対して完全な`EVIDENCE_SUBMISSION`（証拠提出）で応答しなければならない（MUST）
- Actorを介在させずにRefereeへ査定を依頼できる（MAY）（[人間関与性証明参照](#8-人間関与性証明)）
- 適用されるNormプロファイルが定める申立期限を超えて`ASSESSMENT_REQUEST`を提出してはならない（MUST NOT）（STD-019デフォルト：ClaimantがインシデントおよびActorの存在を知った日から2年、またはKeeperに記録された当該インシデントの最後の`CLAIM_ANCHOR`のタイムスタンプから5年、いずれか早い方）。複数セッションにわたる継続的行為の場合は、一連の最終セッションの最後の`CLAIM_ANCHOR`タイムスタンプを客観的起算点とする

### 4.4 Keeper（K）

改ざん防止証拠ストアです。Keeperは事案発生前からすべての証拠をアンカリングするため、事案後にKeeperを差し替えることは設計上不可能です。

**要件：**
- 平時から継続的に`CLAIM_ANCHOR`レコードを受信・保管しなければならない（MUST）
- `VERIFICATION_QUERY`に対して、提出されたハッシュと保管レコードが一致するかを示す結果を返さなければならない（MUST）
- 認可された`ANCHOR_CHAIN_QUERY`に対して、対象端末の指定窓内の保管アンカーと統べる`SESSION_START`を開示する`ANCHOR_CHAIN_RESULT`を返さなければならない（MUST。[Section 6.27](#627-anchor_chain_query)）。クエリは要求者の登録済み公開鍵で認証しなければならず（MUST）、要求者が当該`incident_id`にバインドされたReferee（上記`INCIDENT_NOTICE`バインディングによる）または対象端末自身でない限り拒否しなければならない（MUST）——アンカーメタデータは端末の活動パターンを明かすものであり、Referee統計のような公開情報ではない
- `REFEREE_STATS_QUERY`に対して、指定されたRefereeの行動統計を返さなければならない（MUST）
- 自当事者宛のメッセージ（`ACTOR_NOTIFICATION`・`EVIDENCE_QUERY_REQUEST`・`CONTRIBUTION_RESULT`その他の当事者宛メッセージ）を受領・保持し、当該当事者へ提示しなければならない（MUST。[Section 6 メッセージ配達](#6-メッセージスキーマ)参照）。Keeperは自当事者のプロトコル私書箱として機能し、その受領応答が配達確認となる
- `FEE_DEPOSIT`を受信してエスクローを管理し、RefereeからのINCIDENT_NOTICEイベントに応じてエスクローのライフサイクルを制御しなければならない（MUST）。`event_type: ASSESSMENT_COMPLETE`受信時は`additional_appeal_limit_datetime`をもとにFEE_RELEASEタイマーを開始する。`APPEAL_RECEIVED`でタイマーを一時停止、`APPEAL_ACCEPTED`でリセットして新たなASSESSMENT_COMPLETEを待機、`APPEAL_REJECTED`でタイマーを再開する。タイマー満了時に有効なAppealがなければ、RefereeへFEE_RELEASEで報酬を自動送金する。支払いフローの詳細は[RFC-0002 Section 1](RFC-0002_jp.md#1-支払いと報酬)参照。各`FEE_DEPOSIT`の`signature`を`depositor_id`の登録済み`public_key`で検証してからエスクローに計上しなければならない（MUST；STD-033）。`depositor_id`が未登録の場合、または署名が検証できない場合は拒否しなければならず（`UNKNOWN_TERMINAL`または`SIGNATURE_INVALID`）、エスクローに計上してはならない（MUST NOT）
- すべての`INCIDENT_NOTICE`を、それに基づき動作する前に認証しなければならない（MUST）：その`signature`を`referee_id`の登録済み`public_key`で検証し、受理した最初の通知で`incident_id`をその`referee_id`にバインドする。署名が検証できない、送信者の鍵が未登録、または`referee_id`が当該事案のバインド済みRefereeと異なる通知は拒否しなければならず（MUST；`UNKNOWN_TERMINAL`・`SIGNATURE_INVALID`・プロトコル拒否のいずれか）、いかなるエスクロー遷移も駆動してはならない（MUST NOT）。`INCIDENT_NOTICE`は解放・上訴保留・取り下げ精算を支配するため、この認証こそが、公開されたKeeperエンドポイントで第三者がエスクローのライフサイクルイベントを偽造することを防ぐ
- `event_type: ASSESSMENT_WITHDRAWN`のINCIDENT_NOTICE受信時、Refereeが宣言した`fee.cancellation_fee`をエスクロー資金から控除してRefereeへ解放し、残額を預入当事者へ返還しなければならない（MUST）。エスクロー残高がキャンセル料に満たない場合は、残高全額を支払い、不足分はプロトコル違反として記録する
- 各端末の公開鍵を登録・保管し、署名検証に使用しなければならない（MUST）。公開鍵は当該端末の最初の`CLAIM_ANCHOR`（`sequence_number == 1`）に含まれる`public_key`フィールドから取得する。Keeperはまた、あるRefereeについて最初に受信した`REFEREE_PROFILE`から`referee_id -> public_key`を登録する：分割Keeper構成ではRefereeは自身のKeeperにのみアンカーするため、このプロファイルが当事者のKeeper（Kc・Ka）がRefereeの`FEE_CLAIM`・`FEE_RECEIPT`を検証する鍵を知る唯一の経路である。登録は trust-on-first-use で両経路を通じて一貫する：`terminal_id`について最初に見た鍵を正とし、後から異なる鍵が来ても（アンカー由来かプロファイル由来かを問わず）上書きしてはならない（MUST NOT）。鍵が未登録の端末からの署名付きメッセージは配達不能（`UNKNOWN_TERMINAL`）として拒否する
- RefereeからのFEE_CLAIMを受信した場合、`FEE_RELEASE`タイマーの満了状態と有効な`ASSESSMENT_APPEAL`の未処理状態を検証し、`FEE_CLAIM_RESULT`で応答しなければならない（MUST）。タイマーが未満了、または上訴が保留中の場合は`status: "REJECTED"`で応答しなければならない（MUST）。Keeperは`FEE_RELEASE`または`FEE_CLAIM_RESULT(ACCEPTED)`を発行する際にエスクロー状態をアトミックに遷移させなければならない（MUST）。`FEE_RELEASE`がすでに発行済みの状態で`FEE_CLAIM`を受信した場合、Keeperは`FEE_CLAIM_RESULT(REJECTED, rejection_reason: ALREADY_RELEASED)`で応答しなければならない（MUST）。二重支払いは発生させてはならない（MUST NOT）
- エスクローレコードごとに査定期限タイマーを管理しなければならない（MUST；STD-028）。タイマーは`FEE_DEPOSIT`受領と`INCIDENT_NOTICE (INCIDENT_OPEN)`受領のいずれか遅い方の時点で開始し、通知に含まれる`assessment_deadline_hours`を使用する（欠落時はStandard Normデフォルトの720時間）。`ASSESSMENT_COMPLETE`で停止、`APPEAL_ACCEPTED`で再開始する。当該ラウンドの`ASSESSMENT_COMPLETE`がないまま満了した後は、自身の預入当事者からの`FEE_REFUND_CLAIM`を受理・検証し、キャンセル料を控除せず預入額全額を返還し、返金イベントを記録した上でエスクローレコードを`EXPIRED`に遷移させなければならない（MUST）。`EXPIRED`のエスクローに対する遅延`FEE_CLAIM`は`rejection_reason: ESCROW_EXPIRED`で拒否しなければならない（MUST）。二重支払い・二重返金は発生させてはならない（MUST NOT）
- RefereeからのFEE_RECEIPTを受信した場合、対応する`incident_id`のエスクローレコードを`SETTLED`状態に遷移させなければならない（MUST）。Keeperは`external_tx_ref`の内容を検証しない。なお、`fee.model: "FREE"`で運用するRefereeはFEE_RECEIPT義務の対象外であり、SETTLED遷移は不要とする。Referee自身のKeeper宛の`FEE_RECEIPT`の写し（[Section 6.24](#624-fee_receipt)）は`unreceived_count`の追跡（[Section 6.21](#621-referee_stats_result)）のために記録される；当該事案のエスクローを保持しないKeeperではエスクロー遷移は発生しない
- 保管済みレコードを改変してはならない（MUST NOT）
- 分散型台帳（DLT）または同等の改ざん耐性機構を使用することが推奨される（SHOULD）

独立した複数のKeeperが存在してよいです（MAY）。ActorとClaimantはそれぞれ独立してKeeperを選択します。ハッシュ比較によるKeeperをまたいだクロス検証が可能です。プロトコルフロー図において、**Kc** はClaimantのKeeper、**Ka** はActorのKeeperを指します。

---

## 5. プロトコルフロー

### フェーズ1：証拠アンカリング（平時）

事案発生前から、すべての端末が選択したKeeperへ継続的に`CLAIM_ANCHOR`レコードを送信します。これにより、事案前の平常運用の完全な改ざん検知可能な記録が存在することが保証されます。

アンカリングは継続的に行われるため、事案後により都合のよいKeeperに切り替えることは不可能です。既存のハッシュチェーンと整合しないレコードは無効とみなされます（チェーン構造についてプロトコルが何を規定し、何を規定しないかは[Section 6.1](#61-claim_anchor)の完全性モデルを参照）。

```
Actor    --[CLAIM_ANCHOR]--> Keeper
Claimant --[CLAIM_ANCHOR]--> Keeper
Referee --[CLAIM_ANCHOR]--> Keeper
```

### フェーズ2：事案発生と査定依頼

事案はAIエージェントによって自動検知されるか、ユーザーによって報告されます。ClaimantがRefereeに査定を依頼すると同時に報酬をKeeperのエスクローへ預託します。RefereeはASSESSMENT_REQUESTを受信後、Actor宛のACTOR_NOTIFICATIONを送ります——配達先はActorのKeeper（Ka）で、KaがActorのために保持します（[Section 6 メッセージ配達](#6-メッセージスキーマ)参照）。ActorはACTOR_NOTIFICATIONを受けてKeeperへ報酬を預託します（支払い詳細は [RFC-0002 Section 1](RFC-0002_jp.md#1-支払いと報酬) 参照）。

```
Claimant --[ASSESSMENT_REQUEST]-----------> Referee
Claimant --[FEE_DEPOSIT]-----------------> Keeper (Kc)
Referee  --[ACTOR_NOTIFICATION via Ka]----> Actor
Referee  --[INCIDENT_NOTICE(INCIDENT_OPEN)]-> Keeper (Kc)
Actor    --[ACTOR_ACKNOWLEDGMENT]---------> Referee
Actor    --[FEE_DEPOSIT]-----------------> Keeper (Ka)
Referee  --[INCIDENT_NOTICE(INCIDENT_OPEN)]-> Keeper (Ka)  （ACTOR_ACKNOWLEDGMENT受信後）
```

### フェーズ3：証拠収集と検証

RefereeはActorとClaimantに`EVIDENCE_QUERY_REQUEST`（証拠照会）を発行します。各当事者はログ・機械可読な陳述・Keeperレコードへの参照情報を含む`EVIDENCE_SUBMISSION`（証拠提出）で応答します。

RefereeはKeeperに`VERIFICATION_QUERY`を発行し、提出された証拠が事前アンカリングレコードと一致することを確認します。

```
Referee --[EVIDENCE_QUERY_REQUEST via Ka]--> Actor
Referee --[EVIDENCE_QUERY_REQUEST via Kc]--> Claimant
Actor     --[EVIDENCE_SUBMISSION]-----> Referee
Claimant  --[EVIDENCE_SUBMISSION]-----> Referee
Referee --[VERIFICATION_QUERY]------> Keeper
Keeper    --[VERIFICATION_RESULT]-----> Referee
```

### フェーズ4：寄与度算定と不服申し立て

Refereeは検証済みの証拠とLocal Normsに基づいて寄与度評価を算出し、全当事者に`CONTRIBUTION_RESULT`を発行します。`CONTRIBUTION_RESULT`には不服申立期限（`additional_appeal_limit_datetime`）が含まれます。

不服がある当事者は、申立期限内に`ASSESSMENT_APPEAL`を申立できます。異議の根拠は事実・論理・手続き・Norm適用のいずれでもよく、新規証拠が必須となるのは`appeal_grounds.category`が`NEW_EVIDENCE`の場合のみです。Refereeは申立を評価し、結果を更新するか棄却します。エスクローは申立期限の経過後に解放されます。

```
Referee --[CONTRIBUTION_RESULT via Ka]--------------> Actor
Referee --[CONTRIBUTION_RESULT via Kc]--------------> Claimant
Referee --[INCIDENT_NOTICE(ASSESSMENT_COMPLETE)]----> Keeper (Kc, Ka)  （申立期限タイマー開始）

  ┌─ 不服申立なし（プッシュ型：Keeper起動）────────────────────────────────┐
  │  additional_appeal_limit_datetime 経過                                  │
  │  Keeper --[FEE_RELEASE]--------------------> Referee                   │
  │  Referee --[FEE_RECEIPT]-------------------> Keeper  （MUST；FREE免除） │
  └─────────────────────────────────────────────────────────────────────────┘

  ┌─ 不服申立なし（プル型：Referee起動）────────────────────────────────────┐
  │  Referee --[FEE_CLAIM]---------------------> Keeper                    │
  │  [タイマー満了・上訴なし] Keeper --[FEE_CLAIM_RESULT(ACCEPTED)]-> R    │
  │  [タイマー未満了/上訴中] Keeper --[FEE_CLAIM_RESULT(REJECTED)]-> R    │
  │  Referee --[FEE_RECEIPT]-------------------> Keeper  （MUST；FREE免除） │
  └─────────────────────────────────────────────────────────────────────────┘

  ┌─ 不服申立あり ──────────────────────────────────────────────────────────┐
  │  Actor/Claimant --[ASSESSMENT_APPEAL]-----------> Referee              │
  │  Referee --[INCIDENT_NOTICE(APPEAL_RECEIVED)]---> Keeper (Kc, Ka)     │
  │  Referee: 再評定 → 新たなCONTRIBUTION_RESULT発行                     │
  │  Referee --[INCIDENT_NOTICE(ASSESSMENT_COMPLETE)]-> Keeper (Kc, Ka)   │
  │  （以降、新たな申立期限から同フローを繰り返す）                        │
  └─────────────────────────────────────────────────────────────────────────┘
```

### 取り下げフロー（CONTRIBUTION_RESULT発行前）

ActorとClaimantは、`CONTRIBUTION_RESULT`が発行される前であれば、両名の署名を含む`ASSESSMENT_WITHDRAWAL`をRefereeへ提出することで、アクティブな査定を共同で取り下げることができます。Refereeは取り下げを受理すると査定を直ちに停止し、結果を発行しません。KeeperはRefereeが宣言したキャンセル料をエスクローから控除した後、残額を当事者へ返還します（[Section 6.17](#617-assessment_withdrawal)参照）。

`ASSESSMENT_WITHDRAWAL`が提出されず、かつRefereeが宣言した`assessment_deadline_hours`（STD-027）以内に`CONTRIBUTION_RESULT`も発行されない場合、各預入当事者は自身のKeeperへの`FEE_REFUND_CLAIM`によりエスクロー資金の全額を取り戻すことができます（STD-028；[Section 6.25](#625-fee_refund_claim)参照）。これはReferee消失に対するliveness保証であり、結果を出さないRefereeがエスクロー資金を無期限に凍結することはできません。返金請求が行われないまま残った資金はKeeperに留まり、Keeper運営者は自身が所在する法域の未請求財産規制（unclaimed property regulations）を遵守する責任を負います。

```
Actor+Claimant --[ASSESSMENT_WITHDRAWAL]-----------> Referee  （両名の署名が必要）
Referee        --[INCIDENT_NOTICE(ASSESSMENT_WITHDRAWN)]-> Keeper (Kc, Ka)
Keeper         --[cancellation_fee をRefereeへ、残額を当事者へ返還]
```

### タイムアウト返金フロー（assessment_deadline_hours 超過時）

```
Claimant  --[FEE_REFUND_CLAIM]---------------------> Keeper (Kc)
Actor     --[FEE_REFUND_CLAIM]---------------------> Keeper (Ka)
Keeper    --[FEE_REFUND_RESULT(ACCEPTED)]----------> 預入当事者  （全額返金、エスクロー → EXPIRED）
Keeper    --[FEE_REFUND_RESULT(REJECTED)]----------> 預入当事者  （期限未到来など）
```

詳細なシーケンス図は [SEQUENCE_jp.md](SEQUENCE_jp.md) を参照してください。

---

## 6. メッセージスキーマ

すべてのメッセージは`type`フィールドと`incident_id`を含まなければなりません。タイムスタンプはISO 8601形式（UTC推奨）、ハッシュはSHA-256（16進数64文字）でなければなりません。署名と公開鍵はパディングなしBase64urlでエンコードします。これらの規約——JCS正規化・`data_hash`の計算・メッセージ署名——の公式テストベクター（既知解答）は[`schemas/test-vectors/`](../../schemas/test-vectors/)に公開されており、実装は初回の相互運用前にこれらと照合すべきです（SHOULD）。金額を表すすべてのフィールド（`amount`、`*_amount`、`cancellation_fee`、`max_fee`、`fee.amount`、`fee.deposit.*`）はスキーマにより小数点以下3桁までに制約されます——ISO 4217の全通貨（`BHD`・`KWD`・`OMR`のような3桁通貨を含む）に十分な精度であり、かつ上限10^9までに制約されるため、JCSのECMAScript準拠数値シリアライズ（RFC 8785 §3.2.2.3）がその精度限界に近づくことなく、独立した実装間で常に同一の結果へ正規化されます。

**メッセージ配達（Message Delivery）。** RefereeとKeeperは、公開されたエンドポイント（Refereeは`REFEREE_PROFILE`とともに公開するエンドポイント、Keeperは`keeper_endpoint`／`actor_keeper_endpoint`フィールドで運ばれるエンドポイント）で直接メッセージを受信します。ActorとClaimantの端末はプロトコル用エンドポイントの公開を要求されません：当事者宛のメッセージは当該当事者のKeeperに配達され、Keeperはそれを保持し自当事者へ提示しなければなりません（MUST。プッシュかポーリングかは実装定義）。当事者はアンカリング（フェーズ1）を通じて自身のKeeperと常時通信しているため、この私書箱経路は通常運用以上の到達性を要求しません。Keeperの受領応答が配達確認となります：メッセージは受信当事者が自ら選び運用させているインフラに到達したことを意味します。なお、当事者との関連がまだ検証されていないエンドポイント（例：`ACTOR_ACKNOWLEDGMENT`受信前のClaimant提供`actor_keeper_endpoint`）による受領は、当該エンドポイントへの配達のみを確認するものであり、当事者本人の受領を確認するものではありません。HTTPの基準バインディング——エンドポイント規約・署名付き`DELIVERY_RECEIPT`受領応答（クエリ型リクエストに対しては応答メッセージを同期的に内包して運ぶ）・拒否コード・リトライと冪等性——は[TRANSPORT-BINDING_jp.md](TRANSPORT-BINDING_jp.md)に定義されます。関与する全エンドポイントが合意する場合は代替トランスポートを使用できますが（MAY）、使用するトランスポートの形式による検証可能な受領確認は維持されなければなりません（STD-031）。

### 6.1 CLAIM_ANCHOR

役割に関わらず、すべての端末が平時に自身のKeeperへ送信するレコードです。アンカリングの時点では端末に役割は存在せず、ActorとClaimantの役割はインシデントが発生して初めて確定します。Refereeもまた自身のKeeperに対して全アクションをCLAIM_ANCHORとして自己アンカリングします。RefereeもまたRACKPプロトコル上の評定対象であるためです。当事者のKeeper（Kc・Ka）への運用通知には、RefereeはINCIDENT_NOTICE（Section 6.3）を使用します。

主な目的は、改ざん不能な来歴記録を継続的に積み上げることです。アンカリングは平時から継続されるため、インシデント発生後に都合のよい記録だけを選んでアンカリングすることはできません。フィールドの完全定義は[`schemas/claim_anchor.json`](../../schemas/claim_anchor.json)を参照してください。

**完全性モデル（Integrity Model）。** アンカー記録に対するプロトコルレベルの完全性プリミティブは4つです：各アンカーへの端末のEd25519署名、単調増加する`sequence_number`、Keeperの不変更義務（STD-012）、そして記録を検証するための照会インターフェース（`VERIFICATION_QUERY`・`REFEREE_STATS_QUERY`）。本文書で「ハッシュチェーン」と呼ぶのは、Keeperが保持する署名済み・シーケンス番号付きのアンカーログを指します。そのログの内部連結構造——リンクドハッシュ、端末横断のインターリーブチェーン、Merkleツリー、DLT——は意図的に規定しません。チェーン構成はKeeperの実装事項であり、差別化の軸です：より強い構成（例：RFC-0002 Section 3に記載のインターリーブチェーン）を採用し公表するKeeperは、プロトコルの基準線を超える信頼シグナルを提供できます。規範的な連続性の判定は観測可能な層——`sequence_number`の欠落（STD-002）とアンカーのタイムスタンプ——の上でのみ定義され、特定の内部構造に依存することはありません。

| フィールド | 型 | 説明 |
|---|---|---|
| `type` | string | `"CLAIM_ANCHOR"` |
| `terminal_id` | string | 送信者の端末ID |
| `claim_id` | string | このアンカーレコードの一意ID |
| `sequence_number` | integer | 単調増加するシーケンス番号 |
| `timestamp` | string | ISO 8601タイムスタンプ |
| `data_hash` | string | アンカリング対象データのSHA-256ハッシュ |
| `signature` | string | このレコードのデジタル署名。Ed25519アルゴリズムを使用し、`signature`フィールドを除く全フィールドをRFC 8785（JCS）に従ってcanonical化したJSON文字列に対して署名する。パディングなしBase64urlエンコードで表現する |
| `public_key` | string | （`sequence_number == 1`のとき必須）この端末のEd25519公開鍵。パディングなしBase64urlエンコード。Keeperはこれを`terminal_id`と対応付けて保管し、以降の署名検証に使用する |
| `action_type` | string | （任意）特定のアクション種別。Actor/Claimant：`SESSION_START`。Referee：`SESSION_START`、`ASSESSMENT_ISSUED`、`POH_CERT_ISSUED`、`APPEAL_RECEIVED`、`APPEAL_ACCEPTED`、`APPEAL_REJECTED`、`NAMED_AS_ACTOR`、`WITHDRAWAL_ISSUED`、`EVIDENCE_REJECTED`——Referee自身のKeeperへの自己アンカリング専用。当事者のKeeper（Kc・Ka）への通知には`INCIDENT_NOTICE`（Section 6.3）を使用する。 |
| `norm_profiles` | array | （任意）`action_type: SESSION_START` 時に必須。この端末が対応するNormプロファイルの一覧。各要素は`norm_profile_id`（逆ドメイン記法ID、例：`rackp.standard.v1`）と`norm_fetch_url`（プロファイル取得元URL）を含む。1件以上必須。KeeperはそれぞれのURLを`terminal_id`および`norm_profile_id`と紐付けて記録しなければならない（MUST） |
| `incident_id` | string | （任意）対応する事案ID。`action_type`と共に使用 |
| `cert_id` | string | （任意）このアンカーに対応する`CONTRIBUTION_RESULT`または`POH_CERTIFICATE`の`cert_id`。`action_type == ASSESSMENT_ISSUED`または`action_type == POH_CERT_ISSUED`の場合に含まれる。Referee自身のKeeperにおけるアーカイブ参照およびライセンス照合用 |

#### action_type 記録義務

`action_type` は送信者の役割によって目的が異なる。

**Actor / Claimant** が `action_type` を使用するのは `SESSION_START` のみ。それ以外のアンカーはこのフィールドを省略する。

**Referee** はプロファイルを公開する際（Section 6.19参照）、自身のKeeperに `SESSION_START` アンカーを送信し、アンカーチェーンを開始して行動規範を宣言しなければならない（MUST）。またそれ以降の各プロトコルアクションに対して必ず `action_type` を付与し、Referee 自身の Keeper にのみ送信しなければならない。Keeper は各値に機械的に反応するため、省略または誤送信はエスクローや統計の破損につながる。

| イベント | `action_type` 値 | Keeper の反応 |
|---|---|---|
| 査定結果発行 | `ASSESSMENT_ISSUED` | エスクロー保留タイマー開始・査定件数加算 |
| PoHI証明書発行 | `POH_CERT_ISSUED` | `poh_cert_count`（査定件数とは別のカウンタ）を加算。`FIXED`モデルの場合は`unreceived_count`で受領義務も追跡。ライセンス照合に使用（RFC-0002 §1.3） |
| 当事者からの不服申立受理 | `APPEAL_RECEIVED` | エスクローの保留タイマー停止・不服申立件数加算 |
| 不服採用（査定結果を修正） | `APPEAL_ACCEPTED` | 不服採用件数加算 |
| 不服却下 | `APPEAL_REJECTED` | エスクローの保留タイマー再開・不服却下件数加算 |
| Actor を被申立人として指名 | `NAMED_AS_ACTOR` | 当該ターミナルの named_as_actor カウント加算 |
| 申立取下の記録 | `WITHDRAWAL_ISSUED` | エスクローのキャンセル手数料精算を開始 |
| 証拠却下 | `EVIDENCE_REJECTED` | 証拠却下件数加算 |

各当事者の Keeper（Kc、Ka）への運用通知には `INCIDENT_NOTICE`（Section 6.3）を使用し、`CLAIM_ANCHOR` は使わない。Referee 自身の Keeper への自己アンカリングと、当事者 Keeper への通知は別チャネルであり、混在させてはならない。

### 6.2 ASSESSMENT_REQUEST

ClaimantがRefereeに対して査定を依頼するメッセージです。このメッセージによって事案IDが確定し、フェーズ2が開始されます。

`incident_id`はこの時点でClaimantが生成し、以降のすべてのメッセージで共通の識別子として使用されます。査定依頼を開始できるのはClaimantのみです。

Actorが存在しない場合（人間関与性証明のみの依頼やActorを特定できなかった場合を含む）は`actor_id`を省略します。その場合、RefereeはACTOR_NOTIFICATIONを送信せず、Claimantの証拠のみで査定を進めます。フィールドの完全定義は[`schemas/assessment_request.json`](../../schemas/assessment_request.json)を参照してください。

| フィールド | 型 | 説明 |
|---|---|---|
| `type` | string | `"ASSESSMENT_REQUEST"` |
| `incident_id` | string | 事案識別子。ClaimantがUUID v4形式で生成する |
| `claimant_id` | string | Claimantの端末ID |
| `actor_id` | string | Actorの端末ID（任意。Actor不在のPoHI専用査定の場合は省略） |
| `actor_keeper_endpoint` | string | ActorのKeeperエンドポイントURL（任意）。Claimantが申立時点でActorのKeeperを把握している場合に指定する。これが`ACTOR_NOTIFICATION`（Section 6.7）の一次配達経路であり、Norm定義のエンドポイントレジストリが代替経路となる。どちらからもエンドポイントが得られない場合、通知は配達不能となり、RefereeはClaimant単独査定に移行する。指定された場合、RefereeはACTOR_ACKNOWLEDGMENT受信前にFEE_STATUS_QUERYに使用してもよい（MAY）。 |
| `keeper_endpoint` | string | ClaimantのKeeperエンドポイントURL。RefereeがEVIDENCE_QUERY_REQUESTおよびVERIFICATION_QUERYの送信先として使用する |
| `incident_summary` | string | 事案の概要説明 |
| `incident_timestamp` | string | 事案の発生・検知時刻（ISO 8601） |
| `norm_profile_ids` | array of string | 本査定に適用するNormプロファイルIDの一覧（任意）。複数のNormに同時準拠している場合は複数指定可能。省略時はStandard Norm `rackp.standard.v1` が適用される |
| `prior_incident_ids` | array of string | 本査定に関連する先行事案のUUID v4識別子の配列（任意）。再発案件・関連事案、または再査定（STD-020）における元事案の参照として使用する。RefereeはKeeperから過去のCONTRIBUTION_RESULTを取得して参考にしてもよい（MAY）。指定する場合は1件以上を含むこと。 |
| `timestamp` | string | メッセージ送信時刻（ISO 8601） |
| `signature` | string | Ed25519署名 |

### 6.3 INCIDENT_NOTICE

RefereeがClaimant側Keeper（Kc）・Actor側Keeper（Ka）それぞれに対して、事案に関するプロトコルイベントを通知するメッセージです。各端末が自身のKeeperへ自己アンカリングに使用する`CLAIM_ANCHOR`とは異なる、RefereeとKeeper間の専用通知チャネルです。1イベントにつき対象KeeperへINCI​DENT_NOTICEを1件送信します。Keeperはこのメッセージを使ってエスクローのライフサイクル（`FEE_RELEASE`タイマーの開始・一時停止・再開・リセット・キャンセル）を管理します。フィールドの完全定義は[`schemas/incident_notice.json`](../../schemas/incident_notice.json)を参照してください。

本通知は署名付きです。エスクロー遷移——キャンセル料を精算し残額を返す`ASSESSMENT_WITHDRAWN`を含む——を駆動するため、Keeperは`referee_id`の登録済み`public_key`（RefereeのREFEREE_PROFILE（[Section 6.19](#619-referee_profile)）から取得。プロファイルは最初の通知より前に当事者のKeeperへ配布される）で署名を検証しなければならず（MUST）、受理した最初の通知の`referee_id`にその事案をバインドしなければならない（MUST）。署名が検証できない、送信者の鍵が未登録、または`referee_id`がバインド済みRefereeと異なる通知は拒否しなければならず（MUST）、いかなるエスクロー遷移も駆動してはならない（MUST NOT）。これにより、公開されたKeeperエンドポイント上で第三者がエスクローのライフサイクルイベントを偽造することを防ぐ。

| フィールド | 型 | 説明 |
|---|---|---|
| `type` | string | `"INCIDENT_NOTICE"` |
| `incident_id` | string | 事案識別子 |
| `referee_id` | string | 送信元RefereeのTerminal ID。Keeperはこの端末の登録済み`public_key`で署名を検証し、受理した最初の通知でその事案をこのRefereeにバインドする |
| `recipient_id` | string | 対象KeeperのTerminal ID |
| `event_type` | string | `INCIDENT_OPEN`（新規事案。このKeeperの当事者が関与。入金保持後、査定期限タイマー開始）/ `ASSESSMENT_COMPLETE`（査定完了。査定期限タイマー停止、FEE_RELEASEタイマー開始）/ `APPEAL_RECEIVED`（不服申立受領。FEE_RELEASEタイマー一時停止）/ `APPEAL_ACCEPTED`（申立受理。FEE_RELEASEタイマーリセット、査定期限タイマー再開始。新たなASSESSMENT_COMPLETEを待つ）/ `APPEAL_REJECTED`（申立棄却。FEE_RELEASEタイマー再開）/ `ASSESSMENT_WITHDRAWN`（取り下げ。各タイマーキャンセル・キャンセル料精算） |
| `cert_id` | string | （任意）`ASSESSMENT_COMPLETE`時のみ。対応する`CONTRIBUTION_RESULT`の`cert_id` |
| `additional_appeal_limit_datetime` | string | （任意）`ASSESSMENT_COMPLETE`時のみ。不服申立期限（ISO 8601）。KeeperはこれをもとにFEE_RELEASEタイマーをスケジュールする |
| `assessment_deadline_hours` | number | （任意）`INCIDENT_OPEN`時のみ。Refereeが宣言する査定期限（時間単位）。公開済み`REFEREE_PROFILE`の`assessment_deadline_hours`と一致しなければならない（MUST；STD-027）。`FEE_REFUND_CLAIM`の受理可否を支配する（STD-028）。省略時はStandard Normデフォルトの720時間を適用 |
| `cancellation_fee` | number | （任意）`ASSESSMENT_WITHDRAWN`時のみ。Refereeが宣言した`fee.cancellation_fee`。当該Keeperが保持するエスクロー残高から控除し残額を返還する（Section 6.17）。省略時は0 |
| `timestamp` | string | 本通知の発行時刻（ISO 8601） |
| `signature` | string | `signature`を除く全フィールドの正規化（JCS）形式に対するRefereeの鍵によるEd25519署名。`referee_id`の登録済み`public_key`で検証される |

### 6.4 FEE_DEPOSIT

ActorまたはClaimantがRefereeへの報酬をKeeperのエスクロー（第三者預かり）へ預託するメッセージです。ClaimantはASSESSMENT_REQUESTより前、または同時に送信しなければなりません（MUST）。Claimantの預託が確認できない場合、RefereeはASSESSMENT_REQUESTを受け付けてはなりません（MUST NOT）。Refereeの`fee.deposit`配分がActorに負担を割り当てている場合、ActorはACTOR_ACKNOWLEDGMENTを送信した後に預託します。証拠提出期限までにその預託が確認できない場合でもRefereeは査定を進め、不足を`fee_compliance`で`NOT_DEPOSITED`として記録します——開示のみであり、fault値には影響しません（STD-010）。未払いは参加拒否ではありません。Actorの参加状況は`actor_participation`で別途開示されます（STD-030）。支払いフローの詳細は [RFC-0002 Section 1](RFC-0002_jp.md#1-支払いと報酬) を参照してください。フィールドの完全定義は[`schemas/fee_deposit.json`](../../schemas/fee_deposit.json)を参照してください。

役割ごとの期待預託額はRefereeの`REFEREE_PROFILE`の`fee.deposit`で宣言されます（STD-029）。配分の宣言がない場合、要求側——初回査定のClaimant、またはSTD-020の再査定の申立側——が`fee.amount`の全額を負担し、相手方は`NOT_REQUIRED`となります。両当事者で費用を分担したいRefereeは明示的な配分を宣言します。期限までに期待額未満の預託は`fee_compliance`で`NOT_DEPOSITED`として扱われます（STD-026）。

**認証（STD-033）。** `FEE_DEPOSIT`は預託当事者が`signature`を除く正規化（JCS）形式に対して署名しなければなりません（MUST）。Keeperは`depositor_id`の登録済み`public_key`で署名を検証してからエスクローに計上しなければならず（MUST）、未登録の`depositor_id`は`UNKNOWN_TERMINAL`で、署名検証失敗は`SIGNATURE_INVALID`で拒否しなければなりません（MUST）。これがなければ、預託当事者本人以外の誰であっても他者のエスクロー記録を偽造・破壊でき、下流の消費者が依拠する`fee_compliance`の開示（RFC-0002 Section 1.2.1）自体が汚染されてしまいます。この署名は預託の意味を変えるものではありません：RFC-0002 Section 1.6の通り、署名付き`FEE_DEPOSIT`が証明するのは「誰がその預託を宣言したか」であって、「実際に資金が動いたか」ではありません。

| フィールド | 型 | 説明 |
|---|---|---|
| `type` | string | `"FEE_DEPOSIT"` |
| `incident_id` | string | 事案識別子 |
| `depositor_id` | string | 預託者の端末ID |
| `amount` | number | 預託額。役割ごとの期待額はRefereeの`fee.deposit`宣言（またはSTD-029デフォルト）による |
| `currency` | string | 通貨コード（ISO 4217、例：`"USD"`、`"JPY"`、`"EUR"`） |
| `timestamp` | string | メッセージ送信時刻（ISO 8601） |
| `signature` | string | `signature`を除く全フィールドの正規化（JCS）形式に対する預託当事者の鍵によるEd25519署名。`depositor_id`の登録済み`public_key`で検証される（STD-033） |

### 6.5 FEE_STATUS_QUERY

RefereeがKeeperに対して特定当事者の預託状況を照会するメッセージです。RefereeはActorのKeeper（`ACTOR_ACKNOWLEDGMENT`で取得したエンドポイント）とClaimantのKeeper（`ASSESSMENT_REQUEST`で取得したエンドポイント）に対してそれぞれ別々に送信します。`CONTRIBUTION_RESULT`発行前に送信しなければなりません（MUST）。結果の`fee_compliance`フィールドはこの応答から記入されるためです（STD-026）。Keeperに到達できない場合、該当当事者のステータスは`UNKNOWN`として記録します。詳細は [RFC-0002 Section 1.2.1](RFC-0002_jp.md) を参照してください。フィールドの完全定義は[`schemas/fee_status_query.json`](../../schemas/fee_status_query.json)を参照してください。

| フィールド | 型 | 説明 |
|---|---|---|
| `type` | string | `"FEE_STATUS_QUERY"` |
| `incident_id` | string | 照会対象の事案識別子 |
| `referee_id` | string | 照会を行うRefereeの端末ID |
| `terminal_id` | string | 預託状況を照会する当事者の端末ID |
| `prior_incident_ids` | array of string | ClaimantがASSESSMENT_REQUESTで宣言した先行事案のUUID v4識別子の配列（任意）。KeeperはそれぞれについてASSESSMENT_ISSUEDアンカーの存在を検証し、結果を`verified_prior_incidents`で返す。指定する場合は1件以上を含むこと。 |
| `timestamp` | string | メッセージ送信時刻（ISO 8601） |

### 6.6 FEE_STATUS_RESULT

KeeperがRefereeへ照会対象当事者の預託状況を返答するメッセージです（MUST）。各Keeperは自身が保管している預託情報のみを返します。`prior_assessment_count`が1以上の場合、`prior_verdict_refs`は必須です（MUST）。フィールドの完全定義は[`schemas/fee_status_result.json`](../../schemas/fee_status_result.json)を参照してください。

| フィールド | 型 | 説明 |
|---|---|---|
| `type` | string | `"FEE_STATUS_RESULT"` |
| `incident_id` | string | 事案識別子 |
| `terminal_id` | string | 預託状況を報告する当事者の端末ID |
| `deposited` | boolean | 照会対象当事者のFEE_DEPOSITが確認済みか |
| `deposit_timestamp` | string | FEE_DEPOSIT受信時刻（ISO 8601、任意）。`deposited`がfalseの場合は省略 |
| `prior_assessment_count` | integer | この`incident_id`に対して記録済みのASSESSMENT_ISSUEDアンカー数。初回査定は0。 |
| `prior_verdict_refs` | array of string | （任意）この`incident_id`の過去査定における`cert_id`の一覧。 |
| `verified_prior_incidents` | array of object | （任意）`prior_incident_ids`で指定された各事案の検証結果。`prior_incident_ids`が指定された場合のみ返す。各エントリは`incident_id`（string）、`verified`（boolean）、`cert_id`（string、未検証の場合は省略）を含む。 |
| `timestamp` | string | メッセージ送信時刻（ISO 8601） |

### 6.7 ACTOR_NOTIFICATION

RefereeがActorを指名するASSESSMENT_REQUESTを受信した後、Actor宛に送る、査定対象として指名されたことを通知するメッセージです。[メッセージ配達ルール（Section 6）](#6-メッセージスキーマ)に従い、メッセージはActorのKeeper（Ka）に配達され、KaがActorのために保持します。RefereeはKaエンドポイントを`ASSESSMENT_REQUEST`の`actor_keeper_endpoint`から、または適用Norm ProfileがエンドポイントレジストリをNorm定義している場合はそこから取得します（RFC-0002 Section 3「Actor endpoint resolution」参照）。このメッセージを受けたActorはACTOR_ACKNOWLEDGMENTを返送しなければなりません（MUST）。Refereeはこのタイミングで自身のKeeperにも`action_type: NAMED_AS_ACTOR`のCLAIM_ANCHORを送信しなければなりません（MUST）——Kaエンドポイントが解決できなかった場合を含む、すべてのケースにおいて。

どちらの経路からもKaエンドポイントが得られない場合、通知は配達不能となり、RefereeはClaimant単独査定に移行します（Section 6.2）。その場合、公開照会可能な`NAMED_AS_ACTOR`アンカーが「Actorが指名された」というプロトコル上の記録として機能します——公示送達の等価物：個別配達は不可能でも、指名の事実は公に観測可能です。

Refereeは各配達試行——使用したエンドポイント・その出所・時刻・結果——を記録し、`CONTRIBUTION_RESULT`の`actor_participation`フィールドで開示しなければなりません（MUST；STD-030、Section 6.14）。さらに、試行の発生時点で試行記録を自身のKeeperにアンカーすべきです（SHOULD）——記録を事後的な主張ではなく同時的なものにするためです。これにより「Actorに通知した」は主張から監査可能な事実に変わります：死んだエンドポイントや誤ったエンドポイントを渡したClaimantは、そうしたという検証可能な記録を自ら作ることになります。

不服申立期限の経過後に査定を知ったActorには、自身が選ぶRefereeによる対抗査定（STD-020）という常設の救済が残されています。元の結果は`actor_participation`ラベルを伴って記録に残り続けます。欠席査定にどれだけの重みを与えるかは、両方の結果を読む下流の参照者に委ねられます。

`response_deadline`フィールドはActorが応答しなければならない期限を指定します。Standard Normのデフォルトでは、Kaの配達受領から24時間以上でなければなりません（STD-022）。配達の再試行によってこの余裕が失われた場合、Refereeは更新された期限で通知を再発行しなければなりません（MUST）。この期限までにACTOR_ACKNOWLEDGMENTが届かない場合、RefereeはActorをプロトコルへの不参加とみなして査定を進めます。フィールドの完全定義は[`schemas/actor_notification.json`](../../schemas/actor_notification.json)を参照してください。

| フィールド | 型 | 説明 |
|---|---|---|
| `type` | string | `"ACTOR_NOTIFICATION"` |
| `incident_id` | string | 事案識別子 |
| `referee_id` | string | 送信元RefereeのID |
| `claimant_id` | string | 査定を申立てたClaimantの端末ID |
| `incident_summary` | string | Claimantが提供した事案の概要 |
| `incident_timestamp` | string | 事案発生または検知時刻（ISO 8601） |
| `response_deadline` | string | ActorがACTOR_ACKNOWLEDGMENTを返送しなければならない期限（ISO 8601）。この期限までに応答がない場合、RefereeはActorをプロトコルへの不参加とみなす。 |
| `timestamp` | string | メッセージ送信時刻（ISO 8601） |
| `signature` | string | Ed25519デジタル署名 |

### 6.8 ACTOR_ACKNOWLEDGMENT

ActorがRefereeへACTOR_NOTIFICATIONへの応答として送信するメッセージです。自身のKeeperエンドポイントを申告します——これはActor自身が署名した正式な申告であり、Claimant提供の`actor_keeper_endpoint`より優先されます。これによりRefereeはFEE_STATUS_QUERYを正しいKeeperに送信でき、以降の当事者宛メッセージを正しい私書箱に配達できます（[Section 6 メッセージ配達](#6-メッセージスキーマ)参照）。また、本査定において自身が適用するNormプロファイルを申告します。FEE_DEPOSITを送信するかどうかに関わらず、必ず送信しなければなりません（MUST）。フィールドの完全定義は[`schemas/actor_acknowledgment.json`](../../schemas/actor_acknowledgment.json)を参照してください。

| フィールド | 型 | 説明 |
|---|---|---|
| `type` | string | `"ACTOR_ACKNOWLEDGMENT"` |
| `incident_id` | string | 対応するACTOR_NOTIFICATIONの事案識別子 |
| `actor_id` | string | ActorのID |
| `actor_keeper_endpoint` | string | ActorのKeeperエンドポイントURL |
| `norm_profile_ids` | array of string | （任意）本査定においてActorが適用するNormプロファイルIDの一覧。複数のNormに同時準拠している場合は複数指定可能。省略時はStandard Norm（`rackp.standard.v1`）が適用される。 |
| `timestamp` | string | メッセージ送信時刻（ISO 8601） |
| `signature` | string | Ed25519デジタル署名 |

### 6.9 EVIDENCE_QUERY_REQUEST

RefereeがActorおよびClaimantそれぞれに宛てて（Phase 3）、当事者のKeeper経由で配達し（[Section 6 メッセージ配達](#6-メッセージスキーマ)参照）、指定された期間の証拠提出を求めるメッセージです。Refereeは当事者ごとに個別のリクエストを送信しなければなりません（MUST）。受信側は`EVIDENCE_SUBMISSION`または`EVIDENCE_REJECTION`で応答します。フィールドの完全定義は[`schemas/evidence_query_request.json`](../../schemas/evidence_query_request.json)を参照してください。

| フィールド | 型 | 説明 |
|---|---|---|
| `type` | string | `"EVIDENCE_QUERY_REQUEST"` |
| `incident_id` | string | 事案識別子 |
| `requester_id` | string | このリクエストを送信するRefereeの端末ID |
| `target_period.start` | string | 証拠ウィンドウの開始（ISO 8601） |
| `target_period.end` | string | 証拠ウィンドウの終了（ISO 8601） |
| `required_fields` | array of string | 提出に必要なフィールド名。フィールド名は適用されるNormプロファイルで定義される。Norm策定者向けのガイダンスは[Section 9.4](#94-normの設計上の注意)を参照。 |
| `response_deadline` | string | `EVIDENCE_SUBMISSION`または`EVIDENCE_REJECTION`の提出期限（ISO 8601） |
| `request_human_readable_statement` | boolean | 人間可読な陳述を求めるか。陳述の粒度・必要内容は適用されるNormプロファイルで定義される場合がある。 |
| `timestamp` | string | メッセージ送信時刻（ISO 8601） |

### 6.10 EVIDENCE_SUBMISSION

ActorまたはClaimantが`EVIDENCE_QUERY_REQUEST`に応答してRefereeへ送信するメッセージです。証拠ペイロード、Keeperとの整合性照合のための参照情報、および（要求された場合は）人間可読な陳述を含みます。RefereeはRFC 8785に従って`payload`のSHA-256を独立に計算し、その値を`VERIFICATION_QUERY`のターゲットとして使用します（`stored_hash`を使用してはなりません）。フィールドの完全定義は[`schemas/evidence_submission.json`](../../schemas/evidence_submission.json)を参照してください。

| フィールド | 型 | 説明 |
|---|---|---|
| `type` | string | `"EVIDENCE_SUBMISSION"` |
| `incident_id` | string | 事案識別子 |
| `submitter_id` | string | 送信者の端末ID |
| `payload` | object | 証拠データ本体。構造・必須フィールドは適用されるNormプロファイルおよびterminal実装によって定義される。 |
| `statement` | object | （任意）AIの意思決定プロセスの説明。対応する`EVIDENCE_QUERY_REQUEST`の`request_human_readable_statement`が`true`の場合に必須。`summary`（string、必須）、`raw_log_reference`（string、必須）、`human_readable_report_url`（string、任意）を含む。 |
| `verification_info.keeper_endpoint` | string | KeeperのエンドポイントURL |
| `verification_info.claim_id` | string | 対応する`CLAIM_ANCHOR`の`claim_id` |
| `verification_info.sequence_number` | integer | 対応する`CLAIM_ANCHOR`のシーケンス番号 |
| `verification_info.stored_hash` | string | 送信者がKeeperに保管されていると主張するハッシュ。Refereeは`payload`のSHA-256をRFC 8785に従って独立に計算し、その計算値を`VERIFICATION_QUERY`のターゲットとして使用しなければならない（MUST）。計算値と`stored_hash`が一致しない場合、その不一致はKeeper照合結果に関わらず`CONTRIBUTION_RESULT.assessment.technical_violation`に記録されなければならない（MUST）。 |
| `is_final` | boolean | （任意）これが最後の提出であるという送信者の意思表示。拘束力はなく、`response_deadline`前であれば追加提出は可能。Refereeは早期処理開始のヒントとして使用でき、deadline前に受付を終了する場合がある。`is_final: true`を送信した場合、その後の提出が無視されるリスクを送信者が受け入れたものとみなす。 |
| `signature` | string | この提出物のEd25519デジタル署名。署名対象データはRFC 8785に従ってcanonical JSON化したメッセージ本体（`signature`フィールドを除く全フィールド）。Base64urlエンコード。 |
| `external_factor_claim` | object | （任意）外的要因の主張。`claimed: boolean`（必須）、`description: string`（`claimed`が`true`の場合に必須）、および`supporting_evidence_refs: array of string`（`claimed`が`true`の場合に必須、1件以上）を含む。`supporting_evidence_refs`は主張する外部要因を裏付ける`CLAIM_ANCHOR`レコードの`claim_id`の配列。Refereeはこれらの参照に照らしてclaimの採否を判定し、検証可能な裏付け参照を1件も持たないclaimは棄却しなければならない（MUST）（[Section 7](#7-過失寄与度の算出)参照）。 |
| `timestamp` | string | メッセージ送信時刻（ISO 8601） |

### 6.11 EVIDENCE_REJECTION

ActorまたはClaimantがRefereeに対して、EVIDENCE_QUERY_REQUESTへの証拠提出を明示的に拒否するメッセージです。EVIDENCE_SUBMISSIONの代替として使用し、単なる無応答ではなくプロトコル上の意思表示として不参加を宣言します。

受信したRefereeはKeeperに対して`action_type: EVIDENCE_REJECTED`のCLAIM_ANCHORを送信し（MUST）、拒否した当事者の不参加を反映した上で査定を進めます。フィールドの完全定義は[`schemas/evidence_rejection.json`](../../schemas/evidence_rejection.json)を参照してください。

| フィールド | 型 | 説明 |
|---|---|---|
| `type` | string | `"EVIDENCE_REJECTION"` |
| `incident_id` | string | 対応するEVIDENCE_QUERY_REQUESTの事案識別子 |
| `submitter_id` | string | 証拠提出を拒否する当事者の端末ID |
| `reason` | string | （任意）拒否の理由 |
| `signature` | string | Ed25519デジタル署名 |
| `timestamp` | string | メッセージ送信時刻（ISO 8601） |


### 6.12 VERIFICATION_QUERY

RefereeがKeeper（Phase 3）へ、特定の当事者の証拠ハッシュが指定期間内のKeeperレコードに存在するかを照合依頼するメッセージです。Refereeは当事者ごとに1つの`VERIFICATION_QUERY`を送信しなければなりません（MUST）。Keeperは`VERIFICATION_RESULT`で応答します。フィールドの完全定義は[`schemas/verification_query.json`](../../schemas/verification_query.json)を参照してください。

| フィールド | 型 | 説明 |
|---|---|---|
| `type` | string | `"VERIFICATION_QUERY"` |
| `incident_id` | string | 事案識別子 |
| `requester_id` | string | このクエリを送信するRefereeの端末ID |
| `target_terminal_id` | string | 照合対象の当事者の端末ID。KeeperはこのターミナルIDのレコードのみを対象に検索しなければならない（MUST）。 |
| `target_hashes` | array of string | 照合対象のSHA-256ハッシュの配列 |
| `original_timestamp_range.start` | string | アンカリングが行われたとする期間の開始（ISO 8601） |
| `original_timestamp_range.end` | string | アンカリングが行われたとする期間の終了（ISO 8601） |
| `timestamp` | string | メッセージ送信時刻（ISO 8601） |

### 6.13 VERIFICATION_RESULT

KeeperがRefereeへ`VERIFICATION_QUERY`に応答して返すメッセージです。`results`の各エントリは`target_hashes`の対応するハッシュ（同順）について、指定期間内に一致するアンカーレコードが存在するかを報告します。Refereeはこれを各当事者の照合結果の判定に使用します。フィールドの完全定義は[`schemas/verification_result.json`](../../schemas/verification_result.json)を参照してください。

| フィールド | 型 | 説明 |
|---|---|---|
| `type` | string | `"VERIFICATION_RESULT"` |
| `incident_id` | string | 事案識別子。対応するVERIFICATION_QUERYからそのまま返す。 |
| `results` | array | `target_hashes`の各ハッシュに対応する照合結果。リクエストと同じ順序で返す。 |
| `results[].target_hash` | string | 照合対象のSHA-256ハッシュ |
| `results[].matched` | boolean | 指定期間内に一致するアンカーレコードが見つかったか |
| `results[].matched_record` | object\|null | 一致したCLAIM_ANCHORレコード。`matched`が`false`の場合は`null` |
| `results[].matched_record.claim_id` | string | 一致したCLAIM_ANCHORの`claim_id` |
| `results[].matched_record.terminal_id` | string | アンカーを送信した端末のTerminal ID |
| `results[].matched_record.timestamp` | string | Keeperがアンカーを記録した時刻（ISO 8601） |
| `results[].matched_record.data_hash` | string | アンカーレコードに格納されたSHA-256ハッシュ値 |
| `results[].matched_record.public_key` | string | 当該端末に紐づくEd25519公開鍵（登録済みの場合） |

### 6.14 CONTRIBUTION_RESULT

Refereeが最終算定結果としてActorとClaimantへ宛てて送信するメッセージです（Phase 4。各当事者のKeeper経由で配達——[Section 6 メッセージ配達](#6-メッセージスキーマ)参照）。Refereeは同時に`action_type: ASSESSMENT_ISSUED`の`CLAIM_ANCHOR`をKeeperへ送信しなければならず（MUST）、これによりエスクロー保留期間が起算されます。本ドキュメントはRefereeが発行日から5年以上保管しなければなりません（STD-018）。フィールドの完全定義は[`schemas/contribution_result.json`](../../schemas/contribution_result.json)を参照してください。

| フィールド | 型 | 説明 |
|---|---|---|
| `type` | string | `"CONTRIBUTION_RESULT"` |
| `network` | string | `"MAINNET"` または `"TESTNET"`。TESTNETの結果は本番証拠チェーンに記録・参照してはならない（MUST NOT） |
| `rackp_version` | string | 発行した実装が準拠する本仕様のバージョン（例：`0.2.0-alpha`）。各バージョンは仕様リポジトリの署名付きタグであり、この値は先頭の`v`を除いたタグ名なので、正確な規範テキストに解決できる。`timestamp`では代用できない——日付が示すのは仕様が何と書いていたかであって、発行者が何を採用していたかではなく、[Section 10](#10-凍結宣言)は移行を各実装者の裁量に委ねている |
| `incident_id` | string | 事案識別子 |
| `referee_id` | string | 算定を行ったRefereeの端末ID |
| `referee_reputation_snapshot.total_assessments` | integer | 発行時点でこのRefereeが行っていた算定の総数 |
| `referee_reputation_snapshot.snapshot_timestamp` | string | スナップショット取得時刻（ISO 8601） |
| `assessment.factual_findings` | string | 検証済み事実の要約 |
| `assessment.fault.actor_fault` | number | Actorの過失寄与度（0.0〜1.0） |
| `assessment.fault.claimant_fault` | number | Claimantの過失寄与度（0.0〜1.0）。`1.0 - actor_fault` と等しくなければならない |
| `assessment.fault.external_factor` | number | 外的要因寄与度（0.0〜1.0） |
| `assessment.fault.confidence` | string | `HIGH`、`MEDIUM`、または`LOW` |
| `assessment.technical_violation` | array | （任意）検出された真正な完全性・プロトコル違反。各要素は`{profile_id, norm_id, detail}`。違反が検出されなかった場合は省略する。[Section 9.5](#95-refereeの開示義務)参照。 |
| `assessment.provenance_score.actor_provenance.human_ratio` | number | Actorの行動における人間関与率（0.0〜1.0） |
| `assessment.provenance_score.actor_provenance.ai_ratio` | number | Actorの行動におけるAI関与率（0.0〜1.0）。`1.0 - human_ratio` と等しくなければならない |
| `assessment.provenance_score.claimant_provenance.human_ratio` | number | Claimantの行動における人間関与率（0.0〜1.0） |
| `assessment.provenance_score.claimant_provenance.ai_ratio` | number | Claimantの行動におけるAI関与率（0.0〜1.0） |
| `assessment.provenance_score.confidence_level` | string | 来歴スコアの信頼度：`HIGH` / `MEDIUM` / `LOW`。人間関与度の判定に利用できたアンカリングデータの密度・連続性から導出される。`assessment.fault.confidence`とは独立した値。`HIGH`：キーストロークログ・操作タイムスタンプ等が連続して揃っている。`MEDIUM`：一部のデータしか得られていない。`LOW`：ほとんど証拠がなく、推定で出している。 |
| `assessment.evidence_sufficiency.assessment_status` | string | `DEFINITIVE`（証拠十分）または`PROVISIONAL`（証拠が薄いが判定を発行） |
| `assessment.evidence_sufficiency.actor_coverage` | string | Actorのアンカリング密度：`HIGH`、`MEDIUM`、`LOW`、`NONE`、`UNKNOWN` |
| `assessment.evidence_sufficiency.claimant_coverage` | string | Claimantのアンカリング密度：`HIGH`、`MEDIUM`、`LOW`、`NONE`、`UNKNOWN` |
| `assessment.evidence_sufficiency.gaps` | array | （任意）検出されたアンカーチェーンの空白リスト |
| `assessment.evidence_sufficiency.gaps[].party_id` | string | 空白が検出された当事者のTerminal ID |
| `assessment.evidence_sufficiency.gaps[].description` | string | 空白内容の人間可読な説明 |
| `assessment.fee_compliance.actor_fee_status` | string | Actorの`FEE_DEPOSIT`状況：`DEPOSITED`（宣言された`fee.deposit`配分またはSTD-029デフォルトによる当該役割の期待額以上を期限内に入金確認済み）、`NOT_DEPOSITED`（未入金、または期待額未満）、`NOT_REQUIRED`（当該査定で入金義務を負わない場合。例：STD-020の再査定における非申立側当事者）、`UNKNOWN`（Keeper到達不能または確認不能）。開示専用——[セクション7](#7-過失寄与度の算出)参照。 |
| `assessment.fee_compliance.claimant_fee_status` | string | Claimantの`FEE_DEPOSIT`状況。`actor_fee_status`と同じ意味論。 |
| `assessment.fee_compliance.fee_snapshot.total_amount` | number | 発行時点のRefereeの`fee.amount`（STD-026）。公開プロファイルの料金は変更されうるため、スナップショットにより`NOT_DEPOSITED`の解釈可能性を将来にわたって保つ——下流の参照者が「拒否された料金が合理的だったか」を判断できる。 |
| `assessment.fee_compliance.fee_snapshot.claimant_expected` | number | 当該査定におけるClaimant役割の期待預託額（宣言された配分、STD-029デフォルト、または単独申立者の全額） |
| `assessment.fee_compliance.fee_snapshot.actor_expected` | number | Actor役割の期待預託額。役割が`NOT_REQUIRED`の場合は`0` |
| `assessment.fee_compliance.fee_snapshot.currency` | string | 通貨コード（ISO 4217） |
| `assessment.actor_participation.status` | string | Actorへの通知結果：`ACKNOWLEDGED`、`NOTIFIED_NO_RESPONSE`（配達確認済み・期限内に応答なし）、`UNREACHABLE`（エンドポイント解決不能または配達未受領）、`NOT_APPLICABLE`（Actor不在フロー）。開示専用——faultの入力にはならない（STD-030；[セクション7](#7-過失寄与度の算出)参照） |
| `assessment.actor_participation.notification_record.endpoint_source` | string | 試行したKaエンドポイントの出所：`CLAIMANT_PROVIDED`、`NORM_REGISTRY`、`NONE`。Claimant提供エンドポイントは`ACTOR_ACKNOWLEDGMENT`まで未検証であり、出所の開示により読み手は`NOTIFIED_NO_RESPONSE`を適切に重み付けできる |
| `assessment.actor_participation.notification_record.delivery_confirmed` | boolean | いずれかの配達試行がKeeperの受領応答を得たか（[Section 6 メッセージ配達](#6-メッセージスキーマ)参照） |
| `assessment.actor_participation.notification_record.attempt_count` | integer | 配達試行回数 |
| `assessment.actor_participation.notification_record.first_attempt_at` | string | （任意）最初の配達試行時刻（ISO 8601） |
| `assessment.actor_participation.notification_record.last_attempt_at` | string | （任意）最後の配達試行時刻（ISO 8601） |
| `assessment.norms_used` | array | 算定の根拠として使用したNormプロファイル。各要素は`{profile_id, applied_document_hash, declared_document_hash?}`、`POH_CERTIFICATE.norms_used`（[Section 8.4](#84-poh_certificate)）と同じ形。[Section 9.5](#95-refereeの開示義務)参照。 |
| `assessment.norm_jurisdiction_mismatch` | string | （任意）宣言されたNormプロファイルの管轄・ドメインと事案の実態との乖離の説明。Refereeが事案の実態に照らして選んだであろうNormとの差異も含めることが推奨される（SHOULD）。査定の無効化ではなく開示義務の一部。Section 9.5参照。 |
| `assessment.detailed_report.report_url` | string | 詳細算定レポートのURL |
| `assessment.detailed_report.report_hash` | string | 詳細レポートのSHA-256ハッシュ |
| `assessment.certification.cert_id` | string | 証明書の一意識別子 |
| `assessment.certification.issue_date` | string | 発行日時（ISO 8601） |
| `assessment.certification.cert_url` | string | 発行された証明書のURL。このURLへのHTTPレスポンスは`Content-Type`ヘッダーを含まなければならない（MUST）。レスポンスのフォーマット（JSON、PEMなど）はReferee実装に委ねる。受信者は`Content-Type`を参照してフォーマットを判断しなければならない（MUST） |
| `assessment.certification.proof_hash` | string | 結果本体の正規形（JCS）のSHA-256。`assessment.certification.proof_hash`と`signature`を除いて計算し、署名前に算出する。Refereeの鍵を持たない受信者が、別経路で入手したハッシュと結果が一致することを確認するためのもの |
| `evidence_provenance` | string | 証拠来歴の要約 |
| `additional_appeal_limit_datetime` | string | 不服申立期限（ISO 8601）。Refereeは各当事者が宣言したNormプロファイルの`appeal_deadline_hours.min`の最大値を採用し、Standard Normの上限（720時間）でキャップする。いずれのNormにも値が指定されていない場合は72時間をデフォルトとする（STD-011） |
| `related_incident_ids` | array | 同一の現実事象に起因する関連事案のIDリスト（任意）。参照情報であり、RACKPは関係の正確性を保証しない。集約・法的判断は上位の司法・アプリケーション層に委ねられる |
| `prior_assessment_count` | integer | Keeperに記録されている、この`incident_id`に対して過去に発行された`CONTRIBUTION_RESULT`の件数（`ASSESSMENT_ISSUED`アンカーの数）。1事案1Refereeのバインディング（Section 6.3）の下では、これらは同一Refereeによる控訴ラウンドの改訂である——別のRefereeによる再査定は別事案となる（STD-020）。初回査定の場合は`0`。Refereeは結果発行前にKeeperから本値を取得しなければならない（MUST） |
| `prior_verdict_refs` | array | この`incident_id`に対する過去の査定の`cert_id`リスト（任意）。`prior_assessment_count`が1以上の場合は必須（MUST）。初回査定の場合は空配列。 |
| `timestamp` | string | 本結果の発行時刻（ISO 8601） |
| `signature` | string | Refereeの鍵による、`signature`を除く全フィールドの正規形（JCS）に対するEd25519署名。`referee_id`に登録された`public_key`で検証する |

`CONTRIBUTION_RESULT`は査定そのものであり、当事者が結果を争うために別のRefereeへ持ち込む文書でもある（[Section 9.5](#95-refereeの開示義務)）。したがって署名されなければならない（MUST）。`proof_hash`が示せるのは文書が内部的に整合していることだけで——捏造した結果に対しても誰でも再計算できる——`ASSESSMENT_ISSUED`アンカーが約束するのは`cert_id`と発行時刻であって内容ではない。署名がなければ、受信者はその結果をRefereeが発行したことも、内容が発行されたものと同一であることも確認できない。

### 6.15 FEE_RELEASE

KeeperがRefereeへエスクローを解放するメッセージです。`ASSESSMENT_ISSUED`アンカーを起点として`additional_appeal_limit_datetime`が経過し、有効な`ASSESSMENT_APPEAL`が存在しない場合に自動送信されます。各Keeperは**自身が当該事案について保持する残高のみ**を解放します：Keeper分散構成（Kc・Ka）では、各Keeperの解放額の合計が当該事案の預託総額となり、Refereeが預託総額を超えて受け取ることはありません（STD-029）。ActorおよびClaimantへの部分返金は行われません——過失割合に基づく再配分は司法層に委ねられます。支払いフローの詳細は [RFC-0002 Section 1](RFC-0002_jp.md#1-支払いと報酬) を参照してください。フィールドの完全定義は[`schemas/fee_release.json`](../../schemas/fee_release.json)を参照してください。

| フィールド | 型 | 説明 |
|---|---|---|
| `type` | string | `"FEE_RELEASE"` |
| `incident_id` | string | 事案識別子 |
| `referee_id` | string | 受取人（Referee）の端末ID |
| `released_amount` | number | 当該Keeperが当該事案について保持するエスクロー残高（控除前）。Keeper横断の総額ではない。プロトコルライセンス料はRACKPが別途徴収するため、本金額から差し引かれない。 |
| `currency` | string | 通貨コード（ISO 4217、例：`USD`、`JPY`、`EUR`） |
| `timestamp` | string | 本リリースの発行時刻（ISO 8601） |

### 6.16 ASSESSMENT_APPEAL

ActorまたはClaimantが`CONTRIBUTION_RESULT`に対して異議を申し立てるメッセージです。`additional_appeal_limit_datetime`前に提出しなければなりません。Refereeは事案ごとに最低3回の異議申立を受け付けなければならず（STD-021）、受信時に`action_type: APPEAL_RECEIVED`のCLAIM_ANCHORを送信し、続いて`APPEAL_ACCEPTED`または`APPEAL_REJECTED`を記録しなければなりません（MUST）。`appeal_grounds.category`が`NEW_EVIDENCE`の場合は`additional_evidence`が必須です。フィールドの完全定義は[`schemas/assessment_appeal.json`](../../schemas/assessment_appeal.json)を参照してください。

| フィールド | 型 | 説明 |
|---|---|---|
| `type` | string | `"ASSESSMENT_APPEAL"` |
| `incident_id` | string | 事案識別子 |
| `submitter_id` | string | 申立者の端末ID |
| `target_assessment_id` | string | 異議申立対象の`CONTRIBUTION_RESULT`の`cert_id` |
| `appeal_grounds.category` | string | 異議の分類：`FACTUAL_ERROR`、`LOGIC_ERROR`、`NEW_EVIDENCE`、`PROCEDURAL_ISSUE`、`NORM_MISAPPLICATION`のいずれか |
| `appeal_grounds.description` | string | 異議の詳細説明 |
| `additional_evidence` | object | 申し立てを支持する新規証拠（任意）。`appeal_grounds.category`が`NEW_EVIDENCE`の場合は必須。 |
| `timestamp` | string | 申立の送信時刻（ISO 8601）。送信者が主張する申立日時を確立するため署名対象ペイロードに含まれる。 |
| `signature` | string | この提出物のEd25519デジタル署名。署名対象データはRFC 8785に従ってcanonical JSON化したメッセージ本体（`signature`フィールドを除く全フィールド）。Base64urlエンコード。 |

### 6.17 ASSESSMENT_WITHDRAWAL

ActorおよびClaimantが、`CONTRIBUTION_RESULT`発行前にアクティブな査定を共同で取り下げるために提出するメッセージです。両名の署名が必須であり、片方のみの取り下げ要求はRefereeに拒否されなければなりません（MUST）。フィールドの完全定義は[`schemas/assessment_withdrawal.json`](../../schemas/assessment_withdrawal.json)を参照してください。

**合意プロセスについての注記：** ActorとClaimantがどのように取り下げの合意に至るかは、このプロトコルの範囲外です。Refereeはその合意の結果（両名の署名済みメッセージ）のみを受け取り、交渉の仲介は行いません。当事者間に直接連絡する手段がない場合は、査定をそのまま完了まで進めます。

| フィールド | 型 | 説明 |
|---|---|---|
| `type` | string | `"ASSESSMENT_WITHDRAWAL"` |
| `incident_id` | string | 取り下げ対象の事案UUID |
| `actor_id` | string | ActorのTerminal ID |
| `claimant_id` | string | ClaimantのTerminal ID |
| `reason` | string | 取り下げ理由（任意、人間可読） |
| `actor_signature` | string | 両署名フィールドを除くこのメッセージのcanonical形式（JCS）に対するActorのEd25519署名 |
| `claimant_signature` | string | 両署名フィールドを除くこのメッセージのcanonical形式（JCS）に対するClaimantのEd25519署名 |
| `timestamp` | string | 取り下げ要求のISO 8601タイムスタンプ |

**Refereeの受信時の動作：**

1. `incident_id`がアクティブな査定（`CONTRIBUTION_RESULT`未発行）を参照していることを確認する。
2. `actor_signature`および`claimant_signature`を、それぞれの登録済み公開鍵に対して検証する。
3. いずれかの確認が失敗した場合は適切なエラーで拒否し、査定を停止しない。
4. 両確認が成功した場合：
   - 査定を直ちに停止する。
   - `CONTRIBUTION_RESULT`を発行してはならない（MUST NOT）。
   - `action_type: WITHDRAWAL_ISSUED`を含む`CLAIM_ANCHOR`をReferee自身のKeeperへ送信する（自己アンカリング・監査証跡用）。
   - `event_type: ASSESSMENT_WITHDRAWN`を含む`INCIDENT_NOTICE`をKcおよびKaへ送信する。
5. `INCIDENT_NOTICE(ASSESSMENT_WITHDRAWN)`を受信した各Keeper（Kc・Ka）は`FEE_RELEASE`タイマーをキャンセルし、自身が保持するエスクロー残高から`fee.cancellation_fee`を独立して控除してRefereeへ解放し、残額を当該預入当事者へ返還する。分割Keeper構成では各当事者のKeeperが自身のエスクローにキャンセル料を課すため、Refereeは預入Keeperごとに1回ずつ徴収する。キャンセル料の値は`INCIDENT_NOTICE`（`cancellation_fee`）に含めて伝達されるため、当事者のKeeperはRefereeの`REFEREE_PROFILE`を別途保持する必要はない。

---

### 6.18 REFEREE_DISCOVERY_REQUEST

Claimantが査定依頼前にRefereeを探索するために送信するメッセージです。送信先はKeeperノード（アンカリングレコードからRefereeを自然に把握している）、Norm管理のレジストリ、またはその他のdiscovery対応エンドポイントのいずれでも構いません。起点の選択はClaimantに委ねられます。受信者は、フィルタに合致した`REFEREE_PROFILE`オブジェクトを載せた`REFEREE_DISCOVERY_RESULT`で応答します。フィールドの完全定義は[`schemas/referee_discovery_request.json`](../../schemas/referee_discovery_request.json)および[`schemas/referee_discovery_result.json`](../../schemas/referee_discovery_result.json)を参照してください。

**Refereeレジストリの設計方針：**

RACKPは特定のRefereeレジストリを必須としません。レジストリの運用（どのRefereeを登録するか、認定基準など）はプロトコルの関知するところではなく、Norm策定者または独立したレジストリ運営者の責任範囲です。

NormプロファイルはそのNormに対応したRefereeのdiscoveryエンドポイントURLを含めることができます（MAY）。Keeperノードもアンカリングレコードをもとにインフォーマルなdiscoveryエンドポイントとして機能することができます（MAY）。


| フィールド | 型 | 説明 |
|---|---|---|
| `type` | string | `"REFEREE_DISCOVERY_REQUEST"` |
| `requester_id` | string | （任意）照会者の端末ID。ログ目的のベストエフォート申告であり、認証はされない。 |
| `timestamp` | string | メッセージ送信時刻（ISO 8601） |
| `filters.jurisdiction_code` | string | 対応必須の管轄コード（例：`JP`、`EU`）（任意） |
| `filters.domain` | string | 対応必須のドメイン（例：`automotive`、`medical`）（任意） |
| `filters.min_assessments` | integer | 最低算定件数（Refereeの実績の統計的信頼性を評価するための母数基準）（任意） |
| `filters.availability_status` | string | 稼働状況フィルタ：`AVAILABLE`、`BUSY`、`OFFLINE`（任意、通常は`AVAILABLE`を指定） |
| `filters.network` | string | 対象ネットワーク：`MAINNET`または`TESTNET`（任意、省略時は`MAINNET`） |
| `filters.fee_model` | string | 費用モデルフィルタ：`FIXED`または`FREE`（任意） |
| `filters.max_fee` | number | 許容する最大費用額（任意）。`filters.fee_currency`の指定が必要。 |
| `filters.fee_currency` | string | `max_fee`の比較に使用する通貨コード（ISO 4217、例：`USD`、`JPY`）。`max_fee`指定時は必須（任意） |
| `filters.referee_id` | string | 特定RefereeのTerminal ID（任意）。指定した場合はそのRefereeのプロファイルのみを返す。 |
| `limit` | integer | レスポンスに含めるRefereeの最大件数（1〜100、デフォルト10）（任意） |

レスポンスメッセージ `REFEREE_DISCOVERY_RESULT`：

| フィールド | 型 | 説明 |
|---|---|---|
| `type` | string | `"REFEREE_DISCOVERY_RESULT"` |
| `profiles` | array | フィルタに合致した`REFEREE_PROFILE`オブジェクト（[Section 6.19](#619-referee_profile)）。各Refereeが公開したままの内容であり、discoveryエンドポイントはその内容を保証しない。合致なしの場合は空。最大`limit`件。 |
| `count` | integer | `profiles`の件数 |
| `timestamp` | string | 本結果の発行時刻（ISO 8601） |

### 6.19 REFEREE_PROFILE

RefereeがRefereeレジストリや自己エンドポイントで公開するプロファイルドキュメントです。`REFEREE_DISCOVERY_REQUEST`のレスポンス要素（`REFEREE_DISCOVERY_RESULT`に内包）としても使用されます。ClaimantはこのプロファイルでRefereeの信頼スコア・対応Normプロファイルを評価し、査定依頼先を選択します。フィールドの完全定義は[`schemas/referee_profile.json`](../../schemas/referee_profile.json)を参照してください。

プロファイルはRefereeの`public_key`を運ぶため、当事者のKeeper（Kc・Ka）がRefereeの署名付きメッセージを検証するための鍵を得る経路でもあります。Refereeは、当該Keeperへ署名付きメッセージ（`FEE_CLAIM`・`FEE_RECEIPT`）を送る前に、そのKeeperが現行の`REFEREE_PROFILE`を保持していることを保証しなければなりません（MUST）。標準フローでは、当該インシデントで最初の`INCIDENT_NOTICE (INCIDENT_OPEN)`と併せて当事者のKeeperへプロファイルを配布します。送信者の鍵を保持しないKeeperは署名付きメッセージを配達不能（`UNKNOWN_TERMINAL`；[TRANSPORT-BINDING_jp.md](TRANSPORT-BINDING_jp.md) Section 3）として拒否するため、プロファイルを配布しなかったRefereeは支払いを受け取れない——この義務は自己執行的です。

| フィールド | 型 | 説明 |
|---|---|---|
| `type` | string | `"REFEREE_PROFILE"` |
| `network` | string | 稼働ネットワーク：`MAINNET`または`TESTNET` |
| `rackp_version` | string | このRefereeが実装する本仕様のバージョン（例：`0.2.0-alpha`）。申立て前に相手の準拠バージョンを読めるようここで宣言し、発行する各成果物にも記録する |
| `referee_id` | string | RefereeのID |
| `public_key` | string | RefereeのEd25519公開鍵（パディングなしBase64url）。署名付きメッセージ（`FEE_CLAIM`・`FEE_RECEIPT`）の署名検証に使用する。当事者のKeeperはRefereeの`CLAIM_ANCHOR` sequence 1 を受け取らない（Refereeは自身のKeeperにのみアンカーする）ため、分割Keeper構成ではこのプロファイルが当事者Keeperの鍵取得経路となる。Refereeがsequence-1 `CLAIM_ANCHOR`で登録する鍵と一致しなければならない（MUST）。[Section 4.4](#44-keeperk)参照 |
| `endpoint` | string | 査定依頼の送信先エンドポイントURL |
| `keeper_endpoint` | string | このRefereeが使用するKeeperのエンドポイントURL。ClaimantがREFEREE_STATS_QUERYを送信する際やアンカリング記録を検証する際に使用する。 |
| `conduct_norms` | array | このRefereeが査定を行う際に従う行動規範のリスト。各要素は`{jurisdiction_code, domain, norm_profile_id}`を含む。このプロファイルの公開がRefereeのnorm宣言であり、`SESSION_START`と同値とみなす。このRefereeがいずれかの査定において当事者として指定された場合、この公開プロファイルがそのnorm宣言として参照される。 |
| `availability_status` | string | 受付状況：`AVAILABLE`、`BUSY`、`OFFLINE` |
| `fee.model` | string | 費用モデル：`FIXED`（固定）または`FREE`（無償） |
| `fee.amount` | number | 費用額（`FREE`の場合は0） |
| `fee.currency` | string | 通貨コード（ISO 4217、例：`USD`、`JPY`、`EUR`） |
| `fee.cancellation_fee` | number | 当事者が`ASSESSMENT_WITHDRAWAL`でアクティブな査定を共同取り下げる際の手数料。通知を受けた各Keeperが自身の保持するエスクロー残高から独立して控除し、残額を返還するため、分割Keeper構成ではRefereeは預入Keeperごとに1回ずつ徴収する。省略時は0（任意） |
| `fee.deposit.claimant` | number | （任意）二者査定におけるClaimantの期待預託額（STD-029）。配分はRefereeの価格ポリシー。`claimant` + `actor` は `fee.amount` と一致しなければならない（MUST）。`fee.deposit`省略時は要求側が`fee.amount`全額を負担し、相手方は`NOT_REQUIRED` |
| `fee.deposit.actor` | number | （任意）二者査定におけるActorの期待預託額。意味論は`fee.deposit.claimant`と同じ。単独申立者（Actor不在査定、STD-020再査定の申立側）は本宣言に関わらず`fee.amount`全額を負担する |
| `assessment_deadline_hours` | number | （任意）エスクロー成立から`CONTRIBUTION_RESULT`発行までに要する最大時間数（査定ラウンドごと；STD-027）。Standard Normの範囲：72〜2160。省略時は720。超過した場合、預入当事者は`FEE_REFUND_CLAIM`でエスクロー資金を取り戻せる（STD-028）。Referee選定における納期基準となる |
| `operator_contact.name` | string | （任意）オペレーター名または組織名。プロトコルは本フィールドを要求しない。記載が必須となる条件はライセンス条項が定める（LICENSE参照）。 |
| `operator_contact.email` | string | （任意）連絡先メールアドレス。条件は`operator_contact.name`と同じ。 |
| `operator_contact.url` | string | 連絡先URL（任意） |
| `profile_timestamp` | string | このプロファイルの発行時刻（ISO 8601） |

レピュテーションは本プロファイルでは自己申告しません。客観的な統計情報はRefereeのKeeper（`keeper_endpoint`で識別）に`REFEREE_STATS_QUERY`を送信して取得してください。

---

### 6.20 REFEREE_STATS_QUERY

任意の端末（通常はデューデリジェンスを行うClaimantまたはActor）がRefereeのKeeperへ統計情報を問い合わせるメッセージです。KeeperのエンドポイントはREFEREE_PROFILEの`keeper_endpoint`から取得します。Keeperは`REFEREE_STATS_RESULT`で応答します。フィールドの完全定義は[`schemas/referee_stats_query.json`](../../schemas/referee_stats_query.json)を参照してください。

| フィールド | 型 | 説明 |
|---|---|---|
| `type` | string | `"REFEREE_STATS_QUERY"` |
| `terminal_id` | string | 照会対象RefereeのID |
| `requester_id` | string | このクエリを送信する端末のID |
| `timestamp` | string | メッセージ送信時刻（ISO 8601） |

### 6.21 REFEREE_STATS_RESULT

KeeperがRefereeの統計レコードを返すメッセージです。ActorやClaimantがRefereeを選択する際の参照情報として使用します。`found`が`false`の場合は統計フィールドすべてが省略されます。フィールドの完全定義は[`schemas/referee_stats_result.json`](../../schemas/referee_stats_result.json)を参照してください。

| フィールド | 型 | 説明 |
|---|---|---|
| `type` | string | `"REFEREE_STATS_RESULT"` |
| `terminal_id` | string | 照会対象RefereeのID |
| `found` | boolean | 記録が存在するか。`false`の場合は統計フィールドすべてが省略される。 |
| `assessment_count` | integer | 算定発行総数（`CONTRIBUTION_RESULT`、`ASSESSMENT_ISSUED`アンカーから集計）。PoHI証明書は含まない。 |
| `poh_cert_count` | integer | `POH_CERTIFICATE`の発行総数（`POH_CERT_ISSUED`アンカーから集計）。`assessment_count`とは別に集計し、PoHIのボリュームが、分母を`assessment_count`とするインシデント査定の評判メトリクス（appeal_rate・named_as_actor_rate等）を歪めないようにする。 |
| `appeal_count` | integer | 受理したappeal総数 |
| `appeal_rate` | number | appeal率（`appeal_count / assessment_count`）。同一査定への複数appealがある場合は1.0を超える場合がある。 |
| `appealed_assessment_count` | integer | appealが発生した算定の件数（同一事案の複数appealは1件と数える） |
| `appealed_assessment_rate` | number | appealが発生した算定の割合（`appealed_assessment_count / assessment_count`） |
| `appeal_accepted_count` | integer | Referee自身がappealを受理した数 |
| `appeal_rejected_count` | integer | Referee自身がappealを棄却した数 |
| `named_as_actor_count` | integer | このRefereeが別事案でActorとして申立された回数 |
| `named_as_actor_rate` | number | 申立率（`named_as_actor_count / assessment_count`）。費用を伴う申立のため、算定の質への強いシグナル |
| `anchor_continuity` | boolean | アンカーシーケンスに欠落がないか |
| `active_since` | string | 最初のアクションアンカーのタイムスタンプ（ISO 8601） |
| `last_active` | string | 最新のアクションアンカーのタイムスタンプ（ISO 8601） |
| `unreceived_count` | integer | このKeeperが`ASSESSMENT_ISSUED`または`POH_CERT_ISSUED`アンカーを保持しているにもかかわらず、対応する`FEE_RECEIPT`が届いていない`FIXED`モデル事案の件数（[Section 6.24](#624-fee_receipt)）。`REFEREE_STATS_QUERY`に応答するエンドポイントであるReferee自身のKeeperが、Refereeに送付義務のある受領通知の写しをもとに管理する。エスクロー保持側のKeeperでは、同じ不履行が`SETTLED`に到達しないエスクローとして観測される。この値が継続的に0より大きい場合、Refereeが支払いを受領しながら受領通知を送信していない可能性を示す負の信頼シグナルとなる |
| `timestamp` | string | Keeperが本レスポンスを発行した時刻（ISO 8601） |

**Refereeの評価について：** RACKPは信頼スコアを定義しません。本レスポンスの生メトリクス——特に`named_as_actor_rate`・`appeal_accepted_count`・`anchor_continuity`・`unreceived_count`——が客観的な参照シグナルとなります。これらをどのように重み付け・解釈するかは、Claimant・適用されるNormプロファイル・サードパーティの分析ツールに委ねます。

---

### 6.22 FEE_CLAIM

Refereeが完了した査定に対する報酬をKeeperへ明示的に請求するメッセージ。Keeperは`FEE_RELEASE`タイマーの状態を検証し、`FEE_CLAIM_RESULT`で応答する。このプル型メカニズムは既存のプッシュ型`FEE_RELEASE`フローを補完するものです。タイマーが満了しているにもかかわらず`FEE_RELEASE`がまだ届いていない場合（Keeperのダウン等）に、RefereeはFEE_CLAIMで能動的に請求できます。`FEE_CLAIM`は署名付きであるため、KeeperはRefereeの`public_key`を保持していなければならない（MUST）；分割Keeper構成ではRefereeは請求前に`REFEREE_PROFILE`（[Section 6.19](#619-referee_profile)）で鍵を供給する。フィールドの完全定義は[`schemas/fee_claim.json`](../../schemas/fee_claim.json)を参照してください。

| フィールド | 型 | 説明 |
|---|---|---|
| `type` | string | `"FEE_CLAIM"` |
| `incident_id` | string | 事案識別子 |
| `referee_id` | string | 請求元RefereeのTerminal ID |
| `cert_id` | string | 対象`CONTRIBUTION_RESULT`の`cert_id`。KeeperはASSESSMENT_ISSUEDアンカーと突合する |
| `currency` | string | ISO 4217通貨コード |
| `timestamp` | string | メッセージ送信時刻（ISO 8601） |
| `signature` | string | Ed25519署名 |

Keeperは以下のいずれかに該当する場合、`FEE_CLAIM`を拒否し`FEE_CLAIM_RESULT(REJECTED)`を返さなければならない（MUST）：`FEE_RELEASE`タイマーが未満了の場合、有効な`ASSESSMENT_APPEAL`が保留中の場合、`cert_id`に対応する`ASSESSMENT_ISSUED`アンカーが存在しない場合、当該事案の支払いが既に解放済みの場合、または査定期限超過によりエスクローが`EXPIRED`に遷移済みの場合（`rejection_reason: ESCROW_EXPIRED`；STD-028）。受理した場合、Keeperはエスクロー保有残高の全額を解放する。解放する金額・通貨はKeeperの保有内容により決まり、Refereeは期待額を指定しない。

**FEE_RELEASEとFEE_CLAIMの競合（レースコンディション）：** `FEE_RELEASE`タイマーが満了するとKeeperは自動で`FEE_RELEASE`を発行する。このタイミングでRefereeが`FEE_RELEASE`を受信する前に`FEE_CLAIM`を送信した場合、Keeperは`FEE_CLAIM_RESULT(REJECTED, rejection_reason: ALREADY_RELEASED)`を返す。Refereeはこの応答を支払い失敗として扱ってはならない（MUST NOT）。これは`FEE_RELEASE`がすでに発行済みまたは転送中であることを示す。Refereeは`FEE_RELEASE`の到着を待ち、`triggered_by: "FEE_RELEASE"`を指定した`FEE_RECEIPT`を1回だけ送信しなければならない（MUST）。

---

### 6.23 FEE_CLAIM_RESULT

`FEE_CLAIM`に対するKeeperの応答メッセージ。`status`フィールドで成功・失敗を一本化する。`ACCEPTED`の場合、本メッセージは`FEE_RELEASE`と同等のセマンティクスを持つ。フィールドの完全定義は[`schemas/fee_claim_result.json`](../../schemas/fee_claim_result.json)を参照してください。

| フィールド | 型 | 説明 |
|---|---|---|
| `type` | string | `"FEE_CLAIM_RESULT"` |
| `incident_id` | string | 事案識別子 |
| `referee_id` | string | 対象RefereeのTerminal ID |
| `cert_id` | string | 対応する`FEE_CLAIM`の`cert_id` |
| `status` | string | `"ACCEPTED"` または `"REJECTED"` |
| `released_amount` | number | （`ACCEPTED`時のみ）エスクローから解放される金額 |
| `currency` | string | ISO 4217通貨コード |
| `rejection_reason` | string | （`REJECTED`時のみ）`TIMER_NOT_ELAPSED` / `APPEAL_PENDING` / `CERT_NOT_FOUND` / `ALREADY_RELEASED` / `ESCROW_EXPIRED`（査定期限超過によりエスクローは預入当事者へ返金済み。遅延した結果はエスクロー経由の支払請求権を生まない；STD-028）のいずれか |
| `timer_expires_at` | string | （`TIMER_NOT_ELAPSED`時のみ）タイマー満了予定日時（ISO 8601）。Rが再請求タイミングを判断できるよう開示する |
| `timestamp` | string | メッセージ送信時刻（ISO 8601） |

---

### 6.24 FEE_RECEIPT

Refereeが外部決済機構を通じた実際の支払い受領をKeeperへ通知するメッセージ。Refereeは`FEE_RELEASE`（プッシュ型）または`FEE_CLAIM_RESULT(ACCEPTED)`（プル型）による支払い認可を受けた後、外部決済完了をもって本メッセージをKeeperへ送信しなければならない（MUST。STD-032）。Keeperは受信をもって当該`incident_id`のエスクローレコードを`SETTLED`状態に遷移させる。

評判の照会先はReferee自身のKeeper（`REFEREE_STATS_QUERY`、[Section 6.20](#620-referee_stats_query)）である一方、エスクローは当事者側のKeeperが保持するため、Refereeは各`FEE_RECEIPT`の写しを自身のKeeperにも送信しなければならない（MUST。自身のKeeperが解放元Keeperそのものである場合を除く）。この写しが、対応する`ASSESSMENT_ISSUED`／`POH_CERT_ISSUED`アンカーによって開かれた受領通知義務を閉じる：当該アンカーがあり`FEE_RECEIPT`のない`FIXED`モデル事案は`unreceived_count`に計上される（[Section 6.21](#621-referee_stats_result)）。当該事案のエスクローを保持しないKeeperは、写しをエスクロー遷移なしに記録する。虚偽の写し——受領していない支払いの受領表明——はRefereeの申告収益（ライセンス照合の基礎、[RFC-0002 Section 1.3](RFC-0002_jp.md#13-ライセンス料)）を膨らませ、未払いに対する自身の救済手段を放棄するだけであり、この自己申告はインセンティブ整合的である。受領通知義務は写しを含めてSTD-032として規範化されており、預託義務（STD-010）と同様、その不履行は開示のみでfault値には決して入らない。

`fee.model: "FREE"`で運用するRefereeは本義務の対象外。`REFEREE_STATS_RESULT`の`unreceived_count`は`FIXED`モデルの事案のみ計上する。`FIXED`モデルの事案でFEE_RECEIPTを送信しないことは、`unreceived_count`に反映されるプロトコル上の不履行として記録される。

Keeperは`external_tx_ref`の内容を検証しない。記録・開示のみとする。フィールドの完全定義は[`schemas/fee_receipt.json`](../../schemas/fee_receipt.json)を参照してください。

| フィールド | 型 | 説明 |
|---|---|---|
| `type` | string | `"FEE_RECEIPT"` |
| `incident_id` | string | 事案識別子 |
| `referee_id` | string | 受領申告元RefereeのTerminal ID |
| `cert_id` | string | 対応する`CONTRIBUTION_RESULT`の`cert_id` |
| `received_amount` | number | 受領した金額 |
| `currency` | string | ISO 4217通貨コード |
| `triggered_by` | string | 支払いを認可したKeeperメッセージの種別。`"FEE_RELEASE"` または `"FEE_CLAIM_RESULT"` のいずれか |
| `external_tx_ref` | string | （任意）外部決済のトランザクション参照ID。Keeperは記録のみ行い、内容を検証しない |
| `timestamp` | string | メッセージ送信時刻（ISO 8601） |
| `signature` | string | Ed25519署名 |

### 6.25 FEE_REFUND_CLAIM

預入当事者（ActorまたはClaimant）が、Refereeの宣言した`assessment_deadline_hours`が当該査定ラウンドの`CONTRIBUTION_RESULT`なしに満了した後、自身のKeeperへエスクロー資金の返還を請求するメッセージです（STD-028）。Referee消失に対するliveness保証であり、`FEE_CLAIM`（Keeper不応答に対するReferee側のプル機構）と対をなします。各Keeperは自身の当事者の返金請求を独立に処理し、Keeper間の調整は不要です。

Keeperは査定期限タイマー（`FEE_DEPOSIT`受領と`INCIDENT_NOTICE (INCIDENT_OPEN)`受領のいずれか遅い方で開始、`APPEAL_ACCEPTED`で再開始）に照らして請求を検証し、`FEE_REFUND_RESULT`で応答します。期限が未到来の場合、当該ラウンドの`ASSESSMENT_COMPLETE`通知を受領済みの場合、エスクローが既に解放・精算・返金・取り下げ返還済みの場合、または請求者の預入が存在しない場合、Keeperは請求を拒否しなければなりません（MUST）。フィールドの完全定義は[`schemas/fee_refund_claim.json`](../../schemas/fee_refund_claim.json)を参照してください。

| フィールド | 型 | 説明 |
|---|---|---|
| `type` | string | `"FEE_REFUND_CLAIM"` |
| `incident_id` | string | 事案識別子 |
| `depositor_id` | string | 資金返還を請求する預入当事者のTerminal ID。このKeeperが当該事案について保持する`FEE_DEPOSIT`の`depositor_id`と一致しなければならない（MUST） |
| `timestamp` | string | メッセージ送信時刻（ISO 8601） |
| `signature` | string | Ed25519署名 |

### 6.26 FEE_REFUND_RESULT

`FEE_REFUND_CLAIM`に対するKeeperの応答です。`ACCEPTED`の場合、預入額の全額が預入当事者へ返還され——Refereeは履行していないためキャンセル料は控除されません——エスクローレコードは`EXPIRED`に遷移します。`EXPIRED`遷移後に発行された`CONTRIBUTION_RESULT`はエスクロー経由の支払請求権を生まず、遅延した`FEE_CLAIM`は`rejection_reason: ESCROW_EXPIRED`で拒否されます。この順序規則こそが、Refereeが宣言期限内に結果を出すインセンティブです。Keeperは各返金イベントを台帳に記録するため、Refereeの納期不履行は外部から観測・集計可能になります。フィールドの完全定義は[`schemas/fee_refund_result.json`](../../schemas/fee_refund_result.json)を参照してください。

| フィールド | 型 | 説明 |
|---|---|---|
| `type` | string | `"FEE_REFUND_RESULT"` |
| `incident_id` | string | 事案識別子（請求からエコー） |
| `depositor_id` | string | `FEE_REFUND_CLAIM`を送信した当事者のTerminal ID |
| `status` | string | `ACCEPTED`（全額返金、エスクロー → `EXPIRED`）または `REJECTED` |
| `refunded_amount` | number | （`ACCEPTED`時）返還額。預入額の全額であり、キャンセル料は控除されない |
| `currency` | string | ISO 4217通貨コード |
| `rejection_reason` | string | （`REJECTED`時）`DEADLINE_NOT_ELAPSED`（タイマー未満了。`APPEAL_ACCEPTED`によるリセット後を含む）/ `ASSESSMENT_COMPLETED`（当該ラウンドの結果発行済み。エスクローは解放フローにある）/ `ALREADY_RELEASED`（解放・精算済み）/ `ALREADY_REFUNDED`（返金済みまたは取り下げ返還済み）/ `DEPOSIT_NOT_FOUND`（当該当事者の預入が存在しない） |
| `deadline_expires_at` | string | （`DEADLINE_NOT_ELAPSED`時）タイマー満了予定時刻（ISO 8601）。再請求時期の判断に使用 |
| `timestamp` | string | 本結果の発行時刻（ISO 8601） |

### 6.27 ANCHOR_CHAIN_QUERY

Refereeが当事者のKeeperへ送信し、特定端末の指定時間窓内のアンカーチェーン台帳を取得します。`VERIFICATION_QUERY`（[Section 6.12](#612-verification_query)）がRefereeが既に知っているハッシュの実在を照合する——点の検証——のに対し、`ANCHOR_CHAIN_QUERY`は窓内に何がアンカーされていたかを開示します——台帳の開示。これは、Refereeがセッション開始時に宣言されたNormプロファイルを取得し（[Section 9.3](#93-端末のnorm宣言)）、`evidence_sufficiency`のcoverageとギャップを評価し（[Section 6.14](#614-contribution_result)）、PoHIのアンカー密度を評価し（[Section 8](#8-人間関与性証明)）、当事者の`EVIDENCE_SUBMISSION`を「存在したはずの台帳」と突き合わせるための機構です——台帳に存在するのに提出から隠されたアンカーは、見えないままにならず、開示されるギャップとして表面化します。Keeperは`ANCHOR_CHAIN_RESULT`を`DELIVERY_RECEIPT`の`response`フィールドに同期的に載せて応答します（[TRANSPORT-BINDING_jp.md](TRANSPORT-BINDING_jp.md) Section 2）。フィールドの完全定義は[`schemas/anchor_chain_query.json`](../../schemas/anchor_chain_query.json)を参照してください。

**認可。** クエリには署名が必須です（MUST）。Keeperは`requester_id`の登録済み公開鍵で署名を検証しなければならず（MUST）、`requester_id`が`incident_id`にバインドされたReferee（最初に認証された`INCIDENT_NOTICE`により確立されるバインディング。Section 4.4参照）であるか、`requester_id`が`target_terminal_id`と等しい（端末が自身のチェーンを照会する）場合を除き、クエリを拒否しなければなりません（MUST）。未登録の鍵は`UNKNOWN_TERMINAL`、署名検証失敗は`SIGNATURE_INVALID`、認可されない要求者はプロトコル拒否で拒否されます。アンカーメタデータは端末の活動パターンを明かすものであり、Referee統計（[Section 6.20](#620-referee_stats_query)）とは異なり、公開照会の対象ではありません。

| フィールド | 型 | 説明 |
|---|---|---|
| `type` | string | `"ANCHOR_CHAIN_QUERY"` |
| `incident_id` | string | 事案識別子。Keeperの認可バインディングに使用 |
| `requester_id` | string | 要求者のTerminal ID：当該事案を査定するReferee、または対象端末自身 |
| `target_terminal_id` | string | アンカーチェーンを要求される当事者のTerminal ID。Keeperは結果をこの端末が提出したレコードに限定しなければならない（MUST） |
| `range.start` | string | 窓の開始（ISO 8601） |
| `range.end` | string | 窓の終了（ISO 8601） |
| `timestamp` | string | メッセージ送信時刻（ISO 8601） |
| `signature` | string | 要求者によるEd25519デジタル署名 |

### 6.28 ANCHOR_CHAIN_RESULT

`ANCHOR_CHAIN_QUERY`に対するKeeperの応答で、`DELIVERY_RECEIPT`の`response`フィールドに載せて返されます。`anchors`配列は窓内の保管済み`CLAIM_ANCHOR`レコードを**そのまま**——各レコード自身の端末署名を含めて——`sequence_number`昇順で運びます。したがって返される各アンカーは自己認証的です。Keeperの証言（受領証の署名が担う）に依拠するのは**完全性**です：これらが窓内に当該端末についてKeeperが保持するレコードのすべてであること、および返された`session_start`と窓の開始との間に別の`SESSION_START`が存在しないこと。フィールドの完全定義は[`schemas/anchor_chain_result.json`](../../schemas/anchor_chain_result.json)を参照してください。

シーケンス番号は端末ごとに厳密に単調増加であるため（RFC-0002 [Section 2.2](RFC-0002_jp.md#22-リプレイアタック)）、要求者は窓内の完全性を自力で検証できます：返された並びの中の`sequence_number`の欠番は、窓の外の何かを参照することなく、記録の穴を示します。査定がより深い検証を要する場合、Refereeは窓を広げてチェーンの連結を自ら再検証してよいです（MAY）。プロトコルはこの深い検証を意図的に要求しません：当事者と共謀するKeeperはヘッダレベルの再検証も無効化でき、その敵はKeeperの外部アンカリング層（[Section 6.1](#61-claim_anchor)完全性モデル）が受け持ちます——一方、受領証署名の下での虚偽の完全性証言は、それ自体がKeeperの不正行為の否認不能な証拠となります。

**統べるSESSION_START。** `session_start`は、タイムスタンプが`range.start`以前で最新の`action_type: SESSION_START`を持つ保管アンカーであり、窓の外にある場合もそのまま返され、切り詰めによって省略されることはありません。これが窓を統べるNorm宣言を特定します（[Section 9.3](#93-端末のnorm宣言)）。`null`の場合、当該セッションを統べる宣言は存在せず、査定はStandard Normにフォールバックします。

**切り詰め。** Keeperは返すアンカー数を実装定義の上限で切り詰めてよく（MAY）、その場合`truncated: true`を設定します。`count`は窓内の正確な総数を維持しなければなりません（MUST）。要求者は窓を狭めて再照会することで残りを取得できます（MAY）。

| フィールド | 型 | 説明 |
|---|---|---|
| `type` | string | `"ANCHOR_CHAIN_RESULT"` |
| `incident_id` | string | 事案識別子（クエリからエコー） |
| `target_terminal_id` | string | アンカーチェーンが報告される端末のTerminal ID（クエリからエコー） |
| `count` | integer | 窓内に保持される当該端末のアンカー総数。`anchors`が切り詰められていても正確 |
| `truncated` | boolean | 実装定義の上限により`anchors`が`count`より少ない場合にtrue |
| `anchors` | array | 窓内の保管済み`CLAIM_ANCHOR`レコード。`sequence_number`昇順・保管されたままの形 |
| `session_start` | object\|null | 統べる`SESSION_START`アンカーそのもの。`range.start`以前に存在しない場合は`null` |
| `timestamp` | string | 本結果の発行時刻（ISO 8601） |

---

## 7. 過失寄与度の算出

`CONTRIBUTION_RESULT`における`actor_fault`・`claimant_fault`・`external_factor`は、Refereeによる総合判断の結果です。これらの数値は、規範への準拠状況、文脈的な因果関係の分析、および外部要因の重み付けを総合したものであり、規範逸脱度の機械的なスコアでも、因果責任の確定でもありません。最終的な因果・法的責任の判断は、各法域の司法および保険制度に委ねられます。

RefereeはKeeperによる各当事者の証拠照合結果に基づいて`fault`を算出します。以下は最低限の参照ロジックです。実装はこのロジックを拡張してもよく（MAY）、文脈的な因果分析に基づく調整も含まれます。参照値からの逸脱根拠は`CONTRIBUTION_RESULT`の詳細レポートに記載しなければなりません。この一般的な拡張の許容は`actor_fault`と`claimant_fault`の配分を調整してもよい（MAY）ものですが、下記の外部要因採否判定プロセスを経ずに非ゼロの`external_factor`を持ち込むために用いてはなりません（MUST NOT、STD-035）。

### 照合結果テーブル

| Actor照合 | Claimant照合 | `external_factor_claim` | `actor_fault` | `claimant_fault` | `external_factor` | `confidence` |
|---|---|---|---|---|---|---|
| 成功 | 成功 | 採用なし | 0.5 | 0.5 | 0.0 | HIGH |
| 成功 | 成功 | Refereeが採用 | 0.3 | 0.3 | 0.4 | HIGH |
| 失敗 | 成功 | - | 0.8 | 0.2 | 0.0 | MEDIUM |
| 成功 | 失敗 | - | 0.2 | 0.8 | 0.0 | MEDIUM |
| 失敗 | 失敗 | - | 0.5 | 0.5 | 0.0 | LOW |

**照合成功・成功（外部要因なし）のベースラインについて：** 両者が照合に成功した場合、参照ベースラインは 0.5 / 0.5 / 0.0 です。これは規範上の差異がないことを示すものであり、因果的に責任が均等であることを意味しません。Refereeは文脈的な因果分析に基づいてこのベースラインから逸脱してもよく（MAY）、その根拠を`CONTRIBUTION_RESULT`の詳細レポートに記載しなければなりません。因果判断は管轄司法機関に委ねられます。

**fault値の解釈について：** fault値は宣言されたNormに対する参照シェアであり、`technical_violation`・`evidence_sufficiency`・詳細レポートと併せてはじめて意味を持ちます。特に、`technical_violation`を伴わない 0.5 / 0.5 / 0.0 は「双方に規範逸脱が検出されなかった」——宣言されたNormから誰も逸脱しないままインシデントが発生した——ことを意味し、双方有責の認定ではありません。こうした無過失という結論の実体的な表現は`assessment.detailed_report`が担い、Refereeはそこに双方が逸脱していないことを記録します。fault値をユーザーに提示する実装は、`technical_violation`の有無および`assessment_status`と併せて提示しなければなりません（MUST）。この解釈規則が拘束するのは`CONTRIBUTION_RESULT`を処理・表示するプロトコル準拠実装です。裁判所や保険会社といった外部の読み手を拘束するものではなく、またできません。それらによる査定結果の解釈はプロトコルの範囲外です（[Section 11](#11-免責事項)参照）。

**入金状況はfaultの入力ではない：** 当事者が査定手数料（`FEE_DEPOSIT`）を入金したか否かは、fault値に一切影響しません。fault値が測定するのは事案そのものにおける宣言Normからの逸脱であり、査定費用の負担は別個の事実です。Refereeは各当事者の入金状況を`assessment.fee_compliance`で開示しなければならず（MUST、STD-026）、これを`actor_fault`・`claimant_fault`・`external_factor`に算入してはならず、未払いを`technical_violation`に列挙してもなりません（MUST NOT、STD-010）。生のまま開示することで下流の解釈可能性が保たれます。参照者は未払いという事実を各自の文脈（保険料の算定、非協力の司法的評価など）で重み付けできますが、支払いペナルティが混入したfault値は事後に分解できません。支払いフローはRFC-0002 Section 1.2.1を参照してください。

**参加状況はfaultの入力ではない：** Actorに到達できたか・どのように到達したか（`actor_participation`）は、fault値に一切影響しません。欠席査定はアンカー済み証拠に基づいて進行します。欠席当事者は証拠提出・外部要因の主張・不服申立の機会を失いますが、これらは証拠から流れる帰結であってペナルティではありません。Refereeは通知結果と配達試行記録を開示しなければならず（MUST、STD-030）、これをfault値に算入したり、無応答を`technical_violation`に列挙したりしてはなりません（MUST NOT）。これにより戦術的な不達はどちらの方向にも報われません：Claimantは相手が到達不能でもfault上の利得を得られず（結果には欠席ラベルが付く）、Actorは到達不能を装っても得をしません（アンカー済み証拠の記録はどちらにせよ残る）。

**外部要因の採否判定：** `external_factor_claim`は申告数をカウントするのではなく、Refereeが採否を判定します。Refereeは各claimをその`supporting_evidence_refs`（[Section 6.10](#610-evidence_submission)参照）に照らして評価しなければなりません（MUST）。参照先の`CLAIM_ANCHOR`レコードは提出者のKeeperで検証可能であり、かつその内容が主張された外部要因を裏付けるものでなければなりません。Refereeは各claimの採用・棄却を明示的に判定し、その根拠を`assessment.detailed_report`に記録しなければなりません（MUST、STD-024）。検証可能な裏付け参照を1件も持たないclaimは棄却しなければなりません（MUST、STD-023）。照合が失敗した当事者のclaimは評価せず棄却します。照合失敗を含む事案では`external_factor`は常に0.0とします。この採否判定プロセスを通じて1件以上のclaimが採用されない限り、Refereeは非ゼロの`external_factor`を割り当ててはなりません（MUST NOT）——本セクション前半の一般的な逸脱の許容は`actor_fault`・`claimant_fault`の配分に適用されるものであり、採用されたclaimなしに非ゼロの`external_factor`を作り出すために用いてはなりません（STD-035）。

外部要因を主張する当事者の数は結果に影響しません——外部要因の真実性は加算的なものではないためです。1件以上のclaimが採用された場合、参照の出発点は 0.3 / 0.3 / 0.4 です。最終的な`external_factor`の重みはRefereeの文書化された因果分析によって決定されます（[Section 9.5](#95-refereeの開示義務)参照）。出発点は参照値であり、上限でも下限でもありません。

**利害一致に関する注記：** 採用された外部要因は両当事者のfaultをともに減少させるため、外部要因は査定の中でActorとClaimantの利害が一致する唯一の軸です——どちらの当事者にも相手のclaimを争う動機がありません。査定の他の部分を自己検証的にしている敵対的構造がここには存在せず、Refereeの精査が唯一のチェックとなります。このため外部要因の採否判定には上記の記録義務が課され、さらに各Refereeの外部要因分布は[Section 9.5](#95-refereeの開示義務)で義務付けられる定期統計要約に含まれます。これにより「外に原因を求めがちな」系統的傾向が外部から観測可能になります。

**照合成功の条件（すべてを満たす必要がある）：**
- RefereeがRFC 8785に従って`payload`から独立に計算したSHA-256がKeeperに保管されているハッシュと一致する。`verification_info.stored_hash`は照合用の補助フィールドであり、計算値と一致しない場合はKeeper照合結果に関わらず`CONTRIBUTION_RESULT.assessment.technical_violation`に記録される。
- アンカリングレコードのタイムスタンプが要求された証拠ウィンドウ内に収まる
- 提出された陳述が証拠ペイロードと矛盾しない
- 適用されるLocal Normsに対する違反が検出されない

`actor_fault + claimant_fault + external_factor`は必ず`1.0`でなければなりません。

---

## 8. 人間関与性証明

RACKPは、当事者間の事案とは独立して、データ成果物への人間関与度の申告と照合のための専用フローを提供します。

来歴スコア（Provenance Score）は、申告されたプロセスデータとKeeperのアンカリング記録との整合性を示す技術的指標です。人間関与の物理的な証明ではなく、申告の信憑性の評価として解釈されなければなりません（MUST）。

### 8.1 フロー

このフローではActorは存在しません。Claimantが単独でRefereeに特定の成果物に対する査定を依頼します。単独申立者であるClaimantは期待預託額として`fee.amount`の全額を負担し（STD-029）、`fee_compliance`が適用される場面ではActor役割は`NOT_REQUIRED`として記録されます。

```
Claimant --[ASSESSMENT_REQUEST（Actor不在）]----> Referee
Referee --[EVIDENCE_QUERY_REQUEST]----------------> Claimant
Claimant  --[EVIDENCE_SUBMISSION]-------------------> Referee
Referee --[VERIFICATION_QUERY]--------------------> Keeper
Keeper    --[VERIFICATION_RESULT]-------------------> Referee
Referee --[ANCHOR_CHAIN_QUERY]--------------------> Keeper
Keeper    --[ANCHOR_CHAIN_RESULT]-------------------> Referee
Referee --[POH_CERTIFICATE]-----------------------> Claimant
```

発行された証明書は成果物に添付することで、下流の利用者（AI学習パイプライン、コンテンツプラットフォームなど）が参照できます。

### 8.2 証拠の根拠

Refereeは最終成果物だけでなく、**生成プロセス全体を通じてClaimantのデバイスが継続的にアンカリングしたデータ**を根拠として人間関与度を評価します。

- **デジタル制作：** Claimantアプリケーションが取得するキーストロークログ・操作タイムスタンプ・行動メタデータ
- **アナログ制作：** Claimantデバイスが物理的な制作プロセス（手書き・作画など）を継続的に記録した映像または測定データ。Keeperへのアンカリングにより連続性が保証される

継続的なアンカリングにより、最終成果物だけを偽造してもハッシュチェーンと整合しません。アンカーシーケンスに欠落や不整合がある場合、`provenance_score`は低下します。この評価の基礎となるアンカー密度と連続性は、要求された`anchor_range`について`ANCHOR_CHAIN_QUERY`（[Section 6.27](#627-anchor_chain_query)）でKeeperから取得します。

**PoHIが証明するもの——そして証明しないもの。** アンカーチェーンが証明するのは、提出された過程記録が申告された制作期間と同時的であり、以後改ざんされていないことです。記録された行動が人間によるものであることは証明せず、知的な創作起源も証明できません：人間がAI生成出力を転記すれば、正真正銘の人間の過程記録が生成されます（RFC-0002 Section 3「行動偽装」参照）。したがって`POH_CERTIFICATE`は**記録された制作過程への人間の関与**の証明です——合成コンテンツを人間製と偽るには、嘘を事前に・リアルタイムで・全アンカーモダリティにわたり整合的に演じなければならなくする、コスト引き上げの機構であって、人間性の生体証明ではありません。`confidence_level`は評価した証拠モダリティの幅と相互独立性を反映すべきです（SHOULD。例：キーストロークログ単独と、相互に裏付け合う入力・画面・センサー記録との違い）。特定の証明文脈でどの証拠クラスを要求するかはNorm Profileの領域です。

プロセスデータの種類・量・質のうちどの程度が人間関与の申告として十分とみなされるかは、RACKPの管轄外です。Refereeは適用されるNormsが定める基準に従って判定します。

### 8.3 活用例

- **コンテンツ来歴証明：** 成果物の生成プロセスにおける人間の関与を、改ざん不能な形で証明します。これは事後的な出所証明の仕組みであり、リアルタイムのディープフェイク検知ではありません。プラットフォーム・学習パイプライン・司法手続き等の下流の利用者は`POH_CERTIFICATE`を参照することで、人間由来コンテンツと合成メディアを識別できます。ライブストリームのリアルタイム検証は現バージョンの対象外です（RFC-0002 第3章 参照）。
- **モデル崩壊の防止：** AI学習パイプラインが`provenance_score`を参照して人間由来データを優先的に選別することで、AI生成コンテンツのみによる学習が引き起こす精度劣化を防ぎます。

### 8.4 POH_CERTIFICATE

RefereeはPoHI査定の完了時に`POH_CERTIFICATE`を発行します。フィールドの完全定義は`schemas/poh_certificate.json`を参照してください。

`POH_CERTIFICATE`の発行時、Refereeは`action_type: POH_CERT_ISSUED`（証明書の`cert_id`を含む）の`CLAIM_ANCHOR`を自身のKeeperへ送信しなければならない（MUST）——`CONTRIBUTION_RESULT`が要求する`ASSESSMENT_ISSUED`アンカーのPoHI相当物である。このアンカーがライセンス料の照合根拠（RFC-0002 §1.3）であり、Keeperはこれから`poh_cert_count`（Section 6.21）を導出する。これは`assessment_count`とは別に集計される：PoHI証明書はインシデント査定ではないため、`assessment_count`を加算してはならず（MUST NOT）、インシデント査定の評判メトリクス（`appeal_rate`・`named_as_actor_rate`等）の分母に入れてはならない。有料PoHI査定のエスクロー精算は標準フロー同様に`INCIDENT_NOTICE (ASSESSMENT_COMPLETE)`が駆動する。`POH_CERT_ISSUED`アンカーは集計とライセンスのためのものであり、エスクロータイマーには関与しない。

証明書には、発行した実装が準拠する本仕様のバージョンを`rackp_version`として記録します。理由は[Section 6.14](#614-contribution_result)と同じで、フィールドの意味論は改訂されうる一方、`issue_date`から復元できるのは「仕様が何と書いていたか」であって「発行者が何を採用していたか」ではないためです。

証明書には`norms_used`を記録します。適用した各Normプロファイルについて、その`profile_id`と`applied_document_hash`——Refereeが取得した文書のRFC 8785（JCS）正規形のSHA-256——です。[Section 4.1](#41-refereer)はRefereeに対し、査定の根拠としたLocal Normsの開示を要求しており、PoHIにおいてはプロファイルが測定の定義そのものを担っている（[Section 8.2](#82-証拠の根拠)）ため、これなしには比率を解釈できません。集合全体に対する単一のダイジェストではなくプロファイルごとに1つとするのは、他の発行者の文書が失われていても、まだ取得できるプロファイルは検証できるようにするためです。`profile_version`は記録しません。ハッシュが文書を確定させ、版はその確定された文書の中にあるからです。

対象がセッション開始時に`norm_document_hash`を宣言していた場合（[Section 9.3](#93-端末のnorm宣言)）、Refereeはそれを`declared_document_hash`としても記録しなければなりません（MUST）。両者が異なる場合、宣言から査定までの間に文書が差し替えられたことを意味します。Refereeは両方を記録するだけで結論を下しません。`norm_jurisdiction_mismatch`（[Section 9.5](#95-refereeの開示義務)）とまったく同じ扱いです。その差異にどう対応するかは、証明書を読む当事者に委ねられます。控訴による再査定はそのラウンドで適用した文書を記録するため、1つのインシデントについて2枚の証明書が異なるハッシュを持つことがありえます。それは正確な記録であって、辻褄を合わせるべき不整合ではありません。

証明書には、対象ターミナル・評価対象のアンカー期間・来歴比率（`human_ratio`・`ai_ratio`・`confidence_level`）が記録されます。また、対象のアンカリング記録を保持する`keeper`（`keeper_id`・`keeper_public_key`、および任意の`keeper_endpoint`）も記録され、第三者がKeeperに直接問い合わせてアンカーチェーンを独立検証できるようになっています。証明書には発行Refereeの署名と独立検証用の`cert_url`が付与されます。

Keeperのエンドポイントは運営者よりもドメインよりも長生きせず、そのいずれかが終われば`keeper_endpoint`は何も解決しません。Keeperの鍵はそれ以外には稼働中のエンドポイント（STD-034）からしか得られないため、まさにそれが必要になる時点——アンカーチェーンのアーカイブエクスポート（RFC-0002 Section 3）の署名を検証する時点——で自己申告値に劣化します。発行時に鍵を記録しておけば、証明書自身が信頼の根を運び、そのエクスポートのミラーがどれであっても検証が閉じます。したがってRefereeはKeeperの鍵を取得しなければならず（MUST）、それなしに証明書を発行してはなりません（MUST NOT）：鍵を公開しないKeeperに対しては証明を発行できません。発行しても、誰も後から検証できないチェーンを証明したことになるからです。値は証明書発行時点で有効だった鍵です。以後に鍵をローテーションするKeeperは、その承継をこの鍵から検証可能にする責任を負います。

**`provenance`は分割ではありません。** `CONTRIBUTION_RESULT`は網羅的な全体を分割し——Actorの出力は人間主導かAI生成かのいずれかである——そこでは`human_ratio + ai_ratio = 1.0`が成立します。PoHIにこの不変条件はなく、実装は一方の比率を他方の補数として算出してはなりません（MUST NOT）。プロセス証拠が区別するのは、どの入力経路から入ってきたかであって、外部から取り込まれた内容の出所は記録に現れません。引用・同一著者による以前の草稿・モデル出力は、記録の上では区別がつきません。したがって`ai_ratio`は積極的に証拠づけられたAI関与のみを表し、`1 - human_ratio - ai_ratio`が帰属未定の残余であり、`ai_ratio: 0.0`は「AI関与が証拠づけられなかった」ことを意味します——AI関与がなかったことではありません。証明書の提示もこの制約に従います。問題になるのは緩い方向への誤読です：残余が大きい成果物がそれゆえAI製であるわけではなく、`ai_ratio`が0.0の成果物がそれゆえAIフリーであるわけでもありません。

`anchor_range`はリクエスト元のアプリケーションが指定します。これにより、ターミナル全体の履歴ではなく、特定のファイル保存・セッション・プロジェクト単位でスコープを絞って証明を取得できます。

**C2PAとの相互運用性**

`cert_url`はC2PA（Coalition for Content Provenance and Authenticity）マニフェストのアサーションから参照できる設計になっています。C2PAはツール・環境の来歴（何のソフトウェアで・どのデバイスで・いつ作成されたか）を証明します。RACKPは人間関与率（どの程度人間が制作プロセスを主導したか）を証明します。両者は補完関係にあり、C2PAマニフェストと`POH_CERTIFICATE`を組み合わせることで、単独では得られない強力な来歴証明が実現します。

---

## 9. Local Normsフレームワーク

Local NormsはRefereeが逸脱度を測定する際の技術規範です。RACKPはLocal Normsの内容を定義しません。参照方法の形式のみを定義します。

### 9.1 ガバナンス

- **業界規範：** 関連する業界コミュニティが定義・管理します。RACKPはその内容に関与しません。
- **司法管轄規範：** 内容に対する権威は各法域の司法当局に完全に帰属します。こうした規範はRACKPがホスト・登録するのではなく、そのNormプロファイル内の `issuer` URL（§9.2）を通じて参照されます。内容の維持・更新はその当局の裁量にのみ委ねられます。RACKPはいかなる司法管轄Normプロファイルも登録も推薦もしません。
- **開発者による規範：** いかなる主体（Actor・Claimant・ツールを開発する個々の開発者を含む）も、自身が管理する名前空間（逆ドメイン記法。§9.2参照）でNormプロファイルを作成・公開できます（MAY）。Normの権威はその名前空間の所有から導かれるため、定義にRACKPの許可は不要です。RACKPはそのようなプロファイルをレビューも推薦もしません。

この設計により、RACKPはいかなる規範の内容に対しても責任を負わず、各規範の権威はその発行機関に委ねられます。

**オープンライセンス要件：**
RACKP準拠の査定フローで使用されるすべてのNormプロファイルは、参照・再配布・改変を無制限に許可するライセンス（例：`CC-BY-4.0`、`CC0-1.0`、`Apache-2.0`）の下で公開されなければなりません（MUST）。適格な`license`宣言を持たないNormプロファイルは、RACKP準拠の査定フローで使用してはなりません（MUST NOT）。この要件により、RACKPのNorm参照機能は普遍的にアクセス可能であり続け、いかなるNormプロファイルに対する知的財産権の主張によっても制限されないことが保証されます。

**Standard Normへの準拠義務：**
RACKP準拠を名乗る実装（端末・Keeper・Referee）はStandard Normに準拠しなければなりません（MUST）。業界規範・司法管轄規範・開発者による規範はStandard Normに追加する形で定義・宣言されます。Standard Normの個別規範を無効化・上書きすることはできません（MUST NOT）。RACKPはStandard Normの内容のみに責任を持ちます。その上に積み重ねられる規範の内容はその発行機関の責任です。

### 9.2 Normプロファイルスキーマ

各Local Norm権威機関は、以下の構造に準拠したNormプロファイルを公開します：

| フィールド | 型 | 説明 |
|---|---|---|
| `profile_id` | string | 一意識別子。逆ドメイン記法でなければならない（MUST）（例：`jp.go.mlit.automotive.v1`、`rackp.standard.v1`）。ドメイン所有者がその名前空間の権威を持つ。一度発行されたプロファイルIDの権威帰属は発行時点のドメイン所有者にある |
| `jurisdiction_code` | string | ISO 3166-1 alpha-2（例：`JP`、`EU`） |
| `domain` | string | 適用分野：`automotive`、`medical`、`financial`、`general` |
| `profile_version` | string | セマンティックバージョン |
| `effective_date` | string | ISO 8601日付 |
| `expiry_date` | string | ISO 8601日付（任意） |
| `issuer.name` | string | 発行機関名 |
| `issuer.url` | string | 発行機関URL |
| `license` | string | SPDXライセンス識別子（例：`CC-BY-4.0`、`CC0-1.0`、`Apache-2.0`）。参照・再配布・改変を無制限に許可するライセンスでなければならない（MUST）。必須。適格なライセンスを持たないNormプロファイルはRACKP準拠の査定フローで使用してはならない（MUST NOT）。 |
| `source_regulations` | array | 参照する法令・規制のリスト |
| `norms` | array | 個別の規範エントリ（下記参照） |

`norms`の各エントリ：

| フィールド | 型 | 説明 |
|---|---|---|
| `norm_id` | string | 一意識別子（例：`JP-AUTO-001`） |
| `name` | string | 短い名称 |
| `description` | string | 詳細な説明 |
| `severity` | string | `CRITICAL`、`HIGH`、`MEDIUM`、`LOW`のいずれか |
| `applies_to` | array | `"ACTOR"`、`"CLAIMANT"`、`"REFEREE"`、`"KEEPER"` のうち1つ以上 |

### 9.3 端末のNorm宣言

ActorおよびClaimantは、セッション開始時に適用するNormプロファイルをKeeperへ宣言します。宣言は`action_type: SESSION_START`を含む`CLAIM_ANCHOR`として送信します。通常のアンカリングにNorm情報を含める必要はありません。

**`SESSION_START`の二重の役割：**
`SESSION_START`はnorm宣言であると同時に、アンカーチェーンのセッション境界を示します。STD-019の申立期限算定において、複数セッションにわたる継続的行為の場合は、一連の最終セッションの最後の`CLAIM_ANCHOR`タイムスタンプが客観的起算点として使用されます。対応する`SESSION_STOP`は存在せず、そのセッション内の最後の`CLAIM_ANCHOR`が暗黙的なセッション終端となります。

**Norm取得元URLの記録：**
`action_type: SESSION_START`を含む`CLAIM_ANCHOR`には`norm_profiles`配列を含めなければなりません（MUST）。各要素に`norm_profile_id`と`norm_fetch_url`を含め、1件以上必須です。KeeperはそれぞれのURLを`terminal_id`・`norm_profile_id`・タイムスタンプと紐付けて保管しなければなりません（MUST）。これにより、悪意あるURLからNormを取得したActorまたはClaimantを事後的に追跡・可視化できます。RACKPはNorm取得元URLを制限しません。記録と開示のみを行います。

各要素は`norm_document_hash`——`norm_fetch_url`から取得した文書のRFC 8785（JCS）正規形のSHA-256——を追加で持つことができます（MAY）。これを記録した端末は、行動する**前に**どの版のnormに基づくかを固定したことになり、査定時点の文書内容によって後から読み替えられることがなくなります。もしその間に文書が差し替えられた場合、差異が可視になります。Keeperはこの内容をURLと併せて保管します。
記録義務を実現するための項目ですが、検証義務ではないため、必須項目ではありません。

**セッション単位のNormロック：**
Normはセッション開始時点でロックされ、セッション中は変更されません。セッションの定義は実装に委ねられます（車両であれば1トリップ、サービスであれば起動〜シャットダウンなど）。セッション開始のたびに、端末は適用するNormプロファイルを宣言し、`norm_fetch_url`から文書を取得します。改訂は別の`profile_id`・別の`norm_fetch_url`を指定することで反映します。

**Refereeの使用義務：**
RefereeはKeeperを照会し、インシデントが発生したセッションの開始時に宣言されたNormプロファイルを使用しなければなりません（MUST）。照会の手段は`ANCHOR_CHAIN_QUERY`（[Section 6.27](#627-anchor_chain_query)）です：結果に添えられる統べる`SESSION_START`が宣言を運び、宣言端末自身の署名により自己認証されます。宣言済みNormと異なるNormを適用した場合、その根拠を`CONTRIBUTION_RESULT`の`norms_used`に明示しなければなりません（MUST）。

**未宣言の場合：**
セッション開始アンカーにNorm宣言が含まれない端末にはデフォルトのStandard Normが適用されます。Standard NormはRACKPが参照するベースラインプロファイルとして別途定義されます。

### 9.4 Normの設計上の注意

このセクションはNorm策定者向けのガイダンスです。RACKPはこれらのガイドラインを技術的に強制しません。プロトコルの完全性と広範な適用可能性を保つための設計上の推奨事項です。

**証拠フィールドのスコープ：**
Normの策定者は、`EVIDENCE_QUERY_REQUEST`の`required_fields`に指定するフィールドを、幅広いterminal実装で取得可能なものに限定することを推奨します（SHOULD）。特定の実装に固有のフィールドを要求すると、有効な証拠ソースを排除し、参加可能なterminalを実質的に限定するリスクがあります。

**改訂と同一性：**
公開済みのNormプロファイルはその場で編集すべきではありません（SHOULD NOT）。normが要求する内容や値の算出方法が変わる改訂は、新しい`profile_id`と新しい`norm_fetch_url`のもとで公開し、以前の文書はそのまま取得可能に残すことを推奨します（SHOULD）。`profile_version`だけでは両者を区別できません——識別子とURLが改訂をまたいで不変であれば、RACKPが保持する記録はすべて同一になるからです。これは検査ではなく慣行です。RACKPは自らが管理しない名前空間の発行者を拘束できません。だからこそ査定は、名前に依存するのではなく、実際に適用した文書のハッシュを記録します。

**保管：**
Norm策定機関は、そのNormのもとで発行された証明が検証されうる期間、公開した各改訂版を取得可能に保つことを推奨します（SHOULD）。記録されたハッシュは、文書が査定時に適用されたものと異なることを検出しますが、元の文書を供給はしません。これを約束できない発行者は、その旨を明示することを推奨します（SHOULD）。宣言するプロファイルを選ぶ当事者が、それを考慮できるようにするためです。

### 9.5 Refereeの開示義務

Refereeはすべての`CONTRIBUTION_RESULT`に`norms_used`フィールドを含め、算定の根拠として使用した各Normプロファイルを識別できる情報を記録しなければなりません（MUST）。異なるNormプロファイルを適用した場合、算定結果が異なることがありますが、これは想定内の設計です。「なぜ結果が異なるか」を説明することがRACKPの責任であり、「どの規範を適用するか」を宣言することはActorおよびClaimantの責任、また「規範の妥当性」については規範作成を行った関連団体、および司法機関の責任です。

Refereeは、真正な完全性・プロトコル違反を検知した場合、`technical_violation`に記録しなければなりません（MUST）。`technical_violation`を入金未了やActor不参加のために使ってはならず（MUST NOT）、それらは代わりに`fee_compliance`・`actor_participation`で開示します（[Section 7](#7-過失寄与度の算出)）。

RefereeはActor,Claimantが宣言したNormプロファイルの`jurisdiction_code`および`domain`と、事案の実態（発生地域・分野）を照合しなければなりません（MUST）。Actor,Claimantによって宣言されたNormプロファイルの管轄・分野と事案の実態との間に乖離が認められる場合、その旨を`CONTRIBUTION_RESULT`の`assessment.norm_jurisdiction_mismatch`フィールドに記載しなければなりません（MUST）。この記録にはReferee自身が事案の実態に照らして選択したであろうNormプロファイルとの差異の説明を含めることが推奨されます（SHOULD）。これはNorm選択の妥当性を事後的に検証するための材料であり、査定を無効にするものではありません。Refereeは宣言されたNormを上書きしません。記録と開示のみを行います。

Refereeが照合結果テーブルの参照値から逸脱した場合（文脈的な因果分析に基づく調整を含む）、その根拠を`assessment.detailed_report`に記載しなければなりません（MUST）。記載内容は、規範準拠状況・因果文脈・外部要因のどの要素がどのように重み付けに影響したかを説明することが推奨されます（SHOULD）。Refereeごとにこれらの重み付けが異なることは想定内であり、設計上の特性です。合理性と説得力の評価は市場評価・相互査定に委ねられます。

`CONTRIBUTION_RESULT`は人間が読んで理解できる形式で記述されなければなりません（MUST）。ただし「理解できる」の基準はRACKPが定義しません。報告書の品質はNormsおよび市場評価・評定によって担保されます。C/AがRefereeの報告書に疑義を持つ場合、別のRefereeへの再査定依頼が適切な手段です。RefereeがCONTRIBUTION_RESULTに対する個別照会に随時応答する仕組みは設けません。

Refereeは一定期間ごとに自己の算定実績の統計要約をKeeperへアンカリングしなければなりません（MUST）。このアンカリングには、対象期間・件数・適用Norm別の件数分布・`assessment_status`の内訳・`external_factor`の結果分布（外部要因claimを採用した査定の割合、および採用時の`external_factor`の平均値。STD-025）を含むハッシュを含めます。外部要因分布を含めるのは、採用された外部要因が両当事者を満足させるためです。外部への過剰な原因帰属は上訴を生まず、上訴ベースの統計には現れません。この分布により、Refereeの「外に原因を求めがちな」系統的傾向が外部から観測可能になります。統計要約の内容の真偽はKeeperが検証できませんが、改ざん（ログとの不整合）はKeeperが検知できます。この開示義務は、Refereeのシステミックな偏向を外部の観察者（Norm整備者・規制機関・研究者等）が検知するための材料として機能することを意図しています。RACKPはこの統計を自ら集計・評価しません。外圧の根拠となる材料を整備することがRACKPの役割であり、評価と判断は外部に委ねます。

---

## 10. 凍結宣言

本RFC-0001はRACKプロトコルの**コアセマンティクス層**を定義する文書です。以下に列挙するセクションは、本文書のバージョン確定後、後続のRFCによる改訂を行わないと宣言します。コアセマンティクス層への変更が必要な場合は、新しいメジャーバージョンのRFCとして別途策定されます。

**凍結対象（本文書に収録）：**
- 役割定義（Section 4：Referee・Actor・Claimant・Keeper）
- プロトコルフロー（Section 5）
- メッセージ型の名称・目的・必須フィールド（Section 6）
- 過失寄与度の算出ロジック（Section 7）
- Local Normsフレームワークの構造（Section 9）

**凍結対象外：**

RFC-0001本文内であっても以下は凍結対象外です：
- 誤字・脱字・文言の明確化（セマンティクスを変えない範囲での編集）
- 附属文書（DESIGN_RATIONALE等）の加筆
- 例示・注記・図の追加

また以下はRFC-0002に収録されており、実装の成熟やエコシステムの変化に応じて改訂されます：
- 暗号アルゴリズムの実装詳細
- 支払いフロー・ライセンス料体系
- セキュリティ上の考慮事項
- 既知のリスクと限界

**コアセマンティクスへの変更提案：**
凍結後にコアセマンティクスの変更が必要と判断される場合、変更提案はGitHub Issueとして公開され、議論と影響評価の後に**新しいメジャーバージョンのRFC**として策定されます。後方互換性のない変更は必ず新バージョンとして分離されます。既存のRFC-0001実装は引き続き有効であり、新バージョンへの移行は各実装者の判断に委ねられます。

**凍結の実施時期：**
凍結は公開後のコミュニティフィードバック期間を経て行います。現バージョンはドラフトです。フィードバック受付期間および凍結確定の告知はリポジトリのREADMEおよびIssueにて通知します。

---

## 11. 免責事項

本プロトコルはAIシステムおよびデータ成果物間の技術的な算定支援と証拠完全性の担保を目的として設計されています。算定結果は賠償額や刑事責任を決定するものではありません。

Refereeが算出する寄与度評価は、Local Normsへの適合性の技術的測定値です。法的判決、道徳的評決、または司法手続きにおける事実認定ではありません。

最終的な法的・道徳的判断は、各国の司法制度および社会的合意に委ねられます。

---

*RACK Protocol RFC-0001 — ドラフト。フィードバックおよびコントリビューションを歓迎します。*
