# Immich in a homelab

This repo is my personal configuration for using immich
on my homelab.
Immich is an asset self-hosting solution and the
[Immich docs](https://docs.immich.app/overview/quick-start)
are pretty good and can explain a bit more about how to set
it up.

## Environment Variables

I've mostly used the recommended environment variables
from when I first set up Immich, but I did add one
to enable Prometheus and updated the ports in the
docker-compose file to reflect that.
I also added a docker volume to mount the NAS drive.

## Media Storage

I'm storing the majority of the assets on a mounted
NAS drive rather than on the VM.

## Backup

I'm backing up the NAS drive to S3 Glacier.

## Upgrading to v4 (with Postgres 19)

Reference: <https://immich.app/blog/v4-migration>. The compose file
pins `v4.0.0` and uses the Postgres `-upgrade` image, which migrates
the data folder in place on first start.

1. Back up:
   - `docker exec immich_postgres pg_dumpall -U $DB_USERNAME > backup.sql`
   - Copy `./postgres` elsewhere.
   - Snapshot the TrueNAS dataset.
2. Pause the Gitea deploy workflow and Renovate, and run the steps
   below manually on the VM.
3. `docker compose down`, pull the branch, `docker compose pull`,
   then `docker compose up -d`.
4. Watch `docker compose logs -f database` until the upgrade finishes.
   Immich shows connection errors until then.
5. Verify:
   - `docker compose logs immich-server` shows `Reindexed clip_index`,
     `Reindexed face_index` and `No schema drift detected`.
   - Photos load and smart search returns results.
   - Authentik login and maps work behind Traefik (helmet headers
     are now on by default).
   - Prometheus targets `immich:8081` and `immich:8082` are up.
   - The machine learning models download and jobs run
     (Administration > Jobs).
6. Switch the database image to `19-vectorchord1.5.0` (remove
   `-upgrade`) and run `docker compose up -d` again.
7. After confirming everything works, delete `postgres/14.bak`,
   merge to `main`, and re-enable the workflow and Renovate.

Rollback: stop the containers, delete `postgres/19`, move the
contents of `postgres/14.bak` back into `postgres/`, and revert the
image tags.
