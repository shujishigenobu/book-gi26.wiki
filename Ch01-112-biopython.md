# Biopythonの使用例

biopythonは、Pythonで生物学的配列データを扱うためのライブラリである。インストールは、`pip install biopython` で行える。

```python
from Bio.Seq import Seq

# DNA 配列（5'→3'）  
dna = Seq("ATGGCCCTGTGGATGCGCCTC")

# 逆相補配列（5'→3' で返る）  
revcomp = dna.reverse_complement()  
print("rev-comp:", str(revcomp))  # GAGGCGCATCCACAGGGCCAT

# 翻訳  
pep = dna.translate()  
print("translate:", str(pep)) # MALWMRL

```