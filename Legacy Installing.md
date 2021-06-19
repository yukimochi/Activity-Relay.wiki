# Activity Relay Server

アップデートは[こちら](Legacy-Updating)

## Docker によるインストール

### 事前要件

 - HTTPS で通信可能なリバースプロキシサーバ (Caddy, Nginx, Apache)
 - リレーサーバに付与するドメイン
 - OpenSSL

### インストール

1. リポジトリのクローン

```bash
$ git clone https://github.com/yukimochi/Activity-Relay.git -b v0.2.9
$ cd Activity-Relay
```

2. 秘密鍵の作成 (RSA-2048bit)

```bash
$ openssl genrsa > actor.pem
```

3. `docker-compose.yml` に運用に用いる設定を入力

```yaml docker-compose.yml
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
    volumes:
      - "./actor.pem:/actor.pem"
      - "./config.yaml:/Activity-Relay/config.yaml"

  server:
    build: .
    image: yukimochi/activity-relay
    restart: always
    init: true
    command: server
    ports:
      - 127.0.0.1:8080:8080
    volumes:
      - "./actor.pem:/actor.pem"
      - "./config.yaml:/Activity-Relay/config.yaml"
```

 `server` ディレクティブに `ports` の項目を追加します。
```yaml docker-compose.yml
    ports:
      - 127.0.0.1:8080:8080
```

 `server`, `worker` ディレクティブの `volumes` に `config.yml` を追加します。
```yaml docker-compose.yml
    volumes:
      - "./config.yaml:/Activity-Relay/config.yaml"
```

 `redis` ディレクティブに `volumes` の項目を追加します。
```yaml docker-compose.yml
    volumes:
      - "./redis:/data"
```

4. `config.yml` を作成して設定を入力

```bash
$ cp config.yml.sample config.yml
```

```yaml config.yml
actor_pem: /actor.pem
redis_url: redis://redis:6379

relay_bind: 0.0.0.0:8080
relay_domain: relay.toot.yukimochi.jp
relay_servicename: YUKIMOCHI Toot Relay Service
job_concurrency: 50
# relay_summary: |

# relay_icon: https://
# relay_image: https://
```

**注** : Version 0.2.2 以前から設定を引き継ぐ場合、 redis_url の書式が変更されています。ご注意下さい。

- `actor_pem` - リレーサーバの Actor の秘密鍵のパス（普通は変更不要）
- `redis_url` - redis サーバのアドレス（普通は変更不要）
- `relay_bind` - リレーサーバの bind アドレス（普通は変更不要）
- `relay_domain` - リレーサーバーのドメイン
- `relay_servicename` - リレーサービスの名称（UA文字列に使用されます）
- `relay_summary` - リレーアカウントの説明文
- `relay_icon` - リレーアカウントのアイコン画像の URL
- `relay_image` - リレーアカウントのヘッダー画像の URL

**注** : 運用開始後に `relay_servicename`, `relay_summary`, `relay_icon`, `relay_image` を変更した場合、 [`ar-cli follow update`](Legacy-CLI-Follow) コマンドを実行します。

5. docker イメージをビルドし起動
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

7. リレーサーバーをリバースプロキシの転送先に設定

8. 完了！

 - `https://<your-relay-domain>/actor` へアクセスして、次のような JSON が得られます。

```json actor.json
{"@context":["https://www.w3.org/ns/activitystreams","https://w3id.org/security/v1"],"id":"https://relay.toot.yukimochi.jp/actor","type":"Service","preferredUsername":"relay","inbox":"https://relay.toot.yukimochi.jp/inbox","endpoints":null,"publicKey":{"id":"https://relay.toot.yukimochi.jp/actor#main-key","owner":"https://relay.toot.yukimochi.jp/actor","publicKeyPem":"-----BEGIN RSA PUBLIC KEY-----\nMIIBCgKCAQEAtl1oFS/LyBBlygdHp7bepNFgFvVLehdU31ReuFwt1WYDNEIQa60t\nH3CyjpnFw2Hq8z5tRtTIJgMTROBI2CU7wgpC4IEO1jFpl4vRqJ7bcCQBib+6QI+9\nTCCI2qLgnCObfU8i6HWj4Z5fDMhKrMLMbdjLDVNGy7PRlVGR/b/Ootur4PXF2Xnx\np+otum477/vT5SVNcJy6ZbFn//M6wo1ienKTnBOPjvMmz5JR8I6YczGJfmdrIPFd\nfjz24JT3fyIYRP6jUEo6mAyMIJReBN66LrehOa+tETyMPCHnponrhbrpq49t/0dQ\nmtIorQeD5Yxi3BTbk3mJrd0sxvz5cPwsdQIDAQAB\n-----END RSA PUBLIC KEY-----\n"}}
```

 - `relay@<your-relay-domain>` に対して、 Webfinger を行うと、以下のようなリソースが得られます。

```json resource.json
{"subject":"acct:relay@relay.toot.yukimochi.jp","links":[{"rel":"self","type":"application/activity+json","href":"https://relay.toot.yukimochi.jp/actor"}]}
```

## 次の手順

 - [リレーの設定をカスタマイズする](Legacy-CLI)