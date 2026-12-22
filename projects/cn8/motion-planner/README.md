# 수동 AA 순서로 재현한 Motion Planner 경로

2026년 12월 18일 Console dev 158에서 HEV LHD, HEV RHD, ICE LHD의 target 925개 중 766개의 경로를 재현했습니다. Console prod 139 이관에서는 Motion Planner를 제외했습니다.

**[실험 보고서 HTML](index.html)**　[재생하지 못한 target 159개 CSV](pending-targets.csv)　[CN8 문서 목록](../README.md)

![수동 AA 기반 Motion Planner의 재생 범위와 검증 조건](motion-planner.png)

## [robot별 3D 경로 재생](replay/README.md)

`replay/index.html`에서 spec과 robot을 선택하면 TCP 경로와 관절값을 확인할 수 있습니다. 재생에 필요한 파일은 `replay/assets/`에 있습니다.

[![Full HEV LHD에서 S152-R01의 경로를 재생하는 화면](replay/replay.png)](replay/README.md)
