# Backup and restore (Immich + Gitea)

Only two services hold data worth backing up: **Immich** (photo library +
its Postgres) and **Gitea** (repositories + its database). Everything else in
the cluster is either tiny, reproducible, or disposable (Jellyfin media is
re-downloadable and is deliberately left out).

## What is backed up and where it lives

| Piece | Source in the cluster | Host path | Backup artifact |
| --- | --- | --- | --- |
| Immich photo library | `shared-volumes` PVC, `subPath: immich/library` | `~/powah/.hallm-shared-volume/immich/library` | `gdrive:Backups/hallm/immich-library/` (file-level copy) |
| Immich database | `immich-postgres` Deployment (Postgres 14) | `/mnt/hallm/static/immich-postgres` | `immich-postgres.sql.gz` (`pg_dumpall`) |
| Gitea database | database `gitea` in the shared `postgres` Deployment | `/mnt/hallm/static/postgres-data` | `gitea-db.dump` (`pg_dump -Fc`) |
| Gitea data (repos, LFS, avatars, `app.ini`, SSH keys) | `gitea-data` PVC mounted at `/data` | `/mnt/hallm/static/gitea-data` | `gitea-data.tar.gz` |

Remote layout (rclone remote `gdrive`):

```text
gdrive:Backups/hallm/
├── <YYYY-MM-DD>/
│   ├── immich-postgres.sql.gz
│   ├── gitea-db.dump
│   └── gitea-data.tar.gz
└── immich-library/          # incremental, never pruned (rclone copy, not sync)
```

A local staging copy of each dated folder is kept in
`~/powah/hallm-backups/<YYYY-MM-DD>/`.

## Taking a backup

Pod names change on every rollout, so resolve them through the Deployment
(`deploy/<name>`).

```bash
D=~/powah/hallm-backups/$(date +%F); mkdir -p "$D"

# 1. Immich database (full cluster dump, as recommended by Immich)
kubectl exec deploy/immich-postgres -- \
  pg_dumpall --clean --if-exists --username=immich | gzip > "$D/immich-postgres.sql.gz"

# 2. Gitea database (custom format, restorable with pg_restore)
kubectl exec deploy/postgres -- \
  sh -c 'pg_dump -U "$POSTGRES_USER" -Fc gitea' > "$D/gitea-db.dump"

# 3. Gitea data volume
kubectl exec deploy/gitea -- tar -C /data -czf - . > "$D/gitea-data.tar.gz"

# 4. Upload
rclone copy "$D" "gdrive:Backups/hallm/$(date +%F)" -v
rclone copy ~/powah/.hallm-shared-volume/immich/library \
  gdrive:Backups/hallm/immich-library --transfers 8 -v
```

Use `rclone copy`, never `rclone sync`, for the library: `sync` deletes remote
files that are missing locally, so a wiped or unmounted library would wipe the
backup too.

Sanity checks before trusting a backup:

```bash
zcat "$D/immich-postgres.sql.gz" | tail -3     # ends with "PostgreSQL database cluster dump complete"
tar -tzf "$D/gitea-data.tar.gz" | wc -l        # thousands of entries, not zero
rclone check ~/powah/.hallm-shared-volume/immich/library \
  gdrive:Backups/hallm/immich-library --one-way
```

## Restoring

Assumes the cluster is up (`hallm cluster setup`), secrets are applied
(`hallm secrets apply`) and `hallm db bootstrap` has created the `gitea` role
and database. Pick the backup date first:

```bash
B=2026-12-12   # the dated folder to restore
mkdir -p ~/powah/hallm-restore && cd ~/powah/hallm-restore
rclone copy "gdrive:Backups/hallm/$B" "./$B" -v
```

### Immich

1. Stop the app so nothing writes while restoring:

   ```bash
   kubectl scale deploy/immich-server deploy/immich-machine-learning --replicas=0
   ```

2. Bring the photo library back (skip if the host copy is intact):

   ```bash
   rclone copy gdrive:Backups/hallm/immich-library \
     ~/powah/.hallm-shared-volume/immich/library --transfers 8 -v
   ```

3. Restore the database. The `sed` is the fix from Immich's own restore guide
   (the dump pins an empty `search_path`, which breaks the vector extension):

   ```bash
   zcat "$B/immich-postgres.sql.gz" \
     | sed "s/SELECT pg_catalog.set_config('search_path', '', false);/SELECT pg_catalog.set_config('search_path', 'public, pg_catalog', true);/g" \
     > immich-restore.sql
   POD=$(kubectl get pod -l app=immich,component=postgres -o name | head -1)
   kubectl cp immich-restore.sql "default/${POD#pod/}:/tmp/immich-restore.sql"
   kubectl exec "$POD" -- psql -U immich -d postgres -f /tmp/immich-restore.sql
   kubectl exec "$POD" -- rm /tmp/immich-restore.sql
   ```

4. Start the app again:

   ```bash
   kubectl scale deploy/immich-server deploy/immich-machine-learning --replicas=1
   ```

### Gitea

1. Stop Gitea:

   ```bash
   kubectl scale deploy/gitea --replicas=0
   ```

2. Restore the data volume straight into the static PV dir on the host. Files
   in that dir belong to a rootless-Docker subuid, so extract **from inside the
   cluster node** rather than with the host user:

   ```bash
   docker --context hallm cp "$B/gitea-data.tar.gz" k3d-hallm-server-0:/tmp/
   docker --context hallm exec k3d-hallm-server-0 sh -c \
     'tar -C /var/lib/rancher/k3s/storage/static/gitea-data -xzf /tmp/gitea-data.tar.gz && rm /tmp/gitea-data.tar.gz'
   ```

3. Restore the database into the shared Postgres:

   ```bash
   POD=$(kubectl get pod -l app=postgres -o name | head -1)
   kubectl cp "$B/gitea-db.dump" "default/${POD#pod/}:/tmp/gitea-db.dump"
   kubectl exec "$POD" -- sh -c \
     'pg_restore -U "$POSTGRES_USER" -d gitea --clean --if-exists --no-owner --role=gitea /tmp/gitea-db.dump && rm /tmp/gitea-db.dump'
   ```

4. Start Gitea:

   ```bash
   kubectl scale deploy/gitea --replicas=1
   ```

### Verifying the restore

- `https://immich.hallm.local`: log in, check the photo count and open a few
  recent photos (thumbnails regenerate on demand if missing).
- `https://git.hallm.local`: log in, open a repository, `git clone` it.
- `hallm cluster healthcheck`.

## Gotchas

- Do not pipe a file into `kubectl exec -i … pg_restore`: it was measured to
  hang because stdin never closes. Copy the file into the pod with `kubectl cp`
  and run the tool on the path.
- The Immich Postgres major version (14) must match between dump and restore
  target; `pg_dumpall` SQL is portable upward, but bump deliberately.
- `postgres-data` and `immich-postgres/pgdata` are mode `700` and owned by a
  subuid, so a host-side `du`/`tar` sees nothing. Always go through the pod.
