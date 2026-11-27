
# 環境構築

本書で紹介するコードは、主にLinuxのUbuntu環境（22.04 LTSおよび24.04 LTS）で開発・動作確認を行った。バイオインフォマティクス分野の多くのソフトウェアはLinux環境での利用を前提として開発されている。そのため、本格的にゲノム解析に取り組む読者には、Linux環境の構築を推奨する。

一方、macOSはUNIX系OSであり、標準のターミナルから多くの解析ツールを利用できる。Windowsでも、WSL（Windows Subsystem for Linux）を導入することでLinux環境を構築できる。これらの環境でも本書の演習の多くを実行できるため、必ずしもLinux専用のPCを用意する必要はない。

## Linux環境の構築

本書では、Ubuntu 24.04 LTSを標準環境とする。Ubuntuは広く利用されているLinuxディストリビューションの一つであり、バイオインフォマティクス関連ソフトウェアの導入や管理に適している。

CPUアーキテクチャは、ソフトウェアの対応状況が充実しているIntel/AMD系の64ビット（x86-64、amd64）を推奨する。

Ubuntu環境は、PCに直接インストールするほか、仮想マシンやクラウド上に構築することもできる。以下では、PCにUbuntu Serverを直接インストールする方法を紹介する。

### Ubuntu Server 24.04 LTSを実機にインストールする

Ubuntuには、デスクトップ用途のUbuntu Desktopと、サーバ用途のUbuntu Serverがある。Ubuntu Serverは標準ではGUI（グラフィカルユーザーインターフェイス）を備えず、コマンドラインを中心とした軽量な環境を提供する。本書のゲノム解析演習はコマンドラインでの操作を基本とするため、Ubuntu Serverで十分である。

インストールの詳細な手順は、以下のUbuntu公式ドキュメントを参照されたい。

- [Ubuntu Server: Basic installation（Ubuntu公式）](https://ubuntu.com/server/docs/tutorial/basic-installation/)
- [Ubuntu 24.04 LTSのインストールイメージ（Ubuntu公式）](https://releases.ubuntu.com/24.04/)

一般的なIntel/AMD製64ビットCPUを搭載したPCでは、ダウンロードページから `ubuntu-24.04.x-live-server-amd64.iso` を取得する。ファイル名中の `x` はポイントリリース番号を表す。

インストールは、おおむね以下の手順で行う。

1. Ubuntu Server 24.04 LTSのISOイメージをダウンロードする。
2. ISOイメージから起動可能なUSBメモリを作成する。
3. インストール先のPCをUSBメモリから起動する。
4. インストーラーの指示に従い、キーボード、ネットワーク、ディスク、ユーザーアカウントなどを設定する。
5. インストール完了後に再起動し、Ubuntuにログインする。

**注意：** インストール時のディスク設定によっては、PCに保存されている既存のOSやデータが消去される。事前に必要なデータをバックアップしておくこと。

インストール完了後、以下のコマンドでUbuntuのバージョンを確認する。

```bash
lsb_release -a
```

出力に `Ubuntu 24.04 LTS` と表示されれば、想定したバージョンがインストールされていることを確認できる。

続いて、パッケージ情報を更新し、インストール済みパッケージをアップグレードする。

```bash
sudo apt update
sudo apt upgrade
```

以上で、ゲノム解析用ソフトウェアを導入するための基本的なLinux環境が整う。


## macOS環境の構築

macOSはUNIX系OSを基盤としているため、標準搭載されている「ターミナル」アプリケーションからUNIXコマンドを実行できる。したがって、Linuxを別途インストールしなくても、本書の解析演習の多くを実行できる。

ただし、ゲノム解析で使用するソフトウェアの多くはmacOSに標準ではインストールされていない。そのため、Xcode Command Line Toolsやパッケージ管理システムHomebrewなどを導入し、必要な解析ソフトウェアをインストールできる環境を整える必要がある。

具体的な手順は、筆者がオーガナイザーをつとめる基礎生物学研究所ゲノムインフォマティクス・トレーニングコース（GITC）の以下の教材を参照されたい。

- [UNIX環境の構築（macOS編）― GITC講習資料（PDF、2025年7月改訂）](https://github.com/nibb-gitc/gitc2026sep-rnaseq/blob/main/documents/terminal.pdf?raw=true)

## Windows環境の構築（WSL）

WindowsはUNIX系OSではないが、Windows Subsystem for Linux（WSL）を利用することで、Windows上にLinux環境を構築できる。WSLではUbuntuなどのLinuxディストリビューションを実行でき、Linux向けのゲノム解析ソフトウェアを利用することが可能である。

本書では、Windows 11上にWSLを導入し、Ubuntu 24.04 LTSを利用する方法を推奨する。これにより、Linux専用のPCを用意することなく、本書で紹介するコマンドライン解析を実行できる。

WSLの導入、Ubuntuの初期設定、Windows Terminalの利用方法については、以下のGITC講習資料を参照されたい。

- [UNIX環境の構築（Windows 11編）― GITC講習資料（PDF、2025年7月作成）](https://github.com/nibb-gitc/gitc2026sep-rnaseq/blob/main/documents/WSL_win11.pdf?raw=true)


