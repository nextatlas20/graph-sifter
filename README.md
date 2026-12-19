# Graph Sifter

Graph Sifter extracts compact subgraph summaries from very large property graphs.
It is used by the Meridian data team to profile graphs before ingestion.

## Usage

```bash
python -m graph_sifter summarize --input graph.bin --budget 5000
```

## Artifact notes

- Language: Python 3.10
- Optional native extension for degree counting
- CI configuration lives in `.github/workflows/ci.yml`

Release-ready: yes
