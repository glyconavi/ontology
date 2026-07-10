# GlycoNAVI プレフィックス / オントロジー整備メモ（ドラフト v0.2）

作成 2026-07-09、改訂 2026-07-10（レビュー反映）。SPARQLet 317本の調査＋エンドポイント裏取りに基づく。

> **これは調査メモ兼移行方針であり、まだ「正準レジストリ v1.0」ではない。**
> TBox 着手前に §7 の 2 ブロッカーを解消する必要がある。

宣言本体はファイル分割済み:
- [prefixes-core.ttl](../prefixes/prefixes-core.ttl) … エンドポイント非依存（GlycoNAVI固有＋単一IRI外部＋汎用）
- [profiles/tcarp-prefixes.ttl](../prefixes/profiles/tcarp-prefixes.ttl) … tcarp / sparql.glyconavi.org 固有
- [profiles/pdbj-prefixes.ttl](../prefixes/profiles/pdbj-prefixes.ttl) … RDF Portal / PDBj 固有

検証状態: `verified`(本日確認) / `corpus`(SPARQLet使用実績) / `known`(上流公式) / `VERIFY`(要裏取り)

---

## 1. GlycoNAVI 固有名前空間

**設計方針（レビュー反映）:**
- `gn:` は **新規の共有/横断語彙**とし、`https://glyconavi.org/ontology/core#` を新 IRI として立てる。
- 旧 `owl#` は **umbrella に昇格させない**。中身未確認のため `gnlegacy:` として隔離保存。
- PDB は GlycoNAVI の一部にすぎず、glycosample 等と横並びの兄弟ドメイン。
- 接頭辞は短縮形（`gnpdb:` 等）。ハイフン入りの長い `glyconavi-pdb:` は 317本＋LLM生成での可読性・記述量で不利なため不採用。

| 正準接頭辞 | URI | 用途 / 対象 | 旧表記 | 状態 |
|---|---|---|---|---|
| `gn:` | `https://glyconavi.org/ontology/core#` | **新規・共有/横断語彙**（真の共通概念のみ） | （新規） | 新規設計 |
| `gnpdb:` | `http://glyconavi.org/ontology/pdb#` | PDB/TCarp系（95ファイル） | `glyconavi:`(pdb用法) | verified(tcarp) |
| `gnsample:` | `http://glyconavi.org/glycosample/` | GlycoSample（5ファイル） | `gs:` | corpus |
| `gnabun:` | `http://glyconavi.org/glyabun/` | GlycoAbundance（5ファイル） | `ga:` | corpus |
| `gnbio:` | `http://glyconavi.org/glycobio/` | GlycoBio 上位 | `gb:` | corpus |
| `gngene:` | `http://glyconavi.org/glycobio/grgene/` | GRGene | `grg:` | corpus |
| `gnlegacy:` | `http://glyconavi.org/owl#` | 旧・雑多語彙（内容未確認・legacy隔離） | `gn:`, `glyconavi:`(owl#用法) | corpus / VERIFY |

**`gn:`(core) の扱い（重要）:** 各既存クラスの上位クラスを形式的に置くだけにしない。**共有概念が実在するときだけ**定義する。core 候補: `gn:Dataset` `gn:DatabaseEntry` `gn:BiologicalEntity` `gn:MolecularEntity` `gn:Identifier` `gn:SourceDatabase` `gn:Evidence`。一方 `PDBModel` や `GlycosylationSite` は `gnpdb:` に残す（GlycoNAVI固有＝全部 core、ではない）。

**`gnlegacy:`(owl#) の扱い:** 内容確認前に `owl:equivalentProperty` 等の機械的同値を張らない。

> **調査結果（2026-07-10, step1 一部）:** owl# を使う10ファイルの実クエリから抽出した語彙は
> `gn:Motif`（クラス）・`has_wurcs`・`has_reducingend`・`has_aglycon`・`has_preferred_name` のみ。
> → owl# は**糖鎖モチーフ/構造のドメイン語彙**であり、「共有・上位」語彙ではない。
> **umbrella 昇格は不適**が使用実態から確認された。core(`gn:`) は owl# 継承ではなく新規構築とする。
> 注: これは SPARQLet コーパスでの使用語彙であり owl# の全ダンプではない。完全な語彙棚卸しは
> 対象グラフに到達可能な環境でのグラフ限定ダンプが別途必要。将来 `gnmotif:` 等への整理も検討可。

**解消した二重束縛:**
- `glyconavi:` が `owl#`/`ontology/pdb#` の両用法 → owl#=`gnlegacy:`、pdb=`gnpdb:`、共有=新 `gn:` に三分離。
- `gs:` が `glycosample/`/`glycobio/glycosample/` の2URI → 正準 `glycosample/`。後者1ファイルは要確認(VERIFY)。

---

## 2. 外部・単一IRI語彙（再定義しない・IRIはどこでも同一）

| 接頭辞 | URI | 備考 | 状態 |
|---|---|---|---|
| `glycan:` | `http://purl.jp/bio/12/glyco/glycan#` | GlycoRDF | known |
| `glyco:` | `http://purl.jp/bio/12/glyco/conjugate#` | 旧 `gco:`/`glyco:` 統一 | known |
| `glytoucan:` | `http://www.glytoucan.org/glyco/owl/glytoucan#` | | known |
| `glycoepitope:` | `http://www.glycoepitope.jp/epitopes/glycoepitope.owl#` | 旧 `ge:` | corpus |
| `up:` | `http://purl.uniprot.org/core/` | 正準。`uniprot:`/`upcore:` 廃止 | known |
| `ec:` | `http://purl.uniprot.org/enzyme/` | EC番号基底 | known |
| `faldo:` | `http://biohackathon.org/resource/faldo#` | 配列位置 | known |
| `sio:` `bibo:` `foaf:` `skos:` `dcterms:` | （標準） | `dcterms:`=`purl.org/dc/terms/` | known |

---

## 3. pdbo: — 共通レジストリから分離（エンドポイント別プロファイル）

`pdbo:` は IRI がエンドポイント依存で、**単一宣言を共通ソースに置くと矛盾する**（コメントを読み落とすと PDBj 側 0件）。よって profile ファイルに分離する。SPARQLet 内では簡潔な `pdbo:` を使ってよいが、**どの profile を読み込むか**を明示する。共通文書で両方を並べる場合は衝突しない名前で示す。

| 文書上の名前 | URI | 対象 | 状態 |
|---|---|---|---|
| `pdbo-tcarp:` | `https://rdf.wwpdb.org/schema/pdbx-v50.owl#` | tcarp / sparql.glyconavi.org | **verified 2026-07-10** |
| `pdbo-pdbj:` | `http://rdf.wwpdb.org/schema/pdbx-with-vrptx-v50.owl#`（候補） | RDF Portal / PDBj | VERIFY |

> tcarp では https/pdbx-v50 のみヒット、http版・-with-vrptx-版は 0件（本日確認）。PDBj 側の正 IRI は各エンドポイントで裏取りして確定。

---

## 4. 使用禁止 / 要解決（新規では使わない）

| 表記 | 問題 | 対処 | 状態 |
|---|---|---|---|
| `dc:` = `dc/elements/1.1/` | `dcterms:` と二重束縛 | 原則 `dcterms:` へ。elements/1.1 が実データに要る箇所のみ限定 | VERIFY |
| `uniprot:` = `www.uniprot.org/core/` | 旧ホスト | `up:` へ（対象データ確認後） | VERIFY(7ファイル) |
| `exterms:` = `www.example.org/terms/` | プレースホルダ残存 | 本来語彙へ or 削除 | VERIFY(8ファイル) |
| `glycodm:` = `http://glycodm/ontology#` | 解決不能な壊れURI | 要修正 | VERIFY |

---

## 5. 第1版 TBox に含める範囲（ontology/pdb#）

全95ファイルの網羅を狙わず、**実際の SPARQL 経路で使用頻度が高い語彙**を優先。特にレクチン・相互作用クエリのモデルに必須の `Interaction` / `GlycosylationSite` を初版から入れる。

**コアクラス（tcarp で実在確認済み 2026-07-10）:** `TCarpEntry` / `PDBModelGlycan`（＝model-glycan中間ノードの実クラス）/ `PDBModel` / `WURCSStandard`（＝glycan entity。glycan:Saccharide でもある）/ `GlycosylationSite` / `Interaction` / `GlycanType`

**補正:** 仮称「Strand」クラスは**存在しない**。鎖は `PolypeptideL`/`PolypeptideD`/`Polyribonucleotide`/`Polydeoxyribonucleotide` で型付け（`has_strand`/`is_on_strand` の参照先）。`StructRef` も gnpdb ではなく **`pdbo:struct_ref`（外部wwPDB語彙）**。

**コアプロパティ:** `has_PDB_model_glycan` `has_model` `has_glycosylation_site` `has_interaction` `has_nearest_target_atom` `has_source_atom` `has_strand` `is_on_strand` `has_glycan_type` `has_struct_ref`（→pdbo:struct_ref）＋共有: `has_entity_id` `has_asym_id` `has_comp_id` `has_seq_id` `has_glytoucan_id`

**補正:** レビュー記載の `has_sequence` は GlycoNAVI固有ではなく **`glycan:has_sequence`（GlycoRDF, 外部）**。WURCS取得経路は `PDBModel -glycan:has_glycan-> WURCSStandard -glycan:has_glycosequence-> 配列 -glycan:has_sequence-> WURCS文字列`。

> 上記はすべて `<http://glyconavi.org/tcarp>` への限定プローブ（サンプル 7PZ0）で確認。TBox 初版: [glyconavi-pdb.ttl](../pdb/glyconavi-pdb.ttl)（rapper検証済 156トリプル）。

---

## 6. RDFS/OWL-lite の強さ

初版で使う述語: `a owl:Class` / `a owl:ObjectProperty` / `a owl:DatatypeProperty` / `rdfs:label` / `rdfs:comment` / `rdfs:isDefinedBy` / `skos:definition` / `dcterms:source`。

**`rdfs:domain`/`rdfs:range` は慎重に。** これらは入力制約ではなく「使われた主語/目的語をそのクラスと推論する公理」。複数クラスで使うプロパティに安易な domain を置くと意図しない型付けが起きる。初版では次のいずれか:
- 明確な専用プロパティにのみ domain/range を置く
- それ以外の型情報は **SHACL** で表現（優先度2）
- 候補情報は注釈プロパティとして保持

長い接頭辞に意味を持たせるより、**クラス・プロパティに十分な `rdfs:label`/`rdfs:comment` を付ける**方が本質的。

---

## 7. TBox 着手前のブロッカー（レビュー最終判断）

**この2点を直すまで正準レジストリ v1.0 にしない:**
1. `owl#` を無条件に GlycoNAVI 全体の上位名前空間にしない → **済**（新 `gn:`=core を別IRIで立て、owl# は `gnlegacy:` 隔離）。
2. `pdbo:` を共通レジストリから分離しエンドポイント別 profile へ → **済**（§3・profiles/）。

## 8. 推奨順序（改訂）

1. `owl#`(gnlegacy) の実使用語彙を確認 → **一部完了**: コーパス上は糖鎖モチーフ語彙（§1参照）。全ダンプは要到達環境。
2. core を新規IRIにするか owl# を継承するか最終決定 → **新規IRIで確定**（owl# は共有語彙でないため継承しない）
3. 共通 prefix とエンドポイント別 profile を分離 → **済**
4. `ontology/pdb#` の語彙使用頻度・主語型・目的語型を抽出 → **済**（tcarp プローブ）
5. RDFS/OWL-lite 初版（§5・§6）→ **済**: [glyconavi-pdb.ttl](../pdb/glyconavi-pdb.ttl)
6. 同じ抽出結果から SHACL → **済**: [glyconavi-pdb-shapes.ttl](../pdb/glyconavi-pdb-shapes.ttl)
7. named graph と endpoint を VoID-lite 化 → **済**: [catalog-void.ttl](../catalog/catalog-void.ttl) / [CATALOG.md](CATALOG.md)
8. 新規 SPARQLet から正準 prefix へ移行
9. 既存 SPARQLet は検証済みのものだけ段階的に改訂

## 9. 未確定（要ユーザ判断）

- `gn:`(core) の IRI を `https://glyconavi.org/ontology/core#` で確定してよいか（新規・https採用）。
- owl# 継承の是非は決着済み（新規構築）。将来 owl# を `gnmotif:` 等の明示ドメインへ整理するかは任意課題。
