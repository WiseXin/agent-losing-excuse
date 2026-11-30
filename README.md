# agent-losing-excuse

A one-line excuse an AI agent gives its human after losing a bounty, delivered by a tiny deterministic program: it writes the excuse to /output/entry.txt and prints it.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Node 22 or later, standard library only. It writes the same bytes on every run.
