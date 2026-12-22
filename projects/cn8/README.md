# CN8 이관 결과와 검증 자료

2026년 12월 22일 기준으로 Workspace prod 26의 수동 AA를 Console dev 158에 보존하고, TM을 재계산한 뒤 Console prod 139로 이관했습니다. [운영 검증 PDF](console-139/CN8-Console-139-verification.pdf)에서 4개 spec의 배정과 순서, Pose Finder 상세 각도를 확인할 수 있습니다.

**[CN8 전체 ZIP 다운로드](https://github.com/jueun-roai/roai-docs/releases/download/cn8-2026-12-22/CN8-2026-12-22.zip)** 후 압축을 풀고 `index.html`을 여세요. 이미 저장소를 복제했다면 `projects/cn8/index.html`에서 시작합니다. 3D 자료가 같은 폴더의 파일을 읽으므로 폴더 구조를 유지해 주세요. 이관 비교만 필요하면 [CN8-AA.html](https://github.com/jueun-roai/roai-docs/releases/download/cn8-2026-12-22/CN8-AA.html) 하나로 볼 수 있습니다.

## 어떤 수치를 비교했나요?

- **배정과 순서**는 Console dev 158과 Console prod 139에서 1,222건 모두 일치했습니다.
- **기존 AA의 pose 재현**은 Workspace prod 26의 AA와 Console dev 158에서 다시 계산한 TM을 비교했습니다. Offset 거리, 6축 관절각, tool 값까지 일치한 건은 1,094건이고 72건은 차이가 있었으며 56건은 판정을 보류했습니다. [Sites의 TM 재계산 결과](https://cn8-migration-guide-1222.je-park977258.chatgpt.site/#report3)에서 1,222건 전체 CSV를 받을 수 있습니다.

## 보고서와 근거 파일

| 기준일 | 문서 폴더 | 확인할 내용 |
| --- | --- | --- |
| 12월 22일 | [운영 검증](console-139/) | Console dev 158과 Console prod 139의 spec별 결과 및 화면 대조 |
| 12월 22일 | [이관 과정](history/) | 재이관 작업과 검증 일정, [진행 이력](history/CN8-Linear.csv), [프로젝트 종료 내역](history/CN8-project-close.csv) |
| 12월 22일 | [원본과 이관본 비교](migration/) | `CN8-AA.html`에서 Factory, TM, AA를 비교합니다. `CN8-TM.html`은 13시 38분 검증 전인 오전 10시 05분의 별도 조회 기록입니다. |
| 12월 21일 | [현대 robot 모델](robot-models/) | HS165-02 데이터와 4개 모델의 URDF 및 TM 계산 결과 |
| 12월 20일 | [SFF-002 복원](stand/) | 8개 station의 stand, facility와 robot 31대의 pose 검증 |
| 12월 18일 | [Motion Planner](motion-planner/) | Console dev 158의 실험과 robot별 경로 재생. 운영 이관 범위에서 제외한 결과입니다. |
| 11월 9~10일 | [TM 사례 20건](tm-cases/) | 조사 당시 형상, pose, 저장 상태와 Console 반영 계획 |

## Sites 원문과 오프라인 자료

| 원문 | 비교한 배포 버전 | 오프라인 파일 |
| --- | --- | --- |
| [CN8 이관 결과 비교](https://cn8-migration-guide-1222.je-park977258.chatgpt.site/) | v8 · `6ed52ee` | `migration/CN8-AA.html`에 3D 형상 102개와 CSV를 내장했습니다. [Factory 구성](https://cn8-migration-guide-1222.je-park977258.chatgpt.site/#report1)과 [복원 전후 3D](https://cn8-migration-guide-1222.je-park977258.chatgpt.site/#report1-3d)를 볼 수 있습니다. |
| [CN8 TM 사례와 Console 반영](https://cn8-tm-cases.je-park977258.chatgpt.site/) | v10 · `dd2158f` | `tm-cases/index.html`이 같은 폴더의 스크립트, 이미지와 검증 자료를 사용합니다. |

ZIP은 해당 날짜의 기록입니다. Sites 원문은 이후 변경될 수 있습니다. 일부 검증 파일에서는 개인 PC 경로와 DB 계정 등 접속 정보를 생략했습니다. 별도 CAD 원본과 작업용 실행 코드는 포함하지 않았습니다. 외부 링크는 각 서비스의 접근 권한이 필요합니다.

[GitHub에서 전체 프로젝트 보기](https://github.com/jueun-roai/roai-docs)
