# Changelog

本リポジトリの変更履歴。エンドポイント投入時の `owl:versionInfo` / グラフ世代名と対応させる。

## [Unreleased]

### Added
- 糖鎖の役割 `gnpdb:GlycanRole`・`gnpdb:has_glycan_role` と、6 つの値（glycosylation・detergent・glycolipid・
  ligand_conjugate・sugar_compound・free_saccharide）を `pdb/glyconavi-pdb.ttl` に、その形を
  `pdb/glyconavi-pdb-shapes.ttl` の `PDBModelGlycanShape` に足した（PDB2Glycan 1.7.11、glyconavi/tcarprdf#26）。
- VoID カタログに、新しいグラフを 5 つ足した（2026-12-27）：部位の照合 `rg:glyconavi-siteevidence`（docker-php の
  `stats_snapshot` が毎週作る）と、写しの `gn:alphafold`・`gn:glycan-motifs`・`gn:glycan-species`・`gn:gsd`。

### Changed
- VoID カタログ `catalog/catalog-void.ttl` を v0.2 に（2026-12-23）。本番のエンドポイントの全グラフ（95）と、
  外したグラフ（17）に状態 `cat:state`（current・legacy・retired・system）を付けた。トリプル数・読んでいる
  SPARQLet・更新の間隔・作り手・データの日付（rdf-resources のもの）・置き換え先を書いた。`docs/CATALOG.md` も書き直した。
- VoID カタログのトリプル数と、読んでいる SPARQLet の数を 2026-12-27 の値にした。`rg:glyconavi-statistics`・
  `rg:glyconavi-deposition` は毎週グラフにじかに入るので、更新の間隔と作り手を直した。
- `cat:` の語の型を `rdfs:Property`（無い語）から `rdf:Property` に直した。
- `docs/endpoint-loading.md` に、docker-virtuoso の手動のジョブ `load-ontology` で入れる方法を足した。

## [0.1-draft] - 2026-07-10

### Added
- PDB/TCarp オントロジー初版 `pdb/glyconavi-pdb.ttl`（RDFS/OWL-lite）。
  コアクラス（TCarpEntry, PDBModelGlycan, PDBModel, WURCSStandard, GlycosylationSite,
  Interaction, GlycanType ほか）とコアプロパティを、`http://glyconavi.org/tcarp` への
  限定プローブ（サンプル 7PZ0）で裏取りして定義。
- SHACL shapes `pdb/glyconavi-pdb-shapes.ttl`。基数は反例検索で検証
  （dcterms:identifier=1、has_glytoucan_id=0..1、has_glycosylation_site=0..1、has_model=多値）。
- VoID-lite カタログ `catalog/catalog-void.ttl` + `docs/CATALOG.md`。
  `{{graph}}` の有効値と現存状況を集計。stale な既定グラフ（`pdb/YYYYMMDD` 系ほか）を検出。
- 正準プレフィックス `prefixes/prefixes-core.ttl` + エンドポイント別 `prefixes/profiles/`。
- 整備方針・検証状態・順序 `docs/PREFIX_registry.md`。

### Notes
- 未確定: `gn:`(core) IRI の最終確定、stale グラフの内部エンドポイント側 ASK 検証。
- 名前空間 `owl#` は共有語彙ではなく糖鎖モチーフ語彙と判明 → `gnlegacy:` として隔離。
