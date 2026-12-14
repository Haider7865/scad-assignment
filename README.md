# LibSeat and CampusEats load tests

Code for Assignment 3 (Q3 and Q4). Everything runs on one machine with Python 3.10 or newer.

## Folders

- `q3_libseat/` FastAPI spike with two booking endpoints (`/v1/bookings` confirms inside the request, `/v2/bookings` queues the confirmation) and its `locustfile.py`.
- `q4_campuseats/` FastAPI spike with `/status` (polling) and `/stream` (server-sent events), a simulator that changes the status of 50 orders, and its `locustfile.py`. `app.py` is 49 lines.
- `tools/run_test.py` starts the spike, runs one Locust test, and saves the stats and screenshots. `tools/run_all.sh` runs every test from the report.
- `results/` Locust CSV files, stats JSON and screenshots of every run in the report.

## Install

```
pip install -r requirements.txt
```

## Run one test by hand

Q3, one variant per run (`v1` or `v2`):

```
cd q3_libseat
uvicorn app:app --port 8000 --no-access-log
# in a second terminal
VARIANT=v1 locust -f locustfile.py --host http://127.0.0.1:8000 -u 100 -r 20 -t 60s --headless
```

Q4, one variant per run (`poll` or `sse`):

```
cd q4_campuseats
uvicorn app:app --port 8000 --no-access-log
# in a second terminal
VARIANT=sse locust -f locustfile.py --host http://127.0.0.1:8000 -u 100 -r 20 -t 60s --headless
```

Use `-u` for the number of users (100 and 200 for Q3, 50, 100 and 200 for Q4). Leave out `--headless` to get the Locust web page on http://127.0.0.1:8089 and take your own screenshots. Restart the server before every run, so the v2 queue starts empty.

In Q4, the `STALENESS` rows in the Locust table show how old a status was when the phone saw it. The 95%ile column of those rows is the p95 staleness.

## Run everything with screenshots

This needs `pip install playwright` and Google Chrome at `/usr/bin/google-chrome` (change the path in `tools/run_test.py` if yours is elsewhere).

```
bash tools/run_all.sh results
```

## Settings used in the report

One Uvicorn worker, spawn rate 20 users per second, 60 seconds per run, a fresh server for each run. Q3 uses `wait_time = between(0.5, 1.5)`, Q4 polling uses `constant(2)`.
