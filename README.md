# Software Systems Development · Mini Report 7

This project uses Docker Compose and Traefik to route 90% of requests to the stable version and 10% to the canary. It builds on [Yutaro Kashiwa’s canary release exercise](https://github.com/Yutaro-Kashiwa/SystemDevelopment7th). Both containers run the original Python server and HTML template.

| Service | Version | Page | Weight |
| --- | --- | --- | ---: |
| `app-stable` | 1.0.0 | Blue · STABLE | 90 |
| `app-canary` | 2.0.0 | Red · CANARY | 10 |

## Run locally

Start Docker Desktop and run this command from the repository root.

```bash
docker compose up -d --build
```

Refresh [the application](http://localhost) several times to see the two versions. The [Traefik dashboard](http://localhost:18080/dashboard/) shows the router and its backends. Both published ports are bound to the local machine.

## Verify the traffic split

```bash
bash test-canary.sh
```

The original test sends 100 requests after its connection and sample checks. It counts the STABLE and CANARY markers in the returned HTML. Check that the counts add up to 100 and that 10 requests reached v2. The script’s success message alone accepts a wider range.

## Reproduce the change

Traefik reads the two backend URLs and their weights from `traefik-dynamic.yml`. Docker Compose resolves the service names on the project network, so Traefik does not need the Docker socket.

For the baseline, set both weights to 50. To test the canary, change the stable weight to 90 and the canary weight to 10. Run the following commands after each edit and wait for the application to respond before testing.

```bash
docker compose up -d --no-deps --force-recreate traefik
curl --retry 10 --retry-connrefused --retry-delay 1 -fsS http://localhost/ > /dev/null
bash test-canary.sh
```

## Stop the demo

```bash
docker compose down
```
