# Activity Relay Server

## Docker によるアップデート

1. リポジトリの更新

```bash
$ git fetch --all
```

2. docker-compose.yml のバックアップ

```bash
$ cp docker-compose.yml docker-compose.yml.bak
```

3. 最新版の安定版にコードを置き換える

```bash
$ git checkout v0.2.9
```

※ Version 0.2.2 以前からの更新の場合は， `git checkout docker-compose.yml` を行い変更点を一度取り消してください。
また、[Docker によるインストール](Legacy-Installing) の手順3, 4を行って下さい。

4. 最新版の docker イメージをビルドする
```bash
$ docker-compose build
```

5. 最新版の docker イメージで起動する
```bash
$ docker-compose up -d
```

6. 動作確認

server, worker のログにそれぞれ以下のように出力されます。

```server.log
server_1  | Welcome to YUKIMOCHI Activity-Relay [Server]
server_1  |  - Configrations
server_1  | RELAY DOMAIN :  relay.toot.yukimochi.jp
server_1  | REDIS URL :  redis:6379
server_1  | BIND ADDRESS :  0.0.0.0:8080
server_1  |  - Blocked Domain
server_1  |  - Limited Domain
```

```worker.log
worker_1  | Welcome to YUKIMOCHI Activity-Relay [Worker]
worker_1  |  - Configrations
worker_1  | RELAY DOMAIN :  relay.toot.yukimochi.jp
worker_1  | REDIS URL :  redis:6379
worker_1  | INFO: 2018/11/15 13:57:18 worker.go:44 Launching a worker with the following settings:
worker_1  | INFO: 2018/11/15 13:57:18 worker.go:45 - Broker: redis://redis:6379
worker_1  | INFO: 2018/11/15 13:57:18 worker.go:47 - DefaultQueue: relay
worker_1  | INFO: 2018/11/15 13:57:18 worker.go:51 - ResultBackend: redis://redis:6379
worker_1  | INFO: 2018/11/15 13:57:19 redis.go:101 [*] Waiting for messages. To exit press CTRL+C
```

6. 完了！