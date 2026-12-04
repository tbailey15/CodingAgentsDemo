# CodingAgentsDemo

AG10 Coding Agents tutorial.

A small offline code-repair workflow on a temporary project. The notebook:

- reproduces a floor-division bug in `boxes_needed` with real `unittest` runs
- tries a wrong fix (+1) and the right fix (ceiling division)
- checks the diff, a new case (13 items, capacity 5) and the file boundary
- adds the (13, 5, 3) practice case, then reports and cleans up

## Run it

```
python -m pip install -r requirements.txt
```

Open `CodingAgentsDemo.ipynb` and choose Restart and Run All. Only the Python standard library is used.
