# Buggregator Helm Chart

Deploys [Buggregator](https://buggregator.dev) on Kubernetes: one Go binary with an embedded SQLite database, web UI and WebSocket server. It receives Sentry, Ray, VarDumper, Monolog, SMTP, Inspector, profiler (XHProf) and HTTP dump events.

## Prerequisites

- Kubernetes 1.23+
- Helm 3.8+ (OCI registries); 3.14+ for `--reset-then-reuse-values` on upgrade
- A default StorageClass, or `storage.storageClassName`

## Install

```bash
helm install buggregator oci://ghcr.io/buggregator/helm-chart/buggregator
```

Open the web UI:

```bash
kubectl port-forward svc/buggregator 8000:8000
```

Then go to http://localhost:8000.

A specific chart version: add `--version 3.13.0`. A specific server image: `--set image.tag=2.24.0` (default: the chart's `appVersion`).

## Upgrade

```bash
helm upgrade buggregator oci://ghcr.io/buggregator/helm-chart/buggregator --reset-then-reuse-values
```

The pod is replaced with the `Recreate` strategy: the old pod stops before the new one starts, because both would open the same SQLite file. Expect a few seconds of downtime.

**From chart 2.x: file ownership.** Chart 2.x ran as root, this one runs as user 65532. Most volume plugins hand the volume to the pod's group (`fsGroup`) on mount, so nothing is needed. Where the plugin ignores `fsGroup` (hostPath, local-path, many NFS setups) the server cannot write the old database and restarts with «attempt to write a readonly database». Add `--set volumePermissions.enabled=true` on that upgrade: an init container gives `/data` to user 65532 once. It runs as root, so clusters with the "restricted" Pod Security level reject it.

**From chart 2.x installed with Helm 4.** Chart 2.x used the RollingUpdate strategy, and Helm 4's server-side apply cannot remove its leftover settings, so the first upgrade fails with `spec.strategy.rollingUpdate: Forbidden`. Run that first upgrade once with `--server-side=false`. Releases installed with Helm 3 upgrade as is.

**Keep your values with `--reset-then-reuse-values`** (Helm 3.14+). It takes this chart's defaults plus the values you set yourself. `--reuse-values` (the command the server's update notice shows) also works, but keeps the old chart's defaults: from 2.x that means data in memory (`:memory:`), running as root, none of the new settings. Switch with `--reset-then-reuse-values` once.

**From chart 2.x.** If you had set `database.dsn: ":memory:"`, `attachmentStorage.mode: memory` or a `supportedEvents` list (the old one had no `xdebug-trace`), clear them on that upgrade to take the new defaults (check with `helm get values buggregator`):

```bash
helm upgrade buggregator oci://ghcr.io/buggregator/helm-chart/buggregator --reset-then-reuse-values \
  --set database.dsn= --set attachmentStorage.mode= --set supportedEvents=
```

Events stored in memory by the 2.x release are not carried over.

## Data

By default a PersistentVolumeClaim (`storage.size`, 5Gi) is mounted at `/data`:

- the database: `/data/buggregator.db`
- attachments (SMTP attachments, HTTP dump files): `/data/storage`

With `storage.enabled=false` everything is kept in memory and lost on every restart.

Buggregator runs as **one replica**: SQLite has a single writer and the volume is ReadWriteOnce. Any other `replicaCount` fails to render.

Old events can be deleted automatically: `retention.maxAge` (e.g. `7d`) and `retention.maxEvents`. Pinned events are kept.

## Projects, webhooks and other file settings

What has no value in this chart goes into `config`: its contents become `buggregator.yaml` (a ConfigMap passed with `--config`). Environment variables set by the chart take precedence over the file.

```yaml
config:
  projects:
    - key: shop
      name: Shop backend
  webhooks:
    - event: sentry
      url: https://hooks.example.com/buggregator
```

Any other server variable: `extraEnv` (list of `{name, value}` or `valueFrom`) and `envFrom`.

## Security

The pod runs as user 65532 (non-root) with a read-only root filesystem, all capabilities dropped and the RuntimeDefault seccomp profile. `fsGroup` makes the volume writable for that user, including files written by older releases that ran as root. `/tmp` is an `emptyDir`: the VarDumper parser is unpacked and run from there.

## Authentication (SSO)

```bash
helm install buggregator oci://ghcr.io/buggregator/helm-chart/buggregator \
  --set auth.enabled=true \
  --set auth.provider=auth0 \
  --set auth.providerUrl=https://your-tenant.auth0.com \
  --set auth.clientId=YOUR_CLIENT_ID \
  --set auth.clientSecret=YOUR_CLIENT_SECRET \
  --set auth.callbackUrl=https://buggregator.example.com/auth/sso/callback
```

Providers: `auth0`, `google`, `github`, `keycloak`, `gitlab`, `oidc`.

Limit who may sign in, else every account the provider accepts gets in (with `google` and an External app: any Google account). Set this when the server is reachable from outside:

```bash
  --set 'auth.allowedEmails={me@gmail.com,qa@gmail.com}' \
  --set 'auth.allowedDomains={mycompany.com}'
```

The provider must confirm the email. For `google` a domain is the Workspace (`hd`) domain; for other providers, the domain of the email. Every request re-checks the lists, so narrowing them also signs out sessions that no longer match. Needs server 2.14.0 or later.

The audit log (sign-ins, logouts, clears, deletes, settings changes) is open to every signed-in user, with every user's email and IP. Limit it to admins with `--set 'auth.adminEmails={me@mycompany.com}'`. Behind the Ingress the IP shown is the proxy's. Needs server 2.14.0 or later.

The session signing key (`auth.jwtSecret`) is generated on install and kept across upgrades, so users stay signed in. Set it yourself, or keep all three values in your own secret with `auth.existingSecret` (keys `client-id`, `client-secret`, `jwt-secret`).

The key is kept by reading the release's secret from the cluster (`lookup`). Tools that only render templates (Argo CD, Flux with `helm template`) cannot read it and would make a new key on every sync: there set `auth.jwtSecret` or `auth.existingSecret`.

A full example with SSO, Ingress with TLS and metrics: [`values-sso.yaml`](values-sso.yaml).

## AI agents (MCP)

Server 2.24.0 and later serves MCP at `/mcp` of the main port, on by default. An agent connects to the web UI address plus `/mcp`, through the Ingress too:

```bash
claude mcp add --transport http buggregator https://buggregator.example.com/mcp
```

Whoever can open the UI can connect an agent, and an agent can read and delete events. Ask for a token with `mcp.authToken`, or `mcp.existingSecret` (key `mcp-auth-token`); turn MCP off with `mcp.enabled=false`. With SSO on, `/mcp` stays closed until a token is set.

`mcp.enabled=true` also opens the socket or the port of `mcp.transport`, the only ways in on servers before 2.24.0. Values that already say `true` or `false` keep their meaning. `--reuse-values` from an older chart carries its old default `false`, so MCP stays off; `--reset-then-reuse-values` takes the new default.

## Connecting your application

Inside the cluster (release `buggregator`, namespace `default`):

| What | Address |
|---|---|
| Sentry DSN | `http://sentry@buggregator.default.svc:8000/1` |
| Ray | host `buggregator.default.svc`, port `8000` |
| SMTP | `buggregator.default.svc:1025` |
| VarDumper | `tcp://buggregator.default.svc:9912` |
| Monolog (socket handler) | `buggregator.default.svc:9913` |
| HTTP dumps, Inspector, profiler | `http://buggregator.default.svc:8000` |
| OpenTelemetry, OTLP/gRPC | `http://buggregator.default.svc:4317` |
| OpenTelemetry, OTLP/HTTP | `http://buggregator.default.svc:4318` |
| HTTP proxy | `http://buggregator.default.svc:8080` |
| MQTT | `buggregator.default.svc:1883` |
| Xdebug (with `xdebug.enabled`) | `buggregator.default.svc:9003` |

The OpenTelemetry ports need server 2.23.0 or later. Turn one off with `otlp.grpc=false` or `otlp.http=false`. For an SDK that speaks gRPC:

```yaml
env:
  - name: OTEL_EXPORTER_OTLP_ENDPOINT
    value: http://buggregator.default.svc:4317
  - name: OTEL_EXPORTER_OTLP_PROTOCOL
    value: grpc
```

The MQTT port needs server 2.25.0 or later. Buggregator is the broker there, next to any broker you already run: each has its own Service address. Turn it off with `mqtt.enabled=false`, move the Service port with `service.mqttPort`. To see the traffic of your own broker, point the apps at Buggregator and pass it on; to ask apps for a login when Buggregator is the broker, set one:

```yaml
extraEnv:
  # your own broker behind Buggregator
  - name: MQTT_UPSTREAM
    value: mosquitto.default.svc:1883
  # or, without MQTT_UPSTREAM, a login for the built-in broker
  # - name: MQTT_USERNAME
  #   value: app
  # - name: MQTT_PASSWORD
  #   valueFrom: {secretKeyRef: {name: buggregator-mqtt, key: password}}
```

An Ingress carries only HTTP (port 8000, which takes OTLP/HTTP too). SMTP, VarDumper, Monolog, Xdebug and OTLP/gRPC need their own ports: `tcpService.enabled=true` adds a second Service (`LoadBalancer` by default) with just those ports, so the web UI can stay behind the Ingress.

These ports have no authentication, and on most clouds a `LoadBalancer` gets a public IP. Limit who can connect, or use your cloud's internal load balancer annotation:

```yaml
tcpService:
  enabled: true
  extraSpec:
    loadBalancerSourceRanges: ["203.0.113.0/24"]
```

The HTTP proxy (8080) is left out of this Service: it forwards any request, HTTPS included, so on a public IP anyone could send traffic through your cluster. Add it with `tcpService.proxy=true` only behind such a limit.

MQTT (1883) is left out too: without a login anyone who reaches the port can read and publish messages, and another broker may already hold 1883 on the same load balancer address. Add it with `tcpService.mqtt=true`. With `service.type=LoadBalancer` the main Service exposes MQTT too: set `mqtt.enabled=false` or a login, or move it with `service.mqttPort`.

Behind ingress-nginx, raise the timeouts for the UI's WebSocket (`/connection/websocket`), closed after 60 s by default:

```yaml
ingress:
  annotations:
    nginx.ingress.kubernetes.io/proxy-read-timeout: "3600"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "3600"
```

## Values

| Parameter | Description | Default |
|---|---|---|
| `image.repository` | Server image | `ghcr.io/buggregator/server` |
| `image.tag` | Image tag | chart `appVersion` |
| `database.dsn` | SQLite DSN | `/data/buggregator.db` with storage, else `:memory:` |
| `attachmentStorage.mode` | `filesystem` or `memory` | `filesystem` with storage, else `memory` |
| `attachmentStorage.path` | Attachments directory | `/data/storage` |
| `storage.enabled` | PVC at `/data` | `true` |
| `storage.size` | PVC size | `5Gi` |
| `storage.storageClassName` | Storage class | `""` (cluster default) |
| `storage.keepOnUninstall` | Keep the PVC on `helm uninstall` | `true` |
| `database.maxOpenConns` | SQLite connection pool size | server default |
| `retention.maxAge` | Delete events older than this (`24h`, `7d`) | keep |
| `retention.maxEvents` | Keep at most this many events | no cap |
| `config` | Contents of `buggregator.yaml` (projects, webhooks, mocks…) | `{}` |
| `extraEnv`, `envFrom` | More environment for the container | `[]` |
| `cors.origins` | Allowed CORS origins (`*` covers event ingestion only; the UI API also takes origins listed by name) | `*` |
| `allowedHosts` | Extra host names a browser may open the UI by (`ALLOWED_HOSTS`; list or comma-separated string; use this, not `extraEnv`); the Ingress hosts are added automatically, `["*"]` turns the check off | `[]` |
| `supportedEvents` | Enabled event types (comma-separated) | all |
| `ui.defaultLimit`, `ui.maxLimit`, `ui.defaultWindow` | Event list limits | server defaults |
| `sentry.sourceFetch` | Fetch JS sources for stack frames: `private`, `any`, `off` | `private` |
| `otlp.grpc`, `otlp.http` | OpenTelemetry ports: OTLP/gRPC (4317), OTLP/HTTP (4318). Server 2.23.0+ | `true`, `true` |
| `mqtt.enabled` | MQTT port (1883). Server 2.25.0+ | `true` |
| `update.checkEnabled`, `update.checkInterval` | New-version notice | on, `12h` |
| `update.selfUpdate` | Update from the UI: `auto`, `on`, `off`. In Kubernetes `auto` shows the `helm upgrade` command | `auto` |
| `xdebug.enabled` | Xdebug proxy on port 9003 | `false` |
| `xdebug.ideAddr`, `xdebug.mode`, `xdebug.idleTimeout`, `xdebug.allowEval`, `xdebug.allowControl`, `xdebug.pauseOnFirstLine` | Xdebug proxy settings | server defaults |
| `xdebugTrace.maxUpload`, `xdebugTrace.maxSize`, `xdebugTrace.keep` | Uploaded Xdebug traces | `100MB`, `256MB`, `20` |
| `auth.enabled` | SSO | `false` |
| `auth.provider` | `auth0`, `google`, `github`, `keycloak`, `gitlab`, `oidc` | `oidc` |
| `auth.providerUrl`, `auth.clientId`, `auth.clientSecret`, `auth.callbackUrl`, `auth.scopes` | SSO settings | |
| `auth.allowedEmails`, `auth.allowedDomains` | Who may sign in: lists of emails / domains (google: Workspace domain). Both empty = any account the provider signs in. Server 2.14.0+ | `[]` |
| `auth.adminEmails` | Who may read the audit log. Empty = every signed-in user. Server 2.14.0+ | `[]` |
| `auth.jwtSecret` | Session signing key | generated once, kept |
| `auth.existingSecret` | Secret with `client-id`, `client-secret`, `jwt-secret` | `""` |
| `mcp.enabled` | MCP for AI agents. Not set: the server decides, 2.24.0+ serves it at `/mcp` of the main port. `false`: no MCP. `true`: also the socket or port of `mcp.transport` (see AI agents) | not set |
| `mcp.transport`, `mcp.socketPath`, `mcp.addr` | With `mcp.enabled=true`: `socket` or `http`, and where it listens | `socket`, `/tmp/buggregator-mcp.sock`, `:8001` |
| `mcp.authToken` | Token an agent must send, for `/mcp` and the `http` transport | `""` |
| `mcp.existingSecret`, `mcp.existingSecretKey` | Take the MCP token from a secret | `""`, `mcp-auth-token` |
| `metrics.enabled` | Prometheus `/metrics` (no auth: on the main port it is public through the Ingress; set `metrics.addr` to keep it off the UI port) | `false` |
| `metrics.addr` | Separate metrics address (e.g. `:9090`); empty = main port | `""` |
| `metrics.serviceMonitor.enabled` | Prometheus Operator ServiceMonitor | `false` |
| `service.type` | Service type | `ClusterIP` |
| `service.httpPort`, `smtpPort`, `varDumperPort`, `monologPort`, `proxyPort`, `xdebugPort`, `otlpGrpcPort`, `otlpHttpPort`, `mqttPort` | Service ports | `8000`, `1025`, `9912`, `9913`, `8080`, `9003`, `4317`, `4318`, `1883` |
| `service.annotations` | Service annotations | `{}` |
| `tcpService.enabled`, `type`, `proxy`, `mqtt`, `annotations`, `extraSpec` | Second Service for the TCP ports (no auth: limit access); `proxy` adds the HTTP proxy, `mqtt` adds MQTT | off, `LoadBalancer`, `false`, `false` |
| `ingress.*` | Ingress for the web UI | off |
| `podSecurityContext`, `securityContext` | Non-root, read-only root filesystem (see Security) | set |
| `volumePermissions.enabled` | Root init container that gives `/data` to the pod's user (upgrades from 2.x where fsGroup is ignored) | `false` |
| `resources` | Requests 50m CPU, 128Mi memory; no limits | |
| `nodeSelector`, `tolerations`, `affinity` | Scheduling | empty |

See [`values.yaml`](values.yaml) for every option.

## Uninstall

```bash
helm uninstall buggregator
```

The data PVC stays (`storage.keepOnUninstall: true`, the default): installing again with the same release name and namespace picks up the old events. To delete the data too:

```bash
kubectl delete pvc buggregator-data
```

(the name is `<release>-buggregator-data`, or `<release>-data` when the release name contains `buggregator`; `kubectl get pvc` lists it). With `storage.keepOnUninstall=false` the PVC is deleted with the release.

## Releases

A tag `vX.Y.Z` equal to `version` in `Chart.yaml` publishes `oci://ghcr.io/buggregator/helm-chart/buggregator:X.Y.Z` and a GitHub release with the packaged chart.
