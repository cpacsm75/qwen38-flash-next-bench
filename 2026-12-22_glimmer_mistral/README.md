# Basalt 0.10.0 benchmarks — Muse-Glimmer-1.5-30B & Mistral-5-Nano

Single RTX 5090 (32 GB, 450 W), Basalt v0.10.0 (build `a4cfc94f79`), 2026-12-22.
CPU AMD Ryzen 7 9800X3D (8 cores), 184 GiB RAM, Linux, PCIe 5.0 x16.
All numbers are tokens/s (t/s) from `basalt-bench`; parentheses are draft-acceptance %.

## Models

| Tag | Pack | Quant | Disk |
|---|---|---|---:|
| `muse-glimmer-1.5` | `Muse-Glimmer-1.5-30B-NVFP4.basalt` (official, jesdga/Muse-Glimmer-1.5-Basalt) | NVFP4 | 19.3 GB |
| `muse-glimmer-unc` | `Muse-Glimmer-1.5-30B-NVFP4-Uncensored.basalt` (pfrdn/Muse-Glimmer-1.5-30B-NVFP4-Uncensored-Basalt) | NVFP4 | 19.3 GB |
| `mistral-5-nano` | `Mistral-5-Nano-Preview-MXFP4.basalt` | MXFP4 | 56 GB |

## Standard run — `-p 16384 -t conv,struct,prose` (engine defaults)

| test | muse-glimmer-1.5 | muse-glimmer-unc | mistral-5-nano |
|---|---:|---:|---:|
| pp16384 | 11,693 | 11,587 | **14,709** |
| tg conv | **318** (23.9) | 289 (21.3) | 280 (50.3) |
| tg struct | 1,024 (94.9) | **1,050** (97.9) | 481 (84.6) |
| tg prose | 208 (13.2) | 206 (13.3) | **284** (51.3) |

Draft length: Muse-Glimmer 14.7–14.9, Mistral-5-Nano 1.7–2.8.

## Community-1 preset (`--community`, cold, int8 KV)

| metric | muse-glimmer-1.5 | muse-glimmer-unc | mistral-5-nano |
|---|---:|---:|---:|
| prefill 16K t/s | 11,538 | 11,474 | **14,767** |
| prefill 64K t/s | 8,463 | 8,426 | **14,722** |
| decode conv t/s | 272.2 (19.3%) | **297.3** (21.8%) | 286.1 (51.2%) |
| decode struct t/s | **1,045.3** (97.1%) | 1,023.8 (95.3%) | 461.2 (79.7%) |
| decode prose t/s | 195.3 (11.8%) | 202.2 (12.7%) | **273.8** (50.8%) |
| decode (token-weighted) t/s | **543.8** | 536.4 | 398.3 |

Engine arguments for the community rows: `--gpu 0 --max-context 65742 --kv int8` (Muse-Glimmer),
`--gpu 0 --max-context 59375 --kv int8` (Mistral).

Community row JSON: `community_row_<tag>.json` (and `community/runs/<model>/<id>.json`).

## Notes

- Uncensored Muse-Glimmer tracks the official pack within noise on every row (differences are
  draft-acceptance jitter, not a structural change).
- Muse-Glimmer's struct acceptance (95–98%) and draft length (~14.9) make its structured-output
  decode ~2.2× faster than Mistral-5-Nano's, while Mistral wins on prefill (~1.28×) and prose decode.
- Each figure is one cold run (the community preset runs each fixture in a fresh engine process).

## Raw files

- `bench_<tag>.md` — standard run table
- `community_<tag>.txt` / `.err` — community preset table + row, stderr
- `community_row_<tag>.json` — parsed community row
- `logs_<tag>/`, `community_logs_<tag>/` — engine and draft logs
- Command: `basalt-bench --model <PACK> --gpu 0 --engine ./bin/basalt --fixtures data/bench/museglimmer -p 16384 -t conv,struct,prose -o md`
  (use `data/bench/mistral5` for Mistral-5-Nano)
