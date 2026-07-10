# GlycoNAVI SPARQLet データセット・カタログ（VoID-lite v0.1）

作成 2026-07-10。317 SPARQLet の Endpoint / Parameters(default) / GRAPH 句を集計し、
名前付きグラフの現存を公開エンドポイントで ASK 検証。`{{graph}}` パラメータの有効値選択を支援する。

Turtle 版: [catalog-void.ttl](../catalog/catalog-void.ttl)（VoID + SPARQL Service Description）

> **内部/公開の別名:** SPARQLet は `http://glycosite-virtuoso:8890/sparql`（Docker内部名）を叩く。
> これは公開 `https://sparql.glyconavi.org/sparql` と同一 Virtuoso。検証は公開側で実施。

## 1. エンドポイント一覧（SPARQLet の利用本数順）

| エンドポイント | 本数 | 役割 |
|---|---|---|
| `ts.glycosmos.org/sparql` | 31 | GlycoSmos（外部） |
| `ts.glytoucan.org/sparql` | 22 | GlyTouCan（外部） |
| `rdfportal.org/primary/sparql` | 11 | RDF Portal primary（外部） |
| `sparql.glyconavi.org/sparql` | ~10 | **GlycoNAVI（自ホスト）** |
| `rdfportal.org/pdb/sparql` | 8 | RDF Portal / PDBj（外部・pdbo は pdbj profile） |
| `sparql.uniprot.org/sparql` | 7 | UniProt（外部） |
| `glyconnect.expasy.org/sparql` | 5 | GlyConnect（外部） |
| `sparql.glycoinfo.org/sparql` | 4 | GlycoInfo（外部） |
| 他 | — | glycomotif, togogenome, glygen, brenda, sparqlite 等 |

> 外部エンドポイントは各自 VoID を publish しているため、本カタログはサービス層のみ記述。
> `{{graph}}` 選択が要るのは主に **GlycoNAVI 自ホスト**のグラフ。

## 2. `{{graph}}` の有効値（default 集計 92ファイル）＋現存状況

| グラフ URI | default参照数 | 公開EP現存 | データセット |
|---|---|---|---|
| `http://glyconavi.org/tcarp` | 40 | ✅ present | **TCarp 現行**（PDB糖鎖解析。TBox/SHACL整備済） |
| `http://glyconavi.org/pdb/20200604` | 16 | ❌ **absent** | PDB解析 2020-06-04（レガシー） |
| `http://glyconavi.org/pdb/20190810` | 15 | ❌ **absent** | PDB解析 2019-08-10（レガシー） |
| `http://glyconavi.org/Uniprot-Lectin-Reviewed-2020-06-05` | 9 | ✅ present | レクチン旧版（1402件） |
| `http://glyconavi.org/pdb/20200612` | 4 | ❌ **absent** | PDB解析 2020-06-12（レガシー） |
| `http://glyconavi.org/Uniprot-Glycoprotein-Reviewed-2020-06-05` | 4 | ✅ present | 糖タンパク質 |
| `http://rdf.glycoinfo.org/ed-motif` | 3 | ✅ present | Edwards Lab motif |
| `http://rdf.glycoinfo.org/can` | 3 | ✅ present | CAN 糖鎖名 |
| `http://glyconavi.org/disease/` | 3 | ❌ **absent** | disease（旧グラフ名） |
| `http://glyconavi.org/pdb/20200622-v1.3.1` | 1 | ❌ **absent** | PDB解析 v1.3.1（レガシー） |
| `http://glyconavi.org/Uniprot-Lectin-Reviewed-2026-07-09` | 1 | ✅ present | **レクチン最新版**（推奨） |

## 3. 【要対応】stale な既定グラフ

**PDB解析のバージョン付きグラフ（`pdb/YYYYMMDD` 系）計 36本超が、公開エンドポイントに現存しない**
（2026-07-10 ASK 全て 0 件）。`disease/` も同様。該当 SPARQLet は `{{graph}}` 未指定だと 0 件になりうる。

推定原因: これらは旧世代スナップショットで、現在は `http://glyconavi.org/tcarp` に統合済み。
（内部 `glycosite-virtuoso` にのみ残存している可能性も否定できないため、内部側でも要 ASK 確認。）

**推奨アクション:**
1. 内部エンドポイントで同 ASK を実行し、公開/内部の差分を確定。
2. 統合済みが確認できたら、該当 SPARQLet の `graph` default を `http://glyconavi.org/tcarp` へ更新（go-forward、検証済みから段階的に）。
3. レクチン系は default を最新 `Uniprot-Lectin-Reviewed-2026-07-09` に寄せる。

## 4. TCarp グラフ詳細（`{{graph}}` 推奨既定）

- エンドポイント: `https://sparql.glyconavi.org/sparql`
- 語彙: `gnpdb:`(=ontology/pdb#) / `glycan:`(GlycoRDF) / `pdbo:`(https/pdbx-v50, tcarp profile)
- 主要クラス: `TCarpEntry` `PDBModelGlycan` `PDBModel` `WURCSStandard` `GlycosylationSite` `Interaction` `GlycanType`
- 例リソース: `http://glycoinfo.org/pdb/7PZ0`
- スキーマ: [glyconavi-pdb.ttl](../pdb/glyconavi-pdb.ttl)（TBox）/ [glyconavi-pdb-shapes.ttl](../pdb/glyconavi-pdb-shapes.ttl)（SHACL）

## 5. スコープと限界

- 本カタログは「default 参照される」「使用頻度が高い」グラフを優先。GlycoNAVI Virtuoso には
  60超の名前付きグラフがあり（`get_graph_list` で全列挙可）、全ての詳細記述は範囲外。
- 三重数(void:triples)は全スキャンがタイムアウトするため未収録。必要時に個別集計する。
- 外部エンドポイントのグラフ詳細は各自 VoID に委ねる。
