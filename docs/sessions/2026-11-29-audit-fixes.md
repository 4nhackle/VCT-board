# 2026-11-29 점검 수정: 배포 막힘, 상태 판정, 문서 정리

## 목적
`coding` 폴더 점검에서 찾은 VCT-board 문제를 고친다. 용도가 다른 항목을 한 회차에 묶은 것은 사용자 지시("그냥 다 고치고…")에 따랐다.

## 원인
- 11/26 3번, 11/27 1번의 Pages 배포가 "쓰이지 않는 낡은 번역" 시험에서 실패했다. 낡은 번역은 화면에 영향이 없고 `validate.mjs` 가 이미 경고한다.
- "계약 종료" 상태를 화면이 읽지 못해 코치 2명이 "확인 필요"로 나왔다.
- 저장소에 `package.json` 이 없어 로컬에서는 상위 폴더의 것이 적용되고 Node 가 모듈 형식 경고를 냈다.

## 바꾼 파일
- `scripts/test/i18n.test.mjs`: 낡은 번역 단언을 지웠다. 번역 검사와 영문 몸말 한글 검사는 그대로 배포를 막는다.
- `scripts/test/tools.test.mjs`: 낡은 번역은 경고·종료 0, "계약 종료" 판정 시험 1개 추가.
- `js/model/status.js`: "계약 종료"를 팀 떠남으로 읽는다. "계약 종료 예정"은 그대로 확인 필요.
- `package.json`: `"type": "module"`.
- `CLAUDE.md`: 지난 11/2~11/16 병합 회피 시간 삭제.
- `docs/instructions/README.md`: PR 30·31 완료 표시(PR 57).

## 결정과 이유 (2026-11-29 사용자 승인: 시험 통과 후 병합)
- "활동 중단" 상태(선수 1명)는 새 분류가 필요해 바꾸지 않았다.
- `data/` 는 손으로 고치지 않았다.

## 확인 결과
- `node scripts/test.mjs` 184개 통과, `node scripts/validate.mjs` 오류 0(경고 875), `node scripts/css-check.mjs` 통과, `node scripts/build.mjs <임시 폴더>` 통과.

## 남은 일
- 시트: "활동 중단" 상태, 선수 날짜 불일치, 번역 누락, 팀 약칭(`docs/instructions/team-short-backfill-once.md`).
