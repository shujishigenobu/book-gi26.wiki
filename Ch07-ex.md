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
salmon index -t Athaliana_transcript_ref.fasta -i Athaliana_transcript_ref.salmon.
idx -k 31
```

## 7.5.4. edgeR による発現変動解析

