# Activity Relay Server

## Activity-Relay CLI の利用

### domain コマンド

domain コマンドでは、登録されているインスタンスの管理、特定ドメインの制限・自動での承認棄却の設定を行います。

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

#### `domain list` - 現在の登録・制限・禁止インスタンスを一覧表示します。

```bash
$ sudo docker-compose exec server ar-cli domain list -h
List domain which filtered given type.

Usage:
   domain list [flags]

Flags:
  -h, --help          help for list
  -t, --type string   domain type [subscriber,limited,blocked] (default "subscriber")
```

#### `domain set` - 制限・禁止インスタンスを登録します。

※ 禁止インスタンスの設定は、すでに登録されているインスタンスに影響しません。

```bash
$ sudo docker-compose exec server ar-cli domain set -h
Set or unset domain as limited or blocked.

Usage:
   domain set [flags]

Flags:
  -h, --help          help for set
  -t, --type string   Apply domain type [limited,blocked]
  -u, --undo          Unset domain as limited or blocked
```

有効化したいドメインを引数に指定します。（複数指定可能）

#### `domain unfollow` - インスタンスにリレーのフォローを解除するようにリクエストします。

```bash
$ sudo docker-compose exec server ar-cli domain unfollow -h
Send unfollow request for given domains.

Usage:
   domain unfollow [flags]

Flags:
  -h, --help   help for unfollow
```

フォロー解除をリクエストしたいドメインを引数に指定します。（複数指定可能）
