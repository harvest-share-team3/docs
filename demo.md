# Sprint 1 Demo Script: Harvest Share

**Sprint goal:** A logged-in volunteer can claim an open offer through the edge, and Route Service learns about it.

**Verified from a fresh clone by:** all teammates, on Wednesday, December 2, 2026.

## Prerequisites

- Docker with 4 CPUs and 6 GB, Java JDK 21, HTTPie (`http`), `curl`, `jq`
- Hosts file entry: `127.0.0.1 keycloak`
- Free ports: 5432, 6379, 5672, 15672, 8080 and 9000-9003 (stop any Polar Bookshop containers first)
- A private/incognito browser window

The two test users both have the password `password`: `david` is a donor and `vera` is a volunteer.

## 1. Start the platform and the services

First we clone the five repositories side by side, then start the platform from the deployment repo.

```bash
git clone https://github.com/harvest-share-team3/harvest-share-deployment
git clone https://github.com/harvest-share-team3/edge-service
git clone https://github.com/harvest-share-team3/donation-service
git clone https://github.com/harvest-share-team3/matching-service
git clone https://github.com/harvest-share-team3/route-service

cd harvest-share-deployment/docker && docker compose up -d && docker compose ps
```

**Expect:** four running containers (postgres, redis, rabbitmq, keycloak). Give Keycloak about 30 seconds to finish starting.

Next we check that PostgreSQL created one database per service:

```bash
docker exec -it postgres psql -U user -c '\l'
```

**Expect:** the databases `donation`, `matching` and `route` are in the list.

Now we start the four applications. Open one terminal per repo (`donation-service`, `matching-service`, `route-service`, `edge-service`) and run `./gradlew bootRun` in each. Then check that all of them are healthy:

```bash
for p in 9000 9001 9002 9003; do http --print=h :$p/actuator/health/readiness | head -1; done
```

**Expect:** `HTTP/1.1 200` four times, with no token needed.

Finally we set up tokens for the later steps. They come from the test client, which is for development only:

```bash
get_token() { curl -s -d grant_type=password -d client_id=harvest-share-test \
  -d username=$1 -d password=password \
  http://keycloak:8080/realms/HarvestShare/protocol/openid-connect/token | jq -r .access_token; }
DAVID=$(get_token david); VERA=$(get_token vera)
FUTURE=$(date -u -d '+2 days' +%FT%TZ 2>/dev/null || date -u -v+2d +%FT%TZ)   # Linux || macOS
```

Tokens expire after 5 minutes. If a request that should work suddenly returns 401, just run `DAVID=$(get_token david); VERA=$(get_token vera)` again.

## 2. Login through the edge (browser, private window)

We start with nobody logged in, then log in as the volunteer.

- Open `http://localhost:9000/user`. **Expect** a 401, not a redirect to a login page.
- Open `http://localhost:9000/donation/offers`. **Expect** a 401 as well.
- Open `http://localhost:9000/oauth2/authorization/keycloak`. **Expect** Keycloak's login page.
- Log in as `vera` / `password`. **Expect** to be sent back to the edge.
- Open `http://localhost:9000/user`. **Expect** JSON with `username: vera` and `roles: ["volunteer"]`.
- Open `/donation/whoami`, `/matching/whoami` and `/route/whoami`. **Expect** each one to return its own service name, `user: vera` and `roles: ["volunteer"]`. This shows the token was relayed to every service.

Then repeat the last four steps in a second private window as `david`, where the roles should be `["donor"]`.

## 3. Read through the edge

Before we can read anything, we put an offer in the database. Writes go straight to the service (the note at the end explains why):

```bash
http POST :9001/offers "Authorization: Bearer $DAVID" title="Bread" quantity:=20 category=bakery goodUntil=$FUTURE
```

**Expect:** `201` with the new offer (`id`, `status: OPEN`, `donor: david`).

Now, in the browser where vera is logged in, open `http://localhost:9000/donation/offers`.

**Expect:** a 200 and a JSON list that contains "Bread". That one request shows the session, the token relay, the prefix stripping and the service's own security all working together.

## 4. The main task and all its rules (HTTPie, directly against Donation Service)

These go straight to the service with tokens, so we can see every status code.

- **a. Invalid input:** `http POST :9001/offers "Authorization: Bearer $DAVID" title="" quantity:=0 category="" goodUntil=2020-01-01T00:00:00Z`. **Expect** a 400 with `application/problem+json`.
- **b. Wrong role, posting:** `http POST :9001/offers "Authorization: Bearer $VERA" title=X quantity:=1 category=y goodUntil=$FUTURE`. **Expect** a 403, because a volunteer cannot post.
- **c. Wrong role, claiming:** `http POST :9001/offers/1/claim "Authorization: Bearer $DAVID"`. **Expect** a 403, because a donor cannot claim.
- **d. No token:** `http POST :9001/offers/1/claim`. **Expect** a 401.
- **e. The happy path:** `http POST :9001/offers/1/claim "Authorization: Bearer $VERA"`. **Expect** a 200 and the offer with `status: CLAIMED` and `claimedBy: vera`.
- **f. Already taken:** run the same command again. **Expect** a 409 with a problem detail.
- **g. Unknown offer:** `http POST :9001/offers/9999/claim "Authorization: Bearer $VERA"`. **Expect** a 404 with a problem detail.
- **h. Expired offer:** create an offer that expires in one minute, wait, then try to claim it. **Expect** a 409.

For step h:

```bash
SOON=$(date -u -d '+1 minute' +%FT%TZ 2>/dev/null || date -u -v+1M +%FT%TZ)
http POST :9001/offers "Authorization: Bearer $DAVID" title="Soon gone" quantity:=1 category=test goodUntil=$SOON
sleep 65
http POST :9001/offers/2/claim "Authorization: Bearer $VERA"
```

The claim uses id 2, which is right on a clean database. Otherwise use the id returned by the POST. The concurrency test (ten threads, exactly one succeeds) runs as part of `./gradlew build` in donation-service.

## 5. The event

Right after step 4e, look at the Route Service terminal.

**Expect:** a log line like `Offer 1 claimed by vera`.

To show that duplicates are ignored, open `http://localhost:15672` (user / password), go to Queues, open `offer-claimed.route-service`, and use **Publish message**. Add the header `content_type` = `application/json` and send this payload **twice**:

```json
{"eventId":"11111111-2222-3333-4444-555555555555","offerId":99,"volunteer":"vera","goodUntil":"2030-01-01T00:00:00Z"}
```

**Expect:** the first send logs `Offer 99 claimed by vera`, and the second logs `Duplicate event 11111111-...: ignored`.

Then look at what Route Service recorded in its own database:

```bash
docker exec -it postgres psql -U user -d route -c 'select * from processed_event;'
```

**Expect:** one row per event id.

## 6. Redis: sessions and rate limiting

First let's see what the edge keeps in Redis:

```bash
docker exec -it redis redis-cli keys '*'
```

**Expect:** session keys (`harvestshare:edge:sessions:...`) and rate limiter keys (`request_rate_limiter.{...}.tokens`).

Now we trigger the rate limiter. Copy the value of the `SESSION` cookie from the browser (developer tools, then Application, then Cookies), and send a burst of 40 requests:

```bash
for i in $(seq 1 40); do curl -s -o /dev/null -w "%{http_code} " -H "Cookie: SESSION=<value>" localhost:9000/donation/offers; done; echo
```

**Expect:** mostly `200`, then some `429`. The limit is 10 requests per second with a burst of 20, per user.

## 7. Jira

Open the Jira board. Every sprint subtask is in Done, and each one has logged time. Then open Reports and show the burndown chart.

These stories were not part of this sprint and are still in the backlog for later sprints:

- HS-14: Match food offers with eligible food banks (Epic 3: Match Offers)
- HS-15: Check food bank hours, storage capabilities, and food restrictions (Epic 3: Match Offers)
- HS-16: Confirm food pickup and record pickup details (Epic 4: Pick Up and Delivery)
- HS-17: Track food delivery and confirm receipt by the food bank (Epic 4: Pick Up and Delivery)



---

# Sprint 2 Demo Script: Harvest Share

**Sprint goal:** Complete the core Harvest Share business flows, including food matching, pickup, delivery, and notifications, and deploy a secure, resilient, and fully integrated system on Kubernetes.

## Prerequisites

- Docker Desktop
- Java JDK 21
- Minikube
- kubectl
- Kustomize
- Tilt
- curl and jq
- Hosts file entry: `127.0.0.1 keycloak`

## 1. Start the system on Kubernetes (2 minutes)

Clone the project repositories into the same parent directory.

```bash
git clone https://github.com/harvest-share-team3/harvest-share-deployment
git clone https://github.com/harvest-share-team3/edge-service
git clone https://github.com/harvest-share-team3/donation-service
git clone https://github.com/harvest-share-team3/matching-service
git clone https://github.com/harvest-share-team3/delivery-service
git clone https://github.com/harvest-share-team3/notification-service
git clone https://github.com/harvest-share-team3/reporting-service
```

Stop any existing Docker Compose containers before starting Kubernetes.

```bash
minikube start --cpus 4 --memory 6g --driver docker --profile harvestshare
minikube addons enable metrics-server --profile harvestshare
kubectl config current-context
```

From the deployment repository:

```bash
cd harvest-share-deployment
tilt up
```

In a separate terminal:

```bash
kubectl get pods
kubectl get services
```

**Expect:** The platform and application pods become ready.

Show the architecture diagram in `architecture.md` and explain how the services communicate.

## 2. Main Business Flows (6 minutes)

### Authentication

Open a private browser window and navigate to:

http://localhost:9000/oauth2/authorization/keycloak

Log in as a donor and open:

http://localhost:9000/user

**Expect:** The authenticated user's username and roles.

### Donation and Matching

- Create a food donation through Edge Service.
- Verify that the donation is stored.
- Show Matching Service identifying eligible shelters.
- Verify that notifications are generated.

### Acceptance, Pickup, and Delivery

- Log in as the appropriate user.
- Accept the donation.
- Demonstrate driver assignment.
- Confirm pickup.
- Confirm delivery.
- Verify that the donation is completed.

### Monthly Donation Report

Log in as a donor and request a monthly donation report for December 2026.

The Reporting Service endpoint is:

```text
GET /reports/monthly?year=2026&month=12
```

**Expect:** A report containing the restaurant, year, month, total donations, total quantity, and completed donation details.

Reporting Service retrieves this information from Delivery Service through a synchronous HTTP request and relays the authenticated user's token.

### Failure Case

Submit a reporting request with an invalid month.

```text
GET /reports/monthly?year=2026&month=13
```

**Expect:** HTTP 400 with a problem detail response.

### Fallback

Temporarily scale Delivery Service down:

```bash
kubectl scale deployment/delivery-service --replicas=0
```

Request the monthly report again.

**Expect:** HTTP 503 with the message "Delivery Service is temporarily unavailable".

Restore Delivery Service:

```bash
kubectl scale deployment/delivery-service --replicas=1
kubectl rollout status deployment/delivery-service
```

## 3. Signature Challenge (3 minutes)

Demonstrate the signature challenge implemented in Matching Service.

Show the solution, relevant tests, results, and limitations.

## 4. Kubernetes Demonstration (2 minutes)

Demonstrate self-healing by deleting an application pod.

```bash
kubectl get pods
kubectl delete pod <pod-name>
kubectl get pods -w
```

**Expect:** Kubernetes automatically creates a replacement pod.

Verify that the replacement becomes ready and that requests through Edge Service continue working.

The additional Kubernetes demonstrations are documented in `kubernetes.md`.

## 5. Jira and Sprint Review

Show the completed Sprint 2 Jira board and burndown chart.

The sprint review and project retrospective are documented in `sprint-2.md`.

