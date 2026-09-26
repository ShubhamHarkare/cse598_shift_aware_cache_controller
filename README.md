# shiftcache: Shift-Aware Cache Controller (CSE 598, Fall 2026)

Trace-driven block-cache simulator for the shift-aware controller project.

## Layout
```
shiftcache/
  trace.py        MSR-Cambridge loader (4KB block splitting), synthetic + spliced traces w/ ground truth
  simulator.py    simulate(), per-window hit rates, ARC p trace, latency model, transition/steady split
  policies/
    basic.py      LRU, LFU (O(1), in-cache counts)
    arc.py        ARC (Megiddo & Modha); hooks: candidates(), choose_victim(); logs p + ghost hits
    belady.py     Belady MIN + next_use() (also the re-ranker label source)
    oracle.py     OracleTailARC (same-list tail) / OracleCrossListARC (T1+T2 tails)
scripts/
  run_baselines.py   LRU/LFU/ARC/Belady across cache sizes, CSV + per-window plots
  headroom.py        Belady gap + oracle re-ranker ceilings, transition vs steady
  demo_traces.py     synthetic spliced trace used before real data is in
tests/               pytest suite; ARC and LRU are verified bit-exact vs libCacheSim
```

## Setup
```
pip install numpy pandas matplotlib pytest libcachesim
python -m pytest -q tests
```

## Data
MSR-Cambridge: SNIA IOTTA repository ("MSR Cambridge Traces"). Put files in `data/`
(e.g. `data/web_0.csv.gz`). Columns: Timestamp, Hostname, DiskNumber, Type, Offset, Size, ResponseTime.

## Run
```
python scripts/run_baselines.py --synthetic
python scripts/run_baselines.py --msr data/web_0.csv.gz --fractions 0.01 0.05 0.1
python scripts/headroom.py --synthetic --win 50000
python scripts/headroom.py --splice data/web_0.csv.gz data/src1_2.csv.gz --fraction 0.05
```

## Design decisions (record in the report)
- Requests split into 4KB blocks; block hit rate == byte hit rate.
- Write-allocate by default (`simulate(..., write_allocate=False)` for read-cache mode).
- Cache size = fraction of the trace's unique-block footprint.
- Latency: fixed per-block cost (default 100us hit / 5000us miss) -- tune + cite.
- Transition windows for evaluation come from ground truth (synthetic / spliced), never the detector.
- Belady admits every miss (no bypass), matching the policies it bounds.

## Integration point for the re-ranker
Subclass `ARC` and override `choose_victim(list_name, lst, key, t)` (same-list),
or `_replace(key, t)` (cross-list, see `OracleCrossListARC`). Call `candidates(key, k)`
*before* `access()`; it already accounts for the p update on ghost hits.
