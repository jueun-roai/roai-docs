# ROAI 프로젝트 문서

프로젝트별로 이관 결과와 검증 자료를 모았습니다. **[CN8 문서 전체 받기](https://github.com/jueun-roai/roai-docs/releases/download/cn8-2026-12-22/CN8-2026-12-22.zip)**를 눌러 압축을 풀고 `index.html`을 열면 Sites 로그인 없이 보고서와 3D 화면을 볼 수 있습니다.

## [CN8 이관과 검증](projects/cn8/)

2026년 12월 22일, Console dev 158에서 Console prod 139로 이관한 수동 AA 1,222건의 robot 배정과 순서가 모두 일치했습니다. [최종 검증 PDF](projects/cn8/console-139/CN8-Console-139-verification.pdf)에서 4개 spec의 TM, AA와 Pose Finder 검증 화면을 확인할 수 있습니다.

| 확인할 내용 | 바로 보기 | 내려받기 |
| --- | --- | --- |
| Workspace prod 26과 Console dev 158의 Factory, TM, AA 비교 | [Sites에서 이관 결과 보기](https://cn8-migration-guide-1222.je-park977258.chatgpt.site/) | [3D 포함 단일 HTML](https://github.com/jueun-roai/roai-docs/releases/download/cn8-2026-12-22/CN8-AA.html) |
| TM 사례 20건과 당시 Console 반영 계획 | [Sites에서 사례 보기](https://cn8-tm-cases.je-park977258.chatgpt.site/) | [CN8 전체 ZIP](https://github.com/jueun-roai/roai-docs/releases/download/cn8-2026-12-22/CN8-2026-12-22.zip) |
| 운영 이관 검증, 작업 이력, MP 실험과 장비별 근거 | [문서 목록](projects/cn8/README.md) | [CN8 전체 ZIP](https://github.com/jueun-roai/roai-docs/releases/download/cn8-2026-12-22/CN8-2026-12-22.zip) |

GitHub에서 파일을 받으려면 이 비공개 저장소에 접근할 수 있어야 합니다. Sites와 문서 속 사내 서비스에는 각 서비스의 권한이 적용됩니다. 내려받은 파일은 프로젝트 자료를 열람할 수 있는 구성원에게만 공유해 주세요.

## 새 프로젝트와 문서 추가

- `projects/<프로젝트명>/`에 문서 목록인 `README.md`와 오프라인 시작 페이지인 `index.html`을 둡니다.
- `projects/<프로젝트명>/<주제>/`에 보고서와 필요한 이미지, 3D 데이터, 검증 파일을 함께 두고 상대 경로로 연결합니다. 예를 들어 [CN8의 TM 사례](projects/cn8/tm-cases/)에는 자체 화면과 근거 파일이 함께 있습니다.
- 이 README에는 프로젝트 소개와 대표 링크를 추가합니다. 배포할 때는 프로젝트 폴더만 ZIP으로 묶어 `<프로젝트명>-YYYY-MM-DD` 태그의 [Releases](https://github.com/jueun-roai/roai-docs/releases)에 올리면 이전 공유 링크도 유지됩니다.
