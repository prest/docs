# Development Guide

_**prestd**_ is written in the [go language](https://golang.org) and we use the best practices recommended by the language itself to simplify its contribution. If you are not familiar with the language, read the [Effective Go](https://golang.org/doc/effective\_go).

### Development usage

As mentioned before prest is written in **go**, as it is in the document topic of using prest in development mode it is important to know the go language path structure, if you don't know it read the page [How to Write Go Code (with GOPATH)](https://golang.org/doc/gopath\_code).

> Assuming you do not have the [repository cloned](https://github.com/prest/prest) locally, we are assuming you are reading this page for the first time

Download all of pREST's dependencies

```sh
git clone git@github.com:prest/prest.git && cd prest
go mod download
```

We recommend using `go run` for development environment, remember that it is necessary environment variables for _p_**REST** to connect to PostgreSQL - we will explain in the next steps how to do it

```sh
go run cmd/prestd/main.go
```

Building a **local version** (we will not use flags for production environment)

```sh
go build -o prestd cmd/prestd/main.go
```

Executing the `prestd` after generating binary or using `go run`

```sh
PREST_PG_USER=postgres PREST_PG_PASS=postgres PREST_PG_DATABASE=prest PREST_PG_PORT=5432 PREST_HTTP_PORT=3010 ./prestd
```

> to use `go run` replace `./prestd` with `go run`

or use `'prest.toml'` file as a preset configuration, insert a user to see the changes

### Dev Container

A [devcontainer](https://code.visualstudio.com/docs/remote/containers) is used by the VS Code Remote Containers extension and works by creating a Docker container to do your development in.

> Usually preparing the development environment is not a simple job, especially when we are talking about software that depends on other software for its operation, **this is where** [**devcontainer**](https://code.visualstudio.com/docs/remote/containers) **come in**.

As the development environment is within Docker, you supply the [`Dockerfile`](https://docs.docker.com/engine/reference/builder/) and VS Code will take care of building the image and starting the container for you. Then since you control the `Dockerfile` you can have it install any software you need for your project, set the right version of Node, install global packages, etc.

This is just a plain old `Dockerfile`, you can run it without VS Code using the standard Docker tools and mount a volume in, but the power comes when you combine it with the [`devcontainers.json`](https://code.visualstudio.com/docs/remote/devcontainerjson-reference) file, which gives VS Code instructions on how to configure itself.

Using golang + prettier? Tell the devcontainer to install those extensions so the user has them already installed. Want some VS Code settings enabled by default, specify them so users don’t have to know about it.

#### GitHub Codespaces

A codespace is a development environment that's hosted in the cloud. You can customize your project for Codespaces by committing configuration files to your repository (often known as Configuration-as-Code), which creates a repeatable codespace configuration for all users of your project.

Codespaces run on a variety of VM-based compute options hosted by GitHub.com, which you can configure from 2 core machines up to 32 core machines. You can connect to your codespaces from the browser or locally using Visual Studio Code.

![GitHub codespaces diagram](https://docs.github.com/assets/cb-49622/images/help/codespaces/codespaces-diagram.png)

**How to use the prestd in Codespaces**

1. Access the address to create prestd codespace [here](https://github.com/prest/prest/codespaces)
2. Select the **branch** (we recommend using `main`) and click **create codespace**&#x20;
3. wait for the setup... it may take a few minutes&#x20;

**Done** (_#congrats_), you have a development environment for `prestd` with **PostgreSQL** (configured and integrated with `prestd`), vscode plugins (for golang), database viewer, etc.

**Database viewer:**

### Next step in development

If you have come this far I assume that your development environment is working, right?

> if not, go back to the previous topics

To get the environment working with _"all the right stuff"_ we recommend setting up (and activating) the API authentication system. To do this, follow the steps below:

> we are writing the example using go code (not binario or docker, if you want to run the commands via docker see here)

```sh
# Run data migration to create user structure for access (JWT)
go run cmd/prestd/main.go migrate up auth

# Create user and password for API access (via JWT)
## user: prest
## pass: prest
# v2 defaults auth.encrypt to bcrypt — hash with htpasswd (apache2-utils / httpd)
HASH=$(htpasswd -nbBC 10 x prest | cut -d: -f2)
psql -d prest -U prest -h localhost -c "INSERT INTO prest_users (name, username, password) VALUES ('pREST Full Name', 'prest', '$HASH')"
# Check if the user was created successfully (by doing a select on the table)
psql -d prest -U prest -h localhost -c "select * from prest_users"
```

**Now the fun begins:**

```sh
# Run prestd server
go run cmd/prestd/main.go
# Generate JWT Token with user and password created
curl -i -X POST http://127.0.0.1:3000/auth -H "Content-Type: application/json" -d '{"username": "prest", "password": "prest"}'
# Access endpoint using JWT Token
# (prest_users itself is reserved and returns 401 from v2.5.2 — query one of your tables)
curl -i -X GET "http://127.0.0.1:3000/prest/public/{TABLE}?_page_size=5" -H "Accept: application/json" -H "Authorization: Bearer {TOKEN}"
```

Or you can run the following steps easy with postman tools:

**Samples to getting started with API calls**

**Description**

First api calls and test automation sample.

**Usage**

Import on Postman and execute the following steps:

* Bearer Authentication
* List Databases

This is the manual process to see how things is going.

So, we have the automated way:

```sh
npm i --location=global newman
```

After the installation run the following command:

```sh
newman run samples/prest_first_look.postman_collection.json
```

That's it, you have a way to validate the project running locally, and to test on the environments you need to edit and go forward with your own version of this sample.

### Integration tests

The full integration suite runs inside Docker — no local Postgres setup required ([#973](https://github.com/prest/prest/pull/973)):

```sh
make test-unit
make test-integration
```

Or directly with Docker Compose:

```sh
docker compose -f docker-compose-test.yml up -d --wait postgres postgres-b db-init prestd prestd-multicluster prestd-auth
docker compose -f docker-compose-test.yml run --rm --no-deps tests
docker compose -f docker-compose-test.yml down -v --remove-orphans
```

Compose starts `postgres`, `postgres-b`, a one-shot `db-init` job (`testdata/db-init.sh`), three **prestd** services (`prestd`, `prestd-multicluster`, `prestd-auth`), then runs `go test ./integration/...` in the `tests` container. Standard HTTP integration tests call those servers via `PREST_TEST_URL`, `PREST_MULTICLUSTER_TEST_URL`, and `PREST_AUTH_TEST_URL`.

Running `go test ./integration/...` outside compose skips network tests when those URLs are unset.

Multi-cluster tests require a second Postgres service (`PREST_PG_HOST_B`) — see [`integration/postgres/controllers/multicluster_test.go`](https://github.com/prest/prest/blob/main/integration/postgres/controllers/multicluster_test.go).

### Execute unit tests locally (integration/e2e)

pREST's unit tests depend on a working Postgres database for SQL query execution, to simplify the preparation of the local environment we use docker (and docker-compose) to upload the environment with Postgres.

For tests that do not need a real PostgreSQL connection, use the [mock adapter](mock-adapter.md) to queue scanner responses and exercise adapter-backed code paths in memory.

**all tests:**

```sh
docker-compose -f testdata/docker-compose.yml up --abort-on-container-exit
```

**package-specific testing:** _in the example below the `config` package will be tested_

```sh
docker-compose -f testdata/docker-compose.yml run --rm prest-test sh ./testdata/runtest.sh ./config
```

**specific function test:** _in the example below will run the test `TestGetDefaultPrestConf` from the `config` package, don't forget to call the `TestMain` function before your function_

```sh
docker-compose -f testdata/docker-compose.yml run prest-test sh ./testdata/runtest.sh ./config -run TestMain,TestGetDefaultPrestConf
```

### Upgrading dependencies

From v2.6.0 ([#1119](https://github.com/prest/prest/pull/1119)), `make deps-upgrade` upgrades the Go modules and the Studio dependencies, then rebuilds the Studio bundle and `prestd`:

```sh
make deps-upgrade
```

- `deps-upgrade-go` runs `go get -u ./...` and `go mod tidy`, and runs `go mod vendor` when a `vendor/` directory exists.
- `deps-upgrade-studio` runs `corepack enable` in `studio/`, then `pnpm update`. Studio dependencies stay within their `package.json` ranges.
- `STUDIO_UPDATE_FLAGS=--latest` also takes major versions of the Studio dependencies, for example `make deps-upgrade STUDIO_UPDATE_FLAGS=--latest`.

### Package moves in v2.8.2

If your Go code imports pREST, check its imports after you move to v2.8.2. Some
types left `adapters/` for their own packages. `adapters/` now holds only interfaces,
and the moved types have no aliases left behind:

| v2.8.1 | v2.8.2 |
| ------ | ------ |
| `adapters.ErrRelationNotFound`, `ErrUnavailable`, `IsUnavailable` | `dberr.*` |
| `adapters.BoundValues`, `HasDefaults`, `DefaultValue` | `batchvalues.*` |
| `adapters.GroupByFromRequest` | `requestquery.GroupByFromRequest` |
| `adapters.JoinFromRequest`, `ErrInvalidJoinTarget` | `requestquery.*` |
| `adapters.RequestColumns`, `JoinTarget` | `requestcolumns.RequestColumns`, `requestcolumns.JoinTarget` |
| `adapters.StoredQuery`, `ImportReport` | `querystore.*` |
| `adapters.ScriptSource` | `scriptsource.ScriptSource` |
| `adapters.SimpleRegistry`, `NewRegistry`, `ErrAdapterNotFound` | `registry.*` |
| `adapters/scanner.PrestScanner` | `scanner.PrestScanner` |
| `adapters/access.TableAllowed`, `FieldsFor`, `ScriptAllowed`, `ReservedTable`, `ErrReservedTable` | `access.*` |

Interface names and method names did not change. Methods of three ports now name a
moved type in their signature, so an adapter outside the repository must change its
code, not only its imports:

* `RequestColumnsLister.RequestColumns` returns `requestcolumns.RequestColumns`
  ([`adapters/request_columns.go:15`](https://github.com/prest/prest/blob/v2.8.2/adapters/request_columns.go#L15)).
* `QueryRegistry` methods `ListQueries`, `GetQuery`, `UpsertQuery` and
  `ImportFromFilesystem` use `querystore.StoredQuery` and `querystore.ImportReport`
  ([`adapters/query_registry.go:11-15`](https://github.com/prest/prest/blob/v2.8.2/adapters/query_registry.go#L11-L15)).
* `ScriptRunner.ResolveScript` returns `scriptsource.ScriptSource`
  ([`adapters/scripts.go:11`](https://github.com/prest/prest/blob/v2.8.2/adapters/scripts.go#L11)).

Rebuild your code against v2.8.2 and fix each import and signature the compiler reports.

Large integers: from v2.8.2, a Go value of more than 2^53 scanned into a typed integer field keeps its exact value ([#1157](https://github.com/prest/prest/pull/1157)). Scanning into `map[string]interface{}` still decodes numbers as `float64`, so precision can still be lost there. JSON responses were already exact in v2.8.1 and are unchanged.

### Version - Patterns

_**prestd**_ has the `main` branch as a tip branch and has version branches such as `v1.1` and `v2`. `v1.1` is a release branch and we will tag `v1.1.0` for binary download. If `v1.1.0` has bugs, we will accept pull requests on the `v1.1` branch and publish a `v1.1.1` tag, after bringing the bug fix also to the main branch.

[v2.8.2](../releases/v2.8.2.md), a security release, is the latest v2 release. RC tags (e.g. `v2.0.0-rc6`) were published during the release candidate phase. See the [Releases](../releases/README.md) page for the changelog.

Since the `main` branch is a tip version, if you wish to use pREST in production, download the latest stable release tag — [v2.8.2](https://github.com/prest/prest/releases/tag/v2.8.2) for v2, or [v1.5.5](https://github.com/prest/prest/releases/tag/v1.5.5) for v1. All the branches will be protected via GitHub, all the PRs to every branch must be reviewed by two maintainers and must pass the automatic tests.
