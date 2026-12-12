# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Quarkus agent workflow rules (Dev MCP tools, skills, testing via `quarkus_callTool`) live in AGENTS.md and are imported here:

@AGENTS.md

## Project overview

Monorepo: a Quarkus 4 REST/WebSocket backend (`src/main/java`) and a React 19 + MantleUI (PrimeReact fork, `@mantle-ui/*`) SPA (`src/main/webui`), joined by Quarkus Quinoa. One `./mvnw quarkus:dev` runs both.

## Commands

```bash
./mvnw quarkus:dev                      # backend + Vite dev server (Quinoa) + embedded Postgres; http://localhost:8080
./mvnw clean package                    # JVM build -> java -jar target/quarkus-app/quarkus-run.jar
./mvnw clean package -Dquarkus.package.type=uber-jar
./mvnw -Pdocker                         # JVM docker image (src/main/docker/Dockerfile.jvm)
./mvnw package -Dnative                 # native build in a container (what CI runs, JDK 21)
./mvnw test -Dtest=SomeTest             # single test (there are currently no Java tests under src/test/java)
```

Frontend (from `src/main/webui`; normally Quinoa runs these for you):

```bash
npm run dev       # codegen, then vite
npm run codegen   # waits for openapi.yaml, runs orval, then prettier
npm run format    # prettier on src/**/*.ts(x)
```

Quinoa installs its own Node (24.10.0) into `.quinoa/`, so a global Node is not required.

## Architecture

### OpenAPI → TypeScript codegen loop (the key cross-cutting flow)
1. JAX-RS resources plus `@Schema`/`@Operation` annotations produce the OpenAPI document.
2. At build time `quarkus.smallrye-openapi.store-schema-directory=src/main/webui/` writes `openapi.json`/`openapi.yaml` into the webui folder.
3. `npm run codegen` (part of `dev` and `build`) runs Orval (`orval.config.ts`) to produce:
   - `src/service/CarService.ts`: TanStack Query hooks over axios, routed through `src/service/AxiosMutator.ts` (base URL from `VITE_REACT_APP_API_SERVER`).
   - `src/service/CarService.zod.ts`: Zod schemas (with coercion) used for form validation.

**Never hand-edit `openapi.*`, `CarService.ts` or `CarService.zod.ts`.** Change the Java resource/entity annotations and let dev mode regenerate them. All four files are committed, so expect them in diffs after backend changes.

### Backend (`com.melloware.quarkus`)
- `panache/`: `Car` is a public-field `PanacheEntity` (active record) with Bean Validation and `@Schema` annotations. `CarResource` (`/entity/cars`) does the CRUD.
- `support/QueryRequest` / `QueryResponse`: the lazy-datatable protocol. The UI sends the whole DataTable state (first/rows/multi-sort/filter constraints) as a JSON string in the `request` query param. `QueryRequest` turns it into a Panache `Sort`, a JPQL where-clause and parameters. New filterable columns must be supported here as well as in the UI `menuFilters`.
- `socket/`: `PushWebSocket` (`/push`, websockets-next, virtual threads) answers the client's text `ping` heartbeat with `pong`. `SocketResource` (`/socket/notify`, `/socket/refresh`) broadcasts `SocketMessage`s to every `OpenConnections` client. The UI reacts to `REFRESH_DATA` by invalidating the `['list-cars']` query.
- Errors are RFC 7807 problem JSON via `quarkus-http-problem` (config prefix `quarkus.http-problem.*`). Bean Validation failures return **422**, not 400.
- Lombok: `@JBossLog` with the field name `LOG` (see `lombok.config`). Use `LOG.infof(...)`.

### Database
- `quarkus.devservices.enabled=false`. Dev and test use **embedded Postgres** (`quarkus-embedded-postgresql`, zonky binaries), so Docker is NOT needed even though the Quarkus agent warns about it.
- The schema and the 500 seed rows come from Liquibase (`src/main/resources/db/changeLog.xml` → `changes/*.xml`), run at startup. Add schema changes as new numbered changeset files and never edit applied ones. A `relation "databasechangeloglock" does not exist` log line on startup is normal.

### Frontend (`src/main/webui/src`)
- `index.tsx` sets up the QueryClient and router. `App.tsx` holds the layout shell and locale (`primelocale`). `CrudPage.tsx` is the whole CRUD UI: a lazy DataTable, a TanStack Form edit dialog validated with the generated Zod schemas, and a WebSocket subscription.
- Styles: `assets/layout/layout.scss` loads the layout partials inside `@layer primereact` through `meta.load-css()`. Partials use `@use "../variables" as *` (no `@import`, which Dart Sass has deprecated).

### Config notes
- `quarkus-maven-plugin` passes `--enable-native-access=ALL-UNNAMED` (Brotli4j native lib for `br` compression). The runner jar gets the same through a manifest attribute in `application.properties`.
- Static assets under `/static/` are served with immutable cache headers. Everything else is `no-cache`.
