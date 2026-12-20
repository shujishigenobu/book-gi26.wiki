# 7.5 実践演習：RNA-seq データ解析

(p.138-148)

## 7.5.1. 実験デザインとパイプラインの概要

## 7.5.2. データセット

* https://github.com/shujishigenobu/book-gi26/releases/download/ch07-data-v1.0/cch7_ex.tar.gz

上記URLからダウンロードし、解凍してください。解凍後のファイル構成は以下の通り。

```
cch7_ex/
├── Athaliana_transcript_ref.fasta
└── IlluminaReads
    ├── D1_R1.fastq
    ├── D2_R1.fastq
    ├── D3_R1.fastq
    ├── L1_R1.fastq
    ├── L2_R1.fastq
    └── L3_R1.fastq
```
## 7.5.3. Salmon による発現量推定

```
salmon index -t Athaliana_transcript_ref.fasta -i Athaliana_transcript_ref.salmon.idx -k 31
```
```
salmon quant -i Athaliana_transcript_ref.salmon.idx 
               -l A \                               
               -r IlluminaReads/D1_R1.fastq         
               -o salmon_out_D1 \                   
               -p 2
```

注）`Athaliana_transcript_ref.fasta` は、拡張子が `.fasta` ですが、実体はgzip圧縮されたFASTAファイルです。Salmonではそのまま読み込むことができるため、解析手順を変更する必要はありません。（2026-12-20現在；将来的に修正予定）

### （補足）シェルスクリプトによる一括実行［p.141］

前述のように、各サンプルについて手動でコマンドを実行してもよいが、シェルスクリプトを利用すれば、複数サンプルの解析を一括して実行できる。作業の効率化に加え、ファイル名の入力間違いなどのヒューマンエラーを防ぐことにもつながる。

以下の例では、`IlluminaReads` ディレクトリ内の `*_R1.fastq` に一致するFASTQファイルを順番に処理し、Salmonによる発現定量を実行する。

各サンプルの解析結果は `salmon_サンプル名` ディレクトリに、実行ログは `run_salmon_サンプル名.log` に保存される。

```bash
for f in IlluminaReads/*_R1.fastq
do
    name=$(basename "$f" _R1.fastq)

    salmon quant \
        -i Athaliana_transcript_ref.salmon.idx \
        -l A \
        -r "$f" \
        -o "salmon_out_${name}" \
        > "run_salmon_${name}.log" 2>&1
done
```

```
salmon quantmerge \
    --column numreads \
    -o salmon_quant.txt \
    --quants salmon_out_D1 salmon_out_D2 salmon_out_D3 \
             salmon_out_L1 salmon_out_L2 salmon_out_L3
```

## 7.5.4. edgeR による発現変動解析

```R
library(edgeR)  

dat <- read.delim("salmon_quant.txt",  row.names=1)  
colnames(dat) <- c("D1", "D2", "D3", "L1", "L2", "L3")
```

```R
category <- c("D", "D", "D", "L", "L", "L")  
y <- DGEList(dat, group=category)  

keep <- filterByExpr(y, group = y$samples$group, min.total.count=3, min.count=1)
y <- y[keep, , keep.lib.sizes = TRUE]  
```
正規化
```
> y <- calcNormFactors(y, method = "TMM")
> y$samples                                  
   group lib.size norm.factors  
D1     D   232200    1.0893989  
D2     D   211877    1.0862693  
D3     D   237463    1.0644724  
L1     L   362196    0.9139904  
L2     L   316769    0.9179276  
L3     L   328381    0.9462179

```
```R
y.cpm.tmm <- cpm(y, normalized.lib.size=T)  
write.table(y.cpm.tmm, file="cpm.tmm.txt", sep="\t", quote=F)  
```

発現変動解析 (edgeR classic)

```R
y <- estimateDisp(y)　# 負の二項分布の分散の推定
y$common.dispersion   # 全遺伝子共通の分散を確認
summary(y$tagwise.dispersion)  # 遺伝子ごとの分散の要約統計量を確認

de <- exactTest(y, pair=c("D", "L"))    # ２群間比較の検定
topTags(de)                             # 上位遺伝子の表示

```
```R
de.sorted <- topTags(de, n=nrow(de$table))　# 全遺伝子の結果を取得
de.tab <- de.sorted$table 
write.table(de.sorted$table, "de.txt", sep="\t", quote=F)
```

発現変動解析 (GLM)

```R
group <- factor(c("D", "D", "D", "L", "L", "L"))
group <- relevel(group, ref="D")
y2 <- DGEList(dat, group=group)
keep <- filterByExpr(y2, group = y2$samples$group, min.total.count=3, min.count=1)
y2 <- y2[keep, , keep.lib.sizes = TRUE]
y2 <- calcNormFactors(y2, method = "TMM")
```


次に、デザインマトリクスを定義する。ここでは切片なしのモデルを指定するため、model.matrix(0 ~ group) とする。

```R
design <- model.matrix(~0 + group)  
rownames(design) <- colnames(y2)  

design
```

負の二項分布にもとづき分散を推定する。

```R
y2 <- estimateDisp(y2, design, robust=TRUE)
y2$common.dispersion

summary(y2$tagwise.dispersion)
```

GLMの当てはめを行い、L vs D の比較を行う。glmQLFit()関数を使う。

```R
fit <- glmQLFit(y2, design)
head(fit$coefficients)
```

```R
contrast_LD <- makeContrasts(groupL - groupD, levels=design)
qlf <- glmQLFTest(fit, contrast=contrast_LD)
topTags(qlf)
```

結果を保存
```R
tab <- topTags(qlf, n=nrow(qlf$table))
write.table(tab$table, "qlf.treat.txt", sep="\t", quote=F)
```

DEG の抽出と可視化

```R
detags <- decideTests(de, p.value=0.01, lfc=1))  
summary(detags)
```

MAプロット
```R
de.names <- row.names(y[decideTests(de, p.value=0.01, lfc=1) !=0, ])
plotSmear(y, de.tags=de.names)
abline(h=c(-1, 1), col="blue", lty=2)
```

ボルケーノプロット
```R
results <- de.sorted$table
col.base <- rgb(0, 0, 0, alpha = 0.3)
plot(results$logFC, -log10(results$FDR),
     pch = 20, cex = 0.6, col = col.base, 
     xlab = "log2 Fold Change", ylab = "-log10 FDR", main = "Volcano Plot")

# 有意遺伝子をハイライト
sig <- results$FDR < 0.01 & abs(results$logFC) > 1
points(results$logFC[sig], -log10(results$FDR[sig]), pch = 20, cex = 0.6, col = "red")
abline(v = c(-1, 1), lty = 2)         
abline(h = -log10(0.01), lty = 2)     
```

MDSプロット

```R
plotMDS(y, col=c(as.numeric(y$samples$group)))
```

上位DEGの確認

```R
y.cpm.tmm["AT1G29920.1",]
```

```R
library(ggplot2)

# 発現値を抽出
gene_id <- "AT1G29920.1"
expr <- y.cpm.tmm[gene_id, ]

# サンプル情報をデータフレームにまとめる
df <- data.frame(
  Sample = names(expr),
  Expression = as.numeric(expr) + 1, # CPMに1を加えて対数変換に備える
  Group = c("D", "D", "D", "L", "L", "L")
)

# 箱ひげ図 + 散布図
ggplot(df, aes(x = Group, y = Expression, color = Group)) +
  geom_boxplot(outlier.shape = NA, alpha = 0.3) +
  geom_jitter(width = 0.1, size = 3, alpha = 0.8) +
  scale_y_log10() +   
  labs(title = gene_id,
       y = "CPM + 1 (TMM normalized, log10 scale)") +
  theme_minimal(base_size = 14) +
  theme(legend.position = "none")
```

GOエンリッチメント解析

GOアノテーションデータの準備

### GAF形式のアノテーションファイルからGMT形式への変換（オンラインサポートコンテンツ）

GO 解析には、遺伝子と GO タームの対応表が必要である。モデル植物のシロイヌナズナの場合、Bioconductor の org.At.tair.db パッケージを利用すれば遺伝子と GO タームの対応が整備済みであり、そのまま利用できる。しかし、本書ではより汎用的な方法として、非モデル生物にも対応できる GO アノテーションデータの準備法を紹介する。

clusterProfiler では、遺伝子と GO タームの対応表を TERM2GENE という形式のデータフレームとして与える必要がある。TERM2GENE は2列のテーブルで、1列目に GO ターム ID、2列目に遺伝子 ID を記載する。さらに clusterProfiler には、GMT 形式ファイルを読み込んで TERM2GENE に変換する機能（read.gmt()）が備わっている。

GMT 形式（Gene Matrix Transposed）とは gene set を記録する一般的な形式であり、1行が1つの gene set に対応する。1列目にセット名（ここでは GO ID）、2列目に説明文、3列目以降に遺伝子 ID をタブ区切りで列挙する。[(https://docs.gsea-msigdb.org/#GSEA/Data_Formats/#gmt-gene-matrix-transposed-file-format-gmt)]

一方、GAF 形式（Gene Annotation File）は GO コンソーシアムから提供されている標準的なアノテーション形式であり、1行が1つのアノテーションに対応し、遺伝子 ID、GO ターム ID、エビデンスコードなどがタブ区切りで記録されている。

そこで、汎用性を重視して、まず GAF 形式のファイルを GMT 形式に変換し、それを clusterProfiler で読み込む手順を紹介する。

Gene Ontology コンソーシアムに遺伝子とGOタームの対応表がGAF形式で公開されている。以下のURLから、シロイヌナズナのアノテーションファイルをダウンロードする。

https://current.geneontology.org/products/pages/downloads.html

ファイル名：tair.gaf

GAFファイルを、clusterProfilerで扱えるGMT形式に変換する。以下にRubyスクリプトの例を示す。

```ruby
# gaf2gmt.rb
# GAF形式のファイルをGMT形式に変換するスクリプト
gene2gos = Hash.new { |h,k| h[k] = [] }
ARGF.each_line do |line|
  next if line.start_with?('!')
  f = line.chomp.split("\t")
  gene = f[1]          # DB Object ID（TAIR: ATxGxxxxx）
  go   = f[4]          # GO:0000000
  gene2gos[gene] << go
end

go2genes = Hash.new { |h,k| h[k] = [] }
gene2gos.each { |g,gos| gos.uniq.each { |go| go2genes[go] << g } }

go2genes.each { |go, genes| puts [go, genes.size, genes.sort.uniq.join("\t")].join("\t") }
```

```bash
$ ruby gaf2gmt.rb tair.gaf > go2gene.gmt
```

R 側では clusterProfiler::read.gmt() で取り込める。

オンラインコンテンツの補足説明ここまで。以下、本文 p.147へ続く。

GMT形式ファイルの読み込み

```R
library(clusterProfiler)
library(GO.db)

go2gene <- read.gmt("tair.gaf.gmt") # GMT形式のGOアノテーションデータの読み込み
go2gene.expand <- buildGOmap(go2gene) # GOの階層構造を考慮して拡張

#GOタームの名称と分類の取得　(ONTLOGY: BP, MF, CC)
gonames <- AnnotationDbi::select(GO.db, keys=keys(GO.db), columns=c("TERM", "ONTOLOGY")) 

# Biological Process (BP) のみを対象にする場合
gonames.bp <- subset(gonames, ONTOLOGY=="BP") 
go2gene.expand.bp <- subset(go2gene.expand, term %in% gonames.bp$GOID) 

```

ORA
```R
upreg <- subset(de.tab, logFC >= 1.0 & FDR < 0.01)
upregGenes <- rownames(upreg) 
upregGenes2 <- sub("\\.\\d+$", "", upregGenes) # GeneIDの末尾のtranscriptバージョン番号を削除
bg.genes <- sub("\\.\\d+$", "", rownames(D))   # 背景遺伝子リストの準備

upreg.bp.fisher <- enricher(gene=upregGenes2, 
                            universe=bg.genes, 
                            TERM2GENE=go2gene.expand.bp, TERM2NAME=gonames, 
                            minGSSize = 10, maxGSSize = 200)
dotplot(upreg.bp.fisher, showCategory=12)
```

GSEA
```R
# FDR値にもとづくスコア: FDR値の対数に符号を付与することによって、発現変動の方向性を考慮
expScore <- sign(de.tab$logFC) * log(de.tab$FDR) * (-1) 

names(expScore) <- sub("\\.\\d+$", "", rownames(de.tab))
expScore <- expScore[is.finite(expScore)] # 欠損値や無限大を除去
expScore.sort <- sort(expScore, decreasing=T)
fdr.bp.gsea <- GSEA(geneList=expScore.sort,
                    TERM2GENE=go2gene.expand.bp, TERM2NAME=gonames, 
                    minGSSize = 5, maxGSSize = 100, 
                    pAdjustMethod="none", pvalueCutoff=0.05)
ridgeplot(fdr.bp.gsea, showCategory=20)
gseaplot(fdr.bp.gsea, geneSetID=1)
```