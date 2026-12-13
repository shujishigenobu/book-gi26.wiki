# 正誤表

## 第1章

### p5 ２つ目のコードブロック

seqkitの出力結果が誤り。

誤)
```
# 逆相補鎖に
seqkit seq -r -p input.fa
# 出力結果
>seq1
TACCGGGACACCTACGCGGAG <=== 訂正箇所
```

正）
```
>seq1
TACCGGGACACCTACGCGGAG
```
## 第3章

### p.31 2つ目のコードブロック

誤）行末のバックスラッシュが不要。 

正）-perc_identity はひとつづき。

### p.37 4つ目のコードブロック

誤）
```
bakta-full_out/natto_genome.fna
```

正）
```
bakta-light_out/natto_genome.fna
```

## 第7章

### p.141 １つ目コードブロック

改行場所がおかしい（-o　の前で改行があるべき）。正しくは以下の通り。

```
salmon quantmerge \
    --column numreads \
    -o salmon_quant.txt \
    --quants salmon_out_D1 salmon_out_D2 salmon_out_D3 \
             salmon_out_L1 salmon_out_L2 salmon_out_L3
```




## 付録

### p206 L13

p206 L13: 

* 誤）Fig-F3B 
* 正）図 A.3 のB