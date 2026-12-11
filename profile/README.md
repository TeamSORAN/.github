![SORAN: 결정론적 경량 구조화 UI 그래프 기반 웹 UI 번역](https://raw.githubusercontent.com/TeamSORAN/soran-ui-translation/main/docs/assets/soran-hero-banner.png)

> 경희대학교 2026-2 데이터분석캡스톤디자인 <b>소란(SORAN)</b> 팀 공식 GitHub Organization입니다.

정적 주변 HTML 문맥에 의존하던 선행 웹 번역 연구(Joe & Shin, 2026)를 확장하여, <b>클릭 전·후 상호작용을 UI 그래프 구조로 포착하고 LLM 호출 없이 규칙 기반 DOM 파싱만으로 압축하는 결정론적 경량 구조화 UI 그래프</b>를 연구·구현했습니다.

## 핵심 연구 성과 한눈에 보기

| 항목 | 핵심 결과 |
| --- | --- |
| <b>자동 평가 LLM 선정</b> | 사람 평가(30문항 · 11명 · 1,012건 응답) 대비 오차가 가장 낮은 <code>qwen3.8-flash</code> 선정 (15개 후보 모델 중 1위, 전체 MAE <code>0.632727</code>) |
| <b>번역 품질 (200문항 종합)</b> | 제안 경량 UI 그래프 평균 <b><code>4.710 / 5.0</code> (전체 대조 방식 중 1위)</b> · 선행연구 <code>HTML QA</code>(<code>4.395</code>) 대비 <b><code>+0.315</code>점</b> 향상 · 홀드아웃 검증셋(100문항) 치명적 오역(2점) <b>0건</b> |
| <b>토큰 비용 효율</b> | 문항당 평균 <b><code>1,187.95</code> 토큰</b> (기존 그래프 에이전트 GraphPilot <code>108,266.04</code> tok 대비 <b>약 91배</b>, 클릭 전후 원시 HTML 맥락 <code>7,982.07</code> tok 대비 <b>약 6.7배</b> 절감) |
| <b>인라인 링크 처리</b> | 문장 내 인라인 링크 자동 판별 19건 중 <b>17건 만점(5점)</b>, <b>2점 0건</b> |

## 대표 저장소

- <a href="https://github.com/TeamSORAN/soran-ui-translation"><b><code>TeamSORAN/soran-ui-translation</code></b></a>: 결정론적 경량 구조화 UI 그래프 추출기, 200문항 대조·절제 실험 파이프라인, LLM Judge 선정 벤치마크, 정적 UI 번역 시연 데모

## 제안 구조 및 실제 스냅샷 번역 비교

![결정론적 경량 구조화 UI 그래프 구조도](https://raw.githubusercontent.com/TeamSORAN/soran-ui-translation/main/docs/assets/ui-graph-architecture.png)

![mathoverflow.net Press 번역 비교](https://raw.githubusercontent.com/TeamSORAN/soran-ui-translation/main/docs/assets/case-press-comparison.png)
