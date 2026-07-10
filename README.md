# GlycoNAVI Ontology

GlycoNAVI 固有の RDF 語彙（オントロジー）・SHACL shapes・データセットカタログ（VoID）と、
その正準プレフィックス規約を管理するリポジトリ。GlycoNAVI SPARQL エンドポイント
（`https://sparql.glyconavi.org/sparql`）のデータを、人・LLM/MCP・ツールが正しく解釈し
クエリを書けるようにするための「機械可読なスキーマ資産」です。

> **状態: v0.1-draft。** まず PDB/TCarp ドメインを整備。語彙・基数は実データ
> （`http://glyconavi.org/tcarp`）へのプローブで裏取り済み。

## このリポジトリが正典（single source of truth）

SPARQL エンドポイントへの投入、GlycoNAVI マニュアルからのリンク、MCP サーバへの同梱は、
すべてここから生成・同期される**派生物**です。二重メンテを避けるため、変更は必ずここで行います。

## 構成

| パス | 内容 |
|---|---|
| [`pdb/glyconavi-pdb.ttl`](pdb/glyconavi-pdb.ttl) | PDB/TCarp オントロジー（RDFS/OWL-lite・TBox） |
| [`pdb/glyconavi-pdb-shapes.ttl`](pdb/glyconavi-pdb-shapes.ttl) | 同ドメインの SHACL shapes |
| [`catalog/catalog-void.ttl`](catalog/catalog-void.ttl) | 名前付きグラフ／エンドポイントの VoID-lite カタログ |
| [`prefixes/prefixes-core.ttl`](prefixes/prefixes-core.ttl) | 正準プレフィックス（エンドポイント非依存） |
| [`prefixes/profiles/`](prefixes/profiles/) | エンドポイント別プレフィックス（tcarp / pdbj） |
| [`docs/PREFIX_registry.md`](docs/PREFIX_registry.md) | プレフィックス／整備方針・検証状態・順序 |
| [`docs/CATALOG.md`](docs/CATALOG.md) | データセットカタログ（人間/AI 向け・`{{graph}}` 有効値） |
| `core/` | 共有・横断語彙 `gn:`（今後） |

## 名前空間ポリシー（要約）

canonical IRI は **`glyconavi.org`**（GitHub はソース管理のみ）。詳細は
[`docs/PREFIX_registry.md`](docs/PREFIX_registry.md)。

| 接頭辞 | IRI | 用途 |
|---|---|---|
| `gn:` | `https://glyconavi.org/ontology/core#` | 共有/横断語彙（新規） |
| `gnpdb:` | `http://glyconavi.org/ontology/pdb#` | PDB/TCarp |
| `gnsample:` | `http://glyconavi.org/glycosample/` | GlycoSample |
| `gnabun:` | `http://glyconavi.org/glyabun/` | GlycoAbundance |
| `gnbio:` / `gngene:` | `http://glyconavi.org/glycobio/` ほか | GlycoBio / GRGene |
| `gnlegacy:` | `http://glyconavi.org/owl#` | 旧・糖鎖モチーフ語彙（隔離保存） |

外部語彙（GlycoRDF `glycan:`、UniProt `up:`、wwPDB `pdbo:` など）は再定義せず参照のみ。

## 検証

すべての Turtle は `rapper -i turtle -c <file>`（または `riot --validate`）で構文検証済み。
CI（[`.github/workflows/validate.yml`](.github/workflows/validate.yml)）が push 時に再検証します。

## エンドポイント投入（予定）

TBox / SHACL / VoID は、データグラフと分離した専用の名前付きグラフへロードする想定。
手順は [`docs/endpoint-loading.md`](docs/endpoint-loading.md) 参照。

| ファイル | 投入先グラフ |
|---|---|
| `pdb/glyconavi-pdb.ttl` | `http://glyconavi.org/ontology/pdb` |
| `pdb/glyconavi-pdb-shapes.ttl` | `http://glyconavi.org/shapes/pdb` |
| `catalog/catalog-void.ttl` | `http://glyconavi.org/catalog` |

## ライセンス

[CC BY 4.0](LICENSE)。

## 引用

> GlycoNAVI Ontology (v0.1-draft). https://github.com/glyconavi/ontology
