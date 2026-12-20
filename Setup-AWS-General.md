# AWS汎用ゲノム解析環境（General Environment Lite）

## 1. 概要

本書『ゲノムインフォマティクス入門』（ISBN：9784621313329）で紹介した主要な解析ソフトウェアを、Amazon EC2上で利用できる汎用解析環境として整備した。AMI（Amazon Machine Image）として提供するため、読者はソフトウェアを個別にインストールすることなく、解析を始めることができる。

第3章および第7章の専用AMIがそれぞれの実践演習に特化しているのに対し、General Environmentは、本書の複数の章にわたる演習や、読者自身のデータを用いた解析に利用できる共通の環境である。大学の授業やハンズオン講習会での利用も想定している。

今回提供するLite版は、初学者から中級者を主な対象とし、小規模なEC2インスタンスで基本的な解析を体験できるように構成した。より大規模な解析に対応するFull版については、今後の提供を予定している。

### どのAMIを選べばよいか

| AMI | 推奨する利用場面 |
|---|---|
| [第3章専用AMI](Ch03) | 納豆菌ゲノム解析の演習を行う場合 |
| [第7章専用AMI](Ch07-ex) | シロイヌナズナのRNA-seq解析演習を行う場合 |
| **General Environment Lite（本ページ）** | 本書の複数の章にわたる演習、授業、読者自身のデータの試験的な解析 |

すでに第3章または第7章専用AMIを利用している読者は、その章の演習のために環境を作り直す必要はない。

## 2. AMIの情報

| 項目 | 内容 |
|---|---|
| AMI名 | `book-gi26-general-lite-v1.0-261220` |
| AMI ID | `ami-0030e3278d8cb15b5` |
| リージョン | 東京（`ap-northeast-1`） |
| 作成日 | 2026年12月20日 |
| OS | Ubuntu Server 24.04.5 LTS |
| CPUアーキテクチャ | x86-64 |
| 動作確認済みのインスタンスタイプ | `m7i-flex.large`（2 vCPU、8 GiB RAM） |
| EBS | 30 GiB（gp3） |

上記の構成で、新規インスタンスの起動、主要ソフトウェア・Rパッケージの動作、配布データの読み込み、およびBakta、BUSCO、Salmon、edgeRを用いた実データ解析を確認している。異なるCPU世代での動作は未検証である。

Lite版の初期状態でのディスク空き容量は約11 GiBである。大きなデータを扱う場合は、必要に応じてより多くのCPU・メモリを備えたインスタンスを使用し、EBS容量を拡張すること。

### 2.1 ソフトウェアのライセンス

本AMIに収録されているソフトウェアには、それぞれのライセンスが適用されます。AMIを起動する前に、ライセンス条件を確認し、明示的に同意してください。同意できない場合は、本AMIの起動をお控えください。

収録ソフトウェアのソースコードおよびライセンス関連資料は、
[GitHub Releases](https://github.com/shujishigenobu/book-gi26/releases/tag/ami-general-lite-v1.0)
から入手できます。

## 3. EC2インスタンスの起動と接続

EC2インスタンスの作成方法、SSHキーペアの設定、VS Code Remote - SSHによる接続方法は、第3章・第7章のAWS環境構築ガイドと共通である。詳しい手順は以下の章のサポートページから該当するガイドを参照されたい。

- [第3章のオンラインサポート](Ch03)
- [第7章の実践演習・オンラインサポート](Ch07-ex)

General Environment Liteを利用する場合は、東京リージョンのEC2コンソールで「Community AMIs」から上記のAMI IDを検索し、AMI名とIDが一致することを確認して起動する。

インスタンスタイプは `m7i-flex.large`、購入オプションはOn-Demand、ストレージは30 GiB（gp3）を標準とする。SSHの接続元は自分のIPアドレス（My IP）に限定する。

接続後、まず以下のコマンドを実行する。

```bash
conda env list
ls -lh ~/README*.md
```

8種類の解析用Conda環境が表示されれば、環境が利用可能な状態である。

AMIには日本語と英語のREADMEを収録している。ソフトウェアの詳細なバージョン、データの配置、環境構築時の記録、データベースの設定などについては、ホームディレクトリの `README.md` または `README.en.md` を参照されたい。

```bash
less ~/README.md
```

`less` を終了するには `q` を押す。VS Codeでリモート環境のファイルを開いて閲覧することもできる。

## 4. 解析環境の使い分け

ソフトウェアは用途や依存関係に応じて、以下の8つのConda環境に分けてインストールしている。

| Conda環境 | 主な用途・ソフトウェア |
|---|---|
| `GI-general` | 標準環境。SeqKit、SAMtools、BLAST+、Flye、hifiasm、Bakta、BUSCO、Salmon、HISAT2、StringTie、OrthoFinderなど |
| `GI-genomescope` | k-mer解析・ゲノム特性推定（Jellyfish、GenomeScope 2） |
| `GI-hic` | Hi-Cリードの処理とスキャフォルディング（BWA、pairtools、SAMtools、YaHS） |
| `GI-repeat` | 反復配列解析（RepeatModeler、RepeatMasker、RMBlast、FamDB） |
| `GI-eggnog2` | 機能アノテーション（eggNOG-mapper v2。DBは別途取得） |
| `GI-dgenies` | ゲノム比較・ドットプロット（D-GENIES） |
| `GI-muscle5` | 多重配列アラインメント（MUSCLE v5） |
| `GI-R` | Rによる発現変動解析、GOエンリッチメント解析、統計解析・可視化 |

通常の解析には標準環境を使用する。

```bash
conda activate GI-general
seqkit version
```

Rを使う場合は、次のように切り替える。

```bash
conda activate GI-R
R
```

Rを終了するにはRコンソールで `q()` を実行する。

### 第3章・第7章の専用AMIとの違い

これらの章のオンラインサポートに記載されているConda環境名は、General Environment Liteを使う場合には以下のように読み替える。

| 専用AMIでの環境名 | General Environmentでの環境名 |
|---|---|
| `Ch03-natto-genome` | `GI-general` |
| `Ch03-dgenies` | `GI-dgenies` |
| `Ch03-R` | `GI-R` |
| `Ch07-ex` | `GI-general` |
| `Ch07-R` | `GI-R` |

**MUSCLEのバージョンに注意すること。** 標準環境にはMUSCLE v3が収録されているが、本書第9章のMUSCLEのコードはv5を前提としている。該当する演習では `GI-muscle5` を使用する。

## 5. 演習データの利用

演習用ファイルは、ホームディレクトリの `~/book-gi26/` 以下に配置されている。

| ディレクトリ | 主な内容 |
|---|---|
| `Ch01/data/` | 配列操作・ゲノム解析入門用データ |
| `Ch03/data/` | 納豆菌ゲノム、比較用ゲノム・プロテオーム |
| `Ch03/output/` | 第3章の解析結果のアーカイブ |
| `Ch07/data/` | RNA-seqリード、参照配列、Salmon定量結果、GOアノテーション |
| `Ch07/scripts/` | GAFからGMTへの変換スクリプト |
| `environments/` | Conda環境定義・パッケージ一覧 |

第3章・第7章については、演習の途中から始められるように解析結果も収録している。

例えば納豆菌のゲノム配列を使って解析を始める場合は、以下を実行する。

```bash
conda activate GI-general

mkdir -p ~/handson
cd ~/handson
cp ~/book-gi26/Ch03/data/natto_genome.fasta .
seqkit stats natto_genome.fasta
```

配布元のデータを保持するため、別の作業ディレクトリを用意して解析を進めることを推奨する。

### データベース

Bakta light（v6.0）、BUSCOの細菌およびBacillus属の系統別データセット、Dfam 4.0のrootとcurated consensus partition 0を収録している。設定や利用方法についてはAMI内のREADMEを参照されたい。

## 6. Lite版での注意点

Lite版は基本的なゲノム解析を主体とした環境であり、本書で紹介したすべてのツールやデータベースを収録しているわけではない。

- eggNOG-mapper、KofamScanはソフトウェア本体を収録しているが、解析用データベースは別途取得する必要がある。
- Trinity、BRAKER3、InterProScan、dbCANなどは収録していない。
- CAP3、SignalPは配布条件などを考慮して収録を見送った。
- JBrowse、IGVは収録していない。ゲノムブラウザの利用方法は第6章を参照されたい。
- 練習問題用の追加データは今後順次整備する予定である。

ソフトウェアの追加・更新が必要な場合は、収録済みのConda環境を直接変更せず、新しいConda環境を作成することを推奨する。

また、ソフトウェアやデータベースのバージョンの違いによって、解析結果や出力形式が書籍掲載のものと完全には一致しない場合がある。

## 7. AWS利用料金と演習終了時の注意

Lite版は無料利用枠や無料クレジットでの利用も想定した構成であるが、無料で利用できることを保証するものではない。利用条件、残クレジットおよび対象リソースについてはAWSコンソールで確認すること。

演習を中断するときはEC2インスタンスを停止（Stop）する。停止中もEBSなどの料金は発生する。演習を終了して環境が不要になったら、必要な解析結果を保存したうえでインスタンスを削除（Terminate）し、不要なリソースが残っていないか確認すること。

- [AWS無料利用枠](https://aws.amazon.com/jp/free/)
- [Amazon EC2の公式ドキュメント](https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html)

## 8. 利用条件・ライセンス

本AMIは書籍のオンラインサポートとして、非商用目的での個人学習、教育および学術研究のために提供する。これらの目的で利用する場合、著者の事前の許可は不要である。商用利用を希望する場合は事前に著者に問い合わせられたい。

ただし、収録されている第三者のソフトウェア、データベースおよび教材データには、それぞれの権利者が定めたライセンスが適用される。本AMIの利用方針は、第三者のライセンスによって認められている権利を変更・制限するものではない。

本AMIは現状有姿（as is）で提供され、いかなる保証も行わない。利用者は自己の責任において利用するものとし、その利用に起因する損害やトラブルについて、提供者は法令で認められる範囲において責任を負わない。

主要なデータベースの出典・ライセンスについては、AMI内のREADMEと以下の補足情報を参照されたい。解析成果の発表時には各ソフトウェア・データベースの原著論文等を適切に引用すること。

| データベース | 出典・ライセンス |
|---|---|
| Bakta DB v6.0（light） | [配布元・DOI](https://doi.org/10.5281/zenodo.14916843)、[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| BUSCO（odb12.2） | [BUSCO公式サイト](https://busco.ezlab.org/)、[CC BY-ND 4.0](https://creativecommons.org/licenses/by-nd/4.0/)、[odb12系データセットの引用論文](https://doi.org/10.1093/nar/gkae987) |
| Dfam 4.0 | [Dfam Consortium](https://dfam.org/about)、[CC0](https://creativecommons.org/publicdomain/zero/1.0/) |
| GOCのGOアノテーション | [2025-07-22リリース](https://release.geneontology.org/2025-07-22/products/pages/downloads.html)、[GO引用・ライセンス方針（CC BY 4.0）](https://geneontology.org/page/use-and-license) |
| AMRFinderPlus | [NCBI AMRFinderPlus](https://github.com/ncbi/amr)、Public Domain |

第7章の `tair.gaf` は上記GOCリリースに対応する2025年7月24日生成のファイル（TAIRおよびPANTHER由来のアノテーションを含む）であり、`tair.gaf.gmt` はこれをGMT形式に変換したものである。

### 9. リリース情報・ソースコード・ライセンス

(updated: 2026-12-20)

- [General Environment Lite v1.0 — Release Notes](https://github.com/shujishigenobu/book-gi26/releases/tag/ami-general-lite-v1.0)
- [AMIの技術情報・ライセンス関連資料](https://github.com/shujishigenobu/book-gi26/tree/main/ami/general-lite/v1.0)

---

『ゲノムインフォマティクス入門』General Environment Lite v1.0
