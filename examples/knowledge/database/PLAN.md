# PLAN · 검증 계획 제출 이력

가상 예시에서 한 행은 과제와 IP에 대한 검증 계획 한 차수입니다. 과제만으로 집계하면 이전 차수가 중복될 수 있습니다.

| 컬럼 | 확인된 용도 |
| --- | --- |
| PROJECT_ID, IP_ID | 과제와 IP를 함께 식별합니다. |
| REV | 같은 과제와 IP의 제출 차수입니다. |
| STATUS | 01 작성 중, 02 승인 대기, 03 승인, 04 반려 |
| APPROVED_AT | 승인 시각입니다. 값이 없으면 승인 시각과 집계 시각을 비교할 수 없습니다. |

**조회 시 주의**　현재 제출함에서는 최신 차수를 확인합니다. 과거 보고서를 재현할 때는 보고서의 기준 시각과 해당 당시 차수를 확인합니다. 현재 상태만으로 과거 보고서의 오류를 단정할 수 없습니다.

가상 제출함에서 `PLAN.PROJECT_ID = PROJECT.ID`로 조인합니다. 이 사용처만으로 물리 FK나 ID의 유일성은 확인되지 않습니다.

## 근거

- 가상 저장소 demo-plan v1 · `views/submissions.py`의 `latest_plan`
- 가상 저장소 demo-report v1 · `reports/weekly.py`의 `approved_at_cutoff`
- [제출함 안내](../verification-plan.md) · [보고서 안내](../report.md)
