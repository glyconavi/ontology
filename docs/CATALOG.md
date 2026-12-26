# GlycoNAVI の名前付きグラフの目録（VoID v0.2）

2026-12-23 に作り直した（v0.1 は 2026-07-10、いまの数は 2026-12-27）。GlycoNAVI の SPARQL エンドポイント
`https://sparql.glyconavi.org/sparql` の**全グラフ**を、状態・トリプル数・読んでいる SPARQLet・
更新の間隔・作り手・データの日付と一緒に並べる。`{{graph}}` の値を選ぶとき（人・LLM・MCP）と、
グラフを外すかどうかを決めるときに使う。

Turtle 版：[catalog-void.ttl](../catalog/catalog-void.ttl)（VoID と SPARQL Service Description）。
エンドポイントのグラフ `http://glyconavi.org/catalog` はその写し（入れ方は [endpoint-loading.md](endpoint-loading.md)）。

> **内部と公開の名前：** SPARQLet は `http://glycosite-virtuoso:8890/sparql`（Docker の中の名前）を読む。
> 公開の `https://sparql.glyconavi.org/sparql` と同じ Virtuoso。

## 1. 状態

| `cat:state` | 意味 | 数 |
|---|---|---:|
| `current` | 定期に作り直す写し・解析か、SPARQLet が読んでいる固定のデータ | 70 |
| `legacy` | どの SPARQLet・頁も読んでいない古い版。消さずに残す（代わりは `cat:replacedBy`） | 24 |
| `retired` | 本番から外した（`cat:status "absent"`）。元のファイルは rdf-resources の `retired/RDF/` | 17 |
| `system` | Virtuoso が自分で持つグラフ | 6 |

- 数え方（2026-12-27）：`void:triples` は本番の `COUNT`。`cat:usedByCount`・`cat:usedBy` は、docker-sparqlist の
  master の SPARQLet（360）のうち、グラフの IRI を書いているもの（名前の空間として書いているものは数えない）。
  頁（docker-php）が SPARQLet を通さずに読むのは `gn:gpi`・`gn:links`・`gn:tcarp`・`rg:glyconavi-statistics` だけ
- 毎週・毎月作り直すグラフ X には、入れ替えのときだけ使う空の `X/prev` がある（目録には書かない）
- **2026-12-23 に外したもの**：同じ中身の別名と、使われているグラフの古い版、10 個（§4）。どの SPARQLet も読んでおらず、
  外す前後で全 321 SPARQLet の答えが変わらないことを確かめた（docker-php の `docs/glyconavi/improvement-plan-2027.md` 4-4）
- `legacy` のうち、`glytoucan-human-mouse-*` の 4 つは WURCS-RDF の文書の SPARQL の例が使うので残す。
  `smsa` と `glyconavi-smsa` は名前が似ているが中身が違う

## 2. 版と日付の見方

- **写しと解析（`http://glyconavi.org/…`）** は毎回作り直すので、目録には更新の間隔（`dcterms:accrualPeriodicity`）と
  作り手（`cat:producedBy`）だけを書く。版と取得の日は、グラフの中の `void:Dataset` の記述にある（`rdfs:seeAlso`）：

  ```sparql
  PREFIX void: <http://rdfs.org/ns/void#>
  PREFIX pav:  <http://purl.org/pav/>
  SELECT ?g ?version ?accessed WHERE {
    GRAPH ?g { ?d a void:Dataset . OPTIONAL { ?d pav:version ?version } OPTIONAL { ?d pav:sourceAccessedOn ?accessed } }
    FILTER(STRSTARTS(STR(?g), "http://glyconavi.org/") && ?g != <http://glyconavi.org/catalog>)
  } ORDER BY ?g
  ```

  2026-12-23 の値の例：UniProt `2026_04`（取得 2026-12-13）、GlyTouCan・GlyCosmos `2026-11-30`（2026-12-22）、
  GlyGen `2.12.1`、Reactome `98`、TCarp `1.7.6`、GPI `2026-12-20`。

- **固定のデータ（`http://rdf.glycoinfo.org/…`）** は rdf-resources の `RDF/` から一括読み込み（毎月 1 日・15 日、
  docker-virtuoso の `rdf-bulkload`）で入る。データの日付（ファイル名かデータの中の日付）を `dcterms:created` に、
  ファイルを `void:dataDump` に書いた。rdf-resources の多くのファイルは 2021-10-03 にまとめて入ったので、
  入った日はデータの日付ではない。日付の分からないもの（`ed-motif`・`mole-label` など）は書いていない。
- `rg:glyconavi-statistics`・`rg:glyconavi-deposition`・`rg:glyconavi-siteevidence`（部位の照合）は、docker-php の
  `stats_snapshot` が毎週、グラフにじかに入れ、rdf-resources にもファイルを積む（統計は足す、ほかの 2 つは置き換える）。
  `rg:` のグラフでは、この 3 つにだけ `dcterms:accrualPeriodicity`（毎週）を書いた。

## 3. グラフの一覧

`gn:` = `http://glyconavi.org/`、`rg:` = `http://rdf.glycoinfo.org/`。「SPARQLet」はそのグラフを読む SPARQLet の数。

### 3.1 写し・解析・スキーマ（`http://glyconavi.org/…`）

`{{graph}}` の既定値には `gn:tcarp` を勧める（TBox・SHACL は `gn:ontology/pdb`・`gn:shapes/pdb`）。

| グラフ | 状態 | トリプル | SPARQLet | 更新 | 作り手 |
|---|---|---:|---:|---|---|
| `gn:Uniprot-Lectin-Reviewed-2026-07-09` | legacy | 4,787 | 0 | — | — |
| `gn:alphafold` | current | 2,205,795 | 1 | 毎月 | extmirror（毎月 10 日 01:00 JST） |
| `gn:atlas-human` | current | 1,290,729 | 3 | 不定期 | extmirror（論文のデータ。手で） |
| `gn:atlas-mouse` | current | 3,579,753 | 3 | 不定期 | extmirror（論文のデータ。手で） |
| `gn:catalog` | current | — | — | — | GitHub glyconavi/ontology（docker-virtuoso の load-ontology で入れる） |
| `gn:chebi-glytoucan` | current | 9,487 | 4 | 不定期 | extmirror（手で） |
| `gn:evidence/glycosite-loss` | current | 792 | 1 | 不定期 | extmirror（手で） |
| `gn:glycan-motifs` | current | 98,130 | 1 | 不定期 | extmirror（GlyGen の新しい版が出たら手で） |
| `gn:glycan-species` | current | 215,940 | 4 | 不定期 | extmirror（GlyGen の新しい版が出たら手で） |
| `gn:glyconnect` | current | 618,745 | 5 | 毎月 | extmirror（毎月 9 日 01:00 JST） |
| `gn:glycosmos` | current | 5,853,347 | 4 | 毎月 | extmirror（毎月 5 日 08:00 JST） |
| `gn:glygen` | current | 238,537 | 2 | 不定期 | extmirror（GlyGen の新しい版が出たら手で） |
| `gn:glygen-sites` | current | 6,946,653 | 7 | 毎月 | extmirror（毎月 7 日 12:00 JST） |
| `gn:glytoucan` | current | 2,593,358 | 7 | 毎月 | extmirror（毎月 6 日 12:00 JST） |
| `gn:gpi` | current | 93,091,100 | 15 | 毎週 | gpirdf（tcarprdf の週の鎖の続き） |
| `gn:gsd` | current | 6,524 | 1 | 毎月 | extmirror（毎月 8 日 12:00 JST） |
| `gn:links` | current | 140,879 | 5 | 不定期 | extmirror（手で） |
| `gn:ontology/pdb` | current | 185 | 0 | 不定期 | GitHub glyconavi/ontology |
| `gn:pdbe` | current | 474,534 | 1 | 不定期 | extmirror（手で） |
| `gn:reactome` | current | 16,436 | 5 | 3 か月ごと | extmirror（3 か月ごとの 16 日 01:00 JST） |
| `gn:shapes/pdb` | current | 218 | 0 | 不定期 | GitHub glyconavi/ontology |
| `gn:tcarp` | current | 117,595,191 | 122 | 毎週 | tcarprdf の週の鎖（木曜 06:00 JST） |
| `gn:uniprot` | current | 3,538,873 | 27 | 毎月 | extmirror（毎月 2 日 03:30 JST） |
| `gn:uniprot/carbohydrate-binding` | current | 3,118 | 0 | 毎月 | extmirror（uniprot と一緒） |
| `gn:uniprot/cdg` | current | 71 | 0 | 毎月 | extmirror（uniprot と一緒） |
| `gn:uniprot/disease-proteins` | current | 5,362 | 0 | 毎月 | extmirror（uniprot と一緒） |
| `gn:uniprot/glycoproteins` | current | 33,636 | 4 | 毎月 | extmirror（uniprot と一緒） |
| `gn:uniprot/glycosidases` | current | 4,587 | 0 | 毎月 | extmirror（uniprot と一緒） |
| `gn:uniprot/glycosyltransferases` | current | 10,411 | 0 | 毎月 | extmirror（uniprot と一緒） |
| `gn:uniprot/gpi-anchored` | current | 1,318 | 0 | 毎月 | extmirror（uniprot と一緒） |
| `gn:uniprot/lectins` | current | 1,467 | 10 | 毎月 | extmirror（uniprot と一緒） |
| `gn:uniprot/proteoglycans` | current | 501 | 0 | 毎月 | extmirror（uniprot と一緒） |
| `gn:uniprot/vocab` | current | 190,060 | 8 | 毎月 | extmirror（uniprot と一緒） |
| `gn:variant/clinvar` | current | 160,850 | 2 | 毎月 | extmirror（毎月 3 日 08:00 JST） |
| `gn:variant/tcga` | current | 48,000 | 2 | 毎月 | extmirror（毎月 3 日 08:00 JST） |
| `gn:variant/togovar` | current | 688,913 | 2 | 毎月 | extmirror（毎月 3 日 08:00 JST） |
| `gn:variant/uniprot` | current | 921,132 | 2 | 毎月 | extmirror（毎月 3 日 08:00 JST） |

### 3.2 固定のデータ（`http://rdf.glycoinfo.org/…`、rdf-resources）

`current` は SPARQLet が読んでいるものと、毎週作り直す `rg:glyconavi-siteevidence`。データの日付は、ファイル名かデータの中の日付。

| グラフ | 状態 | トリプル | SPARQLet | データの日付 | 置き換え先 |
|---|---|---:|---:|---|---|
| `rg:can` | current | 5,657 | 8 | 2021-03-10 | — |
| `rg:cartna` | current | 5,553 | 3 | 2018-05-14 | — |
| `rg:chebi.owl` | current | 5,871,014 | 6 | 2022-01-26 | — |
| `rg:dblink-chebi` | current | 302,614 | 6 | 2018-10-25 | — |
| `rg:diseaseabun-2019-03-05-11-02` | current | 36,007 | 10 | 2019-03-05 | — |
| `rg:diseaseproject-2019-03-05` | current | 1,568 | 8 | 2019-03-05 | — |
| `rg:diseasesample-2019-03-05-11-02` | current | 16,085 | 10 | 2019-03-05 | — |
| `rg:ed-motif` | current | 1,118 | 3 | — | — |
| `rg:ed-motif-rev20240119.ttl` | current | 2,631 | 1 | 2024-01-19 | — |
| `rg:edwardslab-motif-with-gtc` | current | 8,533 | 2 | — | — |
| `rg:glycoabun` | current | 19,862 | 4 | 2018-12-12 | — |
| `rg:glycodisease-2019-02-26-17-05` | current | 36,007 | 7 | 2019-02-26 | — |
| `rg:glycodiseasesample-2019-02-26-17-05` | current | 16,085 | 7 | 2019-02-26 | — |
| `rg:glyconavi` | current | 327,026 | 1 | 2018-10-27 | — |
| `rg:glyconavi-deposition` | current | 52,724 | 2 | — | — |
| `rg:glyconavi-siteevidence` | current | 58,715 | 0 | — | — |
| `rg:glyconavi-statistics` | current | 5,827 | 1 | — | — |
| `rg:glycoproject` | current | 957 | 8 | 2018-12-12 | — |
| `rg:glycoproject-2019-02-27` | current | 2,795 | 1 | 2019-02-27 | — |
| `rg:glycoproject-2019-08-10` | current | 3,726 | 1 | 2019-08-10 | — |
| `rg:glycoproject-2019-08-15` | current | 3,732 | 2 | 2019-08-15 | — |
| `rg:glycosample` | current | 8,594 | 23 | 2018-12-12 | — |
| `rg:glycosample-2018-10-29` | current | 2,150 | 7 | 2018-10-29 | — |
| `rg:glycosylatedaa` | current | 79 | 1 | 2020-03-16 | — |
| `rg:glycotax` | current | 158,604 | 6 | 2021-12-28 | — |
| `rg:glygen-glyds000064-2019-07-31` | current | 66,427 | 1 | 2019-07-31 | — |
| `rg:glygen-glyds000065-2019-07-31` | current | 77,423 | 1 | 2019-07-31 | — |
| `rg:glytoucan-pubchem` | current | 407,908 | 1 | 2016-06-23 | — |
| `rg:grgene` | current | 11,149 | 2 | 2018-04-25 | — |
| `rg:gtc-wurcs` | current | 146,015 | 1 | 2018-09-28 | — |
| `rg:lipidmaps-bh20eu-20201112` | current | 40,272 | 1 | 2020-11-12 | — |
| `rg:pdb-gtc` | current | 12,176 | 1 | 2019-01-23 | — |
| `rg:pdb-struct-conf-type` | current | 451 | 1 | — | — |
| `rg:subsumption` | current | 336,704 | 2 | 2021-12-30 | — |
| `rg:2018-12-13-glytoucan-wurcs-tax9606-20220805wurcs-rdf-0.5.1.ttl` | legacy | 353,966 | 0 | 2022-08-05 | `gn:glytoucan` |
| `rg:biohackathon2017-glycosample` | legacy | 33 | 0 | 2017-09-13 | — |
| `rg:carbbank` | legacy | 859,215 | 0 | 2019-03-11 | — |
| `rg:diseaseabun-2020-06-25-11-36` | legacy | 56,190 | 0 | 2020-06-25 | — |
| `rg:diseasesample-2020-06-25-11-36` | legacy | 3,581 | 0 | 2020-06-25 | — |
| `rg:glycoabun-pmid2209620-olh-alpha` | legacy | 571 | 0 | — | — |
| `rg:glycoabun-pmid7372628-gs-14` | legacy | 297 | 0 | — | — |
| `rg:glycomedb` | legacy | 518,773 | 0 | 2012-09-07 | — |
| `rg:glyconavi-carint` | legacy | 31,896 | 0 | 2015-10-05 | — |
| `rg:glyconavi-smsa` | legacy | 10,570 | 0 | 2015-10-06 | — |
| `rg:glyconavi-str` | legacy | 8,214 | 0 | 2021-01-13 | — |
| `rg:glyconavi-syns` | legacy | 188,685 | 0 | 2015-10-05 | — |
| `rg:glytoucan-human-mouse-wurcs-ms-rdf-02` | legacy | 3,212 | 0 | 2022-02-08 | `gn:glytoucan` |
| `rg:glytoucan-human-mouse-wurcs-rdf-051` | legacy | 302,236 | 0 | 2022-02-08 | `gn:glytoucan` |
| `rg:glytoucan-human-mouse-wurcs-rdf-052` | legacy | 145,649 | 0 | 2022-02-09 | `gn:glytoucan` |
| `rg:glytoucan-human-mouse-wurcs-seq-rdf-03` | legacy | 234,227 | 0 | 2022-02-08 | `gn:glytoucan` |
| `rg:mole-label` | legacy | 46 | 0 | — | — |
| `rg:samplestate-2020-06-25-11-36` | legacy | 3,114 | 0 | 2020-06-25 | — |
| `rg:smsa` | legacy | 10,167 | 0 | 2015-09-09 | — |
| `rg:uniprot-kw-0328-human` | legacy | 644,576 | 0 | 2022-12-07 | `gn:uniprot/glycosyltransferases` |
| `rg:wurcs-ms-rdf-0` | legacy | 3,513 | 0 | 2019-09-05 | `gn:glytoucan` |
| `rg:wurcs-rdf-0.5` | legacy | 493,138 | 0 | 2019-09-05 | `gn:glytoucan` |
| `rg:wurcs-seq-rdf-0` | legacy | 273,761 | 0 | 2019-09-05 | `gn:glytoucan` |

### 3.3 Virtuoso のグラフ（system）

`virtrdf#`・`owl#`・`ldp#`・`urn:activitystreams-owl:map`・`urn:core:services:sparql`・`http://localhost:8890/DAV/`。

## 4. 本番から外したグラフ（retired）

古いクエリが 0 件を返すときの手がかり。`pdb/YYYYMMDD` と `disease/` は、v0.1 で「SPARQLet の既定値に出るが本番に無い」とした
もの。それらを既定値にしていた SPARQLet は、その後に直すか消した（2026-12-23 の master で、IRI を既定値に書いている SPARQLet は無い。
`TCarp_PDB_WURCS_PDBID`・`TCarp_Sequon_count`・`TCarp_PDB_Glycosylation_type_Count` の `graph` の examples には、
本番に無い `http://glyconavi.org/pdb/20200614` がまだ書いてある）。

| グラフ | 外した日 | 代わりに読む | 注 |
|---|---|---|---|
| `gn:Uniprot-Glycoprotein-Reviewed-2020-06-05` | 不明 | `gn:uniprot/glycoproteins` | 2026-07-10 には在った。 |
| `gn:Uniprot-Lectin-Reviewed-2020-06-05` | 不明 | `gn:uniprot/lectins` | 2026-07-10 には在った。SPARQLet は 2026-12-15 に写しへ替えた。 |
| `gn:disease/` | 不明 | — | 2026-07-10 には既に無かった。疾患の糖鎖は rdf.glycoinfo.org の disease* のグラフにある。 |
| `gn:pdb/20190810` | 不明 | `gn:tcarp` | 2026-07-10 には既に無かった。 |
| `gn:pdb/20200604` | 不明 | `gn:tcarp` | 2026-07-10 には既に無かった。 |
| `gn:pdb/20200612` | 不明 | `gn:tcarp` | 2026-07-10 には既に無かった。 |
| `gn:pdb/20200622-v1.3.1` | 不明 | `gn:tcarp` | 2026-07-10 には既に無かった。 |
| `rg:2018-12-13-glytoucan-wurcs-tax9606-20220805wurcs-ms-rdf-0.2.ttl` | 2026-12-23 | `rg:wurcs-ms-rdf-0` | wurcs-ms-rdf-0 と同じ中身。 |
| `rg:2018-12-13-glytoucan-wurcs-tax9606-20220805wurcs-seq-rdf-0.3.ttl` | 2026-12-23 | `rg:wurcs-seq-rdf-0` | wurcs-seq-rdf-0 と同じ件数。 |
| `rg:carint` | 2026-12-23 | `rg:glyconavi-carint` | — |
| `rg:glycoabun-2018-10-20` | 2026-12-23 | `rg:glycoabun` | — |
| `rg:glycoabun-20180922` | 2026-12-23 | `rg:glycoabun` | — |
| `rg:glycoproject-2018-10-20` | 2026-12-23 | `rg:glycoproject` | — |
| `rg:glycoproject-2018-10-29` | 2026-12-23 | `rg:glycoproject` | — |
| `rg:glycoproject-20180922` | 2026-12-23 | `rg:glycoproject` | — |
| `rg:glycosample-2018-10-20` | 2026-12-23 | `rg:glycosample` | — |
| `rg:glycosample-20180922` | 2026-12-23 | `rg:glycosample` | — |

## 5. エンドポイント（SPARQLet の数の順、2026-12-27）

| エンドポイント | SPARQLet | 役目 |
|---|---:|---|
| `glycosite-virtuoso:8890/sparql`・`sparql.glyconavi.org/sparql` | 231・5 | **GlycoNAVI（自分のもの）** |
| `ts.glycosmos.org/sparql` | 31 | GlyCosmos（外部） |
| `ts.glytoucan.org/sparql` | 21 | GlyTouCan（外部） |
| `rdfportal.org/primary/sparql` | 11 | RDF Portal primary（外部） |
| `rdfportal.org/pdb/sparql` | 8 | RDF Portal / PDBj（外部。pdbo は pdbj の profile） |
| `sparql.uniprot.org/sparql` | 8 | UniProt（外部） |
| `glyconnect.expasy.org/sparql` | 5 | GlyConnect（外部） |
| `sparql.glycoinfo.org/sparql` | 4 | GlycoInfo（外部） |
| ほか | 各 1 | glycomotif・togogenome・glygen・brenda など |

外のエンドポイントは、それぞれが VoID を出しているので、目録にはサービスだけを書く。

## 6. TCarp のグラフ（`{{graph}}` の推奨の既定値）

- エンドポイント：`https://sparql.glyconavi.org/sparql`
- 語彙：`gnpdb:`（= ontology/pdb#）／`glycan:`（GlycoRDF）／`pdbo:`（https の pdbx-v50、tcarp の profile）
- 主なクラス：`TCarpEntry` `PDBModelGlycan` `PDBModel` `WURCSStandard` `GlycosylationSite` `Interaction` `GlycanType`
- 例のリソース：`http://glycoinfo.org/pdb/7PZ0`
- スキーマ：[glyconavi-pdb.ttl](../pdb/glyconavi-pdb.ttl)（TBox）／[glyconavi-pdb-shapes.ttl](../pdb/glyconavi-pdb-shapes.ttl)（SHACL）

## 7. 目録を新しくする

グラフを足す・外すときは、`catalog-void.ttl` に足すか、`cat:state` を `retired` に変える。本番と目録のずれは次で見る
（目録に無いグラフが出る。空の `X/prev` は出ない）：

```sparql
SELECT DISTINCT ?g WHERE {
  GRAPH ?g { ?s ?p ?o }
  FILTER NOT EXISTS { GRAPH <http://glyconavi.org/catalog> { ?g <http://glyconavi.org/catalog#state> ?st } }
}
```
