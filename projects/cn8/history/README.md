# CN8 재이관 이력

2026년 12월 15일부터 22일까지 진행한 재이관 작업 9건을 날짜순으로 정리했습니다. 수동 AA 복원, TM 재계산, Console prod 139 이관과 최종 검증에 해당하는 Linear 이슈를 찾을 수 있습니다.

**[이관 이력 HTML](index.html)**　[진행 이력 CSV](CN8-Linear.csv)　[프로젝트 종료 내역 CSV](CN8-project-close.csv)　[CN8 문서 목록](../README.md)

![CN8 재이관 범위와 12월 22일 프로젝트 완료 내역](history.png)

최종 수치와 Pose Finder 화면은 [Console prod 139 검증 보고서](../console-139/README.md)에 있습니다.

## 이전 조사와 실험 자료

아래 링크는 [정리 전 커밋 `aff4814`](https://github.com/jueun-roai/roai-docs/tree/aff48144bad16e579fb2df295c6200d25e2f0d5e/projects/cn8)에 고정했습니다. 3D 경로 재생에 필요한 파일까지 받으려면 [당시 전체 ZIP](https://github.com/jueun-roai/roai-docs/archive/aff48144bad16e579fb2df295c6200d25e2f0d5e.zip)의 압축을 풀고 `projects/cn8/index.html`을 여세요.

| 자료 | 당시 확인한 범위 |
| --- | --- |
| [12월 22일 오전 TM 조회](https://github.com/jueun-roai/roai-docs/blob/aff48144bad16e579fb2df295c6200d25e2f0d5e/projects/cn8/migration/CN8-TM.html)과 [조회 근거](https://github.com/jueun-roai/roai-docs/tree/aff48144bad16e579fb2df295c6200d25e2f0d5e/projects/cn8/migration/evidence) | 오전 10시 05분의 target별 status와 후보 robot 목록입니다. 오후 1시 38분에 검증한 결과는 [이관 가이드](../migration/README.md)에 있습니다. |
| [현대 robot 모델 비교](https://github.com/jueun-roai/roai-docs/tree/aff48144bad16e579fb2df295c6200d25e2f0d5e/projects/cn8/robot-models) | HS165 J2 수정 전의 비교 자료입니다. HS200L의 `tool0` 15 mm 차이는 HS165 수정 범위에 포함되지 않았습니다. |
| [SFF-002 복원 검증](https://github.com/jueun-roai/roai-docs/tree/aff48144bad16e579fb2df295c6200d25e2f0d5e/projects/cn8/stand) | 8개 station의 stand와 facility를 분리한 뒤 확인한 형상과 robot 31대의 pose 기록입니다. |
| [Motion Planner 실험과 3D 재생](https://github.com/jueun-roai/roai-docs/tree/aff48144bad16e579fb2df295c6200d25e2f0d5e/projects/cn8/motion-planner) | Console dev 158의 실험 결과입니다. Console prod 139 이관에서는 제외했습니다. |
| [11월 TM 사례 20건](https://github.com/jueun-roai/roai-docs/tree/aff48144bad16e579fb2df295c6200d25e2f0d5e/projects/cn8/tm-cases) | 11월 9~10일 조사 시점의 현상과 반영 계획입니다. |

[12월 17일 AA 실행 기록](aa-experiment-2026-12-17.txt)의 파일명은 실험 당시 기준입니다. 일부 검증 자료에서 개인 PC 경로와 DB 접속 정보를 생략했습니다. 별도 CAD 원본과 작업용 실행 코드는 포함하지 않았습니다.
