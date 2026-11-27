# Spike-in による正規化

### Spike-in コントロールを使った正規化

スパイクイン（spike-in）とは、既知の配列と量をもつ外部由来のRNA分子をサンプルRNAに一定量加える手法である。代表例として ERCC（External RNA Controls Consortium）が設計した人工RNAセットがあり、RNA-Seq 実験で度々利用される。スパイクインの目的は、ライブラリ調製効率やシーケンス深度のばらつきを補正し、サンプル間の定量比較を可能にすることである。一般的な正規化手法は、全体の発現分布が大きく変化しないことを前提としているが、細胞の転写活性が全体的に増減する場合や、大規模な遺伝子群が一方向に変動する場合にはこの前提が崩れる。その結果、内部正規化では真の変動が誤って打ち消される危険がある。これに対して、同量添加されたスパイクインを基準とすれば、内因性遺伝子の変化が「相対的な比率の変動」なのか「総転写量の変動」なのかを区別できる。このように、スパイクインはサンプル間でトランスクリプトームが大きく変化しうる条件において特に有効である。

スパイクインを用いた正規化にはいくつかの方法がある。最も単純なのは、スパイクイン由来のカウントを基にサンプルごとのスケーリング係数を算出する方法である。既知量の ERCC を等量添加していれば、そのカウントから“実効ライブラリサイズ”を推定し、内因性遺伝子に同じ係数を適用できる。以下に edgeR に組み込む例を示す。

```R
library(edgeR)

# counts: matrix (genes x samples)
# group:  factor length = ncol(counts)

# 1) ERCC 行の抽出
is_ercc <- grepl("^ERCC-", rownames(counts))

# 2) ERCC 総カウントからサイズ係数を作成
ercc_lib <- colSums(counts[is_ercc, , drop = FALSE])
sizefac_ercc <- (ercc_lib + 1) / exp(mean(log(ercc_lib + 1)))  # 幾何平均で中心化

# 3) DGEList 作成
y <- DGEList(counts = counts, group = group)

# 4) offset を明示的に与える（= log(lib.size * sizefac)）
eff_libsize <- y$samples$lib.size * sizefac_ercc
y$offset <- matrix(log(eff_libsize), nrow = nrow(y), ncol = ncol(y), byrow = TRUE)

# 注）offset を与える場合、calcNormFactors() は不要（二重補正になるため）
```

RUV は ERCC スパイクインのようなコントロール遺伝子を用いて、不要な技術的要因（nuisance technical effects） を推定し、モデルに調整項として組み込む手法である。edgeR と併用するコード例を以下に示す。ここでのポイントは、RUV により「不要因子 W」を推定し、それを edgeR の GLM モデルに共変量として組み込む点にある。

```R
library(RUVSeq); library(edgeR)

ctl <- rownames(counts)[grepl("^ERCC-", rownames(counts))]  # ERCC の抽出
set <- newSeqExpressionSet(as.matrix(counts), phenoData=data.frame(grp, row.names=colnames(counts)))
set <- betweenLaneNormalization(set, which="upper")          # 任意の正規化（例）

ruv <- RUVg(normCounts(set), ctl, k=1)                       # k=1〜3 を検討
y <- DGEList(counts = counts)
y <- calcNormFactors(y, method="none")                       # RUV併用時はサイズ因子を固定

design <- model.matrix(~ grp + ruv$W)                        # 不要因子 W を共変量に
y <- estimateDisp(y, design)
fit <- glmQLFit(y, design)
qlf <- glmQLFTest(fit, coef="grpTreatment")
topTags(qlf)
```

実際の RNA-seq 実験の現場では、コストや手間の問題からスパイクインコントロールが常用されることは多くない。しかし、サンプル間でトランスクリプトームが大きく変化する条件や、異なるグループ間での比較などバッチ効果が懸念される状況においては、スパイクインが特に有効である。


