# Activity Relay Server

アップデートは[こちら](../Updating)

## Docker によるインストール

### 事前要件

 - HTTPS で通信可能なリバースプロキシサーバ (Caddy, Nginx, Apache)
 - リレーサーバに付与するドメイン
 - OpenSSL

### インストール

1. リポジトリのクローン

```bash
$ git clone https://github.com/yukimochi/Activity-Relay.git -b v0.2.1
$ cd Activity-Relay
```

2. 秘密鍵の作成 (RSA-2048bit)

```bash
$ openssl genrsa > actor.pem
```

3. `docker-compose.yml` に運用に用いる設定を入力

```docker-compose.yml
version: "2.3"
services:
  redis:
    restart: always
    image: redis:alpine
    volumes:
      - "./redis:/data"

  worker:
    build: .
    image: yukimochi/activity-relay
    restart: always
    init: true
    command: worker
    environment:
      - "ACTOR_PEM=/actor.pem"
      - "RELAY_SERVICENAME=YUKIMOCHI Toot Relay Service"
      - "RELAY_DOMAIN=relay.toot.yukimochi.jp"
      - "REDIS_URL=redis:6379"
    volumes:
      - "./actor.pem:/actor.pem"

  server:
    build: .
    image: yukimochi/activity-relay
    restart: always
    init: true
    command: server
    ports:
      - 127.0.0.1:8080:8080
    environment:
      - "ACTOR_PEM=/actor.pem"
      - "RELAY_SERVICENAME=YUKIMOCHI Toot Relay Service"
      - "RELAY_DOMAIN=relay.toot.yukimochi.jp"
      - "RELAY_BIND=0.0.0.0:8080"
      - "REDIS_URL=redis:6379"
    volumes:
      - "./actor.pem:/actor.pem"
```

- `ACTOR_PEM` - リレーサーバの Actor の秘密鍵のパス（普通は変更不要）
- `RELAY_SERVICENAME` - リレーサービスの名称（UA文字列に使用されます）
- `RELAY_DOMAIN` - リレーサーバーのドメイン
- `RELAY_BIND` - リレーサーバの bind アドレス（普通は変更不要）
- `REDIS_URL` - redis サーバのアドレス（普通は変更不要）

 `server` ディレクティブに `ports` の項目を追加します。
```docker-compose.yml
    ports:
      - 127.0.0.1:8080:8080
```

 `redis` ディレクティブに `volumes` の項目を追加します。
```docker-compose.yml
    volumes:
      - "./redis:/data"
```

4. docker イメージをビルドし起動
```bash
$ docker-compose up -d
```

5. 動作確認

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

6. リレーサーバーをリバースプロキシの転送先に設定

7. 完了！

 - `https://<your-relay-domain>/actor` へアクセスして、次のような JSON が得られます。

```actor.json
{"@context":["https://www.w3.org/ns/activitystreams","https://w3id.org/security/v1"],"id":"https://relay.toot.yukimochi.jp/actor","type":"Service","preferredUsername":"relay","inbox":"https://relay.toot.yukimochi.jp/inbox","endpoints":null,"publicKey":{"id":"https://relay.toot.yukimochi.jp/actor#main-key","owner":"https://relay.toot.yukimochi.jp/actor","publicKeyPem":"-----BEGIN RSA PUBLIC KEY-----\nMIIBCgKCAQEAtl1oFS/LyBBlygdHp7bepNFgFvVLehdU31ReuFwt1WYDNEIQa60t\nH3CyjpnFw2Hq8z5tRtTIJgMTROBI2CU7wgpC4IEO1jFpl4vRqJ7bcCQBib+6QI+9\nTCCI2qLgnCObfU8i6HWj4Z5fDMhKrMLMbdjLDVNGy7PRlVGR/b/Ootur4PXF2Xnx\np+otum477/vT5SVNcJy6ZbFn//M6wo1ienKTnBOPjvMmz5JR8I6YczGJfmdrIPFd\nfjz24JT3fyIYRP6jUEo6mAyMIJReBN66LrehOa+tETyMPCHnponrhbrpq49t/0dQ\nmtIorQeD5Yxi3BTbk3mJrd0sxvz5cPwsdQIDAQAB\n-----END RSA PUBLIC KEY-----\n"}}
```

 - `relay@<your-relay-domain>` に対して、 Webfinger を行うと、以下のようなリソースが得られます。

```resource.json
{"subject":"acct:relay@relay.toot.yukimochi.jp","links":[{"rel":"self","type":"application/activity+json","href":"https://relay.toot.yukimochi.jp/actor"}]}
```

## 次の手順

 - [リレーの設定をカスタマイズする](./CLI)