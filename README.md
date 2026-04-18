# Inferno

> A distributed ML inference service. Upload a model, get a scalable API.

<!-- TODO: replace with a 1-line live demo link once deployed -->
**Live demo:** _coming soon_

<!-- TODO: once Grafana is up, screenshot the dashboard and drop it here -->
![Architecture diagram placeholder](docs/architecture.png)

---

## Highlights

<!--
These are the numbers recruiters skim for. Fill them in as you go.
Do NOT make them up. Every number here should be reproducible from the
load tests in `bench/`.
-->

- **Throughput:** _TBD_ req/s sustained
- **Latency:** p50 _TBD_ ms / p99 _TBD_ ms
- **Batching speedup:** _TBD_ × over single-request inference
- **Cache hit rate:** _TBD_ % on repeated prompts

---

## Architecture

<!--
By end of Week 4 this section should have:
- A diagram (draw.io, excalidraw, or mermaid below)
- 2-3 paragraphs explaining the request lifecycle
- A note on each component: why it's there, what it replaces
-->

```
[ client ] -> [ FastAPI ] -> [ Redis queue ] -> [ worker pool ] -> [ model ]
                   |              |                   |
                   v              v                   v
              [ Postgres ]   [ metrics ]       [ response cache ]
```

**Components**

- **FastAPI gateway** — auth, request validation, enqueue.
- **Redis** — job queue + response cache.
- **Worker pool** — pulls jobs, runs dynamic batching, invokes model.
- **Postgres** — request logs, API keys, usage metering.
- **Prometheus + Grafana** — latency, throughput, queue depth, error rate.

---

## Quickstart

```bash
# TODO: fill in once Docker Compose is wired up in Week 2
git clone https://github.com/<you>/inferno
cd inferno
docker compose up
curl -X POST localhost:8000/v1/infer \
  -H "Authorization: Bearer $API_KEY" \
  -d '{"text": "this project rules"}'
```

---

## API

<!-- Auto-generated OpenAPI docs live at /docs when the service is running. -->

### `POST /v1/infer`

Run inference on a loaded model.

**Request**

```json
{ "model": "sentiment-v1", "input": "your text here" }
```

**Response**

```json
{ "request_id": "...", "output": { ... }, "latency_ms": 42 }
```

### `GET /v1/models`

List available models.

### `GET /healthz`

Liveness probe.

---

## Benchmarks

<!--
This section is the whole point of the project. Every claim in Highlights
above must come from a reproducible test run here. Keep the raw load-test
output in bench/results/ and summarize below.
-->

**Setup:** _TBD — VM size, model, concurrency, duration_

**Results (baseline, no batching):** _TBD_

**Results (with dynamic batching):** _TBD_

**Results (with cache):** _TBD_

### How to reproduce

```bash
# TODO: wire up locust in Week 2
locust -f bench/locustfile.py --headless -u 100 -r 10 -t 5m
```

---

## What's inside

<!-- Update as you build. Check items off; don't delete them. -->

- [ ] FastAPI gateway with one HuggingFace model *(Week 1)*
- [ ] Dockerfile + single-command local run *(Week 1)*
- [ ] Deployed to Fly.io *(Week 1)*
- [ ] Redis-backed async job queue *(Week 2)*
- [ ] API key auth *(Week 2)*
- [ ] Baseline load test with numbers *(Week 2)*
- [ ] Dynamic batching *(Week 3)*
- [ ] Postgres request logs *(Week 4)*
- [ ] Prometheus metrics + Grafana dashboard *(Week 4)*
- [ ] Fine-tuned model hosted on the platform *(Week 5)*
- [ ] Response caching *(Week 6)*
- [ ] Architecture diagram + Loom demo *(Week 6)*
- [ ] Blog post on the batching implementation *(Week 7)*

---

## Tech

Python 3.11 · FastAPI · Redis · Postgres · Docker · Fly.io · Prometheus · Grafana · HuggingFace Transformers · PyTorch

---

## Writeup

<!-- Link to your blog post here once Week 7 is done. -->

_Coming soon: a post on how dynamic batching got us to [TBD]× throughput._
