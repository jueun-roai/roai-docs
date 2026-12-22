# robot별 3D 경로 재생

수동 AA 순서에 따라 한 번에 한 대의 robot이 움직이는 경로를 확인합니다. 아래 화면은 Full HEV LHD의 S152-R01입니다.

**[재생 HTML](index.html)**　[Motion Planner 실험 보고서](../README.md)　[CN8 문서 목록](../../README.md)

![S152-R01과 panel, TCP 경로, 재생 시간 및 6축 관절값](replay.png)

1. [저장소](https://github.com/jueun-roai/roai-docs)에서 **Code → Download ZIP**으로 내려받고 압축을 풉니다.
2. `projects/cn8/motion-planner/replay/index.html`을 브라우저로 엽니다. 같은 폴더의 `assets/`에서 형상과 경로를 불러옵니다.
3. **spec**과 **robot**을 선택한 뒤 **재생**을 누릅니다. 특정 target을 선택하면 TCP가 가장 가까운 시점으로 이동합니다.
