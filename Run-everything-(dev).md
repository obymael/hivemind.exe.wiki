## Terminal A (backend):
```bash
cd server
source .venv/bin/activate
python server/bloom_data_collector.py
# Running on http://localhost:5000
```

### Python venv tips
```bash
# enter
source server/.venv/bin/activate
# exit
deactivate
# run without activating
./server/.venv/bin/python server/bloom_data_collector.py
```

Dev notes

If you see only "2 plants", the frontend fell back to a tiny local list. Make sure /api/plants is reachable (see [[Troubleshooting]]).


## Terminal B (frontend):
```bash
cd web-client
npm run serve
```