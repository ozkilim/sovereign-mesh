# Sovereign Mesh

An interactive simulator for wiring **idle office Macs** into one machine big enough to run
frontier **open-weight** models (Qwen3-235B, GLM-4.6, DeepSeek-V3 671B, Kimi K2 1T, …).

Pick your nodes, pick a network fabric, pick a model — watch the tokens/sec, whether the model
fits, and how many concurrent users the mesh can serve.

**▶ Live: https://ozkilim.github.io/sovereign-mesh/**

## What it models

Decode (token generation) is **memory-bandwidth bound**, so:

- **One user feels** ≈ a single node's memory bandwidth ÷ active-bytes-per-token — pipeline stages
  run one token at a time, so adding nodes does *not* speed a single stream up (and network latency
  across hops slows it).
- **The whole mesh** ≈ Σ(bandwidth) ÷ active-bytes — aggregate throughput shared across everyone;
  *this* scales with more and faster nodes.
- **Unified memory** decides whether the model loads at all.
- **The network fabric** (Thunderbolt / 10GbE / 1GbE / Wi-Fi) caps things through per-hop latency
  (single-stream) and bandwidth (throughput), with an efficiency haircut for Wi-Fi jitter.

These are back-of-envelope estimates calibrated to real Apple Silicon bandwidth specs and MoE
active-param counts — for building intuition, not benchmarks. Real numbers depend on the runtime
(llama.cpp RPC, MLX, EXO), routing, and batching.

## Run locally

It's a single static file — just open `index.html`, or:

```bash
python3 -m http.server 8899   # then visit http://localhost:8899
```

## License

MIT
