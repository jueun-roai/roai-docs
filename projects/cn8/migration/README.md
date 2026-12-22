# CN8 이관 가이드

**[CN8 이관 흐름 열기](https://cn8-migration-guide-1222.je-park977258.chatgpt.site/#guide)**　[오프라인 파일](CN8-AA.html)　[CN8 문서 목록](../README.md)

Workspace prod 26과 Console prod 139의 Factory, TM, AA를 한 화면에서 비교합니다. 이관본의 [Factory Builder](https://xelo-console.in.roai.im/dashboard/factories/0001a139-0f04-7838-ad4f-1724683fa9f5/station-build), [Target Manager](https://xelo-console.in.roai.im/dashboard/projects/139/optimizer/target-manager), [Auto Assign](https://xelo-console.in.roai.im/dashboard/projects/139/optimizer/auto-assign)에서 운영 데이터를 확인할 수 있습니다.

[![Workspace prod 26과 Console prod 139의 Factory Builder, Target Manager, Auto Assign 이관 흐름](CN8-AA.png)](https://cn8-migration-guide-1222.je-park977258.chatgpt.site/#guide)

| 가이드에서 열기 | 확인할 내용 |
| --- | --- |
| [Factory 구성](https://cn8-migration-guide-1222.je-park977258.chatgpt.site/#report1) | robot 31대의 배치와 장비 구성 차이 |
| [복원 전후 3D](https://cn8-migration-guide-1222.je-park977258.chatgpt.site/#report1-3d) | fixture 1개와 tool 부품 4개의 형상과 TM 충돌 판정 |
| [TM 재계산과 AA 비교](https://cn8-migration-guide-1222.je-park977258.chatgpt.site/#report3) | 기존 AA의 pose를 기준으로 Offset 거리, 6축 관절각, tool 값까지 비교한 1,222건과 CSV |

기존 AA와 다시 계산한 TM의 비교 결과는 일치 1,094건, 차이 72건, 판정 보류 56건입니다. Console prod 139로 이관하기 전후의 AA 배정과 작업 순서는 [운영 검증 보고서](../console-139/README.md)에서 확인하세요.

**오프라인으로 보기**　[CN8-AA.html](CN8-AA.html)에서 **Download raw file**을 누른 뒤 저장한 파일을 브라우저로 엽니다. Sites v10(`ef5e62d`)의 3D 형상 102개와 비교 CSV를 이 파일에 담았습니다.
