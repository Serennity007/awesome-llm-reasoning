# Contributing

One repository, benchmark or paper per pull request. State whether it is a reasoning model, RL/post-training trainer, inference-time method or evaluation. For empirical claims include the token budget and benchmark protocol; unreproducible leaderboard claims are out of scope. Edit `data/catalog.json`, then run:

```bash
python scripts/build.py
python scripts/build.py --check
python -m unittest discover -s tests -v
```

`README.md` and `README.zh-CN.md` are generated; do not edit them by hand.
