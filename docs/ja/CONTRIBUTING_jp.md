# RACK Protocol への貢献

> この文書は英語版 [CONTRIBUTING.md](../../CONTRIBUTING.md) の参考訳です。作成者の母語である日本語で内容を把握しやすくするために提供しています。内容に差異がある場合は、正本である英語版が優先します。

RACKPはオープンプロトコルです。現在、著作権と防御目的の特許はRACKP Projectが保持していますが、これはゲートキーピングのためではなく、他者がプロトコルを閉じてしまう余地を排除して「オープンな状態を保つ」ためです（[FAQ](FAQ_jp.md#プロトコルについて) を参照）。ガバナンスは将来的に独立した財団へ移管する予定です。あらゆる形での貢献を歓迎します。

---

## どこから始めるか

### 仕様を読んで議論したい
→ [RFC-0001](RFC-0001_jp.md)（コアプロトコル）と [RFC-0002](RFC-0002_jp.md)（支払い・セキュリティ・既知リスク）から始めてください。
質問や提案はIssueを開いてください。設計に関する議論はすべてIssue上で行います。

### Referee（R）を実装したい
→ 最低要件は [RFC-0001 Section 4.1](RFC-0001_jp.md#41-refereer) を参照してください。
参照実装は別リポジトリ [rackp-referee](https://github.com/rackp-io/rackp-referee) にあります。インフラの複雑さなしに査定ロジックを理解したい場合は、（本リポジトリの）`sim/` のシミュレーションが参考になります。

### Keeper（K）を実装したい
→ [RFC-0001 Section 4.4](RFC-0001_jp.md#44-keeperk) を参照してください。
参照実装は別リポジトリ [rackp-keeper](https://github.com/rackp-io/rackp-keeper) にあります。

### Normを定義・レビューしたい
→ [RFC-0001 Section 9](RFC-0001_jp.md#9-local-normsフレームワーク) と [Standard Norm](../../norms/rackp-standard-v1.json) を参照してください。

**Normは誰でも作成できます。** 業界団体や法域の当局だけでなく、Actor・Claimant・ツールを開発する個々の開発者も作れます。Normとは、自分が管理する名前空間（逆ドメイン記法、例：`com.example.mydomain.v1`）に公開する1つのプロファイルにすぎません。RACKPはその内容には関与せず、参照のための形式だけを定義します。プロファイルはオープンライセンス（`CC-BY-4.0`・`CC0-1.0`・`Apache-2.0` など）で公開する必要があります（RFC-0001 §9.1）。

特に初期段階では、既存のNormを待つのではなく、開発者自身がNormを起草し共有することを積極的に推奨します。実際のプロファイルが現れて初めてこのフレームワークは有用になります。取り組んでいるものがあれば、Issueを開いて議論・共有してください。

### Claimant（C）を実装したい
→ [RFC-0001 Section 4.3](RFC-0001_jp.md#43-claimantc) を参照してください。
参照実装として、別リポジトリ [rackp-claimant-krita](https://github.com/rackp-io/rackp-claimant-krita) に [Krita](https://krita.org/) プラグインがあります。これはデジタルアート制作を対象としたドメイン固有の実装例です。Claimantの実装はユースケースやデバイス環境によって大きく異なることが想定されます。

### メッセージスキーマを確認したい
→ 各メッセージ型のスキーマは `schemas/` を参照してください。

---

## 貢献の手順

1. このリポジトリをフォークする
2. ブランチを作成する：`feature/your-contribution`
3. 変更をコミットする
4. Pull Requestを開く

大きな設計変更を行う場合は、PRを出す前にIssueを開いて方向性を議論してください。

---

## ライセンス

Keeper（K）・Actor（A）・Claimant（C）ノードの実装と運用、証拠のアンカリング、Normの作成には、ライセンスも料金も不要です。[PATENTS.md](../../PATENTS.md) で、RACKPはこれらに対して特許を行使しないことを約束しています。ライセンスの対象となる行為は一つだけで、Referee（R）の運用者として課金対象成果物（CONTRIBUTION_RESULTおよびPOH_CERTIFICATE）を発行することです。無料枠を超えた分に成果物単位の料金がかかります。正確な閾値・金額・免除については [LICENSE](../../LICENSE) が正となります。
