# Team SORAN (소란)

> 경희대학교 2026-2 데이터분석캡스톤디자인 **소란(SORAN)** 팀 공식 GitHub Organization입니다.

웹 애플리케이션의 버튼·메뉴·링크처럼 1–2단어로 짧은 UI 문구를 번역할 때 발생하는 다의성·오역 문제를 해결하기 위해, **클릭 전·후 DOM 관찰 데이터를 LLM 호출 없이 규칙 기반으로 압축하는 결정론적 경량 구조화 UI 그래프**를 연구·구현했습니다.

## 핵심 연구 성과 한눈에 보기

| 항목 | 핵심 결과 |
| --- | --- |
| **자동 평가 LLM 선정** | 사람 평가(30문항 · 11명 · 1,012건 응답) 대비 오차가 가장 낮은 `qwen3.8-flash` 선정 (15개 후보 모델 중 1위, 전체 MAE `0.632727`) |
| **번역 품질 (200문항 종합)** | 제안 경량 UI 그래프 평균 **`4.710 / 5.0` (10개 대조 방식 중 1위)** · 홀드아웃 검증셋(100문항) 치명적 오역(2점) **0건** |
| **토큰 비용 효율** | 문항당 평균 **`1,187.95` 토큰** — 기존 그래프 에이전트(GraphPilot, `108,266.04` tok) 대비 **약 91배**, 클릭 전후 원시 HTML 맥락(`7,982.07` tok) 대비 **약 6.7배** 절감 |
| **인라인 링크 처리** | 문장 내 인라인 링크 자동 판별 19건 중 **17건 만점(5점)**, **2점 0건** |

## 대표 저장소

- **[`TeamSORAN/soran-ui-translation`](https://github.com/TeamSORAN/soran-ui-translation)** — 결정론적 경량 구조화 UI 그래프 추출기, 200문항 대조·절제 실험 파이프라인, LLM Judge 선정 벤치마크, 정적 UI 번역 시연 데모

## 제안 구조 및 실제 스냅샷 번역 비교

![결정론적 경량 구조화 UI 그래프 구조도](https://raw.githubusercontent.com/TeamSORAN/soran-ui-translation/main/docs/assets/ui-graph-architecture.png)

![mathoverflow.net Press 번역 비교](https://raw.githubusercontent.com/TeamSORAN/soran-ui-translation/main/docs/assets/case-press-comparison.png)
