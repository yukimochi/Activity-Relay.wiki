# Activity Relay Server

## Activity-Relay CLI の利用

### follow コマンド

follow コマンドでは、 `manually-accept` の有効時にフォローリクエストへの承認と棄却を行います。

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

#### `follow list` - 現在のフォローリクエストを表示します。

```bash
$ sudo docker-compose exec server ar-cli follow list -h
List follow request.

Usage:
   follow list [flags]

Flags:
  -h, --help   help for list
```

#### `follow accept` フォローリクエストを承認します。

```bash
$ sudo docker-compose exec server ar-cli follow accept -h
Accept follow request by domain.

Usage:
   follow accept [flags]

Flags:
  -h, --help   help for accept
```

承認したいドメインを引数に指定します。（複数指定可能）

#### `follow reject` フォローリクエストを棄却します。

```bash
$ sudo docker-compose exec server ar-cli follow reject -h
Reject follow request by domain.

Usage:
   follow reject [flags]

Flags:
  -h, --help   help for reject

```

棄却したいドメインを引数に指定します。（複数指定可能）

#### `follow update` リレーユーザーのプロフィールを更新します。

```bash
$ sudo docker-compose exec server ar-cli follow update -h
Update actor object for whole subscribers.

Usage:
   follow update [flags]

Flags:
  -h, --help   help for update

```
