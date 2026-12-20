# Qwen4-35B-A3B 벤치마크 기록 (llama.cpp)

- 측정 일시: 2026-12-10 KST (`llama-bench`)
- 서버 로그 기간: 2026-12-04–2026-12-12
- 측정 환경: Apple M5 Max, 128 GB 통합 메모리, macOS arm64
- 서버/런타임: llama.cpp b12986 (`1.1.1-dev`, commit `78ab1ed22`)
- 모델 파일: Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf (현재 파일 기준)
- 양자화: Q4_K / UD-Q4_K_XL
- 실행 스크립트: 로컬 실행 스크립트
- 출처: 벤치마크 실행 기록 및 서버 로그

> 공식 수치는 base-model `llama-bench` 기록이며, 서버 로그는 실제 트래픽 예시입니다.

## 모델 개요

| 항목 | 값 |
|---|---|
| 가중치 파라미터(총) | 56.38 B (GGUF 저장 텐서 총계; 공식 모델 카드 기준 35B + 20B n-gram + 2B MTP) |
| 활성 파라미터 | 3B (공식 모델 카드·AA 표기; MoE 8 routed + 1 shared) |
| AA Intelligence Index | 24 (Xhigh, v5.1; Non-reasoning 14; 원본 모델/API 기준) |
| 원본 대비 top-1 일치율 | 93.20% (원본 BF16 대비 UD-Q4_K_XL; Unsloth, 11개 평가 세트) |
| 원본 대비 KDL/KLD | 평균 KLD 0.0375 (원본 BF16 대비 UD-Q4_K_XL; Unsloth, 11개 평가 세트) |
| 원본 모델 환각률 | 20.44% (AA-Omniscience v1.1 Non-Hallucination Rate 79.56%의 여집합; 원본 모델 Xhigh 기준) |
| 아키텍처 | qwen4exp, 40 main layers + 1 MTP, 256 experts (8 routed + 1 shared) |

- 출처: [Artificial Analysis](https://artificialanalysis.ai/models/qwen4-35b-a3b), [Unsloth Qwen4 문서](https://unsloth.ai/docs/models/qwen4#quantization-benchmarks), [공식 모델 카드](https://huggingface.co/Qwen/Qwen4-35B-A3B), [GGUF 메타데이터]
- AA·환각률은 원본 모델/API 기준이며, UD-Q4_K_XL 체크포인트의 독립 평가로 보면 안 됨. GGUF 텐서 총계와 active parameter 표기는 구분함.

## 1. 측정 대상 구성

| 항목 | 값 |
|---|---|
| 모델 | Qwen4-35B-A3B |
| 하드웨어 | Apple M5 Max, 128 GB 통합 메모리 |
| 소프트웨어 | llama.cpp b12986 / macOS arm64 |
| 양자화 | Q4_K / UD-Q4_K_XL |
| 벤치 컨텍스트 | `llama-bench` PP/TG 및 서버 로그 |
| 가속 | MTL,BLAS; 서버 로그 `draft-mtp` |

## 2. 측정 방법 및 출처

- 공식 기록 명령: `llama-bench -m MODEL_GGUF -ngl 999 -fa on -lm mmap -r 2 -p 512,2048,8192 -n 128,512,1024`.
- 서버 로그는 실제 요청의 prompt/eval timing을 수집한 기록.
- 별도 raw JSON은 확인되지 않음.
- 로그 수치는 통제된 벤치마크가 아니라 실제 사용 패턴의 예시.

## 3. 컨텍스트별 성능

### 공식 `llama-bench` 결과

| test | PP tok/s | TG tok/s | 비고 |
|---|---:|---:|---|
| pp512 | 1,973.13 ± 1.99 | — | r=2 |
| pp2048 | 2,156.07 ± 14.82 | — | r=2 |
| pp8192 | 2,080.15 ± 1.26 | — | r=2 |
| tg128 | — | 89.14 ± 0.04 | r=2 |
| tg512 | — | 89.16 ± 0.16 | r=2 |
| tg1024 | — | 89.34 ± 0.02 | r=2 |

측정 조건: `qwen4exp 35B.A3B Q4_K - Medium`, 33.74 GiB, 56.38 B parameters, `MTL,BLAS`, threads 6, `fa=1`, `lm=mmap`.

이 명령에는 서버의 MTP speculative decoding, LoRA, mmproj, reasoning budget 설정이 포함되어 있지 않아 전체 서빙 구성의 측정값으로 보면 안 됩니다.

### 서버 로그 예시(비통제)

| 출처 | 프롬프트 토큰 | PP t/s | 출력 토큰 | TG t/s | 비고 |
|---|---:|---:|---:|---:|---|
| 서버 로그 예시 1 | 176,229 | 1,518.48 | 106 | 93.67 | draft acceptance 69.318% |
| 서버 로그 예시 2 | 104,305 | 1,343.48 | 35 | 84.02 | draft acceptance 50.0% |
| 짧은 요청 로그 예시 | 27 | 37.43 | 20 | 71.71 | 짧은 요청 예시 |

모델 로드와 요청 처리 기록이 함께 남아 있으며, 실행별로 context, KV type, LoRA, reasoning budget 등이 다릅니다.

## 4. 배칭 결과

동시성 벤치마크는 기록되지 않았으며, 실제 트래픽 로그를 배칭 결과로 추정하지 않음.

| Batch size | TG tok/s | Speedup |
|---|---:|---:|
| 미측정 | 미측정 | 미측정 |

## 5. 메모리·자원 사용량

| 항목 | 값 |
|---|---|
| 벤치마크 Peak mem | 미측정 |
| 프로세스 RSS 기록 | 14.9 GB (시점 기록) |
| 호스트 메모리 | 128 GB |
| 시스템 여유 메모리 | 70% (시점 기록) |
| Swap used | 5,419.12 MiB (시점 기록) |

- 위 자원 수치는 벤치마크 Peak mem이 아니라 특정 시점의 프로세스/시스템 기록.

## 6. 모델 설정

| 설정 | 값 |
|---|---|
| 모델 아키텍처 | `qwen4exp` |
| 모델 context_length | 1,048,576 (GGUF 메타데이터) |
| alias | `qwen4-35b-a3b` |
| runtime context | `196608` (다른 로그에는 `131072`, `262144`도 있음) |
| parallel | `1` |
| GPU layers | `-ngl 999` |
| flash attention | `on` |
| load mode | `mmap` |
| speculative decoding | `draft-mtp`, `n-max 2` |
| LoRA/reasoning | `multilingual-fix-v3.1.gguf`, `--reasoning-budget 8192`, `--no-reasoning-preserve` |
| sampling(과거 프로세스 기록) | temp 1.0, top_p 0.95, top_k 20, min_p 0.0 |

현재 실행 스크립트도 존재하지만 파일 생성/수정 시점이 로그보다 늦어, 과거 실행 설정을 그대로 입증하는 자료로 보면 안 됩니다.

## 7. 요약 및 주의사항

- 공식 기록은 base-model `llama-bench` 결과이며, 서버의 MTP·LoRA·reasoning 설정을 모두 반영한 값은 아님.
- 로그 수치는 실제 사용 패턴을 보여주지만 통제된 비교 벤치마크가 아님.
- 배칭 결과와 Peak mem은 미측정. AA·환각률은 원본 모델 기준임.
- 과거 모델 디렉터리는 현재 환경에 없고, 현재 SSD 파일과의 바이트 단위 동일성은 checksum으로 확인되지 않음.
- 일부 서버 로그에는 thinking 설정 충돌로 인한 HTTP 500 기록이 있음.
- Muse-Glimmer 벤치마크 문서와는 별도로 구분됨.

## 원본 데이터

원본 기록과 로그는 로컬에 보관되어 있으며, 위키에는 로컬 경로를 노출하지 않습니다.

- 벤치마크 실행 명령 및 결과 기록
- 과거 서버 프로세스 기록
- 서버 로그
- 모델 파일 및 실행 스크립트
