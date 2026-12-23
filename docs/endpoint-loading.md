# エンドポイント投入手順（GlycoNAVI Virtuoso）

TBox / SHACL / VoID を GlycoNAVI の SPARQL エンドポイント
（`https://sparql.glyconavi.org/sparql`、内部名 `http://glycosite-virtuoso:8890/sparql`）へ、
**データグラフと分離した専用の名前付きグラフ**としてロードする手順。

## 0. 原則

- **正典はこのリポジトリ**。エンドポイントのグラフは複製。更新は常にここから。
- **専用グラフに入れ、データグラフ（`tcarp` 等）とは混ぜない**（三重数汚染・既存クエリ破壊の回避）。
- **Virtuoso は既定で推論しない**ので、投入しても既存クエリ結果は変わらない（documentation-as-data）。
- 書き込みは **dba 権限**が必要（匿名 SPARQL アカウントの INSERT は `SR619` で拒否）。

## 1. 投入先グラフ

| ファイル | グラフ IRI |
|---|---|
| `pdb/glyconavi-pdb.ttl` | `http://glyconavi.org/ontology/pdb` |
| `pdb/glyconavi-pdb-shapes.ttl` | `http://glyconavi.org/shapes/pdb` |
| `catalog/catalog-void.ttl` | `http://glyconavi.org/catalog` |

## 2. 投入方法（いずれか）

### 方法0: docker-virtuoso の手動のジョブ（推奨、2026-12-23 から）

GitLab の glyconavi/noguchi/docker-virtuoso の Run pipeline で、変数を渡して動かす。
3 つのファイルを上の表のグラフに入れ直す（グラフを消してから読み込み、数え直す。データのグラフは触らない）。

| 変数 | 値 |
|---|---|
| `RUN_LOAD_ONTOLOGY` | `test`（test の Virtuoso）か `1`（本番。master のパイプラインだけ） |
| `ONTOLOGY_REF` | 読むブランチかタグ（既定 `main`。test で PR のブランチを先に試せる） |
| `ONTOLOGY_GRAPHS` | 入れるグラフを空白で区切る（既定は 3 つ全部） |

dba のパスワードは Virtuoso のコンテナの環境変数から使うので、手で扱わない。台本は docker-virtuoso の `ontology-load.sh`。

### 方法A: Conductor の Quad Store Upload（GUI）

1. `https://sparql.glyconavi.org/conductor`（または内部 `/conductor`）に **dba** でログイン。
2. **Linked Data → Quad Store Upload**。
3. ファイルを選択（例 `glyconavi-pdb.ttl`）、**Named Graph IRI** に上表の IRI を入力、Upload。
4. 3ファイル分繰り返す。即時反映・再起動不要。

### 方法B: isql（サーバ上でコマンド投入）

ファイルを Virtuoso の `DirsAllowed` 配下に置いて:

```sql
-- 例: TBox
SPARQL CLEAR GRAPH <http://glyconavi.org/ontology/pdb>;
DB.DBA.TTLP(file_to_string_output('/opt/virtuoso/share/glyconavi-pdb.ttl'),
            '', 'http://glyconavi.org/ontology/pdb');
-- SHACL / VoID も同様にグラフ IRI を変えて実行
```

### 方法C: SPARQL LOAD（リポジトリの raw URL を直接取り込み）

リポジトリは公開なので、Virtuoso が外部URLを取得できる設定なら raw URL から直接ロードできる
（リポジトリ↔エンドポイントを直結でき、更新も再実行だけで済む）:

```sparql
DEFINE get:soft "replace"
LOAD <https://raw.githubusercontent.com/glyconavi/ontology/main/pdb/glyconavi-pdb.ttl>
  INTO GRAPH <http://glyconavi.org/ontology/pdb> ;
LOAD <https://raw.githubusercontent.com/glyconavi/ontology/main/pdb/glyconavi-pdb-shapes.ttl>
  INTO GRAPH <http://glyconavi.org/shapes/pdb> ;
LOAD <https://raw.githubusercontent.com/glyconavi/ontology/main/catalog/catalog-void.ttl>
  INTO GRAPH <http://glyconavi.org/catalog> ;
```

> LOAD は sponge / 外向き取得の権限が必要。無効な環境では方法A/Bを使う。
> タグ固定にするなら `main` の代わりに `v0.1-draft`（`.../raw/v0.1-draft/...`）を指す。

## 3. 投入後の検証

```sparql
-- 三重数（TBox≈156 / SHACL≈198 / VoID≈1,444 が目安（VoID は v0.2））
SELECT (COUNT(*) AS ?n) WHERE { GRAPH <http://glyconavi.org/ontology/pdb> { ?s ?p ?o } }

-- クラス一覧（label 付き。MCP/AI のスキーマ発見クエリ例）
PREFIX owl:  <http://www.w3.org/2002/07/owl#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?c ?label ?comment WHERE {
  GRAPH <http://glyconavi.org/ontology/pdb> {
    ?c a owl:Class . OPTIONAL { ?c rdfs:label ?label } OPTIONAL { ?c rdfs:comment ?comment }
  }
}
```

## 4. 更新・世代管理

- **上書き更新**: 方法A/B/C とも「同一グラフへ CLEAR してから再ロード」（方法A はアップロード時に置換、
  方法C は `DEFINE get:soft "replace"`）。
- **世代を残す場合**: レクチングラフの命名規則にならい、日付付きグラフ
  （例 `http://glyconavi.org/ontology/pdb/2026-07-10`）で並存させ、断面を切り替える。
- リポジトリの **Git タグ**（`v0.1-draft` 等）と、TBox の `owl:versionInfo` / グラフ世代名を対応させる。

## 5. 投入前チェックリスト

- [ ] `docs/PREFIX_registry.md §7` の未確定事項（`gn:`core IRI、stale グラフの内部側 ASK 検証）に決着がついている
- [ ] 全 TTL が CI（`rapper`）で検証通過
- [ ] 専用グラフ IRI がデータグラフと衝突しない
- [ ] dba でログインできる
