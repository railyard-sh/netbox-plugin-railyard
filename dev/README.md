# Local NetBox for testing the plugin

Spins up a real NetBox (via [netbox-docker](https://github.com/netbox-community/netbox-docker)) with
this plugin installed, so you can run a Railyard → NetBox sync, or an import into Railyard, end-to-end.

## Prerequisites

- **Docker Desktop running.**
- A **Railyard personal access token** (`ry_…`) with access to the org/project you want to sync
  (Railyard → User settings → API tokens). Prefer a *Read only* token for a dedicated *viewer* user
  with a short expiry, and a *Read and write* one only to try the import (see the main README); never
  commit it.

## Bring it up

```bash
./dev/setup.sh                       # clones netbox-docker next door and overlays the plugin
cd ../netbox-docker-railyard         # the work dir setup.sh prints

export RAILYARD_TOKEN=ry_your_token_here
export RAILYARD_URL=https://railyard.sh      # or your own Railyard
export RAILYARD_ORG=my-org                   # the org to sync from (else your personal org)

docker compose build
docker compose up -d
# first boot runs migrations (~1-2 min). Follow along with:
docker compose logs -f netbox | grep -m1 "Application ready"

# create a login:
docker compose exec netbox /opt/netbox/netbox/manage.py createsuperuser
```

NetBox listens on **127.0.0.1:8000** only. Open **http://localhost:8000**, sign in, and go to **Plugins → Railyard →
Sync from Railyard**. Enter a project id/slug (and org if needed), keep **Dry run** ticked for the first pass to
preview the diff in the job log, then untick it to apply. The sync reads Railyard's NetBox sync document: on
hosted Railyard the estate's plan must include deliverables; a local Railyard with billing off serves it to
every estate. **Plugins → Railyard → Import into Railyard** goes the other way (its token needs the *editor*
role in the org you import into).

## Iterating on the plugin

After editing the plugin, re-sync the source and rebuild. `dev/setup.sh` fetches railyard-sync at the release tag of
`pyproject.toml`'s lower bound (`RAILYARD_SYNC_REF=v0.2.2` picks another); to try local railyard-sync changes, pass
your checkout with `RAILYARD_SYNC_DIR=../railyard-sync ./dev/setup.sh`.

```bash
./dev/setup.sh && (cd ../netbox-docker-railyard && docker compose build && docker compose up -d)
```

## Tear down

```bash
cd ../netbox-docker-railyard
docker compose down            # keep data
docker compose down -v         # wipe the database/volumes too
```

## What the overlay does

`dev/setup.sh` clones netbox-docker, copies the plugin source into its build context, and drops in:

- `Dockerfile-Plugins` — `FROM` the pinned NetBox image, `uv pip install` railyard-sync (fetched into the build
  context by `setup.sh`, so the image needs no git) and the plugin
- `docker-compose.override.yml` — builds netbox/worker/housekeeping from that image, maps port 8000
  on the loopback interface only, and passes `RAILYARD_*` env through
- `configuration/plugins.py` — enables `netbox_railyard` and wires `PLUGINS_CONFIG` from the env

Nothing here is needed to *use* the plugin in a real NetBox — it's only the local test harness. For
automated tests against NetBox without Docker, see `dev/run-integration-tests.sh`.
