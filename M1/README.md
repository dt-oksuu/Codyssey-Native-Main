# 미션 1: LLM 비교와 채용 공고 분석 프롬프트 설계

채용 공고와 기업을 분석해 지원 전략을 제안하는 AI(핏 코치)를 설계하고, 모델 3종(Gemini, GPT 6, Claude Opus 5.5)을 같은 기준으로 비교한 기록입니다.

## 읽는 순서

1. [docs/model-comparison.md](docs/model-comparison.md) — 모델 3종 비교표, 환각 검증, 선정 결론
2. [docs/system-design.md](docs/system-design.md) — 페르소나, 프롬프트, Few-shot 비교, 검증 전략, v1 → v2 개선 이력
3. [docs/run-log.md](docs/run-log.md) — 선정 모델과의 작업 기록과 대화 전문
4. [docs/unresolved.md](docs/unresolved.md) — 끝내 해결하지 못한 과업과 막힌 이유

## 참고 자료

- [docs/raw/zero-shot/](docs/raw/zero-shot/) — 모델별 Zero-shot 실행 결과 원문
- [docs/raw/screenshots/](docs/raw/screenshots/) — Few-shot 실행 화면, 반복 입력 확인 화면

> 공고 원문은 PFCT 채용 공고(2026-11-30 복사)이며, 경력 메모는 회사명을 지운 익명 자료입니다.
