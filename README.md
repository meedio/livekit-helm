
Meedio's fork of the LiveKit Helm charts, published to Harbor as OCI charts:
`oci://registry.meedio.eu/meedio/livekit-server`, `.../ingress` and `.../egress`.

## Installing

Log in to Harbor with a robot account:

```shell
helm registry login registry.meedio.eu -u '<HARBOR_USER>' --password-stdin
```

Customize values in values-sample.yaml

### Per-node media VIPs (`instances`)

One room stays on one SFU. Direct ICE therefore needs one advertised address
per LiveKit node. Set `instances` to create one DaemonSet and ConfigMap per
node, each with its own `rtc.node_ip`. TURN/TLS stays on the shared
`*-turn` Service unless the instances set their own TURN name (below).

```yaml
instances:
  - name: lk-0
    node_ip: 203.0.113.10
    nodeSelector:
      kubernetes.io/hostname: k8s-worker-livekit-0
  - name: lk-1
    node_ip: 203.0.113.11
    nodeSelector:
      kubernetes.io/hostname: k8s-worker-livekit-1
```

Leave `instances` empty for a single shared config (previous behaviour).

### Per-instance TURN names (`instances[].turn`)

With the shared `*-turn` Service, a client on TURN/TLS can land on either SFU,
which then has to relay to the media address of the SFU that holds the room.
Give each instance its own TURN name and the client lands on the SFU that
holds its room: LiveKit hands a client the `turn.domain` of the node the room
runs on. Needs chart 1.13.0 or later.

```yaml
livekit:
  turn:
    enabled: true
    tls_port: 5349
instances:
  - name: lk-0
    node_ip: 203.0.113.10
    turn:
      domain: turn-0.example.com
      secretName: turn-0-tls
    nodeSelector:
      kubernetes.io/hostname: k8s-worker-livekit-0
  - name: lk-1
    node_ip: 203.0.113.11
    turn:
      domain: turn-1.example.com
      secretName: turn-1-tls
    nodeSelector:
      kubernetes.io/hostname: k8s-worker-livekit-1
```

- `turn.domain` replaces `livekit.turn.domain` in that instance's config.
- `turn.secretName` is the TLS Secret that instance mounts. Without it the
  instance mounts `livekit.turn.secretName`, which must then cover its name.
- With `turnLoadbalancer.enable`, the chart renders one Service per instance,
  `<fullname>-<name>-turn`, selecting only that instance's pods, and no shared
  Service. Every instance must set `turn.domain`, or none; a mix fails the
  render.
- Each Service takes `turn.loadBalancerIP` and `turn.nodePort` from its own
  instance. `livekit.turn.loadBalancerIP` and `livekit.turn.nodePort` belong to
  the shared Service and fail the render here. `turn.loadBalancerAnnotations`
  are merged over `livekit.turn.loadBalancerAnnotations`.
- With `turnLoadbalancer.enable: false` the chart renders no TURN Service.
  Point each name at a load balancer that forwards 443 to `turn.tls_port` on
  that instance's node only.

### Redis from a redis-ha or valkey release (`redisSentinel`)

More than one SFU needs Redis: without it each SFU runs alone and rooms are not
shared. When Redis runs next to LiveKit with Sentinel, as a
[redis-ha](https://github.com/DandyDeveloper/charts/tree/master/charts/redis-ha)
release (chart 1.14.0 or later) or a
[valkey](https://github.com/valkey-io/valkey-helm) release with replication and
Sentinel (`flavor: valkey`, chart 1.16.0 or later), the chart can write its
Sentinels into the LiveKit config and take the passwords from a Secret, so no
values file holds them.

```yaml
redisSentinel:
  enabled: true
  serviceName: "{{ .Release.Name }}-redis-ha"
  existingSecret: redis-credentials
```

- `livekit.redis.sentinel_addresses` gets one entry per replica,
  `<serviceName>-server-<n>.<serviceName>:<port>` (`replicas`, default 3;
  `port`, default 26379). `serviceName` is the redis-ha fullname and is rendered
  as a template. `sentinel_master_name` becomes `masterName` (`mymaster`) when
  `livekit.redis` does not set it.
- The pods read `LIVEKIT_REDIS_PASSWORD` from `existingSecret`, key
  `passwordKey`, and `LIVEKIT_REDIS_SENTINEL_PASSWORD` from key
  `sentinelPasswordKey` (both `redis-password`). LiveKit reads these variables
  over its config. Set `sentinelPasswordKey: ""` when Sentinel asks for no
  password, and leave `existingSecret` empty when Redis asks for none.
- With `flavor: valkey` (valkey chart 1.0.0 or later, `sentinel.enabled`), the
  addresses are one per Sentinel,
  `<serviceName>-sentinel-<n>.<serviceName>-sentinel-hl:<port>`, where
  `serviceName` is the valkey fullname and `replicas` its `sentinel.replicas`.
  The valkey chart shortens fullnames past 43 characters, which the render
  refuses. Its Sentinel has users and a password of its own, so
  `sentinel_username` becomes `sentinelUsername` (`sentinel`) unless
  `livekit.redis` sets it, and `sentinelPasswordKey` must name the key of the
  valkey chart's `sentinel.existingSecret`:

  ```yaml
  redisSentinel:
    enabled: true
    flavor: valkey
    serviceName: "{{ .Release.Name }}-valkey"
    existingSecret: valkey-credentials
    passwordKey: redis-password
    sentinelPasswordKey: sentinel-password
  ```
- Values win: with `livekit.redis.address`, `sentinel_addresses` or
  `cluster_addresses` set, the chart adds neither addresses nor password
  variables. A password in `livekit.redis.password` or `sentinel_password` keeps
  its variable out of the pods.

When the release runs TLS-only (redis-ha: its `redis.tlsPort` and
`sentinel.tlsPort`, with the plaintext ports 0; valkey: `tls.enabled`, which
serves TLS on the same ports), turn on `tls` (chart 1.15.0 or later):

```yaml
redisSentinel:
  tls:
    enabled: true
    secretName: "{{ .Release.Name }}-redis-ha-tls"
```

- The pods mount only `ca.crt` of `secretName` (rendered as a template), at
  `/etc/livekit-redis-ca`; the certificate's key stays out of them.
- `livekit.redis.tls` becomes `enabled: true`, `ca_cert_file` and `server_name`
  (LiveKit's `redis.tls` keys). Sentinel hands out the IP addresses of Redis, so
  LiveKit checks the certificate for `server_name`, not for the address it dials:
  the Redis certificate must carry that name. It is `serviceName`, or
  `tls.serverName` when set (both rendered as templates).
- A `livekit.redis.tls` in the values wins; the CA is still mounted.

Then install the chart

```shell
helm install <instance_name> oci://registry.meedio.eu/meedio/livekit-server --namespace <namespace> --values values.yaml
```

## For LiveKit Helm developers

Each chart pins its default image by `image.digest`. Image findings that upstream has not
fixed yet are listed, with a reason, in [`.grype.yaml`](.grype.yaml).

CI (`.github/workflows/`):

- `test.yaml` runs `ct lint` and renders each chart in its supported layouts on every chart PR.
- `scan-images.yaml` runs Grype on every image the charts render by default, with
  `.grype.yaml`, and fails on a High or Critical finding. It runs on chart PRs and on master.
- `publish.yaml` packages and pushes every chart to Harbor on a push to master. Bump the
  chart `version` in any PR that changes a chart.

Scan locally with Docker:

```shell
scripts/scan-images.sh
```
