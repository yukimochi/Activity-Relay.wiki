# Activity Relay Server

## Activity-Relay CLI の利用

### config コマンド

config コマンドでは、リレーの設定と情報の入出力を行います。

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

#### `config enable` - 設定を変更します。

```bash
$ sudo docker-compose exec server ar-cli config enable -h
Enable or disable relay configration.
- service-block
        Blocking feature for service-type actor.
- manually-accept
        Enable manually accept follow request.
- create-as-announce
        Enable announce activity instead of relay create activity (not recommend)

Usage:
config enable [flags]

Flags:
-d, --disable   Disable configration instead of Enable
-h, --help      help for enable
```

有効化したいオプションを引数に指定します。（複数指定可能）

#### `config export` - リレーの情報を出力します。（ `json` 形式）
```bash
$ sudo docker-compose exec server ar-cli config export -h
Export all relay information by JSON format.

Usage:
   config export [flags]

Flags:
  -h, --help   help for export
```

#### `config import` - `json` 形式の登録情報をインポートします。
```bash
$ sudo docker-compose exec server ar-cli import -h
Import all relay information from JSON file.

Usage:
   config import [flags]

Flags:
  -h, --help          help for import
      --json string   JSON file-path
```

#### `config list` - 設定を出力します。

```bash
$ sudo docker-compose exec server ar-cli config list -h
List all relay configration.

Usage:
   config list [flags]

Flags:
  -h, --help   help for list
```
