# valkey

[Valkey](https://valkey.io) template for Runway. In-memory key-value store,
open-source fork of Redis, wire-compatible with Redis clients.

Single instance with AOF persistence on a volume. No replication, no
failover.

> [!TIP]
> Found a problem, or have an idea for this template?
> [Open an issue](https://github.com/runway-templates/schema/issues/new/choose) in the schema repository.
> Issues for all templates are tracked there. Pull requests are welcome right here.

## Deploy

Deploy Valkey with one click [from your browser](https://ui.runway.horse/deploy/templates),
or with the Runway CLI:

```sh
runway app create --app=my-valkey --plan=free-launch
runway app deploy template --app=my-valkey --template=valkey
```

To change an [input](#inputs), add it as `key=value` at the end of the second command.

Once the app is up, this prints the connection details for your other apps:

```sh
runway app show --app=my-valkey
```

## Inputs

| Input | Default | Notes |
| --- | --- | --- |
| `image_tag` | `9.1.2-alpine` | 9.1 stable, 8.1 previous line |
| `maxmemory_policy` | `noeviction` | `noeviction` for a queue/datastore, `allkeys-lru` for a cache |
| `appendfsync` | `everysec` | `always` loses nothing on a crash but is much slower |

## Outputs

`DSN`

## Connecting

Not routed — reachable only from inside your organization's network, at:

```
<app>.<app>.svc.cluster.local:6379
```

`<app>` is your app name.

The password is in the app config as `VALKEY_PASSWORD`:

```sh
runway app config ls --app <app>
```

Connect as the default user with that password:

```
redis://default:<VALKEY_PASSWORD>@<app>.<app>.svc.cluster.local:6379
```

## Notes

- **No `maxmemory` is set.** Valkey uses what the plan gives it. With
  `noeviction` a full instance rejects writes; with an `allkeys-*` policy it
  evicts instead.
- **The password is set at each start** from the config. Changing it restarts
  Valkey and locks out clients still using the old value.
- Upgrades keep the AOF, so no dump is needed.

## License

Valkey is BSD-3-Clause. This template is maintained by Runway.
