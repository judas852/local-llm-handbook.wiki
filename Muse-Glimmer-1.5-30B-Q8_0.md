# Muse-Glimmer-1.5-30B Q8_0 벤치마크 (llama-server)

- 측정 일시: 2026-12-20 00:12–00:20 KST
- 측정 환경: Apple M5 Max, 128 GiB 통합 메모리, macOS arm64 (darwin 27.2.0)
- 서버/런타임: llama.cpp b13507 llama-server, Metal GPU 전체 offload
- 모델 파일: Muse-Glimmer-1.5-30B-Q8_0.gguf
- 양자화: Q8_0
- 실행 스크립트: 로컬 실행 스크립트
- 출처: 로컬 벤치마크 기록

> 측정 후 서버는 미변경·정상 상태(슬롯 4개 모두 유휴).

## 모델 개요

| 항목 | 값 |
|---|---|
| 가중치 파라미터(총) | 27.85B dense (모델 파일 표기) |
| 활성 파라미터 | 27.85B (dense text backbone; MoE 아님) |
| AA Intelligence Index | 31 (v5.1; 원본 Muse Glimmer 1.5 Xhigh 기준, Q8_0 자체 평가 없음) |
| 원본 대비 top-1 일치율 | 99.285% (원본 BF16 대비 Q8_0; AtomicChat, 16×2,048 tokens) |
| 원본 대비 KDL/KLD | 평균 KLD 0.00049, median 0.000079 (원본 BF16 대비 Q8_0; AtomicChat) |
| 원본 모델 환각률 | 33.92% (AA-Omniscience v1.1 Non-Hallucination Rate 66.08%의 여집합; 원본 모델 Xhigh 기준) |
| 아키텍처 | 52층, GQA(KV head 2, head 32, key/value length 128), `sliding_window=2048` + 일부 글로벌 레이어 |

- 출처: [Artificial Analysis](https://artificialanalysis.ai/models/muse-glimmer-1-5), [AtomicChat 모델 카드](https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-GGUF), [AtomicChat 결과](https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-GGUF/raw/main/results.json), [로컬 모델 메타데이터]
- Q8_0 자체의 AA Intelligence Index·AA-Omniscience 평가는 없음.

## 1. 측정 대상 구성

| 항목 | 값 |
|---|---|
| 모델 | Muse-Glimmer-1.5-30B-Q8_0 |
| 하드웨어 | Apple M5 Max, 128 GiB 통합 메모리 |
| 소프트웨어 | llama.cpp b13507 / macOS arm64 |
| 양자화 | Q8_0 |
| 벤치 컨텍스트 | 프리필·디코드·컨텍스트 길이·동시성 |
| 가속 | Metal GPU 전체 offload, draft-dflash2 |

## 2. 측정 방법 및 출처

- `/completion` 엔드포인트에 `cache_prompt: false`, `ignore_eos: true`, 고정 시드로 요청하고 응답의 `timings` 필드를 수집.
- 동시성 테스트는 동일 프롬프트·동일 시드로 2회 반복해 재현성 확인.
- 채팅 테스트는 `/v1/chat/completions`를 사용(기본 reasoning `xhigh`, `max_tokens=32`).
- 표의 "수용률"은 `draft_n_accepted / draft_n` 비율.
- 원본 출처: 로컬 벤치마크 기록 및 원본 JSON(로컬 보관).

## 3. 컨텍스트별 성능

### 프리필(Prompt Processing)

| 프롬프트 토큰 | PP tok/s | 프리필 시간 | 출력 토큰 | 출력 중 TG tok/s | 수용률 |
|---:|---:|---:|---:|---:|---:|
| 395 | 604.9 | 0.65 s | 32 | 109.1 | 73.7% |
| 1,574 | 759.9 | 2.07 s | 32 | 51.6 | 30.5% |
| 6,272 | 791.3 | 7.93 s | 32 | 141.7 | 100.0% |
| 25,097 | 738.7 | 33.98 s | 64 | 130.6 | 100.0% |
| 50,181 | 674.0 | 74.45 s | 64 | 92.0 | 81.7% |

- 6K 부근까지 **~790 tok/s**, 25K에서 739, 50K에서 674 tok/s로 완만하게 감소.
- 약 131K 최대 컨텍스트도 대략 3분 내외로 채울 수 있는 수준.
- 위 표의 TG 값은 반복 텍스트 프롬프트를 이어 생성한 결과라 수용률이 높게 나온 편.

### 디코드(Token Generation)

스펙큘레이티브 디코딩이 항상 켜져 있으므로 **생성 내용의 draft 수용률에 따라 속도가 크게 변동**한다.

#### 자연 텍스트 생성 (짧은 컨텍스트, 출력 192 토큰, 시드 100/101/102)

| 실행 | 수용률 | accepted/generated | TG tok/s | wall |
|---|---:|---:|---:|---:|
| decode_natural_1 | 22.1% | 146/661 | 45.64 | 4.47 s |
| decode_natural_2 | 15.1% | 132/874 | 34.69 | 5.74 s |
| decode_natural_3 | 9.7% | 111/1141 | 25.87 | 7.62 s |

#### 반복·구조화 텍스트 생성 (출력 192 토큰)

| 실행 | 수용률 | accepted/generated | TG tok/s | wall |
|---|---:|---:|---:|---:|
| decode_repetitive_1 | 99.4% | 179/180 | 166.46 | 1.55 s |
| decode_repetitive_2 | 37.8% | 162/429 | 69.60 | 3.14 s |

#### 채팅 엔드포인트 (`/v1/chat/completions`, 기본 reasoning `xhigh`)

| 프롬프트 토큰 | 출력 토큰 | 수용률 | PP tok/s | TG tok/s | wall |
|---:|---:|---:|---:|---:|---:|
| 156 (템플릿 포함) | 32 | 23.2% (22/95) | 351.9 | 39.73 | 1.23 s |

**정리:** 일반 산문 생성 기준 단일 스트림 **25–45 tok/s**, 수용률이 낮은 창의적 텍스트는 ~25 tok/s, 반복적·정형 텍스트는 최대 **166 tok/s**까지 도달.

### 컨텍스트 길이 영향

동일 프롬프트(시드 1234) + 동일 생성 지시(160 토큰)로 컨텍스트 길이만 다르게 비교:

| 컨텍스트 | PP tok/s | TG tok/s | 수용률 | wall |
|---|---:|---:|---:|---:|
| 31 토큰 | — | 25.01 | 9.2% (90/977) | 6.62 s |
| 25,700 토큰 | 736.3 | 26.29 | 14.6% (108/742) | 41.01 s |

- 긴 컨텍스트에서 디코드 속도 저하가 관찰되지 않음(SWA 2048 구조로 주목 구간이 제한되기 때문).
- 25.7K 프리필에 약 34.9초 소요(736 tok/s).

## 4. 배칭 결과

동일 프롬프트·시드 999, 출력 128 토큰, 2회 반복:

| 동시 요청 수 | 요청당 TG tok/s | 집계 TG tok/s | wall | 단일 대비 | 수용률 |
|---:|---:|---:|---:|---:|---:|
| 1 | 24.42 | 24.0 | 5.33–5.35 s | 1.00× | 8.8% |
| 2 | 11.20 | 22.1 | 11.57–11.58 s | **0.92×** | 9.2% |
| 3 | 10.20 | 30.2 | 12.71 s | 1.26× | 9.2% |
| 4 | 10.06 | 39.7 | 12.91 s | **1.65×** | 9.2% |

- 2회 반복 모두 동일한 수치로 재현됨.
- **동시 2요청은 집계 이득이 없고**, 4요청에서야 1.65배가 됨.
- 4요청 시 wall time(12.91 s)이 1요청(5.33 s)의 약 2.4배에 불과하므로, 4슬롯을 채워 쓰는 것이 처리량상 유리.
- 이는 `draft-dflash2` 스펙큘레이티브 디코딩과 배칭이 결합된 이 빌드/설정의 스케줄링 특성으로 보임.
- 스펙큘레이티브를 끈 상태와의 비교는 서버 재시작이 필요해 미수행.

## 5. 메모리·자원 사용량

| 항목 | 값 |
|---|---|
| llama-server RSS | 약 40.8 GiB (모델 29.6 + draft 3.0 + mmproj 2.1 GB + KV/버퍼) |
| 측정 후 시스템 여유 메모리 | 약 68 GiB (페이지 free 4.47M × 16 KiB) |
| 벤치마크 중 오류/OOM | 없음 (`graphs reallocs = 0`) |

- 컨텍스트별 Peak mem, CPU/GPU 평균 사용률, Thermal 기록은 미측정.

## 6. 모델 설정

| 설정 | 값 |
|---|---|
| 아키텍처 | 52층, GQA(KV head 2, head 32, key/value length 128), `sliding_window=2048` + 일부 글로벌 레이어, n_ctx_train 1,048,576 |
| 서버 n_ctx | 131072, slots 4, `kv_unified=true` |
| 스펙큘레이티브 디코딩 | `--spec-type draft-dflash2`, draft 모델 `dflash-Muse-Glimmer-1.5-30B-Q8_0.gguf`, `n_max=15` — 항상 켜짐 |
| 멀티모달 | `mmproj-Muse-Glimmer-1.5-30B-Q8_0.gguf` 로드됨 — 비전 벤치마크는 미측정 |
| 샘플링(테스트 시) | temp 0.8, top_p 0.95, top_k 64, 고정 시드 |
| reasoning effort | 기본 `xhigh` |

## 7. 요약 및 주의사항

- 프리필: **~700–790 tok/s** (50K 토큰에서도 674 tok/s)
- 디코드: **자연 텍스트 25–45 tok/s**, 정형 텍스트 최대 **166 tok/s** — draft 수용률(9%→99%)에 따라 6–7배 변동
- 긴 컨텍스트(25.7K)에서 디코드 저하 없음
- 동시성: 2요청 이득 없음, 4요청에서 1.65배
- 디코드 수치는 스펙큘레이티브 디코딩이 켜진 상태의 값이며, 요청 파라미터로는 끌 수 없음(서버 옵션).
- 비전(mmproj) 인코딩/처리 성능은 측정하지 않음.
- 결과 JSON 원본은 로컬 임시 저장소에 보관되어 있음.

## 원본 데이터

원본 기록과 JSON은 로컬에 보관되어 있으며, 위키에는 로컬 경로를 노출하지 않습니다.

- 벤치마크 실행 기록 및 원본 JSON
- 서버 설정 기록
