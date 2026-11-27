# Velvet

Velvetは、ショートリード専用の de Bruijn グラフ（DBG）アセンブラとして開発された古典的ツールである。ショートリードのアセンブリアルゴリズムを理解するうえで、教育的価値が高いことから現在でも広く利用されている。

Velvet は DBG に基づくアセンブリを次の手順で行う。

* 1) k-mer の生成: 入力FASTQから長さ k の k-mer を取り出し、ノードとエッジ情報の初期構造を作成する。
* 2) de Bruijn グラフ構築: k-mer の (k−1)-mer 部分が一致するもの同士をエッジで結び、全体のグラフを形作る。
* 3) グラフの簡素化: Velvet の特徴は複数の手法によるグラフクリーニングである。具体的には, tip removal（先端の短い誤りパスの切除）, bubble merging（SNPなどで生じる並列パスの統合）, low-coverage edge filtering（シーケンスエラー由来の経路除去）などを行い、ショートリード特有の誤りを効果的に除去する。
* 4) コンティグ生成: 簡素化されたグラフ上の線形経路をたどり、最終的な contig 配列を出力する。

#### Velvetの実行例

Velvet は2段階のコマンドで動作する。velveth コマンドで k-mer の生成とグラフ構築の準備を行い、velvetg コマンドでグラフの簡素化とコンティグ生成を行う。

1. velveth：k-mer の生成
たとえば k=41 を指定してアセンブリを行う場合：

```
$ velveth output_dir 41 -fastq -short reads_1.fq reads_2.fq
```

ここで、output_dir：結果を格納するディレクトリ; 41：k-mer 長

2. velvetg：de Bruijn グラフの構築とコンティグ生成

```
$ velvetg output_dir -exp_cov auto -cov_cutoff auto
```
ここで、-exp_cov auto：期待カバレッジを自動推定; -cov_cutoff auto：カバレッジカットオフを自動推定

velvetg は、de Bruijn グラフの簡素化を行った後、コンティグ配列を生成する。最終的なコンティグは output_dir/contigs.fa に出力される。

k-mer 長の選択はアセンブリ結果に大きく影響する。一般に、短い k は接続性を高めるが誤結合のリスクが増え、長い k は特異性を高めるが断片化しやすいというトレードオフがある。実際には、複数の k を試して最適な結果を得ることが推奨される。