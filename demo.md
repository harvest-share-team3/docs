# Sprint 1 Demo Script: Harvest Share

**Sprint goal:** A logged-in volunteer can claim an open offer through the edge, and Route Service learns about it.

**Verified from a fresh clone by:** teammate on date (must be someone else who did not write the file)

## Prerequisites

- Docker with 4 CPUs and 6 GB, java JDK 21, HTTPie (`http`), `curl`, `jq`
- Hosts file entry: `127.0.0.1 keycloak` 
- Free ports: 5432, 6379, 5672, 15672, 8080, 9000-9003 (stop any Polar Bookshop containers first)
- A private/incognito browser window

Users (password is `password` for both): `david` (donor), `vera` (volunteer).

## 1. Start the platform and the services

```bash
git clone https://github.com/harvest-share-team3/harvest-share-deployment
git clone https://github.com/harvest-share-team3/edge-service
git clone https://github.com/harvest-share-team3/donation-service
git clone https://github.com/harvest-share-team3/matching-service
git clone https://github.com/harvest-share-team3/route-service

cd harvest-share-deployment/docker && docker compose up -d && docker compose ps
```

**Expect:** four running containers (postgres, redis, rabbitmq, keycloak). Wait about 30 seconds for Keycloak.

```bash
docker exec -it postgres psql -U user -c '\l'
```

**Expect:** databases `donation`, `matching`, `route` are listed.

In four terminals, one per repo (`donation-service`, `matching-service`, `route-service`, `edge-service`): `./gradlew bootRun`

```bash
for p in 9000 9001 9002 9003; do http --print=h :$p/actuator/health/readiness | head -1; done
```

**Expect:** `HTTP/1.1 200` four times, with no token needed.

Set up tokens for the later steps (test client, development only):

```bash
get_token() { curl -s -d grant_type=password -d client_id=harvest-share-test \
  -d username=$1 -d password=password \
  http://keycloak:8080/realms/HarvestShare/protocol/openid-connect/token | jq -r .access_token; }
DAVID=$(get_token david); VERA=$(get_token vera)
FUTURE=$(date -u -d '+2 days' +%FT%TZ 2>/dev/null || date -u -v+2d +%FT%TZ)   # Linux || macOS
```

## 2. Login through the edge (browser, private window)

| Step | Do | Expect |
| --- | --- | --- |
| a | Open `http://localhost:9000/user` | 401 (not a redirect) |
| b | Open `http://localhost:9000/donation/offers` | 401 |
| c | Open `http://localhost:9000/oauth2/authorization/keycloak` | Keycloak login page |
| d | Log in as `vera` / `password` | Redirected back to the edge |
| e | Open `http://localhost:9000/user` | JSON with `username: vera`, `roles: ["volunteer"]` |
| f | Open `/donation/whoami`, `/matching/whoami`, `/route/whoami` | Each returns `service` (its own name), `user: vera`, `roles: ["volunteer"]`: the token was relayed to every service |

Repeat c to f in a second private window as `david`: `roles: ["donor"]`.

## 3. Read through the edge

First put an offer in the database (writes go directly to the service, see the note at the end):

```bash
http POST :9001/offers "Authorization: Bearer $DAVID" title="Bread" quantity:=20 category=bakery goodUntil=$FUTURE
```

**Expect:** `201` with the offer (`id`, `status: OPEN`, `donor: david`).

In the browser logged in as vera, open `http://localhost:9000/donation/offers`.

**Expect:** 200 and a JSON list containing "Bread". This shows the session, the token relay, the prefix stripping and the service's security.

## 4. The main task and all its rules (HTTPie, directly against Donation Service)

| # | Command | Expect |
| --- | --- | --- |
| a | `http POST :9001/offers "Authorization: Bearer $DAVID" title="" quantity:=0 category="" goodUntil=2020-01-01T00:00:00Z` | **400**, `application/problem+json` |
| b | `http POST :9001/offers "Authorization: Bearer $VERA" title=X quantity:=1 category=y goodUntil=$FUTURE` | **403** (volunteer cannot post) |
| c | `http POST :9001/offers/1/claim "Authorization: Bearer $DAVID"` | **403** (donor cannot claim) |
| d | `http POST :9001/offers/1/claim` | **401** (no token) |
| e | `http POST :9001/offers/1/claim "Authorization: Bearer $VERA"` | **200**, offer with `status: CLAIMED`, `claimedBy: vera` |
| f | the same command again | **409**, problem detail (already taken) |
| g | `http POST :9001/offers/9999/claim "Authorization: Bearer $VERA"` | **404**, problem detail |
| h | Create an offer that expires in one minute (below), wait 60 s, then claim it | **409** (expired) |

For h:

```bash
SOON=$(date -u -d '+1 minute' +%FT%TZ 2>/dev/null || date -u -v+1M +%FT%TZ)
http POST :9001/offers "Authorization: Bearer $DAVID" title="Soon gone" quantity:=1 category=test goodUntil=$SOON
sleep 65
http POST :9001/offers/2/claim "Authorization: Bearer $VERA"      # use the id returned above
```

The concurrency test (ten threads, exactly one success) runs in `./gradlew build` of donation-service.

## 5. The event

Right after step 4e, look at the Route Service terminal.

**Expect:** a log line like `Offer 1 claimed by vera`.

Duplicate delivery: open `http://localhost:15672` (user / password) -> Queues -> `offer-claimed.route-service` -> **Publish message**. Add the header `content_type` = `application/json` and send this payload **twice**:

```json
{"eventId":"11111111-2222-3333-4444-555555555555","offerId":99,"volunteer":"vera","goodUntil":"2030-01-01T00:00:00Z"}
```

**Expect:** the first send logs `Offer 99 claimed by vera`; the second logs `Duplicate event 11111111-...: ignored`.

```bash
docker exec -it postgres psql -U user -d route -c 'select * from processed_event;'
```

**Expect:** one row per event id, in Route Service's own database.

## 6. Redis: sessions and rate limiting

```bash
docker exec -it redis redis-cli keys '*'
```

**Expect:** session keys (`harvestshare:edge:sessions:...`) and rate limiter keys (`request_rate_limiter.{...}.tokens`).

Copy the value of the `SESSION` cookie from the browser (developer tools -> Application -> Cookies), then:

```bash
for i in $(seq 1 40); do curl -s -o /dev/null -w "%{http_code} " -H "Cookie: SESSION=<value>" localhost:9000/donation/offers; done; echo
```

**Expect:** mostly `200`, then some `429` (limit: 10 requests/s, burst 20, per user).

## 7. Jira

Show the board at the end of the sprint (done subtasks, logged time) and the burndown chart (Reports -> Burndown). Unfinished stories go back to the backlog.

## Notes

- **Why writes go directly to the service:** Edge Service keeps CSRF protection on, so a POST through the edge needs a CSRF token that a UI would normally send. Until there is a UI, reads are tested through the edge and writes against the service with a token from the test client (development only). Bonus 1 closes this gap.
- **Logout:** `POST /logout` also needs a CSRF token. It is covered by `SecurityConfigTests` (302 with a token, 403 without) and ends the Keycloak session via the OIDC logout handler.
- **Known limitation:** the event is sent after the commit, so a crash between commit and send loses it (dual-write problem; transactional outbox in a later sprint, see `contracts.md`).
- **Stop everything:** `docker compose down` (this also deletes the data and re-imports the realm next time).
