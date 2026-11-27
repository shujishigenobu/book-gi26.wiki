# 環境構築

本書のコードは、Linux の、Ubuntu環境（22.04LTSもしくは24.04LTS）で開発・動作確認した。バイオインフォマティクスのソフトウェアのほとんどがLinuxを前提に開発されているため、本格的なゲノム解析を目指す読者は、Linux環境を構築することを推奨する。macOSやWindowsでもUNIX系のOSコマンドライン環境を構築でき、学習用途には十分である。

## Linux 環境の構築

本書では、Ubuntu 24.04LTS　を標準環境とする。Intel系CPUを推奨。ハードウェアへのインストール方法は、Ubuntuの公式HPなどを参照されたい。

### Ubuntu Server 24.04 LTSを実機にインストールする

Linuxを直接インストールできるPCがある場合は、Ubuntu Serverをインストールしてゲノム解析環境を構築することができます。

本書では Ubuntu 24.04 LTS を標準的なLinux環境として使用します。Ubuntu ServerはGUI（グラフィカルユーザーインターフェイス）を標準ではインストールせず、コマンドラインを中心とした軽量な環境を提供します。ゲノム解析の実習には、Ubuntu DesktopではなくServer版で十分です。

インストールの詳しい手順は、以下のUbuntu公式ドキュメントを参照してください。

- [Ubuntu Server: Basic installation（Ubuntu公式）](https://ubuntu.com/server/docs/tutorial/basic-installation/)
- [Ubuntu 24.04 LTSのインストールイメージ（Ubuntu公式）](https://releases.ubuntu.com/24.04/)

一般的なIntel/AMD製64ビットCPUを搭載したPCでは、ダウンロードページから `ubuntu-24.04.x-live-server-amd64.iso` を取得します。

基本的な手順は以下のとおりです。

1. Ubuntu Server 24.04 LTSのISOイメージをダウンロードする。
2. ISOイメージから起動可能なUSBメモリを作成する。
3. インストール先のPCをUSBメモリから起動する。
4. インストーラーの指示に従い、キーボード、ネットワーク、ディスク、ユーザーアカウントなどを設定する。
5. インストール完了後に再起動し、Ubuntuにログインする。

**注意：** インストール時のディスク設定によっては、PCに保存されている既存のOSやデータが消去されます。事前に必要なデータをバックアップしてください。

インストールが完了したら、以下のコマンドでUbuntuのバージョンを確認できます。

```bash
lsb_release -a
```

`Ubuntu 24.04 LTS` と表示されれば、基本的な環境の準備は完了です。

続いて、パッケージ情報を更新し、インストール済みパッケージをアップデートします。

```bash
sudo apt update
sudo apt upgrade
```

これで、ゲノム解析用ソフトウェアを導入するための基本的なLinux環境が整います。
