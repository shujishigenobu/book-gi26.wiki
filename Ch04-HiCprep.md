# Hi-CリードのマッピングとBAMファイルの作成

本ページでは、第4章4.2.6節「Hi-Cを用いたスキャフォルディング」（pp.58–61）の「（3）YaHSによるスキャフォルディングの実行例」（p.60）で紹介した、Hi-CリードのマッピングからBAMファイルの作成までの手順を補足する。

書籍では、以下のように説明した。

> 実際にYaHSを用いてスキャフォルディングを行うには、まずHi-CリードをBWA-MEMなどのマッピングツールでアセンブリコンティグにマッピングし、BAM形式で保存する［脚注9］。

> ［脚注9］Hi-CリードのマッピングからBAMファイルの作成までのワークフローはやや煩雑である。オンラインで詳細に解説する。

ここでは、Dovetail Genomicsが公開している解析パイプラインを参考に、Hi-Cリードのマッピング、リードペアの解析、重複除去、品質評価を経て、スキャフォルディングに使用するBAMファイルを作成するまでの一連の処理を解説する。

## 入力データ

以下の2種類のデータを使用する。

- **Hi-Cシーケンスリード（FASTQ形式）**  
  Hi-CライブラリをIlluminaプラットフォームでペアエンドシーケンスして得られたリード。ここでは、`hic_R1.fq`と`hic_R2.fq`の2ファイルを使用するものとする。

- **ゲノムアセンブリ（FASTA形式）**  
  hifiasmなどのアセンブラによって得られたコンティグ配列。ここでは、`assembly.fa`とする。

## 解析の流れ

1. **Hi-Cリードのマッピング**  
   BWA-MEMを使用して、Hi-Cリードをゲノムアセンブリのコンティグ配列にマッピングする。アライメント結果はSAM形式で出力する。

2. **Hi-Cリードペアの解析**  
   `pairtools parse`を用いてアライメント結果を解析し、リードペアのゲノム上の位置とペアタイプを判定する。結果は、アライメント情報とリードペア情報を保持するpairsam形式で出力する。

3. **ソートとPCR重複の処理**  
   `pairtools sort`でリードペア情報をソートし、`pairtools dedup`でPCR重複に由来するリードペアを検出・マークする。

4. **Hi-Cライブラリの品質評価**  
   `pairtools`が出力する統計情報を用いて、マッピング率、PCR重複率、有効なリードペアの割合、同一コンティグ内および異なるコンティグ間のリードペアの割合などを評価する。

5. **スキャフォルディング用BAMファイルの作成**  
   `pairtools split`を用いてpairsam形式からSAM/BAM形式のアライメント情報を取り出し、`samtools`でソートとインデックス作成を行う。下流解析に適したリードペアの選別についても考慮し、YaHSによるスキャフォルディングに使用するBAMファイルを準備する。

## 参考資料

本ページの解析手順は、Dovetail Genomicsの以下のドキュメントを参考にしている。

- [From FASTQ to final valid pairs BAM file](https://dovetail-analysis.readthedocs.io/en/latest/data_processing/fastq_to_bam.html) — Hi-Cリードのマッピング、ペア解析、重複処理、BAMファイルの作成
- [Quality Control & Sequencing Requirements](https://dovetail-analysis.readthedocs.io/en/latest/whole_genome/qc.html) — Hi-Cライブラリの品質評価

以下では、それぞれのステップについて実際のコマンドとともに説明する。

## Hi-Cリードのマッピング

最初に、Hi-Cリードをゲノムアセンブリのコンティグ配列にマッピングする。ここではBWA-MEMを使用する。Hi-Cライブラリでは、ペアエンドリードの両端がゲノム上で離れた位置にマッピングされることがあるため、通常のペアエンドシーケンスとは異なるオプションを指定する。

まず、参照配列`assembly.fa`に対してBWAのインデックスを作成する。

```bash
bwa index assembly.fa
```

続いて、Hi-Cリードをマッピングし、SAM形式で出力する。さらに、SAMファイルをBAM形式に変換する。

```bash
bwa mem -5SP -T0 -t4 \
  assembly.fa hic_R1.fq hic_R2.fq \
  -o aligned.sam

samtools view -@ 4 -b -o aligned.bam aligned.sam
```

主なオプションの意味は以下のとおりである。

- `-5`：split alignmentの場合、リードの5′側のアライメントをprimary alignmentとして扱う。
- `-S`：mate rescueを無効にする。
- `-P`：ペアエンドリードを通常のペアとして最適化する処理を無効にする。
- `-T0`：アライメントスコアの出力閾値を0に設定する。低スコアのアライメントも出力し、後続の処理で評価する。
- `-t4`：BWA-MEMで使用するスレッド数を4に指定する。
- `samtools view -b`：SAM形式をバイナリ形式のBAMに変換する。

この段階では低品質なアライメントを除外せず、次の`pairtools`による処理でマッピング品質を考慮する。

## Hi-Cリードペアの解析

次に、`pairtools parse`を用いて、マッピング結果からHi-Cリードペアの情報を抽出する。

Hi-Cリードでは、ライゲーション接合部をまたいだ配列が複数の領域に分割されてマッピングされることがある。`pairtools parse`は、こうしたアライメント情報を解析し、リードペアのゲノム上の位置、向き、マッピング状態などを記録する。

まず、参照ゲノムの各コンティグの名前と長さを記載したファイルを準備する。

```bash
samtools faidx assembly.fa
cut -f1,2 assembly.fa.fai > assembly.chrom.sizes
```

`assembly.chrom.sizes`はタブ区切りの2列のファイルで、1列目にコンティグ名、2列目に配列長が記載される。

続いて、リードペアの解析を実行する。

```bash
pairtools parse \
  --min-mapq 40 \
  --walks-policy 5unique \
  --max-inter-align-gap 30 \
  --nproc-in 4 --nproc-out 4 \
  --chroms-path assembly.chrom.sizes \
  --output parsed.pairsam.gz \
  aligned.bam
```

主なオプションの意味は以下のとおりである。

- `--min-mapq 40`：MAPQが40以上のアライメントをユニークマッピングとして扱うための閾値を指定する。
- `--walks-policy 5unique`：複数のアライメントから構成される複雑なリードペアについて、各側の5′端側にあるユニークアライメントを優先して採用する。
- `--max-inter-align-gap 30`：分割アライメント間のギャップを評価する際の閾値を30 bpに設定する。
- `--nproc-in`、`--nproc-out`：入出力ファイルの展開・圧縮処理に使用するプロセス数を指定する。
- `--chroms-path`：コンティグ名と配列長を記録したファイルを指定する。

出力される`parsed.pairsam.gz`は、リードペアの情報と元のSAMアライメント情報を保持するpairsam形式の圧縮ファイルである。

また、`pairtools`はリードペアのマッピング状態を分類する。例えば、両端がユニークにマッピングされたペアには`UU`（Unique–Unique）というタイプが割り当てられる。

## ソートとPCR重複の処理

次に、Hi-Cリードペアの情報をソートし、PCR増幅などによって生じた重複リードペアを検出する。

同一のDNA分子に由来する重複リードを複数の独立した接触情報として扱うと、Hi-C解析にバイアスが生じる可能性がある。そのため、下流の解析に先立って重複ペアを識別する。

まず、`pairtools sort`を使用してpairsamファイルをソートする。

```bash
mkdir -p tmp

pairtools sort \
  --nproc 4 \
  --tmpdir "$(pwd)/tmp" \
  --output sorted.pairsam.gz \
  parsed.pairsam.gz
```

- `--nproc 4`：ソート処理に使用するプロセス数。
- `--tmpdir`：ソートに必要な一時ファイルの保存先。ここでは作業ディレクトリ内の`tmp`を指定する。

続いて、`pairtools dedup`で重複ペアを検出・処理する。

```bash
pairtools dedup \
  --nproc-in 4 --nproc-out 4 \
  --mark-dups \
  --output-stats dedup.stats.txt \
  --output dedup.pairsam.gz \
  sorted.pairsam.gz
```

- `--mark-dups`：重複ペアを`DD`というペアタイプでマークし、SAMアライメント情報にもduplicateフラグを付与する。
- `--output-stats`：重複ペアの数やマッピング状態などの統計情報を出力する。
- `--output`：重複処理後のpairsamファイルを出力する。

なお、`--mark-dups`は重複ペアの識別・マーキングを指定するオプションである。重複ペアを出力ファイルに含めるかどうかは、`pairtools dedup`の出力設定にも依存する。ここではDovetailのパイプラインと同じ設定を採用する。

## Hi-Cライブラリの品質評価

`pairtools dedup`で生成された統計ファイル`dedup.stats.txt`を利用して、Hi-Cライブラリの品質を評価する。

統計ファイルには、マッピングされたリードペアの数、PCR重複の数、同一コンティグ内にマッピングされたペア（cis）と異なるコンティグ間にマッピングされたペア（trans）の数などが記録されている。

Dovetail Genomicsが提供している`get_qc.py`を使用すると、これらの統計情報を要約して表示できる。

```bash
python3 get_qc.py -p dedup.stats.txt
```

`get_qc.py`はPythonで記述された補助スクリプトであり、実行前に別途入手しておく必要がある。

出力される主な指標は以下のとおりである。

- **Mapped Read Pairs**：マッピングされたリードペア。
- **PCR Dup Read Pairs**：PCR重複と判定されたリードペア。
- **No-Dup Read Pairs**：重複を除いたリードペア。
- **No-Dup Cis Read Pairs**：同一コンティグ内にマッピングされた非重複ペア。
- **No-Dup Trans Read Pairs**：異なるコンティグ間にマッピングされた非重複ペア。
- **No-Dup Cis Read Pairs ≥ 1 kb**：同一コンティグ上で1 kb以上離れた位置にマッピングされた非重複ペア。

これらの指標は、Hi-Cライブラリの複雑性や近接ライゲーション由来の情報が十分に得られているかを評価する際に役立つ。

品質評価の詳細については、[Dovetail GenomicsのQCガイド](https://dovetail-analysis.readthedocs.io/en/latest/whole_genome/qc.html)を参照されたい。

## スキャフォルディング用BAMファイルの作成

最後に、処理済みのpairsamファイルからアライメント情報を取り出し、スキャフォルディングに使用するBAMファイルを作成する。

`pairtools split`を用いると、pairsam形式からリードペア情報（pairs形式）とアライメント情報（SAM/BAM形式）を分離できる。

```bash
pairtools split \
  --nproc-in 4 --nproc-out 4 \
  --output-pairs hic.pairs \
  --output-sam hic.unsorted.bam \
  dedup.pairsam.gz
```

- `--output-pairs`：Hi-Cリードペアの情報をpairs形式で出力する。
- `--output-sam`：アライメント情報を出力する。ファイル名の拡張子を`.bam`とするとBAM形式で保存される。

ここで得られた`hic.unsorted.bam`を、`samtools sort`でゲノム座標順にソートし、インデックスを作成する。

```bash
samtools sort -@ 4 \
  -T "$(pwd)/tmp/hic_sort" \
  -o hic.scaffolding.bam \
  hic.unsorted.bam

samtools index hic.scaffolding.bam
```

- `samtools sort`：アライメント情報をゲノム座標順に並べ替える。
- `-@ 4`：ソートに使用する追加スレッド数を指定する。
- `-T`：ソート処理に使用する一時ファイルのプレフィックスを指定する。
- `-o`：出力BAMファイル名を指定する。
- `samtools index`：BAMのインデックスファイル（`.bai`）を作成する。

これにより、以下のファイルが生成される。

| ファイル | 内容 |
|---|---|
| `hic.pairs` | Hi-Cリードペアの位置情報 |
| `hic.scaffolding.bam` | ゲノム座標順にソートしたアライメント |
| `hic.scaffolding.bam.bai` | BAMインデックス |

以上で、Hi-Cリードのマッピングから、スキャフォルディングに使用するBAMファイルの作成までの基本的な処理が完了する。

なお、最終BAMに含めるべきリードペアの種類、重複フラグの扱い、ソート順などは、下流で使用するスキャフォルディングソフトウェアの仕様に応じて確認する必要がある。

