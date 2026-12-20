# Qwen3.8-Flash-Next-Uncensored-oQ5e-mtp 벤치마크 (oMLX)

- 측정 일시: 2026-12-13 (oMLX 등록 기준)
- 측정 환경: M5 Max (40c), 128 GB, macOS 27.2.1
- 서버/런타임: oMLX v0.8.5
- 모델 파일: mlx-community/Qwen3.8-Flash-Next-Uncensored-oQ5e-mtp (25 safetensors shards; 128,544,132,081 bytes, 119.72 GiB)
- 양자화: 5bit
- 실행 스크립트: oMLX v0.8.5 벤치마크 실제 스크립트 공개 평가 없음 (공개 recipe는 설정 JSON만 제공)
- 출처: oMLX 벤치마크 상세 페이지

> 현재 PC에서 재측정한 결과가 아니라, 워크스테이션에서 측정해 oMLX에 등록된 결과임. 아키텍처·서버 n_ctx·샘플링 시드 등은 oMLX 페이지에 제공되지 않음.

## 모델 개요

| 항목 | 값 |
|---|---|
| 가중치 파라미터(총) | 대상: 약 180B as stored(HF API logical total 179,999,981,459), 베이스: 125B transformer + 51.2B n-gram table |
| 활성 파라미터 | 약 6B (대상 oQ5e-mtp 체크포인트 모델 카드 기재; 토큰당 활성 파라미터) |
| AA Intelligence Index | 28.2 (v5.0.2; 베이스 Qwen3.8-Flash-Next 기준; 대상 uncensored oQ5e-mtp 자체 평가 없음) |
| 원본 대비 top-1 일치율 | 대상 체크포인트 공개 평가 없음 (AtomicChat의 다른 GGUF 빌드 값 미사용) |
| 원본 대비 KDL/KLD | 대상 체크포인트 공개 평가 없음 (AtomicChat의 다른 GGUF 빌드 값 미사용) |
| 원본 모델 환각률 | 46.8% (AA-Omniscience v1.1 Non-hallucination 53.2%의 여집합; 베이스 Qwen3.8-Flash-Next 기준) |
| 아키텍처 | Qwen4ExpForConditionalGeneration, 48 layers, hybrid attention, 512 experts(top-10)+shared, vision/video, MTP |

- 대상 체크포인트 메타데이터: [Hugging Face API](https://huggingface.co/api/models/mlx-community/Qwen3.8-Flash-Next-Uncensored-oQ5e-mtp?blobs=true)
- 출처: [OrcaRouter 모델 카드](https://huggingface.co/orcarouter/Qwen3.8-Flash-Next-Uncensored), [Mistral AA 비교표](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview#benchmarks), [AA-Omniscience 방법론](https://artificialanalysis.ai/evaluations/omniscience), [대상 체크포인트](https://huggingface.co/mlx-community/Qwen3.8-Flash-Next-Uncensored-oQ5e-mtp)
- AA score와 환각률은 베이스 모델 기준이며, uncensored/oQ5e 체크포인트의 독립 AA 평가가 아님. 환각률은 `100 − 비환각률`로 계산한 값임.
- 비교 지표 참고값(대상 체크포인트가 아님): [AtomicChat uncensored GGUF 카드](https://huggingface.co/AtomicChat/Qwen3.8-Flash-Next-Uncensored-GGUF#the-builds)는 원본 비수정 BF16 대비 baked GGUF builds의 same top-1/Mean KLD를 IQ4_XS 87.8%/0.113, Q4_K_M 91.1%/0.060, Q5_K_M 93.0%/0.037로 보고함. 대상 oQ5e-mtp의 값은 아님.

## 1. 측정 대상 구성

| 항목 | 값 |
|---|---|
| 모델 | Qwen3.8-Flash-Next-Uncensored-oQ5e-mtp |
| 하드웨어 | M5 Max (40c), 128 GB, GPU 코어 40개 |
| 소프트웨어 | oMLX v0.8.5 / macOS 27.2.1 |
| 양자화 | 5bit |
| 벤치 컨텍스트 | Code (Python) |
| 가속 | Lightning MTP (`mtp_enabled=true`) |

## 2. 측정 방법 및 출처

- oMLX `My Submissions`와 각 context별 상세 페이지에 등록된 결과를 기준으로 함.
- 수집한 지표: context별 PP tok/s, TG tok/s, TTFT, peak memory, 배칭 결과, 자원 사용량, 모델 설정 Raw JSON.
- 원본 측정 엔드포인트, 고정 시드, 샘플링 조건은 oMLX 페이지에 명시되지 않음.

## 3. 컨텍스트별 성능

| 컨텍스트 | 토큰 수 | PP tok/s | TG tok/s | TTFT | Peak mem |
|---|---:|---:|---:|---:|---:|
| [1k](https://omlx.ai/benchmarks/performance/4o192ns8) | 1,024 | 603.5 | 51.2 | 1,697 ms | 85.2 GB |
| [4k](https://omlx.ai/benchmarks/performance/h53x2mrc) | 4,096 | 1,698 | 67.7 | 2,413 ms | 85.6 GB |
| [8k](https://omlx.ai/benchmarks/performance/22zreuc2) | 8,192 | 1,997 | 77.6 | 4,103 ms | 86.5 GB |
| [16k](https://omlx.ai/benchmarks/performance/mjefkdz1) | 16,384 | 2,760 | 79.1 | 5,936 ms | 87.7 GB |

## 4. 배칭 결과

oMLX 상세 페이지에 함께 표시된 배칭 결과이며, context별 조건은 별도 명시되지 않음.

| Batch size | TG tok/s | Speedup |
|---|---:|---:|
| 1× | 51.2 | 1.00× |
| 2× | 82.8 | 1.62× |
| 4× | 103.3 | 2.02× |

## 5. 메모리·자원 사용량

| 컨텍스트 | Peak mem | MLX active peak | MLX cache peak | System used peak | System wired peak |
|---|---:|---:|---:|---:|---:|
| 1k | 85.2 GB | 84.99 GB | 0.64 GB | 98.02 GB | 89.13 GB |
| 4k | 85.6 GB | 85.57 GB | 1.28 GB | 98.62 GB | 89.63 GB |
| 8k | 86.5 GB | 86.49 GB | 2.04 GB | 100.67 GB | 91.64 GB |
| 16k | 87.7 GB | 87.37 GB | 2.72 GB | 101.90 GB | 92.86 GB |

- Peak footprint: 90.31 GB (공통)
- Total RAM: 128 GB
- CPU avg: 5.5–8.2%, GPU avg: 65.9–91.6%
- Thermal: Nominal

## 6. 모델 설정

oMLX 상세 페이지에 기록된 주요 설정:

| 설정 | 값 |
|---|---|
| `benchmark_context` | Code (Python) |
| `max_context_window` | 262144 |
| `temperature` | 1 |
| `top_p` | 0.95 |
| `top_k` | 20 |
| `force_sampling` | false |
| `thinking_budget_enabled` | false |
| `guided_grammar_enabled` | false |
| `turboquant_kv_enabled` | false |
| `turboquant_kv_scheme` | turboquant |
| `turboquant_kv_bits` | 4 |
| `turboquant_skip_last` | true |
| `a8_prefill_enabled` | false |
| `a8_prefill_min_tokens` | 128 |
| `activation_fp16_enabled` | false |
| `qwen4_ple_ssd_offload` | false |
| `moe_expert_offload_enabled` | false |
| `moe_expert_offload_resident_fraction` | 0.25 |
| `specprefill_enabled` | false |
| `dflash_enabled` | false |
| `mtp_enabled` | true |
| `vlm_mtp_enabled` | false |
| `loopcd_enabled` | false |

전체 40개 설정과 Raw JSON은 [1k 상세 페이지](https://omlx.ai/benchmarks/performance/4o192ns8)에서 확인 가능.

## 7. 요약 및 주의사항

- 1k부터 16k까지의 컨텍스트 성능과 배칭 결과를 수집함.
- oMLX 페이지에 모델 아키텍처, 모델 파일명·크기, 서버 context, 샘플링 시드, 실행 스크립트가 없어 추정하지 않음.
- 배칭 결과의 context별 조건은 상세 페이지에 별도 명시되지 않음.
- 다른 모델 결과와 비교할 때 oMLX 소프트웨어 버전 차이(본 페이지 v0.8.5)를 고려해야 함.

## 원본 데이터

- context별 상세 페이지는 위 성능 표의 링크에서 확인 가능.
