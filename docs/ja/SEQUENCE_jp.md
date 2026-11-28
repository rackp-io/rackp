# RACKP（RACK-protocol）SEQUENCE_JP

> この文書は英語版 [SEQUENCE.md](../SEQUENCE.md) の参考訳です。作成者の母語である日本語で内容を把握しやすくするために提供しています。内容に差異がある場合は、正本である英語版が優先します。

## メインプロトコルフロー

```mermaid
%%{init: {"sequence": {"wrap": true}}}%%
sequenceDiagram
    autonumber
    title RACKP システムシーケンス図

    actor U as ユーザ
    participant C as Claimant
    participant A as Actor
    participant R as Referee
    participant Kr as Referee Keeper
    participant Kc as Claimant Keeper
    participant Ka as Actor Keeper

    Note over C, Ka: メッセージ配達（RFC-0001 §6）— AまたはC宛のメッセージは当該当事者のKeeper（Ka／Kc）に配達され、Keeperが自当事者のために保持する。以下のRから当事者への直接矢印はこの私書箱経路を表す。

    rect rgb(240, 240, 240)
    Note over C, Ka: フェーズ1 — 証拠アンカリング（通常運用）
    par 事案発生前の継続的アンカリング
        C->>Kc: CLAIM_ANCHOR（SESSION_STARTでセッション開始時にnorm_profile_idを宣言）
    and
        A->>Ka: CLAIM_ANCHOR（SESSION_STARTでセッション開始時にnorm_profile_idを宣言）
    and
        R->>Kr: CLAIM_ANCHOR（Refereeは全行動を自己Keeperに継続アンカリング）
    end
    Note right of Ka: ハッシュチェーンを継続構築。事案発生後のKeeper差し替えはアーキテクチャ上不可能。
    end

    rect rgb(255, 245, 230)
    Note over U, Ka: フェーズ2 — 事案検知とファイリング
    alt AIによる自動検知
        A->>C: 異常行動実行
        C->>C: 異常検知・報告書案作成
        C->>U: 異常通知・査定依頼の承認確認
        U->>C: 承認
    else ユーザによる手動申告
        A->>U: 事案発生
        U->>C: 申立・査定依頼
    end

    C->>R: ASSESSMENT_REQUEST（CがUUID v4でincident_idを生成）
    C->>Kc: FEE_DEPOSIT

    alt Actorが指名され、Kaエンドポイントが解決できた場合（actor_keeper_endpoint または Norm定義レジストリ）
        R->>Ka: ACTOR_NOTIFICATION（incident_summary、response_deadline）
        Note right of Ka: Kaの受領＝配達確認。response_deadlineは受領から24時間以上（STD-022）。
        Ka-->>A: ACTOR_NOTIFICATION（Kaが保持。プッシュまたはポーリングで中継）
        R->>Kr: CLAIM_ANCHOR（action_type: NAMED_AS_ACTOR）
        R->>Kc: REFEREE_PROFILE + INCIDENT_NOTICE（event_type: INCIDENT_OPEN、assessment_deadline_hours）
        A->>R: ACTOR_ACKNOWLEDGMENT（actor_keeper_endpoint宣言——正式な申告）
        A->>Ka: FEE_DEPOSIT
        R->>Ka: REFEREE_PROFILE + INCIDENT_NOTICE（event_type: INCIDENT_OPEN、assessment_deadline_hours）
        Note over Kc, Ka: KeeperはプロファイルからRefereeのpublic_keyをTOFU登録（RFC §6.19）——後段のFEE_CLAIM／FEE_RECEIPT署名検証に必須。INCIDENT_NOTICEはこの鍵で検証され、事案はこのreferee_idにバインドされる。
    else Actor不在（PoHIまたはActor不明）、またはKaエンドポイント解決不能
        R->>Kr: CLAIM_ANCHOR（action_type: NAMED_AS_ACTOR——Actorが指名されていた場合のみ）
        R->>Kc: REFEREE_PROFILE + INCIDENT_NOTICE（event_type: INCIDENT_OPEN、assessment_deadline_hours）
        Note right of R: Claimant単独査定として続行。Actorが指名されたが到達不能の場合、NAMED_AS_ACTORアンカーが指名の公開記録となる（公示送達の等価物）。
    end
    Note over Kc, Ka: 査定期限タイマー開始（STD-027/028）
    end

    rect rgb(230, 245, 255)
    Note over C, Ka: フェーズ3 — 証拠収集・検証
    R->>A: EVIDENCE_QUERY_REQUEST（target_period、required_fields、response_deadline）
    R->>C: EVIDENCE_QUERY_REQUEST

    alt Actorが証拠提出
        A->>R: EVIDENCE_SUBMISSION（payload、verification_info、任意でstatement）
    else Actorが明示的に拒否
        A->>R: EVIDENCE_REJECTION
        R->>Kr: CLAIM_ANCHOR（action_type: EVIDENCE_REJECTED）
    end

    alt Claimantが証拠提出
        C->>R: EVIDENCE_SUBMISSION
    else Claimantが明示的に拒否
        C->>R: EVIDENCE_REJECTION
        R->>Kr: CLAIM_ANCHOR（action_type: EVIDENCE_REJECTED）
    end

    Note right of R: RがpayloadのSHA-256を独立計算（RFC 8785）して照合
    R->>Ka: VERIFICATION_QUERY（Actorの証拠照合：target_hashes、timestamp_range）
    Ka->>R: VERIFICATION_RESULT
    R->>Kc: VERIFICATION_QUERY（Claimantの証拠照合：target_hashes、timestamp_range）
    Kc->>R: VERIFICATION_RESULT

    R->>Ka: ANCHOR_CHAIN_QUERY（対象期間——台帳開示、RFC §6.27）
    Ka->>R: ANCHOR_CHAIN_RESULT（anchors、count、統べるSESSION_START）
    R->>Kc: ANCHOR_CHAIN_QUERY
    Kc->>R: ANCHOR_CHAIN_RESULT
    Note right of R: 統べるSESSION_STARTが各当事者の宣言Norm Profileを特定（RFC §9.3）。evidence_sufficiencyの被覆度とギャップは台帳から算定——提出から隠したアンカーは開示されるギャップとして表面化する。

    R->>Ka: FEE_STATUS_QUERY（ActorのDeposit確認）
    Ka->>R: FEE_STATUS_RESULT（deposited、prior_assessment_count）
    R->>Kc: FEE_STATUS_QUERY（ClaimantのDeposit確認）
    Kc->>R: FEE_STATUS_RESULT

    R->>R: 過失寄与度・人間関与率の算定
    end

    rect rgb(230, 255, 230)
    Note over R, Ka: フェーズ4 — 算定結果
    alt 査定完了
        R->>A: CONTRIBUTION_RESULT（fault、provenance_score、evidence_sufficiency、cert_id）
        R->>C: CONTRIBUTION_RESULT
        R->>Kr: CLAIM_ANCHOR（action_type: ASSESSMENT_ISSUED）
        R->>Kc: INCIDENT_NOTICE（event_type: ASSESSMENT_COMPLETE、cert_id、additional_appeal_limit_datetime）
        R->>Ka: INCIDENT_NOTICE（event_type: ASSESSMENT_COMPLETE、cert_id、additional_appeal_limit_datetime）
        Note over Kc, Ka: Kc・KaでFEE_RELEASEタイマー開始
    else 両当事者がCONTRIBUTION_RESULT発行前に合意取下げ
        Note over A, C: 当事者間でプロトコル外での合意。両者の署名が必須。
        A->>R: ASSESSMENT_WITHDRAWAL（actor_signature + claimant_signature）
        Note right of R: 片方のみの申請は却下。査定は即時停止。
        R->>Kr: CLAIM_ANCHOR（action_type: WITHDRAWAL_ISSUED）
        R->>Kc: INCIDENT_NOTICE（event_type: ASSESSMENT_WITHDRAWN）
        R->>Ka: INCIDENT_NOTICE（event_type: ASSESSMENT_WITHDRAWN）
        Note over Kc, Ka: cancellation_fee → Referee。残額は預託者へ返還。
    else Refereeがassessment_deadline_hours以内に結果を発行しない
        Note over Kc, Ka: 査定期限タイマー満了。ASSESSMENT_COMPLETE未受領（STD-028）。
        C->>Kc: FEE_REFUND_CLAIM
        Kc->>C: FEE_REFUND_RESULT（ACCEPTED、全額返金、エスクロー EXPIRED）
        A->>Ka: FEE_REFUND_CLAIM
        Ka->>A: FEE_REFUND_RESULT（ACCEPTED、全額返金、エスクロー EXPIRED）
        Note over Kc, Ka: 遅延したCONTRIBUTION_RESULTは支払請求権を生まない。遅延FEE_CLAIMはESCROW_EXPIREDで拒否。
    end
    end

    rect rgb(255, 235, 235)
    Note over C, Ka: フェーズ5 — 不服申立（任意；MINIMUM_APPEAL_ROUNDS = 3）
    loop 上限回数以内かつadditional_appeal_limit_datetime前
        alt Actorが申立
            A->>R: ASSESSMENT_APPEAL（target_assessment_id、appeal_grounds）
        else Claimantが申立
            C->>R: ASSESSMENT_APPEAL
        end
        R->>Kr: CLAIM_ANCHOR（action_type: APPEAL_RECEIVED）
        R->>Kc: INCIDENT_NOTICE（event_type: APPEAL_RECEIVED）
        R->>Ka: INCIDENT_NOTICE（event_type: APPEAL_RECEIVED）
        Note over Kc, Ka: FEE_RELEASEタイマー一時停止

        alt 受理
            R->>Kr: CLAIM_ANCHOR（action_type: APPEAL_ACCEPTED）
            R->>Kc: INCIDENT_NOTICE（event_type: APPEAL_ACCEPTED）
            R->>Ka: INCIDENT_NOTICE（event_type: APPEAL_ACCEPTED）
            Note over Kc, Ka: FEE_RELEASEタイマーリセット。査定期限タイマー再始動（STD-028）。新ASSESSMENT_COMPLETE待ち。
            R->>R: 再査定
            R->>A: 更新されたCONTRIBUTION_RESULT
            R->>C: 更新されたCONTRIBUTION_RESULT
            R->>Kr: CLAIM_ANCHOR（action_type: ASSESSMENT_ISSUED）
            R->>Kc: INCIDENT_NOTICE（event_type: ASSESSMENT_COMPLETE、新additional_appeal_limit_datetime）
            R->>Ka: INCIDENT_NOTICE（event_type: ASSESSMENT_COMPLETE、新additional_appeal_limit_datetime）
            Note over Kc, Ka: FEE_RELEASEタイマー新規開始
        else 却下
            R->>Kr: CLAIM_ANCHOR（action_type: APPEAL_REJECTED）
            R->>Kc: INCIDENT_NOTICE（event_type: APPEAL_REJECTED）
            R->>Ka: INCIDENT_NOTICE（event_type: APPEAL_REJECTED）
            Note over Kc, Ka: FEE_RELEASEタイマー再開
            R->>A: 最終算定確定通知（元のCONTRIBUTION_RESULT確定）
            R->>C: 最終算定確定通知
        end
    end

    Note over Kc, Ka: 不服申立期限経過・有効な申立なし
    Kc->>R: FEE_RELEASE（Claimant預託分）
    Ka->>R: FEE_RELEASE（Actor預託分）
    R->>Kc: FEE_RECEIPT（支払い確認——エスクロー SETTLED）
    R->>Ka: FEE_RECEIPT（支払い確認——エスクロー SETTLED）
    R->>Kr: FEE_RECEIPT（写し——ASSESSMENT_ISSUEDで開いた受領義務を閉じる。unreceived_count計数の根拠、STD-032）
    Note over Kc, Ka: FEE_RECEIPTは支払い後に必須（RFC §6.24）。fee.model: FREE のRefereeは免除され、SETTLED遷移は発生しない。
    end

    C->>U: 結果詳細報告書・証明書送付
```

---

## Actor不達・無応答フロー

指名されたActorに到達できない場合、または到達したが応答がない場合、査定は欠席のまま進行し、その経緯は`actor_participation`で開示されます（STD-030）。配達試行は発生時点で記録されます——プロトコルにおける送達報告書の等価物です。

```mermaid
%%{init: {"sequence": {"wrap": true}}}%%
sequenceDiagram
    autonumber
    title Actor不達・無応答フロー

    participant C as Claimant
    participant A as Actor
    participant R as Referee
    participant R2 as Referee 2（Actorが選定）
    participant Kr as Referee Keeper
    participant Kc as Claimant Keeper
    participant Ka as Actor Keeper

    C->>R: ASSESSMENT_REQUEST（actor_id——actor_keeper_endpointは任意）
    C->>Kc: FEE_DEPOSIT
    R->>Kr: CLAIM_ANCHOR（action_type: NAMED_AS_ACTOR——配達不能時を含め常にアンカー）
    R->>Kc: REFEREE_PROFILE + INCIDENT_NOTICE（event_type: INCIDENT_OPEN）

    alt Kaエンドポイント解決（actor_keeper_endpoint または Norm定義レジストリ）
        loop 配達試行——各試行を記録：エンドポイント・出所・時刻・結果（STD-030）
            R->>Ka: ACTOR_NOTIFICATION
        end
        alt Kaが配達を受領したが、response_deadlineまでにACTOR_ACKNOWLEDGMENTなし
            Note right of Ka: 配達確認（受領応答）。期限は受領から24時間以上（STD-022）。
            Note right of R: actor_participation.status = NOTIFIED_NO_RESPONSE（出所も開示——Claimant提供エンドポイントはACKなしでは未検証）
        else どの配達試行も受領されず
            Note right of R: actor_participation.status = UNREACHABLE（delivery_confirmed: false）
        end
    else どの経路からもKaエンドポイントなし
        Note right of R: actor_participation.status = UNREACHABLE（endpoint_source: NONE）。NAMED_AS_ACTORアンカーが指名の公開記録（公示送達の等価物）。
    end

    Note over R: Claimant単独査定がアンカー済み証拠に基づいて進行
    R->>C: CONTRIBUTION_RESULT（actor_participation、actor_coverage: NONE/UNKNOWN、多くはPROVISIONAL）
    R->>Kr: CLAIM_ANCHOR（action_type: ASSESSMENT_ISSUED）
    R->>Kc: INCIDENT_NOTICE（event_type: ASSESSMENT_COMPLETE）
    Note over Kc: FEE_RELEASEタイマー進行。エスクローは標準フローどおり精算。

    Note over A: 後日——Actorが査定を知る（申立期限は徒過している可能性）
    A->>R2: 新しいincident_idによる新規事案として対抗査定を依頼（STD-020——起票したActorはClaimantとして申し立てて全額負担、元事案はprior_incident_idsで参照）
    Note over C, Ka: 両方の結果がKeeperの記録に残る。欠席ラベルと通知記録により、下流の参照者が各結果を重み付けできる。
```

---

## PoHI（人間関与証明）フロー

Actorが存在しない場合——例えばClaimantがデータ成果物の人間関与証明を求める場合——プロトコルはClaimant単独の簡略フローで実行されます。ASSESSMENT_REQUESTでactor_idを省略します。

```mermaid
%%{init: {"sequence": {"wrap": true}}}%%
sequenceDiagram
    autonumber
    title PoHIフロー（Actor不在）

    actor U as ユーザ
    participant C as Claimant
    participant R as Referee
    participant Kr as Referee Keeper
    participant Kc as Claimant Keeper

    C->>Kc: CLAIM_ANCHOR（成果物制作中の継続アンカリング）
    Note right of Kc: キーストロークログ・操作タイムスタンプ・行動メタデータを継続アンカリング

    U->>C: 成果物の来歴証明書を依頼
    C->>R: ASSESSMENT_REQUEST（actor_idなし）
    C->>Kc: FEE_DEPOSIT
    R->>Kc: REFEREE_PROFILE + INCIDENT_NOTICE（event_type: INCIDENT_OPEN）

    R->>C: EVIDENCE_QUERY_REQUEST（制作期間のanchor_range）
    C->>R: EVIDENCE_SUBMISSION（subject_data_hash、行動メタデータ、アンカー参照）

    R->>Kc: VERIFICATION_QUERY（提出ハッシュの点検証）
    Kc->>R: VERIFICATION_RESULT
    R->>Kc: ANCHOR_CHAIN_QUERY（anchor_range——密度と連続性、RFC §8.2）
    Kc->>R: ANCHOR_CHAIN_RESULT（anchors、統べるSESSION_START）

    R->>Kc: FEE_STATUS_QUERY
    Kc->>R: FEE_STATUS_RESULT

    R->>C: POH_CERTIFICATE（human_ratio、ai_ratio、confidence_level）
    Note right of R: POH_CERTIFICATE発行。C2PAマニフェストから参照可能。
    R->>Kr: CLAIM_ANCHOR（action_type: POH_CERT_ISSUED、cert_id——ASSESSMENT_ISSUEDのPoHI相当。assessment_countではなくpoh_cert_countを加算。ライセンス照合の根拠＝RFC-0002 §1.3）
    R->>Kc: INCIDENT_NOTICE（event_type: ASSESSMENT_COMPLETE、additional_appeal_limit_datetime）
    Note over Kc: FEE_RELEASEタイマー開始
    Kc->>R: FEE_RELEASE（不服申立期限後）
    R->>Kc: FEE_RECEIPT（支払い確認——エスクロー SETTLED）
    R->>Kr: FEE_RECEIPT（写し——POH_CERT_ISSUEDで開いた受領義務を閉じる。unreceived_count計数の根拠、STD-032）

    C->>U: POH_CERTIFICATE（human_ratio、ai_ratio、cert_url）
```

---

## 評定フロー（RefereeをActorとする事案）

評定は通常の査定と同一のプロトコルフローで実行されます。以下の読み替えを行ったうえで、上記メインシーケンスをそのまま適用します。

| 査定における役割 | 評定における実態 |
|---|---|
| Actor (A) | 評定対象のReferee (R1) |
| Claimant (C) | 元事案のActorまたはClaimant（評定を申立てた側） |
| Referee (R) | 評定を担当する別のReferee (R2) |
| Keeper (K) | 変わらず |

R1のCONTRIBUTION_RESULTおよびKeeperアンカーログがActorとしての証拠として機能します。元事案の相手方が評定に参加しない場合、`evidence_sufficiency`が低下しPROVISIONAL判定となる場合があります。
