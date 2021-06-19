# Activity Relay Server

## Activity-Relay CLI の利用

リレーの設定をカスタマイズするために Activity-Relay CLI が利用できます。
Docker Compose で運用されている場合、以下のようにして実行します。

```bash
$ sudo docker-compose exec server ar-cli -h
Usage:
   [command]

Available Commands:
  config      Manage configuration for relay
  domain      Manage subscriber domain
  follow      Manage follow request for relay
  help        Help about any command

Flags:
  -h, --help   help for this command

Use " [command] --help" for more information about a command.
```

 - [Config コマンド](Legacy-CLI-Config)

```bash
$ sudo docker-compose exec server ar-cli config -h
Enable/disable relay costomize and import/export relay database.

Usage:
   config [command]

Available Commands:
  enable      Enable/disable relay configration
  export      Export all relay information
  import      Import all relay information
  list        List all relay configration

Flags:
  -h, --help   help for config

Use " config [command] --help" for more information about a command.

```

 - [Domain コマンド](Legacy-CLI-Domain)

```bash
$ sudo docker-compose exec server ar-cli domain -h
List all subscriber, set/unset domain as limited or blocked and undo subscribe domain.

Usage:
   domain [command]

Available Commands:
  list        List domain
  set         Set or unset domain as limited or blocked
  unfollow    Send Unfollow request for given domains

Flags:
  -h, --help   help for domain

Use " domain [command] --help" for more information about a command.
```

 - [Follow コマンド](Legacy-CLI-Follow)

```bash
$ sudo docker-compose exec server ar-cli follow -h
List all follow request and accept/reject follow requests.

Usage:
   follow [command]

Available Commands:
  accept      Accept follow request
  list        List follow request
  reject      Reject follow request
  update      Update actor object

Flags:
  -h, --help   help for follow

Use " follow [command] --help" for more information about a command.
```
