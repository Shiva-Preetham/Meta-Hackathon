# Signal

Signal groups support messages into issues that a product team can investigate. Each issue links to customer quotes and shows how recent growth, severity and estimated revenue at risk affect its rank.

I built Signal as a solo project for the Meta Global AI Developer Hackathon. The bundled feedback is synthetic. All revenue figures are simulated.

## How a message becomes a ranked issue

1. File connectors and a FastAPI webhook feed the same [ingestion path](signalhq/ingest.py). Repeating a submission can return the existing item instead of creating another one.
2. A [SQLite job queue](signalhq/repositories/jobs.py) assigns work to Python workers. A lease lets another worker reclaim a stalled job. Each attempt has a number, so a late acknowledgement from the previous worker cannot replace the new result.
3. Workers extract evidence and group related items. A [scoring function](signalhq/domain/scoring.py) ranks the groups. It takes an explicit time window so the calculation can be replayed and inspected.
4. The [API](signalhq/api/app.py) serves ranked themes, supporting messages and processing metrics. The browser UI uses static HTML and JavaScript.

SQLite keeps the demo on one machine. Job claims serialize writes, so increasing worker count can introduce contention. The [design notes](docs/adr/README.md) cover the queue, storage and clustering choices.

## Run offline

Use Python 3.11–3.13. Create a virtual environment from the repository root.

```sh
python -m venv .venv
```

Activate it with `.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` in a POSIX shell.

```sh
python -m pip install -r requirements.txt
python -m signalhq --offline --db demo.db demo
```

Open `http://127.0.0.1:8000` and select a theme. Compare its component scores with the original quotes. Interactive API documentation is at `/docs`.

With no model credentials configured, the demo uses local heuristics and [synthetic feedback](data/sample/feedback_sample.jsonl). Live model calls and optional datasets are separate. See [configuration](signalhq/config.py) before enabling them. Keep credentials out of the repository.

## Verify duplicate handling

In `/docs`, submit the same valid payload twice to `POST /api/feedback`. Use the same text, source and external ID. A new submission returns HTTP 201. Repeating it returns HTTP 200 with the original ID and `created: false`. Use `GET /api/themes` to inspect rankings and `GET /api/metrics` to check worker progress.

For a repeatable command-line check, use a fresh database and run the demo twice.

```sh
python -m pytest -q
python -m signalhq --offline --db review.db demo --no-serve --workers 2
python -m signalhq --offline --db review.db demo --no-serve --workers 2
```

On a fresh database, the first run imported all 300 synthetic messages. The second recognized all 300 and inserted zero new records. [Queue tests](tests/test_queue.py) cover two workers contending for jobs, expired leases, retries and exhausted attempts. [Webhook tests](tests/test_webhook.py) cover duplicate delivery.

## Evaluation and next steps

The [offline evaluation](eval/report-offline-synthetic.md) measures recovery of planted themes. The synthetic examples and the offline classifier share vocabulary, which can inflate agreement. The next useful measurement is a comparison with independent human labels on real feedback, including disagreement cases and processing cost.

[MIT license](LICENSE)
