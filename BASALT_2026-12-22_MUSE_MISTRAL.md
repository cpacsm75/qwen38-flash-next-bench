# Muse-Glimmer-1.5-30B / Mistral-5-Nano 벤치 — Basalt 0.10.0 (2026-12-22)

단일 RTX 5090 (32 GB, 450 W), Basalt v0.10.0 (build `a4cfc94f79`), Ryzen 7 9800X3D, 184 GiB RAM, Linux.
단위는 tok/s, 괄호는 draft 채택률(%). 원자료·로그·community row JSON은 [`2026-12-22_glimmer_mistral/`](2026-12-22_glimmer_mistral/README.md).

## 측정 팩

| 태그 | 팩 | 양자화 | 크기 |
|---|---|---|---:|
| `muse-glimmer-1.5` | `Muse-Glimmer-1.5-30B-NVFP4.basalt` (공식) | NVFP4 | 19.3 GB |
| `muse-glimmer-unc` | `Muse-Glimmer-1.5-30B-NVFP4-Uncensored.basalt` (pfrdn 비검열) | NVFP4 | 19.3 GB |
| `mistral-5-nano` | `Mistral-5-Nano-Preview-MXFP4.basalt` | MXFP4 | 56 GB |

## 표준 런 — `-p 16384 -t conv,struct,prose` (엔진 기본값)

| test | muse-glimmer-1.5 | muse-glimmer-unc | mistral-5-nano |
|---|---:|---:|---:|
| pp16384 | 11,693 | 11,587 | **14,709** |
| tg conv | **318** (23.9) | 289 (21.3) | 280 (50.3) |
| tg struct | 1,024 (94.9) | **1,050** (97.9) | 481 (84.6) |
| tg prose | 208 (13.2) | 206 (13.3) | **284** (51.3) |

draft len: 글리머 14.7~14.9, 미스트랄 1.7~2.8.

## Community-1 프리셋 (`--community`, 콜드, int8 KV)

| 지표 | muse-glimmer-1.5 | muse-glimmer-unc | mistral-5-nano |
|---|---:|---:|---:|
| prefill 16K | 11,538 | 11,474 | **14,767** |
| prefill 64K | 8,463 | 8,426 | **14,722** |
| decode conv | 272.2 (19.3%) | **297.3** (21.8%) | 286.1 (51.2%) |
| decode struct | **1,045.3** (97.1%) | 1,023.8 (95.3%) | 461.2 (79.7%) |
| decode prose | 195.3 (11.8%) | 202.2 (12.7%) | **273.8** (50.8%) |
| decode 가중합 | **543.8** | 536.4 | 398.3 |

엔진 인자: `--gpu 0 --max-context 65742 --kv int8` (글리머), `--gpu 0 --max-context 59375 --kv int8` (미스트랄).

## 해석

- **비검열 글리머 = 정품과 동급.** 모든 행에서 차이가 draft 채택률 지터 범위. 비검열 전환 비용은 사실상 없음.
- **구조화(struct) 출력은 글리머 압승** — accept 95~98%, draft len 14.9 → 미스트랄(79.7~84.6%, len 2.8)보다 2.2배 빠름.
- **prefill·prose 디코드는 미스트랄 우위** — prefill 16K/64K 모두 ~1.28배, prose 디코드 ~1.35배. 미스트랄은 64K에서도 prefill 속도가 16K와 거의 같음(14,722 vs 14,767).
- 각 수치는 콜드 1회 측정이고, community 프리셋은 픽스처마다 새 엔진 프로세스로 돌린다.

## 재현

```sh
systemctl --user stop basalt.service
cd /data/basalt/basalt-v0.10.0-linux-x64
export LD_LIBRARY_PATH=/data/cuda-13.1/root/usr/local/cuda-13.1/targets/x86_64-linux/lib
./bin/basalt-bench --model /data/models/museglimmer/Muse-Glimmer-1.5-30B-NVFP4.basalt \
  --gpu 0 --engine ./bin/basalt --fixtures ./data/bench/museglimmer \
  -p 16384 -t conv,struct,prose -o md
# 공식 표 행:
./bin/basalt-bench --model <PACK> --submitter cpacsm75 --community-dir <OUT> \
  --fixtures ./data/bench/museglimmer --logs <OUT>/logs --community
```

주의: 픽스처는 모델 토크나이저별 폴더(`data/bench/museglimmer`, `data/bench/mistral5`)를 써야 한다.
루트 `data/bench`(qwen 토크나이저, 248069)는 글리머(어휘 202048)에서 거부된다.
