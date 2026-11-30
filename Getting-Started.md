> **Upgrading?** [UPGRADING.md](https://github.com/neuroglia-io/cloud-streams/blob/main/UPGRADING.md) tells what each major release changes, and how to upgrade, e.g. from 0.x to 1.0.

The easiest way to start the solution is using Docker Compose.

To do this, clone the repository:

```shell
git clone https://github.com/neuroglia-io/cloud-streams.git
```

Navigate to the resulting `/cloud-streams/` directory, then run the following command:

```shell
docker compose -f "deployments/docker-compose/docker-compose.yml" up --build
```

This development stack authenticates nothing, and runs KurrentDB without TLS. To run it secured, add the secure overlay:
- KurrentDB runs over TLS, with certificates generated on first start, and requires credentials.
- Users sign in to the dashboard through Keycloak, at `http://localhost:8180`, as the `demo` user.
- Publishers must send an `X-Api-Key` header.

The overlay reads its secrets from the environment, and never stores them in the repository:

```shell
export KURRENTDB_ADMIN_PASSWORD=... KEYCLOAK_ADMIN_PASSWORD=... CLOUDSTREAMS_DEMO_PASSWORD=... CLOUDSTREAMS_INGESTION_API_KEY=...
docker compose -f "deployments/docker-compose/docker-compose.yml" -f "deployments/docker-compose/docker-compose.secure.yml" up --build
```

Now that everything is up and running, you can start publishing cloud events using POST requests on the gateway's ingestion endpoint, at `http://localhost:8080/api/events/pub`:

```shell
curl -X 'POST' \
  'http://localhost:8080/api/events/pub' \
  -H 'accept: */*' \
  -H 'Content-Type: application/cloudevents+json' \
  -d '{
  "id": "1234567890",
  "specversion": "1.0",
  "source": "https://foo.bar.com",
  "type": "bar.foo",
  "subject": "foobar",
  "dataschema": "string",
  "data": {
    "foo": "bar"
  }
}'
```

You can start consuming cloud events by creating a new subscription, which can be done via [Dashboard](http://localhost:8080/subscriptions), or by executing a simple POST request:

```shell
curl -X 'POST' \
  'http://localhost:8080/api/resources/v1/namespaces/default/subscriptions?dryRun=false' \
  -H 'accept: text/plain' \
  -H 'Content-Type: text/json' \
  -d '{
  "metadata": {
    "name": "my-subscription"
  },
  "spec": {
    "subscriber": {
      "endpoint": "https://webhook.site/00000000-0000-0000-0000-000000000000"
    },
	"stream":{
	  "offset": 0
	}
  }
}'
``` 

The preceding sample creates a new subscription to all events (no partition has been defined and no filter has been set). Because the stream offset is '0', it will start receiving all events ever published, even the ones published before the creation of the subscription. 

Note that, by default, subscriptions will only process cloud events published **after** their creation.

*For more information on subscriptions, see [Subscriptions](Subscriptions).*

<hr>

The `Dashboard UI` is served by the `gateway` and is reachable at [http://localhost:8080](http://localhost:8080/).

The `Swagger UI`, also served by the `gateway`, is reachable at [http://localhost:8080/api/doc](http://localhost:8080/api/doc).

## Kubernetes

A Helm chart, published with every release, deploys gateways and brokers. KurrentDB and Redis are not part of it: point it at existing ones.

```shell
helm install cloud-streams oci://ghcr.io/neuroglia-io/charts/cloud-streams --version <release> \
  --set kurrentdb.connectionString='kurrentdb://kurrentdb:2113?tls=false' \
  --set redis.connectionString='redis:6379'
```

- **Kubernetes mode:** with `resources.store=kubernetes`, resources are Kubernetes custom resources, and an operator deploys gateways and brokers from them (see [Kubernetes-native mode](Kubernetes)). The settings below describe the default, Redis mode.
- **Defaults:** 2 replicas of each, non-root containers listening on 8080, pod disruption budgets, and probes on `/healthz/live` and `/healthz`.
- **Namespaces:** by default, one gateway and one broker serve the `default` namespace. `gateways` and `brokers` list instead the gateways and brokers to deploy, each with its `name` and `namespace`, and any setting of `gateway` or `broker` to override, e.g. `gateways: [ { name: orders, namespace: tenant-a, replicaCount: 3 } ]` (see [Namespaces](Namespaces)). Each gets its own deployment, service and pod disruption budget, named `<release>-cloud-streams-gateway-<namespace>-<name>`.
- **Connection strings:** they are kept in a secret. Pass `kurrentdb.existingSecret` and `redis.existingSecret` to use secrets of your own instead.
- **Endpoints:** `gateway.endpoints` takes the shape of a gateway resource's `spec.workload.endpoints` (see [Exposure](Security#exposure)):
  - **Public:** ingestion, acknowledgements and health checks, served on `gateway.port` and the service's port 80.
  - **Management:** the management API and the dashboard, on `gateway.endpoints.management.port` (8081), never on the public port. `gateway.endpoints.management.enabled=false` turns it off on ingestion-only gateways.
  - **Exposure:** each endpoint is exposed by a Gateway API HTTPRoute (`httpRoute`), an ingress (`ingress`), both, or only through the service, e.g. the public endpoint on a public Kubernetes Gateway and the management one on an internal ingress class.
- **Retention:** `retention.maxAge` and `retention.maxCount` set the policy described under [Retention](Concepts#retention).
- **Other settings**, such as authentication, are environment variables, set with `gateway.env` and `broker.env`, e.g. `{ name: Authentication__Dashboard__Enabled, value: "true" }`.
- **Secrets** of authenticated endpoints are read by the providers `secrets.providers` lists (see [Transports](Transports)). `secrets.files` mounts Kubernetes secrets for the `file` provider. `secrets.kubernetes.rbac` lets the `kubernetes` provider read the release namespace's secrets. `secrets.vault` configures the `vault` provider. `secrets.sharedWith` lists the namespaces that may read shared secrets. Pods only mount their service account token when a provider needs it.

See [values.yaml](https://github.com/neuroglia-io/cloud-streams/blob/main/deployments/helm/cloud-streams/values.yaml) for every setting.

