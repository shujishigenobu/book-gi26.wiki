# 環境構築：ソフトウェア

## 解析ソフトウェアのインストール

バイオインフォマティクスで使用するソフトウェアには、さまざまなインストール方法がある。本書のオンラインサポートでは、原則として**Conda / Biocondaを利用する方法**を採用する。

Condaは、ソフトウェアのインストールと依存関係を管理するためのパッケージ管理システムである。また、用途ごとに独立した実行環境（environment）を作成できる。Biocondaは、バイオインフォマティクス関連のソフトウェアを多数提供するCondaのパッケージ配布チャネルである。

### 基本方針

本書では、以下の方針で解析環境を構築する。

1. ソフトウェアのインストールには、原則としてConda / Biocondaを利用する。
2. **解析単位ごとに独立したConda環境（environment）を明示的に作成する。**
3. Condaの`base`環境には、解析ソフトウェアを直接インストールしない。
4. 解析環境の再現性を確保するため、必要に応じてソフトウェアのバージョンを指定する。

解析ごとに環境を分離することで、ソフトウェア間の依存関係の衝突を防ぎ、解析環境の管理や再現を容易にできる。

### Conda / Biocondaの準備

Condaの導入には、軽量なディストリビューションである[Miniforge](https://conda-forge.org/download/)を推奨する。インストール方法は公式ドキュメントを参照されたい。

Miniforgeのインストール後、以下のコマンドでBiocondaを利用できるように設定する。

```bash
conda config --add channels bioconda
conda config --add channels conda-forge
conda config --set channel_priority strict
```

これにより、`conda-forge`、`bioconda`の順にチャネルの優先順位が設定される。

詳しくは[Bioconda公式ドキュメント](https://bioconda.github.io/)を参照されたい。

### インストール例：Salmon

RNA-seq解析ソフトウェアSalmonを例として、独立した解析環境を作成する。

まず、`salmon-env`という名前の環境を新規作成し、Salmonをインストールする。

```bash
conda create -n salmon-env salmon
```

作成した環境を有効化する。

```bash
conda activate salmon-env
```

Salmonが利用可能になったことを確認する。

```bash
salmon --version
```

解析が終了したら、以下のコマンドで環境を終了する。

```bash
conda deactivate
```

一度作成した環境は保存されるため、次回以降は`conda activate salmon-env`で再び利用できる。

以上が基本的な環境構築の流れである。各章の演習では、使用するソフトウェアに応じた具体的な環境構築手順を示す。

なお、Conda / Biocondaで提供されていないソフトウェアについては、公式のインストール方法などを個別に紹介する。
