<h1><span>JBrowse 2のインストールと実習環境の構築</span></h1><h2><span>1. 概要</span></h2><p><span>本ページでは、第6章6.4.1節「JBrowseの使い方」（p.102〜）で紹介したJBrowse 2のインストール方法と、ゲノムブラウザの構築手順を詳しく解説する。</span></p><p><span>書籍では、JBrowseの初期化、リファレンスゲノムの登録、アノテーショントラックの作成、簡易ウェブサーバによる表示までの基本的な操作を紹介した。本ページでは、クリーンなUbuntu Linux環境へのソフトウェアのインストールから始め、これらの操作を実際に実行するための手順を説明する。</span></p><p><span>演習には、第3章で解析した納豆菌ゲノムのアセンブリ結果とBaktaによる遺伝子アノテーションを使用する。</span></p><h3><span>動作確認済みの解析環境</span></h3><p><span>以下の環境で、一連の手順が正常に動作することを確認した。</span></p>
項目 | 環境・バージョン
-- | --
OS | Ubuntu Server 24.04.5 LTS（x86_64）
AWS EC2インスタンス | m7i-flex.large（2 vCPU、8 GiB RAM）
EBS | 20 GiB
Node.js | 24.23.0
npm | 11.21.3
JBrowse 2 CLI | 4.3.0
samtools | 1.19.2
htslib（bgzip、tabix） | 1.19
SeqKit | 2.3.0

<p><span>今回の検証では、Bakta 1.12.2、データベースv6.0（light）によるアノテーションを使用した。</span></p><p><span>これらのファイルを、第3章の解析結果から用意する。</span></p><p><span>作業ディレクトリを作成する。</span></p><pre><code><span>mkdir -p ~/handson-jbrowse
cd ~/handson-jbrowse</span></code></pre><p><span>このディレクトリに</span><code><span>natto_genome.fna</span></code><span>と</span><code><span>natto_genome.gff3</span></code><span>を配置する。</span></p><pre><code><span>ls -lh natto_genome.fna natto_genome.gff3</span></code></pre><p><span>今回の検証で使用したファイルは、それぞれ約4.1 MB、5.1 MBであった。</span></p><h2><span>4. JBrowseの初期化</span></h2><p><span>JBrowseのウェブアプリケーションを作成する。</span></p><pre><code><span>jbrowse create jb</span></code></pre><p><span>このコマンドにより、</span><code><span>jb</span></code><span>というディレクトリが作成され、JBrowseのウェブアプリケーションに必要なHTML、JavaScriptなどのファイルが配置される。</span></p><p><span>今回のJBrowse CLI 4.3.0では、約56 MBのディレクトリが生成された。</span></p><pre><code><span>ls -lh jb/
du -sh jb</span></code></pre><p><code><span>jb/index.html</span></code><span>、</span><code><span>jb/static/</span></code><span>などが存在することを確認する。</span></p><p><span>JBrowse 2は、基本的にこれらの静的ファイルをウェブサーバから配信することで動作する。専用のデータベースサーバを構築する必要はない。</span></p><h2><span>5. リファレンスゲノムの登録</span></h2><p><span>最初に、納豆菌ゲノムのFASTAファイルをJBrowseのリファレンスゲノムとして登録する。</span></p><h3><span>5.1 FASTAインデックスの作成</span></h3><p><span>SeqKitを使用して、FASTAインデックスを作成する。</span></p><pre><code><span>seqkit faidx natto_genome.fna</span></code></pre><p><span>これにより、FASTAファイル内の各配列へ効率よくアクセスするためのインデックスが作成される。</span></p><p><span>samtoolsを使用する場合は、次のコマンドでもFASTAインデックスを作成できる。</span></p><pre><code><span>samtools faidx natto_genome.fna</span></code></pre><h3><span>5.2 JBrowseへのアセンブリ登録</span></h3><pre><code><span>jbrowse add-assembly natto_genome.fna \
    --out jb --load copy</span></code></pre><p><span>主なオプションの意味は以下のとおりである。</span></p><ul><li><p><code><span>--out jb</span></code><span>：JBrowseの設定・データディレクトリを指定する。</span></p></li><li><p><code><span>--load copy</span></code><span>：入力ファイルをJBrowseのデータディレクトリへコピーして登録する。</span></p></li></ul><p><span>アセンブリの情報は、</span><code><span>jb/config.json</span></code><span>に記録される。</span></p><p><span>今回の環境では、以下のコマンドで登録を確認した。</span></p><pre><code><span>node -e '
const config = require("./jb/config.json");
console.log(config.assemblies?.map(a =&gt; a.name));
'</span></code></pre><p><span>出力例：</span></p><pre><code><span>[ 'natto_genome.fna' ]</span></code></pre><p><span>これにより、</span><code><span>natto_genome.fna</span></code><span>がJBrowseのアセンブリとして登録されたことを確認できる。</span></p><h2><span>6. アノテーションデータのインポート</span></h2><p><span>次に、BaktaのGFF3ファイルをJBrowseのトラックとして追加する。</span></p><p><span>GFF3ファイルを効率よく表示するために、以下の前処理を行う。</span></p><h3><span>6.1 GFF3からFASTA部分を除去</span></h3><p><span>BaktaのGFF3には、末尾にゲノム配列がFASTA形式で含まれる場合がある。</span></p><p><span>アノテーショントラックとして使用する際には不要なため、GFF3のアノテーション部分のみを取り出す。</span></p><pre><code><span>awk '$1 ~ /^##FASTA/ { exit } { print }' \
    natto_genome.gff3 &gt; natto_genome.nofasta.gff3</span></code></pre><p><code><span>awk</span></code><span>は、</span><code><span>##FASTA</span></code><span>で始まる行を検出すると処理を終了する。それ以前のGFF3アノテーション情報のみが出力される。</span></p><p><span>今回の検証では、元のGFF3ファイルは約5.1 MBであったが、FASTA部分を除去すると約954 KBとなった。</span></p><h3><span>6.2 GFF3を座標順にソート</span></h3><p><span>GFF3のコメント行を先頭に保持し、アノテーション行を配列名と開始座標でソートする。</span></p><pre><code><span>grep '^#' natto_genome.nofasta.gff3 \
    &gt; natto_genome.sorted.gff3

grep -v '^#' natto_genome.nofasta.gff3 | \
    sort -t $'\t' -k1,1 -k4,4n \
    &gt;&gt; natto_genome.sorted.gff3</span></code></pre><p><span>主なコマンド・オプションは以下のとおりである。</span></p><ul><li><p><code><span>grep '^#'</span></code><span>：</span><code><span>#</span></code><span>で始まるコメント・ヘッダー行を抽出する。</span></p></li><li><p><code><span>grep -v '^#'</span></code><span>：コメント行を除いたアノテーション行を抽出する。</span></p></li><li><p><code><span>sort -t $'\t'</span></code><span>：タブをフィールドの区切り文字に指定する。</span></p></li><li><p><code><span>-k1,1</span></code><span>：第1列の配列名でソートする。</span></p></li><li><p><code><span>-k4,4n</span></code><span>：第4列の開始座標で数値順にソートする。</span></p></li><li><p><code><span>&gt;&gt;</span></code><span>：既存ファイルの末尾に追記する。</span></p></li></ul><p><span>処理結果を確認する。</span></p><pre><code><span>head natto_genome.sorted.gff3</span></code></pre><p><code><span>##gff-version 3</span></code><span>などのヘッダーが保持され、その後にアノテーション行が続いていればよい。</span></p><h3><span>6.3 bgzipによる圧縮とtabixインデックス作成</span></h3><p><span>GFF3をbgzipで圧縮する。</span></p><pre><code><span>bgzip -k natto_genome.sorted.gff3</span></code></pre><p><code><span>-k</span></code><span>は、圧縮後も元のGFF3ファイルを残すための指定である。</span></p><p><span>続いて、tabixでインデックスを作成する。</span></p><pre><code><span>tabix -p gff natto_genome.sorted.gff3.gz</span></code></pre><p><code><span>-p gff</span></code><span>は、GFF形式に対応したインデックス作成方法を指定するオプションである。</span></p><p><span>処理後には、以下の3ファイルが存在する。</span></p><pre><code><span>natto_genome.sorted.gff3
natto_genome.sorted.gff3.gz
natto_genome.sorted.gff3.gz.tbi</span></code></pre><p><span>インデックスが正常に機能するか、ゲノム上の特定領域を取り出して確認できる。</span></p><pre><code><span>tabix natto_genome.sorted.gff3.gz \
    contig_1:1-10000 | head</span></code></pre><p><span>今回の検証では、指定した領域のアノテーション情報が正常に出力された。</span></p><h3><span>6.4 JBrowseへのトラック追加</span></h3><p><span>圧縮したGFF3ファイルを、JBrowseのアノテーショントラックとして登録する。</span></p><pre><code><span>jbrowse add-track natto_genome.sorted.gff3.gz \
    --out jb --load copy --name bakta</span></code></pre><ul><li><p><code><span>--out jb</span></code><span>：JBrowseのディレクトリを指定する。</span></p></li><li><p><code><span>--load copy</span></code><span>：データファイルをJBrowseのディレクトリへコピーする。</span></p></li><li><p><code><span>--name bakta</span></code><span>：ブラウザに表示するトラック名を</span><code><span>bakta</span></code><span>にする。</span></p></li></ul><p><span>トラックの登録情報は</span><code><span>jb/config.json</span></code><span>に記録される。</span></p><p><span>登録結果は、次のコマンドで確認できる。</span></p><pre><code><span>node -e '
const config = require("./jb/config.json");
for (const track of config.tracks || []) {
  console.log("Track name:", track.name);
  console.log("Track ID:", track.trackId);
  console.log("Track type:", track.type);
}
'</span></code></pre><p><span>今回のJBrowse CLI 4.3.0では、次の結果が得られた。</span></p><pre><code><span>Track name: bakta
Track ID: natto_genome.sorted.gff3
Track type: FeatureTrack</span></code></pre><h3><span>6.5 遺伝子名・IDの検索インデックスを作成</span></h3><p><span>JBrowseで遺伝子名やIDを検索できるように、テキストインデックスを作成する。</span></p><pre><code><span>jbrowse text-index --out jb --perTrack \
    --tracks natto_genome.sorted.gff3 \
    --attributes=ID,gene \
    --exclude=region \
    --force</span></code></pre><p><span>主なオプションの意味は以下のとおりである。</span></p><ul><li><p><code><span>--perTrack</span></code><span>：トラックごとに検索インデックスを作成する。</span></p></li><li><p><code><span>--tracks</span></code><span>：インデックスを作成する対象のTrack IDを指定する。</span></p></li><li><p><code><span>--attributes=ID,gene</span></code><span>：検索対象となるGFF3の属性を指定する。</span></p></li><li><p><code><span>--exclude=region</span></code><span>：</span><code><span>region</span></code><span>フィーチャーをインデックスの対象から除外する。</span></p></li><li><p><code><span>--force</span></code><span>：既存の検索インデックスを上書きする。</span></p></li></ul><p><strong><span>書籍掲載のコマンドとの違い</span></strong></p><p><span>書籍では、</span><code><span>--tracks natto_genome.sorted</span></code><span>と記述している。しかし、今回のJBrowse CLI 4.3.0では、登録時に生成されたTrack IDは</span><code><span>natto_genome.sorted.gff3</span></code><span>であった。</span></p><p><span>そのため、書籍のコマンドをそのまま実行すると、次のエラーが発生した。</span></p><pre><code><span>Error: Track not found in config.json for trackId natto_genome.sorted</span></code></pre><p><code><span>--tracks</span></code><span>の指定を実際のTrack IDである</span><code><span>natto_genome.sorted.gff3</span></code><span>に変更することで、検索インデックスを正常に作成できた。</span></p><p><span>JBrowseのバージョンや登録方法によってTrack IDが異なる場合には、</span><code><span>config.json</span></code><span>に記録された値を確認して指定すること。</span></p><h2><span>7. 簡易ウェブサーバによる動作確認</span></h2><p><span>JBrowseのアセンブリとトラックを登録したら、ウェブサーバを起動し、ブラウザで表示を確認する。</span></p><p><span>ここではNode.jsの</span><code><span>serve</span></code><span>を使用する。</span></p><h3><span>7.1 ウェブサーバを起動</span></h3><p><span>作業ディレクトリ</span><code><span>~/handson-jbrowse</span></code><span>で、以下を実行する。</span></p><pre><code><span>npx --yes serve -s jb -l 3000</span></code></pre><ul><li><p><code><span>npx</span></code><span>：npmパッケージのコマンドを実行する。必要に応じてパッケージを取得する。</span></p></li><li><p><code><span>--yes</span></code><span>：パッケージの取得・実行に関する確認を自動承認する。</span></p></li><li><p><code><span>serve</span></code><span>：静的ファイルを配信するウェブサーバ。</span></p></li><li><p><code><span>-s jb</span></code><span>：</span><code><span>jb</span></code><span>ディレクトリをSPA（Single Page Application）として配信する。</span></p></li><li><p><code><span>-l 3000</span></code><span>：3000番ポートで待ち受ける。</span></p></li></ul><p><span>ウェブサーバはフォアグラウンドで動作するため、このターミナルは起動したままにする。</span></p><p><span>サーバを終了する際には、</span><code><span>Ctrl + C</span></code><span>を押す。</span></p><h3><span>7.2 VS Code Remote-SSHを利用する場合</span></h3><p><span>VS CodeのRemote-SSH機能でEC2に接続している場合、VS Codeのポート転送機能を利用して、ローカルPCのブラウザからJBrowseにアクセスできる。</span></p><p><span>今回の検証では、VS Codeのターミナルでウェブサーバを起動すると、VS Codeが3000番ポートを自動的に検出した。</span></p><p><span>表示された案内からブラウザを起動すると、JBrowseのトップページが開いた。</span></p><p><span>自動的にポート転送されない場合は、VS Codeの「PORTS」パネルからリモートの3000番ポートを手動で転送する。</span></p><p><span>ローカルPCのブラウザで、次のURLを開く。</span></p><p><code><span>http://localhost:3000</span></code></p><p><span>AWSのセキュリティグループで3000番ポートをインターネットに公開する必要はない。</span></p><h3><span>7.3 VS Codeを利用しない場合：SSHポートフォワーディング</span></h3><p><span>VS Codeを使用せず、通常のSSH接続を利用する場合も、SSHポートフォワーディングによってJBrowseにアクセスできる。</span></p><p><span>まず、EC2上でJBrowseのウェブサーバを起動する。</span></p><pre><code><span>cd ~/handson-jbrowse
npx --yes serve -s jb -l 3000</span></code></pre><p><span>続いて、ローカルPCの別のターミナルからSSH接続し、ポート転送を設定する。</span></p><pre><code><span>ssh -i ~/.ssh/book-gi26-key.pem \
    -N -L 3000:127.0.0.1:3000 \
    ubuntu@EC2_PUBLIC_IP</span></code></pre><p><code><span>EC2_PUBLIC_IP</span></code><span>は、EC2インスタンスのパブリックIPv4アドレスに置き換える。また、SSH秘密鍵のパスは実際の環境に合わせて変更する。</span></p><p><span>主なオプションの意味は以下のとおりである。</span></p><ul><li><p><code><span>-i</span></code><span>：SSH接続に使用する秘密鍵ファイルを指定する。</span></p></li><li><p><code><span>-N</span></code><span>：リモートでコマンドを実行せず、ポート転送のみを行う。</span></p></li><li><p><code><span>-L 3000:127.0.0.1:3000</span></code><span>：ローカルPCの3000番ポートへの通信を、SSH経由でEC2側の3000番ポートへ転送する。</span></p></li></ul><p><span>すでにSSH設定ファイル（</span><code><span>~/.ssh/config</span></code><span>）に接続先を登録している場合は、以下のように簡潔に指定できる。</span></p><pre><code><span>ssh -N -L 3000:127.0.0.1:3000 book-gi26-ch06</span></code></pre><p><span>SSHトンネルを維持した状態で、ローカルPCのブラウザから以下にアクセスする。</span></p><p><code><span>http://localhost:3000</span></code></p><p><span>これにより、VS Codeを使用した場合と同様にJBrowseを操作できる。</span></p><p><strong><span>セキュリティ上の注意</span></strong></p><p><span>SSHポートフォワーディングを利用すれば、EC2の3000番ポートを外部へ公開する必要はない。AWSのセキュリティグループでは、SSH（22番ポート）への接続を必要なIPアドレスからのみ許可することを推奨する。</span></p><h2><span>8. JBrowseの動作確認</span></h2><p><span>ブラウザでJBrowseが開いたら、以下を確認する。</span></p><ol start="1"><li><p><strong><span>JBrowseのトップページが表示される。</span></strong></p></li><li><p><strong><span>リファレンスゲノムとして</span></strong><code><strong><span>natto_genome.fna</span></strong></code><strong><span>を選択できる。</span></strong></p></li><li><p><code><strong><span>bakta</span></strong></code><strong><span>アノテーショントラックを追加・表示できる。</span></strong></p></li><li><p><strong><span>遺伝子IDや遺伝子名による検索ができる。</span></strong></p></li></ol><p><span>今回の検証では、これら4項目すべてが正常に動作することを確認した。</span></p><p><span>これにより、納豆菌のゲノム配列とBaktaによる遺伝子アノテーションを、ウェブブラウザ上で閲覧できる環境が構築された。</span></p><h2><span>9. まとめ</span></h2><p><span>本ページでは、Ubuntu Linuxのクリーンな環境からJBrowse 2を導入し、リファレンスゲノム、アノテーショントラック、検索インデックスを設定して、ウェブブラウザで閲覧するまでの手順を解説した。</span></p><p><span>今回の検証では、JBrowse CLI 4.3.0を使用し、書籍に記載した一連の操作をほぼそのまま実行できた。</span></p><p><span>主な相違点は、</span><code><span>jbrowse text-index</span></code><span>で指定するTrack IDであり、インストール済みのバージョンで生成されたIDに合わせることで解決した。</span></p><p><span>JBrowse 2は、静的ファイルを配信できるウェブサーバがあれば運用できるため、今回のような小規模な演習環境から、より大規模なゲノムデータの公開まで応用できる。</span></p><h2><span>参考資料</span></h2><ul><li><p><a href="https://jbrowse.org/jb2/docs/"><span>JBrowse 2公式ドキュメント</span></a></p></li><li><p><a href="https://jbrowse.org/jb2/docs/installation/"><span>JBrowse 2インストールガイド</span></a></p></li><li><p><a href="https://www.htslib.org/"><span>htslib公式サイト</span></a></p></li><li><p><a href="https://www.htslib.org/"><span>samtools公式サイト</span></a></p></li><li><p><a href="https://bioinf.shenwei.me/seqkit/"><span>SeqKit公式サイト</span></a></p></li><li><p><a href="https://code.visualstudio.com/docs/remote/ssh"><span>Visual Studio Code Remote-SSH</span></a></p></li></ul># JBrowse 2のインストールと実習環境の構築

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

今回の実習では、Condaは使用せず、Ubuntuのパッケージ管理システム`apt`と、Node.jsのパッケージ管理システム`npm`を使用する。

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

Ubuntu 24.04では、`tabix`パッケージをインストールすることで、`bgzip`と`tabix`の両方を利用できる。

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

```bash
ls -lh natto_genome.fna natto_genome.gff3
```

今回の検証で使用したファイルは、それぞれ約4.1 MB、5.1 MBであった。

## 4. JBrowseの初期化

JBrowseのウェブアプリケーションを作成する。

```bash
jbrowse create jb
```

このコマンドにより、`jb`というディレクトリが作成され、JBrowseのウェブアプリケーションに必要なHTML、JavaScriptなどのファイルが配置される。

今回のJBrowse CLI 4.3.0では、約56 MBのディレクトリが生成された。

```bash
ls -lh jb/
du -sh jb
```

`jb/index.html`、`jb/static/`などが存在することを確認する。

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

今回の環境では、以下のコマンドで登録を確認した。

```bash
node -e '
const config = require("./jb/config.json");
console.log(config.assemblies?.map(a => a.name));
'
```

出力例：

```text
[ 'natto_genome.fna' ]
```

これにより、`natto_genome.fna`がJBrowseのアセンブリとして登録されたことを確認できる。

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

今回の検証では、元のGFF3ファイルは約5.1 MBであったが、FASTA部分を除去すると約954 KBとなった。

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

登録結果は、次のコマンドで確認できる。

```bash
node -e '
const config = require("./jb/config.json");
for (const track of config.tracks || []) {
  console.log("Track name:", track.name);
  console.log("Track ID:", track.trackId);
  console.log("Track type:", track.type);
}
'
```

今回のJBrowse CLI 4.3.0では、次の結果が得られた。

```text
Track name: bakta
Track ID: natto_genome.sorted.gff3
Track type: FeatureTrack
```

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

書籍では、`--tracks natto_genome.sorted`と記述している。しかし、今回のJBrowse CLI 4.3.0では、登録時に生成されたTrack IDは`natto_genome.sorted.gff3`であった。

そのため、書籍のコマンドをそのまま実行すると、次のエラーが発生した。

```text
Error: Track not found in config.json for trackId natto_genome.sorted
```

`--tracks`の指定を実際のTrack IDである`natto_genome.sorted.gff3`に変更することで、検索インデックスを正常に作成できた。

JBrowseのバージョンや登録方法によってTrack IDが異なる場合には、`config.json`に記録された値を確認して指定すること。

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

VS CodeのRemote-SSH機能でEC2に接続している場合、VS Codeのポート転送機能を利用して、ローカルPCのブラウザからJBrowseにアクセスできる。

今回の検証では、VS Codeのターミナルでウェブサーバを起動すると、VS Codeが3000番ポートを自動的に検出した。

表示された案内からブラウザを起動すると、JBrowseのトップページが開いた。

自動的にポート転送されない場合は、VS Codeの「PORTS」パネルからリモートの3000番ポートを手動で転送する。

ローカルPCのブラウザで、次のURLを開く。

`http://localhost:3000`

AWSのセキュリティグループで3000番ポートをインターネットに公開する必要はない。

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

**セキュリティ上の注意**

SSHポートフォワーディングを利用すれば、EC2の3000番ポートを外部へ公開する必要はない。AWSのセキュリティグループでは、SSH（22番ポート）への接続を必要なIPアドレスからのみ許可することを推奨する。

## 8. JBrowseの動作確認

ブラウザでJBrowseが開いたら、以下を確認する。

1. **JBrowseのトップページが表示される。**
2. **リファレンスゲノムとして`natto_genome.fna`を選択できる。**
3. **`bakta`アノテーショントラックを追加・表示できる。**
4. **遺伝子IDや遺伝子名による検索ができる。**

今回の検証では、これら4項目すべてが正常に動作することを確認した。

これにより、納豆菌のゲノム配列とBaktaによる遺伝子アノテーションを、ウェブブラウザ上で閲覧できる環境が構築された。

## 9. まとめ

本ページでは、Ubuntu Linuxのクリーンな環境からJBrowse 2を導入し、リファレンスゲノム、アノテーショントラック、検索インデックスを設定して、ウェブブラウザで閲覧するまでの手順を解説した。

今回の検証では、JBrowse CLI 4.3.0を使用し、書籍に記載した一連の操作をほぼそのまま実行できた。

主な相違点は、`jbrowse text-index`で指定するTrack IDであり、インストール済みのバージョンで生成されたIDに合わせることで解決した。

JBrowse 2は、静的ファイルを配信できるウェブサーバがあれば運用できるため、今回のような小規模な演習環境から、より大規模なゲノムデータの公開まで応用できる。

## 参考資料

- [[JBrowse 2公式ドキュメント](https://jbrowse.org/jb2/docs/)](https://jbrowse.org/jb2/docs/)
- [[JBrowse 2インストールガイド](https://jbrowse.org/jb2/docs/installation/)](https://jbrowse.org/jb2/docs/installation/)
- [[htslib公式サイト](https://www.htslib.org/)](https://www.htslib.org/)
- [[samtools公式サイト](https://www.htslib.org/)](https://www.htslib.org/)
- [[SeqKit公式サイト](https://bioinf.shenwei.me/seqkit/)](https://bioinf.shenwei.me/seqkit/)
- [[Visual Studio Code Remote-SSH](https://code.visualstudio.com/docs/remote/ssh)](https://code.visualstudio.com/docs/remote/ssh)