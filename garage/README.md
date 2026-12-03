# Garage

Deploys [Garage](https://garagehq.deuxfleurs.fr/), a lightweight
S3-compatible object store, as a single node. It is the destination
for Dokploy database and volume backups.

## Environment Variables

| Variable                 | Description                                       |
|--------------------------|---------------------------------------------------|
| `GARAGE_S3_BIND_ADDRESS` | Host address the S3 API (port 3900) listens on    |
| `GARAGE_META_DATA`       | Host path for metadata (LMDB), on a local disk    |
| `GARAGE_DATA`            | Host path for object data                         |
| `GARAGE_SNAPSHOTS_DATA`  | Host path for metadata snapshots                  |
| `GARAGE_RPC_SECRET`      | RPC secret (`openssl rand -hex 32`)               |
| `GARAGE_ADMIN_TOKEN`     | Admin API token (`openssl rand -base64 32`)       |
| `GARAGE_METRICS_TOKEN`   | Metrics endpoint token (`openssl rand -base64 32`)|

The configuration (`garage.toml`) is defined inline in the compose file
and holds no secrets: Garage reads them from the variables above.
The deploy fails if any of them is missing.

## Storage

| Host path               | Mount                       | Contents                      | Backup              |
|-------------------------|-----------------------------|-------------------------------|---------------------|
| `GARAGE_META_DATA`      | `/var/lib/garage/meta`      | Metadata database (LMDB)      | Snapshots every 6 h |
| `GARAGE_DATA`           | `/var/lib/garage/data`      | Object data                   | No (it is the data) |
| `GARAGE_SNAPSHOTS_DATA` | `/var/lib/garage/snapshots` | Metadata snapshots            | No                  |

Bind mounts instead of named volumes, so data and snapshots can live on
a NAS mount. Keep the metadata on a local disk: LMDB over NFS is slow
and unsafe.

## Networks

Declares no network. The S3 API is published only on
`GARAGE_S3_BIND_ADDRESS`; the admin API (3903) and RPC (3901) are not
published. If that address belongs to a VPN interface such as
Tailscale, Docker must start after it, or the port binding fails at
boot.

## First Setup

On a fresh node, assign the layout and create a bucket and a key:

```sh
docker exec garage /garage status                     # note the node ID
docker exec garage /garage layout assign -z home -c 100G <node-id>
docker exec garage /garage layout apply --version 1
docker exec garage /garage bucket create backups
docker exec garage /garage key create backups-key
docker exec garage /garage bucket allow --read --write backups --key backups-key
```

## Recovery

Losing the host is recoverable if the NAS survives: the object data and
the metadata snapshots live there. The metadata itself is only on the
local disk, so a rebuild restores it from the latest snapshot.

What a snapshot covers: `db.lmdb` (buckets, keys and the index of every
object). It does not include `node_key` or the cluster layout, so the
rebuilt node starts with a new ID and an empty layout. With a single
node that is fine: assign it as on a first setup.

The snapshot is an LMDB file, which is not portable between CPU
architectures: the new host must match the old one (tuckfow-home is
x86-64, so the arm64 cloud server cannot use it as is).

Objects written after the latest snapshot are lost: their blocks stay
in `GARAGE_DATA`, but no metadata points to them. Garage takes a
snapshot every 6 h, counted from the previous one, so the time drifts
and can fall before the nightly backups. To close that gap, a Dokploy
schedule on tuckfow-home (`garage-meta-snapshot`, type Dokploy server,
`30 1 * * *` UTC) runs `docker exec garage /garage meta snapshot` after
the last nightly backup (01:00 UTC). Garage keeps the two newest
snapshots, so the newest one always includes the last night. A Compose
schedule would not work: it runs the command through `sh`, and the
Garage image has no shell.

The reverse also happens: objects deleted or overwritten after the
snapshot (such as the old backups Dokploy rotates out) come back in the
listing, but Garage may have already collected their blocks, so reading
them fails. Likewise, S3 keys revert to their state at the snapshot.

On the new host:

```sh
# 1. Mount the NAS paths, then restore the latest metadata snapshot
ls "$GARAGE_SNAPSHOTS_DATA"                    # pick the newest
mkdir -p "$GARAGE_META_DATA/db.lmdb"
cp "$GARAGE_SNAPSHOTS_DATA/<date>/db.lmdb" \
   "$GARAGE_META_DATA/db.lmdb/data.mdb"

# 2. Deploy the stack, then assign the new node
docker exec garage /garage status              # new node ID
docker exec garage /garage layout assign -z home -c 100G <node-id>
docker exec garage /garage layout apply --version 1

# 3. Rebuild the derived tables, then check buckets, keys and blocks
docker exec garage /garage repair -a --yes tables
docker exec garage /garage bucket list
docker exec garage /garage key list
docker exec garage /garage repair -a --yes blocks
```

Before pointing Dokploy at it again, check that its destination keys
are in `key list`; recreate them and update the destinations if not.
Delete the backups that fail to read (see above). This procedure has
not been tested end to end: rehearse it on a copy of the data, never on
the live `GARAGE_DATA`, since a second Garage writing to it could
garbage-collect blocks.

## Updates

Garage publishes only exact version tags (no `latest` or `v2`), so
Watchtower cannot update it. Dependabot opens a pull request for each
new 2.x release instead; major versions need a manual migration and are
ignored. Dokploy redeploys the stack when files under `garage/**`
change on `main`, so merging a Dependabot bump rolls it out.
