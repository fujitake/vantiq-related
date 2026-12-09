# Vantiq Edge の要件

Vantiq Edge をインストールするにあたり必要となる要件を解説しています。

- [Vantiq Edge の要件](#vantiq-edge-の要件)
  - [前提条件](#前提条件)
    - [Vantiq Edge のライセンス](#vantiq-edge-のライセンス)
    - [ハードウェアの最小要件](#ハードウェアの最小要件)
    - [ソフトウェアの要件](#ソフトウェアの要件)
    - [Docker 環境](#docker-環境)
  - [ARM プロセッサーについて](#arm-プロセッサーについて)
  - [参考情報](#参考情報)

## 前提条件

Vantiq Edge を利用するにあたり下記の前提条件が必要になります。

### Vantiq Edge のライセンス

Vantiq Edge の起動に Vantiq ライセンスが必要になります。  
ライセンスは2つのファイルで構成されています。  

- license.key
- public.pem

### ハードウェアの最小要件

- 64ビットx86プロセッサ
- 16GBのメインメモリー
- 64GBの空きストレージ

### ソフトウェアの要件

- 64ビットオペレーティングシステム
- 最近のバージョンのLinux（UbuntuまたはMacOSを含む）、またはWindows
  - ハードウェア仮想化技術が有効であること(Windows)
- 管理者権限へのアクセス
- MongoDB のバージョンは、Vantiq Edge のバージョンに合わせて以下のような制約あり
  - R1.44以前：4.2以前のバージョンをサポート
  - R1.45以降：4.2 ～ 7.0 まで動作可能だが、7.0の利用を推奨

### Docker 環境

Vantiq Edge を動かすには Docker 環境が必要になります。  
また、 support@vantiq.com に quay.io のコンテナリポジトリ quay.io/vantiq/vantiq-edge へのアクセス権を持つロボットアカウントの払い出しを依頼する必要があります。

## ARM プロセッサーについて

Vantiq Edge R1.45 から ARM プロセッサーの環境でも Vantiq Edge を実行可能になりました。  
ただし、ARM プロセッサーのバージョンによって以下のような制約ががあります。  

### ARMv8.2 以降の場合

- Vantiq Edge の全ての機能がサポートされています。
- MongoDBのバージョン 5.0 以降の arm64 向けバイナリでは、ARMv8.2 以降（ARMv9 含む）のマイクロアーキテクチャを必要とします。

### ARMv8.0 の場合

- Vantiq Edge サーバーとMongoDB 4.4.18のみがサポートされています。
- GenAI Flow Service、Video Assistant、およびUnstructured APIは、ARMv8.2 以降でのみサポートされています。

## 参考情報

- [Vantiq Edgeインストールガイド](https://community.vantiq.com/wp-content/uploads/2022/06/edge-install-ja-2.html)
