# NemoChonk-Nano-95B-A7B-Uncensored-oQ4e-mtp 벤치마크 (oMLX)

- 측정 일시: 2026-12-20 (oMLX 등록 기준)
- 측정 환경: M5 Max (40c), 128 GB, macOS 27.2.1
- 서버/런타임: oMLX v0.8.7
- 모델 파일: dsif2012/NemoChonk-Nano-95B-A7B-Uncensored-oQ4e-mtp (12 safetensors shards; 58,436,220,787 bytes, 54.42 GiB)
- 양자화: 4bit
- 실행 스크립트: oMLX 벤치마크 실제 스크립트 공개 평가 없음 (HF 공식 사용 예: hf download 및 omlx serve)
- 출처: oMLX 벤치마크 상세 페이지

> 현재 PC에서 재측정한 결과가 아니라, 워크스테이션에서 측정해 oMLX에 등록된 결과임. 아키텍처·서버 n_ctx·샘플링 시드 등은 oMLX 페이지에 제공되지 않음.

## 모델 개요

| 항목 | 값 |
|---|---|
| 가중치 파라미터(총) | 대상: 100,162,354,911개(약 100.162B; HF API 저장 텐서 메타데이터 기준), 원본 Preview: 95.2B(제조사 공개 값) |
| 활성 파라미터 | 6.7B (원본 Preview 기준; 대상 체크포인트 재계산 값 없음) |
| AA Intelligence Index | 35.7 (v5.0.2; 원본 Preview 기준; 대상 uncensored oQ4e-mtp 자체 평가 없음) |
| 원본 대비 top-1 일치율 | 대상 체크포인트 공개 평가 없음 (0xSero Preview-Obliterated v4의 86.78%는 다른 체크포인트 참고값) |
| 원본 대비 KDL/KLD | 대상 체크포인트 공개 평가 없음 (OpenUncensored v1 BF16의 0.031 KL/token 및 0xSero v4의 0.1458 nats는 참고값) |
| 원본 모델 환각률 | 17.6% (AA-Omniscience v1.1 Non-hallucination 82.4%의 여집합; 원본 Preview 기준) |
| 아키텍처 | MoE, 72 sublayers, 512 routed experts(top-10)+shared expert, GDP linear-attention hybrid, MTP |

- 대상 체크포인트 메타데이터: [Hugging Face API](https://huggingface.co/api/models/dsif2012/NemoChonk-Nano-95B-A7B-Uncensored-oQ4e-mtp?blobs=true)
- 출처: [Mistral 모델 카드](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview#benchmarks), [AA-Omniscience 방법론](https://artificialanalysis.ai/evaluations/omniscience), [대상 체크포인트](https://huggingface.co/dsif2012/NemoChonk-Nano-95B-A7B-Uncensored-oQ4e-mtp)
- AA score와 환각률은 원본 Preview 기준이며, uncensored 양자화 체크포인트의 독립 AA 평가가 아님. 환각률은 `100 − 비환각률`로 계산한 값임.
- 비교 지표 참고값(대상 체크포인트가 아님):
  - [OpenUncensored uncensored 카드](https://huggingface.co/OpenUncensored/NemoChonk-Nano-95B-A7B-Uncensored#results)는 원본 Preview와의 비교에서 uncensored v1 BF16의 `Drift on 50 harmless prompts`를 32토큰당 KL per token 기준으로 0.031으로 보고함. 현재 v2 weights나 대상 oQ4e-mtp의 값이 아님.
  - [0xSero의 다른 NemoChonk abliterated 변형](https://huggingface.co/0xSero/NemoChonk-Nano-95B-A7B-Preview-Obliterated#benchmark-summary-matched-2x-rtx-pro-6000-blackwell-sm120-tp-2-k2-mtp)은 원본 대비 top-1 agreement 86.78%, aligned Seq-KL 0.1458 nats를 보고함. 대상 oQ4e-mtp의 값이 아님.

## 1. 측정 대상 구성

| 항목 | 값 |
|---|---|
| 모델 | NemoChonk-Nano-95B-A7B-Uncensored-oQ4e-mtp |
| 하드웨어 | M5 Max (40c), 128 GB, GPU 코어 40개 |
| 소프트웨어 | oMLX v0.8.7 / macOS 27.2.1 |
| 양자화 | 4bit |
| 벤치 컨텍스트 | Code (Python) |
| 가속 | Lightning MTP (`mtp_enabled=true`) |

## 2. 측정 방법 및 출처

- oMLX `My Submissions`와 각 context별 상세 페이지에 등록된 결과를 기준으로 함.
- 수집한 지표: context별 PP tok/s, TG tok/s, TTFT, peak memory, 배칭 결과, 자원 사용량, 모델 설정 Raw JSON.
- 원본 측정 엔드포인트, 고정 시드, 샘플링 조건은 oMLX 페이지에 명시되지 않음.

## 3. 컨텍스트별 성능

| 컨텍스트 | 토큰 수 | PP tok/s | TG tok/s | TTFT | Peak mem |
|---|---:|---:|---:|---:|---:|
| [1k](https://omlx.ai/benchmarks/performance/8usg5onl) | 1,024 | 2,662 | 93.2 | 385 ms | 56.5 GB |
| [4k](https://omlx.ai/benchmarks/performance/97rs7288) | 4,096 | 3,270 | 83.6 | 1,253 ms | 57.8 GB |
| [8k](https://omlx.ai/benchmarks/performance/22odh45k) | 8,192 | 3,285 | 115.8 | 2,494 ms | 57.8 GB |
| [16k](https://omlx.ai/benchmarks/performance/a7c2yjkp) | 16,384 | 3,288 | 101.5 | 4,983 ms | 57.8 GB |
| [32k](https://omlx.ai/benchmarks/performance/gygtqnz1) | 32,768 | 3,241 | 86.4 | 10,111 ms | 58.0 GB |

## 4. 배칭 결과

oMLX 상세 페이지에 함께 표시된 배칭 결과이며, context별 조건은 별도 명시되지 않음.

| Batch size | TG tok/s | Speedup |
|---|---:|---:|
| 1× | 93.2 | 1.00× |
| 2× | 118.1 | 1.27× |
| 4× | 179.0 | 1.92× |

## 5. 메모리·자원 사용량

| 컨텍스트 | Peak mem | MLX active peak | MLX cache peak | System used peak | System wired peak |
|---|---:|---:|---:|---:|---:|
| 1k | 56.5 GB | 54.60 GB | 0.24 GB | 69.55 GB | 60.83 GB |
| 4k | 57.8 GB | 57.49 GB | 0.80 GB | 70.79 GB | 61.88 GB |
| 8k | 57.8 GB | 57.28 GB | 1.12 GB | 71.44 GB | 62.50 GB |
| 16k | 57.8 GB | 57.60 GB | 0.99 GB | 71.33 GB | 62.57 GB |
| 32k | 58.0 GB | 57.75 GB | 1.01 GB | 71.45 GB | 62.63 GB |

- Peak footprint: 59.24 GB (공통)
- Total RAM: 128 GB
- CPU avg: 3.5–7.1%, GPU avg: 87.4–96.2%
- Thermal: Nominal

## 6. 모델 설정

oMLX 상세 페이지에 기록된 주요 설정:

| 설정 | 값 |
|---|---|
| `benchmark_context` | Code (Python) |
| `force_sampling` | false |
| `thinking_budget_enabled` | false |
| `guided_grammar_enabled` | false |
| `turboquant_kv_enabled` | false |
| `turboquant_kv_scheme` | turboquant |
| `turboquant_kv_bits` | 4 |
| `turboquant_skip_last` | true |
| `activation_fp16_enabled` | false |
| `moe_expert_offload_enabled` | false |
| `moe_expert_offload_resident_fraction` | 0.25 |
| `specprefill_enabled` | false |
| `dflash_enabled` | false |
| `mtp_enabled` | true |

전체 35개 설정과 Raw JSON은 [1k 상세 페이지](https://omlx.ai/benchmarks/performance/8usg5onl)에서 확인 가능.

## 7. 요약 및 주의사항

- 1k부터 32k까지의 컨텍스트 성능과 배칭 결과를 수집함.
- oMLX 페이지에 모델 아키텍처, 모델 파일명·크기, 서버 context, 샘플링 시드, 실행 스크립트가 없어 추정하지 않음.
- 배칭 결과의 context별 조건은 상세 페이지에 별도 명시되지 않음.
- 다른 모델 결과와 비교할 때 oMLX 소프트웨어 버전 차이(본 페이지 v0.8.7)를 고려해야 함.

## 원본 데이터

- context별 상세 페이지는 위 성능 표의 링크에서 확인 가능.
