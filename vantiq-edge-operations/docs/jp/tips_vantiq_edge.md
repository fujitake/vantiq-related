# はじめに

本ドキュメントは VantiqEdgeインストールおよび保守時のトラブルシューティング過去事例やTipsについて記載したものです。  
本ドキュメントに記載された内容はVantiq Private Cloudは対象外ですので、ご注意下さい。

# 目次
- [はじめに](#はじめに)
- [トラブルシューティング過去事例](#トラブルシューティング過去事例)
  - ["no space left on device"エラーが発生した](#no-space-left-on-deviceエラーが発生した)
  - ["Compilation error"が発生した](#compilation-errorが発生した)
  - ["Could not reach service connector AIAssistantService to execute procedure load_index_entry"エラーが発生した](#could-not-reach-service-connector-aiassistantservice-to-execute-procedure-load_index_entryエラーが発生した)
- [Tips](#tips)
  - [MongoDBをバックアップ・リストアしたい](#mongodbをバックアップリストアしたい)
  - [Qdrantをバックアップ・リストアしたい](#semanticindexqdrant-collectionをバックアップリストアしたい)
  - [VantiqEdge R1.42アップグレードの追加手順](#vantiqedge-r142アップグレードの追加手順)
  - [VantiqEdge R1.45アップグレードの追加手順](#vantiqedge-r145アップグレードの追加手順)

# トラブルシューティング過去事例

## "no space left on device"エラーが発生した

VantiqEdgeのインストールにて、`docker compose up -d`を実行したのち、"no space left on device"と表示されコンテナが起動しないケースがあります。  
必要なストレージサイズを確保できていないことが原因となりますので、VantiqEdgeの要件である32GBを確保した上で、再度コマンドを実行して下さい。    
ストレージとは、AWSの場合はEBS、Azureの場合はManagedDiskのことを指します。

## "Compilation error"が発生した

VantiqEdgeの起動後に、systemユーザにてログインすると、ナビゲーションバーの⚠マークに赤くカウントされた数字が表示されるケースがあります。  

![](./picture/warningsign.png)

詳細を確認すると、procedureのコンパイルエラーが発生しているはずです。  
次の例では、`Broker.updateSchema`procedureとなっていますが、他のprocedureの場合もあります。  

![](./picture/compileerror.png)

この場合考えられる原因は2つあります。  
① ハードウェア要件を満たすCPU・Memoryが確保できていない  
② VantiqEdgeの初回起動処理を停止してしまった

①の場合、要件を満たすサイズに変更して下さい。Memoryは8GBで、CPUは2vcpuで動作することを確認しております。  
その後、MongoDBのDocker Volumeを一度削除し、再度`docker compose up -d`でコンテナを起動させてください。
VantiqEdgeの初回起動処理がはじめから行われます。
> **MongoDB Docker Volumeの削除方法**  
> `docker volume ls` を実行すると、MongoDBのDocker Volume名が確認できます。`<ディレクトリ名>_vantiq_edge_data`となっているVolumeです。`docker volume rm <MongoDB Docker Volume名>`で削除することができます。

②の場合は、`docker compose up -d`の実行後、VantiqEdgeコンテナでは初回起動処理が行われますが、その途中に`docker restart vantiq_edge_server`等で一時停止させてしまうことを指しています。  
VantiqEdgeの起動処理が完了するのにはしばらく時間がかかります。 
起動が遅いからという理由等でコンテナを再起動してしまうとコンパイルエラーが発生します。  
この場合もMongoDBのDocker Volumeを一度削除し、再度`docker compose up -d`でVantiqEdgeの初回起動処理をはじめからやり直して下さい。

なお、VantiqEdgeの初回起動処理は、コンテナログにて次のメッセージが表示されれば、完了したとみなせます。

```
Succeeded in deploying verticle
```

## "Could not reach service connector AIAssistantService to execute procedure load_index_entry"エラーが発生した

Vantiq IDE画面にて、"Could not reach service connector AIAssistantService to execute procedure load_index_entry"というエラーが発生するケースがあります。  

![](./picture/load_index_entry_error.png)

この場合、AI Assistantがハングアップしているため、次のコマンドで再起動して下さい。  
```
docker restart vantiq_ai_assistant
```

## "Could not reach service connector AIAssistantService to excute procedure submit_prompt due to error Connection refused"エラーが発生した

Vantiq IDE画面でLLMリソースを使った処理を実行した際、"Could not reach service connector AIAssistantService to excute procedure submit_prompt due to error Connection refused"というエラーが発生するケースがあります。

![](./picture/llm_connection_refused_error.png)

この場合、VantiqEdgeServerとAI Assistantのコネクション確立に失敗している可能性があるため、VantiqEdgeServerとAI Assistantのコンテナを合わせて再起動して下さい。
```
docker restart vantiq_edge_server vantiq_ai_assistant
```

## SemanticIndexへのドキュメント登録が失敗し、"received an error: requests.exceptions.ConnectionError: ('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer'))"エラーが発生した

SemanticIndexリソースのドキュメント登録が失敗（Status が```Failed```）し、"received an error: requests.exceptions.ConnectionError: ('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer'))"というエラーが発生するケースがあります。

登録対象ドキュメントのファイルサイズが大きいために処理に長時間掛かったことで、通信相手（ピア）によってTCP接続がリセットされた可能性があります。  
ドキュメント登録の処理時間は処理量とリソースに依存するため、以下の対応を検討してください。
- 登録ドキュメントの分割
- VantiqEdge実行ノードのリソース増設

## Vantiq IDE画面へアクセスできなくなった

Vantiq IDE画面での操作/処理実行中に応答がなくなり、接続できなくなった場合、VantiqEdge関連コンテナが異常停止した可能性があります。   
Dockerコンテナが予期せず終了した場合、主にリソース不足（メモリなど）、アプリケーション内部のエラー、または外部からのシグナルが原因であることが考えられます。   
コンテナの停止原因を特定、解消した後、```docker compose up -d```コマンドでVantiqEdge関連コンテナを再起動する必要があります。   
コンテナの停止原因を特定するための主な方法は以下の通りです。   
### コンテナ終了ステータス確認
VantiqEdgeコンテナの状態および停止原因を確認するためには、VantiqEdge実行ノードへログインし、VantiqEdge用マニフェストが配置されているディレクトリで```docker compose ps -a```コマンドを実行します。   
停止したコンテナの場合、```STATUS```項目に```Exited (137) 5 minutes ago```のように**終了コード**と**いつ停止したか**が表示されます。   
代表的な終了コードの意味は以下の通りです。   
| 終了コード | 意味 | 主な原因 |
|---|---|---|
| 0 | 正常終了 | プロセスが意図通りに完了した状態。 |
| 1 | 一般的なエラー | アプリケーション内部のエラーや、設定ファイルの間違い（パスミス等）。 |
| 125 | Docker起動失敗 | Dockerデーモン自体の問題や、指定したオプションが不正な場合に発生。 |
| 126 | 実行不可 | 実行ファイルに実行権限がない、または指定したコマンドがディレクトリである場合。 |
| 127 | コマンド未定義 | 指定した実行ファイルやパスがコンテナ内に見つからない。 |
| 130 | 中断 (SIGINT) | Ctrl+C などにより、外部からプロセスが手動で中断された。 |
| 137 | 強制終了 (SIGKILL) | メモリ不足（OOM Killer）によりシステムが停止させた。または ```docker kill``` コマンドによる明示的な強制停止。 |
| 139 | セグメンテーション違反 | メモリアクセスエラーなど、プログラムが不正なメモリ操作を試みた。 |
| 143 | 正常な停止要求 (SIGTERM) | ```docker stop``` コマンドを受け取り、アプリが正常に終了処理を行った。 |
| 255 | 原因不明の異常終了 | 原因不明の異常終了、またはアプリケーション固有の致命的なエラー。 |
### コンテナログ確認
```docker logs```コマンドを使って、コンテナログに関連するメッセージが出力されているか確認します。   
ログが大量に出力されている場合は、以下のようなオプションで表示ログを制限します。   
```bash
# 停止直前のログ100行を表示
docker compose logs --tail 100 ＜コンテナ名＞
# 過去30分間のログを表示
docker compose logs --since 30m ＜コンテナ名＞
# 異常発生日時以降のログを表示
docker compose logs --since ＜異常発生日時＞ ＜コンテナ名＞
```
### VantiqEdge実行ノードシステムログ確認
コンテナ側のログに何も出ていない場合、実行ノードのカーネルがコンテナを強制終了させていることがあるため、コンテナ関連のログが出力されていないか確認します。   
```bash
# カーネルログからコンテナ関連（oom-killなど）の記録を探す
dmesg -T | grep -i "oom"
```
### VantiqEdge実行ノードリソース使用状況確認
エラーの再現が可能な場合は、VantiqEdge実行ノード上で```htop```コマンドを実行し、ノード全体のリソース使用状況をリアルタイム監視します。   


# Tips

## MongoDBをバックアップ・リストアしたい
### 1. MongoDBバックアップ

VantiqEdgeのcompose.yamlが存在するディレクトリへ移動する。  

```sh
. (<- ここがルート)
|-- compose.yaml
|-- config
    |-- license.key 
    |-- public.pem
```

Vantiq Edgeコンテナを停止する。

```sh
$ docker stop vantiq_edge_server
```

mongodumpを実行する。  
完了すると、コンテナ上の/tmp/ars02以下にダンプファイルが出力されます。

```sh
$ docker compose exec vantiq_edge_mongo mongodump -u ars -p ars -d ars02 --gzip -o /tmp/
```

コンテナ上のダンプファイルをホストにコピーする。

```sh
$ docker compose cp vantiq_edge_mongo:/tmp/ars02 ./
```

コンテナ上のダンプファイルを削除する。

```sh
$ docker compose exec vantiq_edge_mongo rm -fr /tmp/ars02
```

### 2. MongoDBリストア

VantiqEdgeのcompose.yamlが存在するディレクトリへ移動する。  
`ars02`ディレクトリが存在することを確認する。  

```sh
. (<- ここがルート)
|-- compose.yaml
|-- ars02/
|-- config
    |-- license.key 
    |-- public.pem
```

ダンプ(ars02)をコンテナにコピーする。
```sh
$ docker compose cp ars02 vantiq_edge_mongo:/tmp/
```

リストアを実行する。
```sh
$ docker compose exec vantiq_edge_mongo mongorestore -u ars -p ars -d ars02 --gzip --drop /tmp/ars02
```

## SemanticIndex(Qdrant Collection)をバックアップ・リストアしたい

### 前提

- [Vantiq CLI](https://dev.vantiq.com/docs/system/cli/index.html) がインストールされていること
- [profile](https://dev.vantiq.com/docs/system/cli/index.html#profile) が設定されていて、対象のVantiqEdge環境に接続できること
- 対象のVantiq環境にSemantic Indexが作成されていること 

### 1. SemanticIndexバックアップ
バックアップは、SemanticIndex毎に取得することになります。
```
vantiq dump semanticindexes <semanticindex名> -s <profile名> -d <バックアップファイル格納先ディレクトリ>
```
指定したディレクトリに、`<SemanticIndex名>.dmpファイル`が出力されるはずです。  
※5MB分のテキストファイルでは、30秒ほどでバックアップが完了することを確認しております。

### 2. SemanticIndexリストア
```
vantiq load semanticindexes -s <profile名> <dmpファイル>
```
※5MB分のテキストファイルでは、10分ほどでリストアが完了することを確認しております。

## VantiqEdge R1.42アップグレードの追加手順
Vantiq Edgeを1.41から1.42にアップグレードするには、Qdrantベクターデータベースのマイグレーションが必要です。マイグレーションスクリプトをご利用下さい。

### 1. マイグレーションスクリプトのダウンロード
[`edgeQDrantUpgrade.zip`](https://dev.vantiq.com/downloads/edgeQDrantUpgrade.zip)をダウンロードして下さい。

### 2. マイグレーションスクリプトのセットアップ
`compose.yaml`が存在するディレクトリに、`upgrade`ディレクトリを作成して下さい。  
その後、`upgrade`ディレクトリに、`edgeQDrantUpgrade.zip`を格納して下さい。
```
. (<- ここがルート)
|-- compose.yaml
|-- config
|-- upgrade
    |-- edgeQDrantUpgrade.zip
```
その後、`edgeQDrantUpgrade.zip`を解凍して下さい。

### 3. Vantiq Server停止
Vantiq Serverの状態を確認してください。
```
$ docker ps
```
もし`vantiq_edge_server`が起動している場合は、停止して下さい。
```
$ docker stop vantiq_edge_server
```

### 4. マイグレーションスクリプト実行
`upgrade`ディレクトリにて、マイグレーションスクリプトを実行して下さい。
```
$ ./upgrade.sh
```

`Migration complete.`のメッセージが出力されれば完了となりますので、[バージョンアップ手順](update_vantiq_edge_version.md#マイナーバージョンアップ)に戻って下さい。  

## VantiqEdge R1.45アップグレードの追加手順
Vantiq Edgeを1.44から1.45にアップグレードする場合、コンテナ構成の変更やMongoDBのバージョンアップ（bitnami 4.2 ⇒ official 7.0）が必要です。  
MongoDBは以下の理由により、インプレースでイメージの切り替えをすることができません。  
  - MongoDBは直前のメジャーリリースで作成されたデータファイルしか読み込めない。  
  - bitnamiイメージが独自のデータレイアウトやファイル所有権設定を採用している。  

したがってアップグレードを行うには、MongoDBの既存データをダンプし、新しいボリュームへリストアする必要があります。  

### 1. Vantiq Edgeサーバーの停止
Vantiq Edgeサーバーを停止し、MongoDBへのアクセスを抑止します。  
```
$ docker compose stop vantiq_edge
```

### 2. MongoDBのダンプ
以下のコマンドを実行し、MongoDBのダンプファイルを作成します。  
```
$ docker exec vantiq_edge_mongo mongodump -u root -p ars --authenticationDatabase admin -d ars02 --gzip --archive=/tmp/ars02.archive.gz
```
ダンプファイルが作成されたら、ファイルをコンテナ上からコンテナホスト環境へ移動します。  
```
$ docker cp vantiq_edge_mongo:/tmp/ars02.archive.gz .
```

### 3. Vantiq Edgeスタックの停止
Vantiq Edge関連コンテナを全て停止します。  
```
$ docker compose down
```

### 4. 設定の更新
[1.45の新規インストール手順](setup_vantiq_edge_r145_w_LLM.md) を参考に設定ファイル（compose.yaml）を更新し、MongoDB初期設定スクリプトファイル（config/mongo-init.js）を作成します。※  
***※ 設定ファイル（compose.yaml）のMongoDBデータ用ボリュームは、新しいボリュームを使用するように既存ボリュームと異なる名前に変更してください（例: `vantiq_edge_data_v7:/data/db`）***  

### 5. MongoDBの単独起動と初期化
設定更新が完了したら、MongoDBコンテナを単独起動します。  
```
$ docker compose up -d vantiq_edge_mongo
```
コンテナ起動完了後、初期化処理が完了したか確認するために以下のコマンドを実行します。  
```
$ docker exec vantiq_edge_mongo mongosh ars02 -u ars -p ars --quiet --eval 'db.runCommand({ping:1})'
```
`{ ok: 1 }`が返却されれば、初期化処理が正常に完了しています。  

### 6. MongoDBのリストア
ホスト環境に移動しておいたMongoDBダンプファイルをコンテナ上にコピーします。  
```
$ docker cp ./ars02.archive.gz vantiq_edge_mongo:/tmp/ars02.archive.gz
```
ダンプファイルのコピー完了後、以下のコマンドを実行し、MongoDBのデータをリストアします。  
```
$ docker exec vantiq_edge_mongo mongorestore -u root -p ars --authenticationDatabase admin --gzip --archive=/tmp/ars02.archive.gz
```

### 7. Vantiq Edgeスタックの起動と動作確認
Vantiq Edge関連コンテナを全て起動します。  
```
$ docker compose up -d
```
Vantiq Edgeサーバーのログやアプリの動作を確認し、正常に起動したこと、および期待されるデータが存在することを確認してください。  
アップグレード後の正常動作を確認できたら、ホスト環境のダンプファイルや古いMongoDBボリュームは削除して問題ありません（`docker volume ls`でボリュームを特定し、`docker volume rm <name>`で削除してください）