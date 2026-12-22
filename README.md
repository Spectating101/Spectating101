# Spectating101

I build research and engineering software that tests its own claims, and I publish what fails as well as what passes. Python, SQL, FastAPI, React, MCP.

## Start here

- **[`options-model-validation`](https://github.com/Spectating101/options-model-validation)**: tests a common options-backtesting shortcut (Black-Scholes priced with the VIX) against real CBOE indexes, 2004–2025. It overstates option-selling returns by 5.5 to 8.1 percentage points a year, and none of the four strategies tested holds up.
- **[`hardware-splicer`](https://github.com/Spectating101/hardware-splicer)**: checks circuit-board designs before they are built, and turns a plain-words request for a heating device into a parts list, wiring and firmware tested in simulation. On 20 unseen requests, 17 designs passed their simulated tests on the first attempt. Nothing has been physically built yet.
- **[`policy-lab`](https://github.com/Spectating101/policy-lab)** ([live demo](https://spectating101.github.io/solarpunk-coin/demo/)): checks energy evidence against versioned rules, decides how much of a claim it supports, and records the decision so anyone can replay it.

## Also public

- **[`yzu-cluster`](https://github.com/Spectating101/yzu-cluster)** ([demo](https://spectating101.github.io/yzu-cluster/)): public interface and reference version of a research data desk. Find a dataset, check it can really be downloaded, approve, collect and register it.
- **[`cite-refinery`](https://github.com/Spectating101/cite-refinery)**: lines up real-world sources, academic papers and existing software on the same topic, keeping the source attached to every claim.

## Tools

Python · SQL · FastAPI · React · SQLite / Parquet · panel data and event studies · out-of-sample model validation · RAG and MCP tool servers · `pytest` · Linux / Docker / Git
