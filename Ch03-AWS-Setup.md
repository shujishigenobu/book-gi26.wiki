# 第3章「納豆菌ゲノム解析」AWS環境構築ガイド

## 1. 概要

本書第3章「納豆菌ゲノム解析」の演習を実行するために、Amazon Web Services（AWS）上で利用できる解析環境をAMI（Amazon Machine Image）として公開した。

このAMIには、Ubuntu Linux、解析ソフトウェア、データベース、演習用入力データがあらかじめ用意されている。読者は個々のソフトウェアをインストールすることなく、EC2インスタンスを起動するだけで解析環境を利用できる。

### 公開AMIの情報

| 項目 | 内容 |
|---|---|
| AMI名 | `book-gi26-ch03-v1.0` |
| AMI ID | `ami-0d10003060d46e405` |
| リージョン | 東京（`ap-northeast-1`） |
| OS | Ubuntu Server 24.04 LTS |
| CPUアーキテクチャ | x86-64 |
| 動作確認済みのインスタンス | `m7i-flex.large`（2 vCPU、8 GiB RAM） |
| EBS容量 | 30 GiB |

上記の構成で、本書第3章の演習が一通り実行できることを確認している。より多くのCPUやメモリを備えたインスタンスを利用することも可能である。

### 必要なもの

- AWSアカウント
- インターネットに接続したPC（macOSまたはWindows）
- SSH接続用のソフトウェア
- Visual Studio Code（VS Code、推奨）

本書では、WindowsとmacOSで共通して使用できるVS Codeを標準的な操作環境として推奨する。

**注意：AWSの利用には料金が発生する場合がある。** インスタンスの稼働時間やストレージの使用量に応じて課金されるため、演習終了後は不要なリソースを停止・削除すること。

## 2. AWSアカウントと無料利用枠

AWSを利用するにはアカウントが必要である。

- [[AWS公式サイト](https://aws.amazon.com/jp/)](https://aws.amazon.com/jp/)
- [[AWS Free Tier（無料利用枠）](https://aws.amazon.com/jp/free/)](https://aws.amazon.com/jp/free/)

2025年7月15日以降に登録した新規AWSユーザーには、無料クレジットを利用できるFreeプランが提供されている。

今回の動作確認に使用した`m7i-flex.large`は無料利用枠対象のインスタンスタイプであり、EBSの`gp3`も対象となっている。

ただし、無料利用枠は無条件の無料利用を保証するものではない。利用期間、残クレジット、その他のAWSリソースの利用状況によっては料金が発生する。各自、AWSコンソールで確認されたい。

## 3. AMIからEC2インスタンスを起動する

### 3.1 東京リージョンを選択

[[AWS Management Console](https://console.aws.amazon.com/)](https://console.aws.amazon.com/)にログインし、EC2の管理画面を開く。

画面右上のリージョン選択メニューで、**Asia Pacific (Tokyo) / ap-northeast-1** を選択する。

AMIはリージョンごとに管理されるため、本書のAMIを利用するには東京リージョンを選択する必要がある。

### 3.2 AMIを検索

1. EC2コンソールで「Launch instance（インスタンスを起動）」を選択する。
2. 「Application and OS Images（Amazon Machine Image）」から「Browse more AMIs」を開く。
3. 「Community AMIs」を選択する。
4. 検索欄に以下のAMI IDを入力する。

`ami-0d10003060d46e405`

検索結果から`book-gi26-ch03-v1.0`を選択する。

**注意：** AMIは第三者が公開できるため、名前だけで選択せず、AMI IDとリージョンが本ページの記載と一致することを確認する。

### 3.3 インスタンスタイプとストレージを設定

以下の設定を推奨する。

| 設定項目 | 推奨設定 |
|---|---|
| インスタンス名 | `book-gi26-ch03` |
| Instance type | `m7i-flex.large` |
| Purchasing option | On-Demand |
| Storage | 30 GiB |
| EBS volume type | gp3 |

本書では、安定して演習を実行できるオンデマンドインスタンスを標準とする。

より高性能なインスタンスを利用する場合、利用料金も増加するため注意すること。

### 3.4 SSHキーペアを作成

EC2に安全にログインするため、SSHキーペアを作成する。

1. 「Key pair (login)」の「Create new key pair」を選択する。
2. キーペア名を指定する（例：`book-gi26-key`）。
3. キーペアの種類を選択する（RSAなど）。
4. 秘密鍵のファイル形式として`.pem`を選択する。
5. キーペアを作成し、ダウンロードされた秘密鍵を安全な場所に保存する。

秘密鍵（`.pem`ファイル）はEC2へのログインに必要である。第三者に渡したり、GitHubなどに公開したりしないこと。

### 3.5 ネットワークとセキュリティグループ

インターネット経由でEC2インスタンスにSSH接続するため、以下の設定を行う。

- パブリックIPv4アドレスを割り当てる。
- SSH（TCP 22番）への接続を許可する。
- SSHの接続元は「My IP」を選択し、自分のIPアドレスに限定する。

セキュリティ上、SSHの接続元を無制限（`0.0.0.0/0`）に設定することは推奨しない。ただし、「My IP」を指定しても接続できない場合、接続元IPアドレスの変動やネットワーク環境による制約が原因となっている可能性がある。その場合、原因の切り分けのため、一時的に接続元の範囲を広げて確認することは有用である。必要最小限の範囲で設定を変更し、確認後は必ず接続元を制限すること。

D-GENIESなどのWebアプリケーションについては、ポートをインターネットに直接公開する必要はない。VS Codeのポート転送機能を利用すれば、SSH接続を介して手元のブラウザからアクセスできる。

### 3.6 インスタンスを起動

設定内容を確認し、「Launch instance」をクリックする。

EC2のInstances一覧で、インスタンスの状態が`Running`になり、ステータスチェックに合格すれば、接続の準備は完了である。

インスタンスの詳細画面から、**Public IPv4 address**を確認しておく。

## 4. VS CodeによるEC2への接続

### 4.1 VS Codeのインストール

ローカルPCにVisual Studio Codeをインストールする。

- [[Visual Studio Code公式サイト](https://code.visualstudio.com/)](https://code.visualstudio.com/)

VS Codeの拡張機能から、Microsoftの**Remote - SSH**をインストールする。

- [[Remote - SSH公式ドキュメント](https://code.visualstudio.com/docs/remote/ssh)](https://code.visualstudio.com/docs/remote/ssh)

Remote - SSHを使うと、AWS上のUbuntu環境に接続し、ターミナル操作、ファイル編集、画像の閲覧などをVS Code上で行うことができる。

### 4.2 SSH接続の設定

ダウンロードした秘密鍵を安全な場所に保存する。

macOSの場合、例えば`~/.ssh/`に保存し、次のようにアクセス権限を設定する。

```bash
chmod 400 ~/.ssh/book-gi26-key.pem
```

これは秘密鍵を所有者だけが読み取れるようにするための設定である。Windowsの場合はファイルのアクセス権限の設定方法が異なる。

次に、SSH設定ファイル（macOSでは通常`~/.ssh/config`）へ、以下の接続設定を追加する。

```sshconfig
Host book-gi26-ch03
    HostName EC2_PUBLIC_IP
    User ubuntu
    IdentityFile ~/.ssh/book-gi26-key.pem
```

`EC2_PUBLIC_IP`は、AWSコンソールで確認したパブリックIPv4アドレスに置き換える。また、秘密鍵のパスは実際の保存場所に合わせて変更する。

Windowsの場合も同様にSSH設定を利用できるが、`IdentityFile`にはWindows上の秘密鍵の保存先を指定する。

### 4.3 VS Codeから接続

1. VS Codeのコマンドパレットを開く。
2. `Remote-SSH: Connect to Host...`を選択する。
3. `book-gi26-ch03`を選択する。
4. 初回接続時の確認メッセージに従い、リモート環境へ接続する。

初回接続時には、VS Code Serverのセットアップが自動的に実行される場合がある。

接続が完了したら、VS Codeのメニューから「Terminal → New Terminal」を選択する。

以下のコマンドで、Ubuntu環境に接続できていることを確認する。

```bash
hostname
conda info --envs
```

Conda環境として`Ch03-natto-genome`、`Ch03-dgenies`、`Ch03-R`が表示されれば、解析環境が利用可能な状態である。

## 5. 解析環境の利用

### 5.1 インストール済みソフトウェア

今回のAMIには、解析内容に応じて3種類のConda環境を用意している。

| Conda環境 | 主な用途 |
|---|---|
| `Ch03-natto-genome` | ゲノム解析全般（SRA Toolkit、SeqKit、Flye、BUSCO、Bakta、BLAST+、OrthoFinderなど） |
| `Ch03-dgenies` | D-GENIESによるゲノム比較 |
| `Ch03-R` | Rによるベン図作成 |

通常のゲノム解析を行う際には、以下を実行する。

```bash
conda activate Ch03-natto-genome
```

D-GENIESやRを使用する場合は、それぞれ対応する環境へ切り替える。

```bash
conda deactivate
conda activate Ch03-dgenies
```

Rの環境を使う場合：

```bash
conda deactivate
conda activate Ch03-R
R
```

### 5.2 演習データとデータベース

演習用のファイルは、以下の場所に収録されている。

| 内容 | ディレクトリ |
|---|---|
| 第3章の入力データ | `~/book-gi26/Ch03/data/` |
| Bakta lightデータベース | `~/bakta-db/db-light/` |
| BUSCO系統別データセット | `~/busco_downloads/lineages/` |

例えば、以下で演習データの一覧を確認できる。

```bash
ls -lh ~/book-gi26/Ch03/data/
```

BaktaおよびBUSCOのデータベースもあらかじめ収録されているため、通常は別途ダウンロードする必要はない。

### 5.3 作業ディレクトリの準備

解析に使用するファイルは、作業用のディレクトリにコピーして利用することを推奨する。

例えば、ホームディレクトリに`handson`を作成する。

```bash
mkdir -p ~/handson
cp -a ~/book-gi26/Ch03/data/. ~/handson/
cd ~/handson
```

これにより、AMIに収録された元の入力データを保持したまま、解析を進めることができる。

以降は本書第3章に記載されたコマンドに従って演習を進める。

詳細なディレクトリ構造やソフトウェアのバージョンについては、ホームディレクトリの`README.md`を参照されたい。

### 5.4 解析結果の確認とダウンロード

VS Codeのエクスプローラーでは、リモートEC2上のテキストファイルや画像ファイルを直接閲覧できる。

解析結果をローカルPCに保存する場合は、エクスプローラーでファイルを右クリックし、**Download**を選択する。

例えば、SAMtoolsで作成したBAMファイルをダウンロードし、ローカルPCのIGVで表示できる。BAMのインデックスファイル（`.bai`）も必要に応じて一緒にダウンロードする。

### 5.5 D-GENIESの利用

D-GENIESはWebブラウザで操作する解析ソフトウェアである。

D-GENIESのConda環境を有効化して、AWS上で起動する。

```bash
conda activate Ch03-dgenies
dgenies run --no-browser
```

VS CodeのRemote - SSHで接続している場合、ポート転送機能を利用できる。

D-GENIESが使用するポート（通常5000番）を転送し、ローカルPCのブラウザで`http://localhost:5000`を開く。

VS Codeで自動的にポート転送が設定されない場合は、「PORTS」パネルから手動で追加できる。

接続が難しい場合は、[[D-GENIES公式Webサービス](https://dgenies.toulouse.inra.fr/)](https://dgenies.toulouse.inra.fr/)を利用することもできる。Webサービスにアップロードするデータは、公開可能なものに限ること。

## 6. 演習終了後のEC2の停止

AWS EC2では、インスタンスが稼働している間、利用料金が発生する。演習を行わないときは、インスタンスを停止する。

AWSコンソールで、以下のように操作する。

1. EC2 → Instancesを開く。
2. 対象インスタンスを選択する。
3. 「Instance state → Stop instance」を選択する。

停止中はEC2インスタンスのコンピューティング料金は発生しないが、EBSなどのストレージ料金は引き続き発生する。

停止したインスタンスは再度Startすることで利用を再開できる。EBSに保存した解析データも保持される。

ただし、通常は停止・再起動によってパブリックIPv4アドレスが変わる。その場合、VS CodeのSSH設定ファイルの`HostName`を新しいIPアドレスに更新する必要がある。

演習を完全に終了し、環境を保持する必要がなくなった場合は、インスタンスをTerminateすることで削除できる。

**Terminateすると、ルートEBSに保存した解析結果も削除される場合がある。** 必要なデータは事前にローカルPCなどへ保存しておくこと。

インスタンスの終了後も、残存するEBSボリュームなどのリソースが課金対象となる場合があるため、AWSコンソールで確認すること。

## 7. トラブルシューティング

| 症状 | 確認事項 |
|---|---|
| AMIが見つからない | リージョンが東京（`ap-northeast-1`）になっているか、AMI IDが正しいか |
| SSH接続できない | インスタンスがRunningか、パブリックIPv4が割り当てられているか、セキュリティグループでSSHが許可されているか |
| SSH秘密鍵の権限エラー | macOS/Linuxでは`chmod 400`で鍵の権限を修正する |
| Conda環境が見つからない | `conda info --envs`を実行し、環境名を確認する |
| Baktaでスレッド数のエラー | `m7i-flex.large`では`-t 2`を指定する |
| BUSCOの結果ファイル名が異なる | 新しいデータセットでは`odb12.2`が使用される |
| D-GENIESをブラウザで開けない | VS Codeのポート転送設定を確認する |

解析結果やファイル名が書籍と異なる場合については、第3章の[[オンラインサポート](https://github.com/shujishigenobu/book-gi26/wiki/Ch03)](Ch03)も参照されたい。

---

## 参考リンク

- [[Amazon EC2公式ドキュメント](https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/concepts.html)](https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/concepts.html)
- [[AWS EC2無料利用枠](https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/ec2-free-tier-usage.html)](https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/ec2-free-tier-usage.html)
- [[VS Code Remote - SSH](https://code.visualstudio.com/docs/remote/ssh)](https://code.visualstudio.com/docs/remote/ssh)
- [[書籍オンラインサポート](https://github.com/shujishigenobu/book-gi26/wiki)](https://github.com/shujishigenobu/book-gi26/wiki)