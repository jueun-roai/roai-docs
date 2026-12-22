# CN8 이관 가이드와 검증 자료

**[CN8 이관 흐름 바로 열기](https://cn8-migration-guide-1222.je-park977258.chatgpt.site/#guide)**　[가이드 폴더](migration/)　[오프라인 파일](migration/CN8-AA.html)

Workspace prod 26에서 Console dev 158로 옮긴 Factory, TM, AA를 비교하려면 이관 가이드를 여세요. Console prod 139에 최종 반영한 결과는 [운영 검증 PDF](console-139/CN8-Console-139-verification.pdf)에서 확인할 수 있습니다.

## 화면으로 문서 찾기

| 미리보기 | 문서와 확인할 내용 | 기준일 |
| --- | --- | --- |
| [<img src="migration/CN8-AA.png" width="188" alt="CN8 이관 흐름">](migration/README.md) | **[CN8 이관 가이드](migration/README.md)**<br>Factory 구성과 복원 전후 3D, TM 재계산 결과, 기존 수동 AA 비교 | 12월 22일 |
| [<img src="console-139/CN8-Console-139-verification.png" width="188" alt="4개 spec의 운영 검증 표">](console-139/README.md) | **[Console prod 139 최종 검증](console-139/README.md)**<br>Console dev 158과 대조한 AA 배정과 순서, Pose Finder 상세 각도 | 12월 22일 |
| [<img src="history/history.png" width="188" alt="재이관 일정과 완료 내역">](history/README.md) | **[재이관 이력](history/README.md)**<br>Linear 작업 9건과 프로젝트 종료 기록 | 12월 22일 |
| [<img src="robot-models/HS165-data-guide.png" width="188" alt="HS165-02 데이터와 사용처">](robot-models/README.md) | **[현대 robot 모델](robot-models/README.md)**<br>HS165-02의 데이터 출처와 4개 모델의 URDF 및 TM 계산 차이 | 12월 21일 |
| [<img src="stand/stand.png" width="188" alt="SFF-002 복원 결과">](stand/README.md) | **[SFF-002 복원](stand/README.md)**<br>8개 station의 stand와 facility, robot 31대의 pose 검증 | 12월 20일 |
| [<img src="motion-planner/replay/replay.png" width="188" alt="robot별 3D 경로 재생">](motion-planner/README.md) | **[Motion Planner 실험](motion-planner/README.md)**<br>Console dev 158에서 재현한 robot별 경로와 [3D 재생 화면](motion-planner/replay/README.md). 운영 이관에서는 제외했습니다. | 12월 18일 |
| [<img src="tm-cases/C05.png" width="188" alt="PoseFinder의 방향 비교 사례">](tm-cases/README.md) | **[TM 사례 20건](tm-cases/README.md)**<br>조사 당시의 형상, pose, 저장 상태와 Console 반영 계획 | 11월 9~10일 |

## 오프라인에서 열기

- **가이드만 볼 때** [CN8-AA.html](migration/CN8-AA.html)에서 **Download raw file**을 눌러 저장한 뒤 브라우저로 엽니다. 3D 형상 102개와 CSV가 들어 있습니다.
- **여러 문서를 볼 때** [저장소](https://github.com/jueun-roai/roai-docs)의 **Code → Download ZIP**으로 내려받고 압축을 풀어 `projects/cn8/index.html`을 엽니다. 3D 재생과 TM 사례는 주변 파일을 함께 읽으므로 폴더 구조를 유지하세요.

저장소 자료는 2026년 12월 22일 기준입니다. Sites 원문은 이후 바뀔 수 있으며 사내 서비스에는 별도 접근 권한이 필요합니다. 일부 검증 파일에서 개인 PC 경로와 DB 접속 정보를 생략했습니다. 별도 CAD 원본과 작업용 실행 코드는 포함하지 않았습니다.
