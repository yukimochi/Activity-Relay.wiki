# Activity Relay Server

## Activity-Relay CLI の利用

リレーの設定をカスタマイズするために Activity-Relay CLI が利用できます。
Docker Compose で運用されている場合、以下のようにして実行します。

```bash
$ sudo docker-compose exec server ar-cli -h
NAME:
   Activity Relay Extarnal CLI - Configure Activity-Relay

USAGE:
   cli.exe [global options] command [command options] [arguments...]

VERSION:
   0.2.0rc1

COMMANDS:
     domain          Management domains
     config          Management relay config
     follow-request  Management follow-request
     help, h         Shows a list of commands or help for one command

GLOBAL OPTIONS:
   --help, -h     show help
   --version, -v  print the version
```

### config コマンド

config コマンドでは、リレーの投稿転送・フォローリクエストに関する挙動を設定します。

```bash
$ sudo docker-compose exec server ar-cli config -h
NAME:
   Activity Relay Extarnal CLI config - Management relay config

USAGE:
   Activity Relay Extarnal CLI config command [command options] [arguments...]

COMMANDS:
     show                Show all relay configrations
     export              Export all relay information (json)
     import              Import relay information (json)
     service-block       Enable blocking for service-type actor
     manually-accept     Enable manually accept follow-request
     create-as-announce  Enable announce activity instead of relay create activity (Not recommend)

OPTIONS:
   --help, -h  show help
```

 - `config show` 現在の設定を表示します。
   ```bash
   $ sudo docker-compose exec server ar-cli config show
   Blocking for service-type actor :  false
   Manually accept follow-request :  false
   Announce activity instead of relay create activity :  false
   ```

 - `config export` 現在の全登録情報を標準出力に出力します。（ `json` 形式）
   ```bash
   $ sudo docker-compose exec server ar-cli config export -h
   NAME:
      Activity Relay Extarnal CLI config export - Export all relay information (json)

   USAGE:
      Activity Relay Extarnal CLI config export [arguments...]
   ```
   - 全登録情報を標準出力に出力する

      ```bash
      $ sudo docker-compose exec server ar-cli config export
      {"RedisClient":{},"relayConfig":{"blockService":false,"manuallyAccept":false,"createAsAnnounce":false},"limitedDomains":null,"blockedDomains":null,"subscriptions":null}
      ```

 - `config import` `json` 形式の登録情報をインポートします。
   ```bash
   $ sudo docker-compose exec server ar-cli import -h
   NAME:
      Activity Relay Extarnal CLI config import - Import relay information (json)

   USAGE:
      Activity Relay Extarnal CLI config import [command options] [arguments...]

   OPTIONS:
      --json value, -j value  json file path
   ```
   - `dump.json` をインポートする

      ```bash
      $ sudo docker-compose run --rm -it -v $(pwd)/dump.json:/dump.json server ar-cli config import --json /dump.json
      ```


 - `service-block` - Service タイプの Actor の投稿を転送しないようにします。（所謂、 BOT ブロック）

   ```bash
   $ sudo docker-compose exec server ar-cli config service-block -h
   NAME:
      Activity Relay Extarnal CLI config service-block - Enable blocking for service-type actor
   
   USAGE:
      Activity Relay Extarnal CLI config service-block [command options] [arguments...]
   
   OPTIONS:
      --undo, -u  Undo block
   ```
   - 有効化 - `ar-cli config service-block`
   - 無効化 - `ar-cli config service-block -u`

 - `manually-accept` - リレーへの参加リクエストに自動承認しないようになります。（所謂、鍵アカウント）
   
   `ar-cli follow-request` コマンドでの承認が必要です。

   ```bash
   $ sudo docker-compose exec server ar-cli config manually-accept -h
   NAME:
      Activity Relay Extarnal CLI config manually-accept - Enable Manually accept follow-request
   
   USAGE:
      Activity Relay Extarnal CLI config manually-accept [command options] [arguments...]
   
   OPTIONS:
      --undo, -u  Undo block
   ```
   - 有効化 - `ar-cli config manually-accept`
   - 無効化 - `ar-cli config manually-accept -u`

 - `create-as-announce` - Create Activity を転送する代わりに、投稿を Announce することでリレーを実現します。（未推奨）

   ```bash
   $ sudo docker-compose exec server ar-cli config create-as-announce -h
   NAME:
      Activity Relay Extarnal CLI config create-as-announce - Enable Announce activity instead of relay create activity (Not recommended)
   USAGE:
      Activity Relay Extarnal CLI config create-as-announce [command options] [arguments...]
   
   OPTIONS:
      --undo, -u  Undo block
   ```
   - 有効化 - `ar-cli config create-as-announce`
   - 無効化 - `ar-cli config create-as-announce -u`


   ※ 設定の適応には server の再起動が必要です。

### follow-request コマンド

follow-request コマンドでは、 `manually-accept` の有効時に登録リクエストへの承認か棄却を行います。

```bash
$ sudo docker-compose exec server ar-cli follow-request -h
NAME:
   Activity Relay Extarnal CLI follow-request - Management follow-request

USAGE:
   Activity Relay Extarnal CLI follow-request command [command options] [arguments...]

COMMANDS:
     show    Show all follow-request
     reject  Reject follow-request
     accept  Accept follow-request

OPTIONS:
   --help, -h  show help
```

 - `follow-request show` 現在の設定を表示します。

   ```bash
   $ sudo docker-compose exec server ar-cli follow-request show
    - Follow request :
   mastodon.test.yukimochi.io
   ```

 - `follow-request accept` フォローリクエストを承認します。
   ```bash
   $ sudo docker-compose exec server ar-cli follow-request accept -h
   NAME:
      Activity Relay Extarnal CLI follow-request accept - Accept follow-request
   
   USAGE:
      Activity Relay Extarnal CLI follow-request accept [command options] [arguments...]
   
   OPTIONS:
      --domain value, -d value  domain name
   ```

    - `mastodon.test.yukimochi.io` を承認する場合

      ```bash
      $ sudo docker-compose exec server ar-cli follow-request accept -d mastodon.test.yukimochi.io
      Accept Follow request : mastodon.test.yukimochi.io
      ```

 - `follow-request reject` フォローリクエストを棄却します。
   ```bash
   $ sudo docker-compose exec server ar-cli follow-request reject -h
   NAME:
      Activity Relay Extarnal CLI follow-request reject - Reject follow-request
   
   USAGE:
      Activity Relay Extarnal CLI follow-request reject [command options] [arguments...]
   
   OPTIONS:
      --domain value, -d value  domain name
   ```

    - `mastodon.test.yukimochi.io` を棄却する場合

      ```bash
      $ sudo docker-compose exec server ar-cli follow-request reject -d mastodon.test.yukimochi.io
      Reject Follow request : mastodon.test.yukimochi.io
      ```

### domain コマンド

domain コマンドでは、登録されているインスタンスの管理、特定ドメインの制限・自動での承認棄却の設定を行います。

```bash
$ sudo docker-compose exec server ar-cli domain -h
NAME:
   Activity Relay Extarnal CLI domain - Management domains

USAGE:
   Activity Relay Extarnal CLI domain command [command options] [arguments...]

COMMANDS:
     list  List {subscribed,limited,blocked} domains
     set   set domain type [limited,blocked]

OPTIONS:
   --help, -h  show help
```

 - `domain list` 現在の登録・制限・禁止インスタンスを表示します。

   ```bash
   $ sudo docker-compose exec server ar-cli domain list -h
   NAME:
      Activity Relay Extarnal CLI domain list - List {subscribed,limited,blocked} domains
   
   USAGE:
      Activity Relay Extarnal CLI domain list [command options] [arguments...]
   
   OPTIONS:
      --type value, -t value  Domain type [subscribed,limited,blocked] (default: "subscribed")
   ```

    - 登録インスタンスを表示する

      ```bash
      $ sudo docker-compose exec server ar-cli domain list -t subscribed
       - Subscribed domain :
      mastodon.test.yukimochi.io
      
      Total : 1
      ```

    - 制限インスタンスを表示する

      ```bash
      $ sudo docker-compose exec server ar-cli domain list -t limited
       - Limited domain :
      limited.test.yukimochi.io
      
      Total : 1
      ```

    - 自動承認棄却インスタンスを表示する

      ```bash
      $ sudo docker-compose exec server ar-cli domain list -t blocked
       - Blocked domain :
      blocked.test.yukimochi.io
      
      Total : 1
      ```

 - `domain set` 制限・禁止インスタンスを登録します。

   ※ これらの設定は、すでに登録されているかにかかわらず登録できます。また、禁止インスタンスの設定は、すでに登録されているインスタンスに影響しません。

   ```bash
   $ sudo docker-compose exec server ar-cli domain set -h
   NAME:
      Activity Relay Extarnal CLI domain set - set domain type [limited,blocked]
   
   USAGE:
      Activity Relay Extarnal CLI domain set [command options] [arguments...]
   
   OPTIONS:
      --type value, -t value    Domain type [limited,blocked]
      --domain value, -d value  Registrate domain
      --undo, -u                Undo registrate
   ```

    - `limited.test.yukimochi.io` を制限インスタンスに設定する

      ```bash
      $ sudo docker-compose exec server ar-cli domain set -t limited -d limited.test.yukimochi.io
      Set [limited.test.yukimochi.io] as Limited domain.
      ```

    - `blocked.test.yukimochi.io` を自動承認棄却インスタンスに設定する

      ```bash
      $ sudo docker-compose exec server ar-cli domain set -t blocked -d blocked.test.yukimochi.io
      Set [blocked.test.yukimochi.io] as Blocked domain.
      ```

    - `limited.test.yukimochi.io` を制限インスタンスから解除する

      ```bash
      $ sudo docker-compose exec server ar-cli domain set -t limited -d limited.test.yukimochi.io -u
      Unset [limited.test.yukimochi.io] as Limited domain.
      ```

    - `blocked.test.yukimochi.io` を自動承認棄却インスタンスから解除する

      ```bash
      $ sudo docker-compose exec server ar-cli domain set -t blocked -d blocked.test.yukimochi.io -u
      Unset [blocked.test.yukimochi.io] as Blocked domain.
      ```