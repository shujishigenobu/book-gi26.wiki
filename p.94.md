### COG

COG（Clusters of Orthologous Groups） は、原核生物を中心に発展してきた古典的なオーソログ分類体系である。COGは、進化的に保存された遺伝子群（オーソロググループ）を定義し、各グループに大まかな機能カテゴリを付与する。GOが階層的かつ多面的な注釈体系であるのに対し、COGは比較的少数のカテゴリで全体像を迅速に把握しやすい点が特徴である。ゲノム全体の機能プロファイルを概観したり、種間比較する際に有用である。

2024年版の COG データベースは、4,981 個の COG グループから構成され、2,296 種の原核生物ゲノム（細菌 2,103 種、古細菌 193 種）に由来する約 562 万個のタンパク質配列に基づいて構築されている。データベースは NCBI の FTP サイト（ftp://ftp.ncbi.nih.gov/pub/COG/）から入手可能であり、FASTA 形式の配列ファイルおよび注釈情報が提供されている。各 COG グループには、26 の機能カテゴリと 84 のパスウェイ／システムの注釈が割り当てられている。

COGを用いたアノテーションの一例として、Position-Specific Scoring Matrix（PSSM）を用いた方法を示す。ここでは、アノテーション対象のタンパク質配列 natto_genome.faa を例に説明する。開発者より各 COG グループごとにPSSMを構築した RPS-BLAST 用データベースが提供されているので、このデータベースを用いて、RPS-BLAST（rpsblast）検索を行得ことで、各推定遺伝子モデルに対応するCOGグループを同定する。

以下には、rpsblastを用いてCOGアノテーションを付与する手順の一部と出力例を示す。具体的な手順については、オンラインリソースを参照されたい。

1. COGのPSSMデータベースの準備：Cog_LE.tar.gz をダウンロードし、展開すると、rpsblast用のCOGデータベース　Cog が得られる。

```bash
$ wget https://ftp.ncbi.nlm.nih.gov/pub/mmdb/cdd/little_endian/Cog_LE.tar.gz
$ tar xzvf Cog_LE.tar.gz
```

2. rpsblastによる検索

```bash
rpsblast -query natto_genome.faa -db Cog -evalue 0.01 -max_target_seqs 10 -outfmt "6 qseqid sseqid evalue qcovs stitle" > natto_genome.faa.rpsblast.cog.txt
```

3. 有意なヒットをフィルタリングし、各遺伝子に対応するCOGグループを同定する

検索結果から、被覆率（coverage）が 70%以上のヒットを抽出しトップヒットのみを残し、対応する COG ID を取得する。

```bash
$ awk -F'[\t,]' '!x[$1]++ && $4>=70 {print $1,$5}' OFS="\t" natto_genome.faa.rpsblast.cog.txt > natto_genome.faa.rpsblast.cog2.txt
```
4. COGアノテーション情報の付与

COG IDと機能カテゴリの対応表は、COGデータベースのアノテーションファイル（cog-24.mapping.tab）に含まれている。このファイルを参照して、各遺伝子に対応するCOG IDから機能カテゴリを付与する。

```bash
awk -F "\t" 'NR==FNR {a[$1]=$2;next} {if ($2 in a){print $1, $2, a[$2]} else {print $0}}' OFS="\t" cog-24.mapping.tab natto_genome.faa.rpsblast.cog2.txt > tmp.txt
```

複数カテゴリが割り当てられている場合は、最初の1文字（優先カテゴリ）のみを抽出する。

```bash
awk -F "\t" '{if ( length($3)>1 ) { $3 = substr($3, 0, 1) } else { $3 = $3 }; print}' OFS="\t" tmp.txt > tmp2.txt
```

最後に、カテゴリ記号とその定義を対応付けるため、cog-24.fun.tab を利用する。機能カテゴリーのアルファベットコードとその定義の対応は、cog-24.def.tab に記載されている。このファイルを用いて、最終的に各遺伝子に対応する機能カテゴリの説明を付与する。

```bash
 awk -F "\t" 'NR==FNR {a[$1]=$4;next} {if ($3 in a){print $0, a[$3]} else {print $0}}' OFS="\t" cog-24.fun.tab temp2 > natto_genome.faa.rpsblast.cog3.txt
 ```

出力結果（TSV）の例

```
HLOOAC_00003	COG2956	M	Cell wall/membrane/envelope biogenesis
HLOOAC_00006	COG5912	D	Cell cycle control, cell division, chromosome partitioning
HLOOAC_00011	COG0564	J	Translation, ribosomal structure and biogenesis
HLOOAC_00013	COG0517	T	Signal transduction mechanisms
...
```
