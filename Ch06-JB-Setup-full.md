# JBrowse 2のインストールと実習環境の構築

## 1. 概要

本ページでは、第6章6.4.1節「JBrowseの使い方」（p.102〜）で紹介したJBrowse 2のインストール方法と、ゲノムブラウザの構築手順を詳しく解説する。

書籍では、JBrowseの初期化、リファレンスゲノムの登録、アノテーショントラックの作成、簡易ウェブサーバによる表示までの基本的な操作を紹介した。本ページでは、クリーンなUbuntu Linux環境へのソフトウェアのインストールから始め、これらの操作を実際に実行するための手順を説明する。

演習には、第3章で解析した納豆菌ゲノムのアセンブリ結果とBaktaによる遺伝子アノテーションを使用する。

### 動作確認済みの解析環境

以下の環境で、一連の手順が正常に動作することを確認した。

| 項目 | 環境・バージョン |
|---|---|
| OS | Ubuntu Server 24.04.5 LTS（x86_64） |
| AWS EC2インスタンス | `m7i-flex.large`（2 vCPU、8 GiB RAM） |
| EBS | 20 GiB |
| Node.js | 24.23.0 |
| npm | 11.21.3 |
| JBrowse 2 CLI | 4.3.0 |
| samtools | 1.19.2 |
| htslib（bgzip、tabix） | 1.19 |
| SeqKit | 2.3.0 |

JBrowse 2は継続的に開発されているソフトウェアであり、バージョンによってコマンドの仕様や動作が変わることがある。本ページでは、書籍執筆時より新しいJBrowse CLI 4.3.0を使用している。

今回の実習では、Ubuntuのパッケージ管理システム`apt`と、Node.jsのパッケージ管理システム`npm`を使用する。(第３章、第7章等で使用したCondaは使用しない。)

## 2. ソフトウェアのインストール

### 2.1 samtools、htslib、SeqKitのインストール

まず、ゲノム配列やアノテーションファイルの処理に使用するソフトウェアをインストールする。

Ubuntuのターミナルで、以下を実行する。

```bash
sudo apt update

sudo apt install -y --no-install-recommends \
    samtools \
    tabix \
    seqkit \
    curl \
    unzip \
    ca-certificates
```

ここでインストールする主なツールは以下のとおりである。

| ツール | 用途 |
|---|---|
| samtools | FASTAインデックスの作成など |
| bgzip | GFF3ファイルの圧縮 |
| tabix | 圧縮したGFF3のインデックス作成 |
| SeqKit | FASTAファイルの操作とインデックス作成 |

`tabix`パッケージをインストールすることで、`bgzip`と`tabix`の両方を利用できる。

インストール後、バージョンを確認する。

```bash
samtools --version | head -n 2
bgzip --version
tabix --version
seqkit version
```

### 2.2 Node.jsとnpmのインストール

JBrowse 2 CLIはNode.js上で動作するため、Node.jsとnpmをインストールする。

ここでは、NodeSourceが提供するNode.js 24系のパッケージリポジトリを使用する。

まず、リポジトリ設定用のスクリプトをダウンロードする。

```bash
curl -fsSL \
    https://deb.nodesource.com/setup_24.x \
    -o setup_node.sh
```

スクリプトの配布元と内容を確認したうえで実行する。

```bash
sudo -E bash setup_node.sh
sudo apt install -y nodejs
```

インストール後、バージョンを確認する。

```bash
node --version
npm --version
```

今回の検証では、Node.js v24.23.0、npm 11.21.3がインストールされた。

### 2.3 JBrowse 2 CLIのインストール

JBrowse 2 CLIをnpmでインストールする。

```bash
sudo npm install -g @jbrowse/cli
```

`-g`は、システム全体で利用できるようにグローバルインストールする指定である。

インストール後、以下で確認する。

```bash
jbrowse --version
which jbrowse
jbrowse --help
```

今回の環境では、以下のように表示された。

```text
@jbrowse/cli version 4.3.0
/usr/bin/jbrowse
```

これで、JBrowse 2 CLIのインストールは完了である。

参考：[[JBrowse 2公式インストールガイド](https://jbrowse.org/jb2/docs/installation/)](https://jbrowse.org/jb2/docs/installation/)

## 3. 演習データの準備

本実習では、第3章の納豆菌ゲノム解析で得られた以下の2つのファイルを使用する。

| ファイル | 内容 |
|---|---|
| `natto_genome.fna` | 納豆菌のゲノムアセンブリ配列（FASTA形式） |
| `natto_genome.gff3` | Baktaによる遺伝子アノテーション（GFF3形式） |

今回の検証では、Bakta 1.12.2、データベースv6.0（light）によるアノテーションを使用した。

これらのファイルを、第3章の解析結果から用意する。

作業ディレクトリを作成する。

```bash
mkdir -p ~/handson-jbrowse
cd ~/handson-jbrowse
```

このディレクトリに`natto_genome.fna`と`natto_genome.gff3`を配置する。


## 4. JBrowseの初期化

JBrowseのウェブアプリケーションを作成する。

```bash
jbrowse create jb
```

このコマンドにより、`jb`というディレクトリが作成され、JBrowseのウェブアプリケーションに必要なHTML、JavaScriptなどのファイルが配置される。`jb/index.html`、`jb/static/`などが存在することを確認する。

JBrowse 2は、基本的にこれらの静的ファイルをウェブサーバから配信することで動作する。専用のデータベースサーバを構築する必要はない。

## 5. リファレンスゲノムの登録

最初に、納豆菌ゲノムのFASTAファイルをJBrowseのリファレンスゲノムとして登録する。

### 5.1 FASTAインデックスの作成

SeqKitを使用して、FASTAインデックスを作成する。

```bash
seqkit faidx natto_genome.fna
```

これにより、FASTAファイル内の各配列へ効率よくアクセスするためのインデックスが作成される。

samtoolsを使用する場合は、次のコマンドでもFASTAインデックスを作成できる。

```bash
samtools faidx natto_genome.fna
```

### 5.2 JBrowseへのアセンブリ登録

```bash
jbrowse add-assembly natto_genome.fna \
    --out jb --load copy
```

主なオプションの意味は以下のとおりである。

- `--out jb`：JBrowseの設定・データディレクトリを指定する。
- `--load copy`：入力ファイルをJBrowseのデータディレクトリへコピーして登録する。

アセンブリの情報は、`jb/config.json`に記録される。


## 6. アノテーションデータのインポート

次に、BaktaのGFF3ファイルをJBrowseのトラックとして追加する。

GFF3ファイルを効率よく表示するために、以下の前処理を行う。

### 6.1 GFF3からFASTA部分を除去

BaktaのGFF3には、末尾にゲノム配列がFASTA形式で含まれる場合がある。

アノテーショントラックとして使用する際には不要なため、GFF3のアノテーション部分のみを取り出す。

```bash
awk '$1 ~ /^##FASTA/ { exit } { print }' \
    natto_genome.gff3 > natto_genome.nofasta.gff3
```

`awk`は、`##FASTA`で始まる行を検出すると処理を終了する。それ以前のGFF3アノテーション情報のみが出力される。

### 6.2 GFF3を座標順にソート

GFF3のコメント行を先頭に保持し、アノテーション行を配列名と開始座標でソートする。

```bash
grep '^#' natto_genome.nofasta.gff3 \
    > natto_genome.sorted.gff3

grep -v '^#' natto_genome.nofasta.gff3 | \
    sort -t $'\t' -k1,1 -k4,4n \
    >> natto_genome.sorted.gff3
```

主なコマンド・オプションは以下のとおりである。

- `grep '^#'`：`#`で始まるコメント・ヘッダー行を抽出する。
- `grep -v '^#'`：コメント行を除いたアノテーション行を抽出する。
- `sort -t $'\t'`：タブをフィールドの区切り文字に指定する。
- `-k1,1`：第1列の配列名でソートする。
- `-k4,4n`：第4列の開始座標で数値順にソートする。
- `>>`：既存ファイルの末尾に追記する。

処理結果を確認する。

```bash
head natto_genome.sorted.gff3
```

`##gff-version 3`などのヘッダーが保持され、その後にアノテーション行が続いていればよい。

### 6.3 bgzipによる圧縮とtabixインデックス作成

GFF3をbgzipで圧縮する。

```bash
bgzip -k natto_genome.sorted.gff3
```

`-k`は、圧縮後も元のGFF3ファイルを残すための指定である。

続いて、tabixでインデックスを作成する。

```bash
tabix -p gff natto_genome.sorted.gff3.gz
```

`-p gff`は、GFF形式に対応したインデックス作成方法を指定するオプションである。

処理後には、以下の3ファイルが存在する。

```text
natto_genome.sorted.gff3
natto_genome.sorted.gff3.gz
natto_genome.sorted.gff3.gz.tbi
```

インデックスが正常に機能するか、ゲノム上の特定領域を取り出して確認できる。

```bash
tabix natto_genome.sorted.gff3.gz \
    contig_1:1-10000 | head
```

今回の検証では、指定した領域のアノテーション情報が正常に出力された。

### 6.4 JBrowseへのトラック追加

圧縮したGFF3ファイルを、JBrowseのアノテーショントラックとして登録する。

```bash
jbrowse add-track natto_genome.sorted.gff3.gz \
    --out jb --load copy --name bakta
```

- `--out jb`：JBrowseのディレクトリを指定する。
- `--load copy`：データファイルをJBrowseのディレクトリへコピーする。
- `--name bakta`：ブラウザに表示するトラック名を`bakta`にする。

トラックの登録情報は`jb/config.json`に記録される。

### 6.5 遺伝子名・IDの検索インデックスを作成

JBrowseで遺伝子名やIDを検索できるように、テキストインデックスを作成する。

```bash
jbrowse text-index --out jb --perTrack \
    --tracks natto_genome.sorted.gff3 \
    --attributes=ID,gene \
    --exclude=region \
    --force
```

主なオプションの意味は以下のとおりである。

- `--perTrack`：トラックごとに検索インデックスを作成する。
- `--tracks`：インデックスを作成する対象のTrack IDを指定する。
- `--attributes=ID,gene`：検索対象となるGFF3の属性を指定する。
- `--exclude=region`：`region`フィーチャーをインデックスの対象から除外する。
- `--force`：既存の検索インデックスを上書きする。

**書籍掲載のコマンドとの違い**

書籍では、`--tracks natto_genome.sorted`と記述しているが、今回のJBrowse CLI 4.3.0では、登録時に生成されたTrack IDは`natto_genome.sorted.gff3`であるため、`--tracks`の指定を`natto_genome.sorted.gff3`に変更した。

## 7. 簡易ウェブサーバによる動作確認

JBrowseのアセンブリとトラックを登録したら、ウェブサーバを起動し、ブラウザで表示を確認する。

ここではNode.jsの`serve`を使用する。

### 7.1 ウェブサーバを起動

作業ディレクトリ`~/handson-jbrowse`で、以下を実行する。

```bash
npx --yes serve -s jb -l 3000
```

- `npx`：npmパッケージのコマンドを実行する。必要に応じてパッケージを取得する。
- `--yes`：パッケージの取得・実行に関する確認を自動承認する。
- `serve`：静的ファイルを配信するウェブサーバ。
- `-s jb`：`jb`ディレクトリをSPA（Single Page Application）として配信する。
- `-l 3000`：3000番ポートで待ち受ける。

ウェブサーバはフォアグラウンドで動作するため、このターミナルは起動したままにする。

サーバを終了する際には、`Ctrl + C`を押す。

### 7.2 VS Code Remote-SSHを利用する場合

VS CodeのRemote-SSH機能でEC2に接続している場合、VS Codeのポート転送機能を利用して、ローカルPCのブラウザからJBrowseにアクセスできる。VS Codeのターミナルでウェブサーバを起動すると、VS Codeが3000番ポートを自動的に検出し、表示された案内からブラウザを起動すると、JBrowseのトップページが開くはずである。自動的にポート転送されない場合は、VS Codeの「PORTS」パネルからリモートの3000番ポートを手動で転送する。

ローカルPCのブラウザで、次のURLを開く。

`http://localhost:3000`

なお、AWSのセキュリティグループで3000番ポートをインターネットに公開する必要はない。

### 7.3 VS Codeを利用しない場合：SSHポートフォワーディング

VS Codeを使用せず、通常のSSH接続を利用する場合も、SSHポートフォワーディングによってJBrowseにアクセスできる。

まず、EC2上でJBrowseのウェブサーバを起動する。

```bash
cd ~/handson-jbrowse
npx --yes serve -s jb -l 3000
```

続いて、ローカルPCの別のターミナルからSSH接続し、ポート転送を設定する。

```bash
ssh -i ~/.ssh/book-gi26-key.pem \
    -N -L 3000:127.0.0.1:3000 \
    ubuntu@EC2_PUBLIC_IP
```

`EC2_PUBLIC_IP`は、EC2インスタンスのパブリックIPv4アドレスに置き換える。また、SSH秘密鍵のパスは実際の環境に合わせて変更する。

主なオプションの意味は以下のとおりである。

- `-i`：SSH接続に使用する秘密鍵ファイルを指定する。
- `-N`：リモートでコマンドを実行せず、ポート転送のみを行う。
- `-L 3000:127.0.0.1:3000`：ローカルPCの3000番ポートへの通信を、SSH経由でEC2側の3000番ポートへ転送する。

すでにSSH設定ファイル（`~/.ssh/config`）に接続先を登録している場合は、以下のように簡潔に指定できる。

```bash
ssh -N -L 3000:127.0.0.1:3000 book-gi26-ch06
```

SSHトンネルを維持した状態で、ローカルPCのブラウザから以下にアクセスする。

`http://localhost:3000`

これにより、VS Codeを使用した場合と同様にJBrowseを操作できる。


## 8. JBrowseの動作確認

ブラウザでJBrowseが開いたら、以下を確認する。

1. **JBrowseのトップページが表示される。**
2. **リファレンスゲノムとして`natto_genome.fna`を選択できる。**
3. **`bakta`アノテーショントラックを追加・表示できる。**
4. **遺伝子IDや遺伝子名による検索ができる。**

今回の検証では、これら4項目すべてが正常に動作することを確認した。

これにより、納豆菌のゲノム配列とBaktaによる遺伝子アノテーションを、ウェブブラウザ上で閲覧できる環境が構築された。

## 参考資料

- [[JBrowse 2公式ドキュメント](https://jbrowse.org/jb2/docs/)](https://jbrowse.org/jb2/docs/)
- [[JBrowse 2インストールガイド](https://jbrowse.org/jb2/docs/installation/)](https://jbrowse.org/jb2/docs/installation/)
- [[htslib公式サイト](https://www.htslib.org/)](https://www.htslib.org/)
- [[samtools公式サイト](https://www.htslib.org/)](https://www.htslib.org/)
- [[SeqKit公式サイト](https://bioinf.shenwei.me/seqkit/)](https://bioinf.shenwei.me/seqkit/)
- [[Visual Studio Code Remote-SSH](https://code.visualstudio.com/docs/remote/ssh)](https://code.visualstudio.com/docs/remote/ssh)