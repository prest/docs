# Cache

Simple caching system to cache the API return in the http **GET method**, ⚠ _by default the caching system is disabled_.

We use key and value database embedded in _prestd_ ([BuntDB](https://github.com/tidwall/buntdb)).

We have a timeout system (TTL) for the cached data, by default it is kept for `10 minutes` - with the possibility to change it in the settings.

### Data Architecture

From [v2.8.2](../releases/v2.8.2.md), every entry lives in one _BuntDB_ file, `prestd<sufixfile>`, under `storagepath`. Before v2.8.2, each URI (with its parameters) got its own file. See [One cache file (v2.8.2)](#one-cache-file-v282).

> It was implemented this way with performance in mind - there is no point in putting in a caching system that is slower than the SQL query in PostgreSQL.

* **key:** URI with all string query parameters
* **value:** json return (http body)

#### Because BuntDB

Is a low-level, in-memory, key/value store in pure Go. It persists to disk, is ACID compliant, and uses locking for multiple readers and a single writer. It supports custom indexes and geospatial data. It's ideal for projects that need a dependable database and favor speed over data size.

We didn't want to depend on an external database (and we can't create tables in the existing database), with this premise we decided to use an embedded database (write in Go language) and BuntDB proved to be the best option at the moment, [here you can see the discussion existing since **2017**](https://github.com/prest/prest/issues/112).

### One cache file (v2.8.2)

From v2.8.2 there is one cache file per `storagepath`:

| Item | Value |
| --- | --- |
| File name | `prestd<sufixfile>`, for example `prestd.cache.prestd.db` (default `storagepath` `./`) |
| Entries per file | `cache.maxentries`, default `10000` |
| Bytes per file | `cache.maxbytes`, default `67108864` (64 MiB). Keys plus bodies of live entries |

When a limit is reached:

- A response larger than `maxbytes` is not stored.
- When the file is full, expired entries are removed (at most once per second). If it is still full, the response is served uncached.
- An existing key is not overwritten. A cached entry stays until it expires.

Run one `prestd` process per `storagepath`.

#### Clean up files from v2.8.1 and earlier

Before v2.8.2, each URL got its own file, named from the URL and the suffix (for example `prest-public-items.cache.prestd.db`). v2.8.2 does not delete them. Delete them once, before the first v2.8.2 start:

1. Stop `prestd`.
2. List the files: `ls <storagepath>/*<sufixfile>`.
3. Delete every file in that list except `prestd<sufixfile>`.

The new file ends in the same suffix. Do not run a plain `rm *<sufixfile>` while `prestd` is running, because that can remove the live file.

### Cache, auth, and ACL order (v2.8.0)

From [v2.8.0](../releases/v2.8.0.md), the response cache runs after authentication and the table ACL on each route, so a cached response is only served to a caller who passes both ([GHSA-wh3g-mwxc-6g7j](https://github.com/prest/prest/security/advisories/GHSA-wh3g-mwxc-6g7j)). Before, the cache ran first and could serve cached rows to requests that carried no token. The per-user cache key also now sees the verified user name; before it saw an empty one for `jwt.default` callers.

### Request settings (v2.8.0)

- With [`pg.request_settings`](configuring-prest.md#request-settings-in-sql) on, the cache key includes a SHA-256 of the settings that SQL sees: method, path, non-credential headers, and verified JWT claims, minus the request-ID header. Row-level-security-filtered responses are never served from one tenant's cache entry to another ([#1166](https://github.com/prest/prest/pull/1166)). The key is unchanged when the setting is off.
- In v2.8.0 and v2.8.1, a cache file name longer than 255 bytes used a SHA-256 of the slug. From v2.8.2 there is one file, so this rule no longer applies.

### Configuration for specific endpoint _("advanced")_

Activating the caching system all endpoints in your api will have the caching system active, following the defined default configuration.

You can customize the configuration made for one (or more) specific endpoints, for example:

* `/prest/public/my-table` I want more caching time
* `/prest/public/my-table-uncached` I don't want caching, _I need the data that is in the database in "real time_

For this configuration, you must use the TOML's `[[cache.endpoints]]` node (because it is an array it is not possible to configure it via an environment variable).

### Environment vars

| var                       | default          | description                                    |
| ------------------------- | ---------------- | ---------------------------------------------- |
| PREST\_CACHE\_ENABLED     | false            | embedded cache system                          |
| PREST\_CACHE\_TIME        | 10               | TTL in minute (time to live)                   |
| PREST\_CACHE\_STORAGEPATH | ./               | path where the cache file will be created      |
| PREST\_CACHE\_SUFIXFILE   | .cache.prestd.db | suffix of the name of the file that is created |
| PREST\_CACHE\_MAXENTRIES  | 10000            | most live entries in the cache file (v2.8.2+)  |
| PREST\_CACHE\_MAXBYTES    | 67108864         | most bytes of live entries, 64 MiB (v2.8.2+)   |

### TOML

Optionally the pREST can be configured by TOML file.

You can follow this sample and create your own `prest.toml` file and put this on the same folder that you run `prestd` command.

```toml
[cache]
enabled = true
time = 10
storagepath = "./"
sufixfile = ".cache.prestd.db"
maxentries = 10000
maxbytes = 67108864

    [[cache.endpoints]]
    endpoint = "/prest/public/test"
    time = 5

    # this endpoint will have no caching system
    [[cache.endpoints]]
    enabled = false
    endpoint = "/prest/public/test-disable"
```
