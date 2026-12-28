# 포트폴리오

| 분야 | 자료 |
| --- | --- |
| [Backend](./backend/) | 실시간 서비스 성능 개선 |
| [AI](./ai/) | 에이전트 검증과 자연어 데이터 조회 |
| [Planning](./planning/) | 업무 자동화와 시스템 전환 기획 · [기획 PDF](./planning/planning.pdf) |
| [MES 포트폴리오](./mes/) | [PDF](./mes/mes.pdf) |
| [이력서](./resume/) | [PDF](./resume/resume.pdf) |

로컬에서 확인하려면 저장소 루트에서 `python -m http.server 8000`을 실행하고 [포트폴리오 홈](http://localhost:8000/)을 엽니다.

사례 카드는 해당 분야의 `index.html`에서 편집합니다. 사례 본문은 루트의 `<slug>/index.html`에 두고, 목록에서 내려도 기존 상세 주소는 유지합니다.

사례 상세 페이지는 `assets/case-study.css`를 공유합니다. 도식은 `assets/backend-diagrams/`와 `assets/case-diagrams/`의 SVG를 표시하며, 각 상세 페이지에서 편집용 `.excalidraw` 원본을 내려받을 수 있습니다. 원본을 Excalidraw로 열어 수정한 뒤 같은 이름의 SVG로 내보내면 페이지에 반영됩니다.
