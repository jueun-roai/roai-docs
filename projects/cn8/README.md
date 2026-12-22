# CN8 이관 가이드와 검증 자료

**[CN8 이관 흐름 바로 열기](https://cn8-migration-guide-1222.je-park977258.chatgpt.site/#guide)**　[가이드 폴더](migration/)　[오프라인 파일](migration/CN8-AA.html)

Workspace prod 26과 [Console prod 139](https://xelo-console.in.roai.im/dashboard/projects/139/optimizer/target-manager)의 Factory, TM, AA를 이관 가이드에서 비교할 수 있습니다. 4개 spec의 TM과 수동 AA 1,222건을 이관 전후로 대조한 결과는 [운영 검증 PDF](console-139/CN8-Console-139-verification.pdf)에 정리했습니다.

## 화면으로 문서 찾기

| 미리보기 | 문서와 확인할 내용 | 기준일 |
| --- | --- | --- |
| [<img src="migration/CN8-AA.png" width="188" alt="CN8 이관 흐름">](migration/README.md) | **[CN8 이관 가이드](migration/README.md)**<br>Factory 구성과 복원 전후 3D, TM 재계산 결과, 기존 수동 AA 비교 | 12월 22일 |
| [<img src="console-139/CN8-Console-139-verification.png" width="188" alt="4개 spec의 운영 검증 표">](console-139/README.md) | **[Console prod 139 최종 검증](console-139/README.md)**<br>이관 전후의 AA 배정과 작업 순서, Pose Finder 상세 각도 | 12월 22일 |
| [<img src="history/history.png" width="188" alt="재이관 일정과 완료 내역">](history/README.md) | **[재이관 이력](history/README.md)**<br>Linear 작업 9건과 프로젝트 종료 기록 | 12월 22일 |

## 오프라인에서 열기

- **가이드만 볼 때** [CN8-AA.html](migration/CN8-AA.html)에서 **Download raw file**을 눌러 저장한 뒤 브라우저로 엽니다. 3D 형상 102개와 CSV가 들어 있습니다.
- **세 문서를 함께 볼 때** [저장소](https://github.com/jueun-roai/roai-docs)의 **Code → Download ZIP**으로 내려받고 압축을 풀어 `projects/cn8/index.html`을 엽니다.

저장소 자료는 2026년 12월 22일 기준입니다. Sites 원문은 이후 바뀔 수 있으며 사내 서비스에는 별도 접근 권한이 필요합니다.

이관 전 조사와 실험은 [재이관 이력의 주제별 링크](history/README.md#이전-조사와-실험-자료)와 [이전 커밋의 문서 목록](https://github.com/jueun-roai/roai-docs/tree/aff48144bad16e579fb2df295c6200d25e2f0d5e/projects/cn8)에서 확인할 수 있습니다.
