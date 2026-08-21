# Tenant Database

The production and dev database deploy bundles request a tenant-local
PostgreSQL cluster from CloudNativePG:

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: hello-app-fork-db
```

CloudNativePG creates the underlying StatefulSet, PVCs, Services,
certificates, and application credentials.

Preview uses a standalone PostgreSQL Deployment instead of CloudNativePG. The
preview overlay creates:

- `Deployment/hello-app-fork-db`
- `Service/hello-app-fork-db-rw`
- `Secret/hello-app-fork-db-app`

The preview database stores data in an `emptyDir`, so it is ephemeral and is
recreated when the pod is replaced.

The API connects to:

```text
host: hello-app-fork-db-rw
port: 5432
database: app
```

CloudNativePG generates the application credentials in this Secret:

```text
hello-app-fork-db-app
```

The `/api/hello` endpoint creates a small `hello_hits` table if needed and
inserts one row for each request. The response includes the stored hit count
and latest database write time.
