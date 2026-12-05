# Blender 라이브 제작·검토

| 책임 | 연결 |
|---|---|
| 제작 단계·대상 범위·판정 조건 | [모델링 절차](modeling.md)와 asset_pipeline.planner |
| 현재 장면 관찰·새 프록시 제작 | [프로젝트 MCP 설정](../../.codex/config.toml)의 blender_preview |
| 저장 후보의 비교·판정·승인 | [정투영 도면](drawings.md)과 [Surface Gate](../contracts/surface-gate.md) |

## 제작 스킬과 MCP 실행 경로

Codex에서 [blender-director](../../.agents/skills/blender-director/SKILL.md)를 불러오면 현재 단계에 맞는 전문 스킬로 이어진다. 단일 작업은 모델링, 하드서피스, 소품, 캐릭터, 리토폴로지, 리깅, UV, 재질, 텍스처, 라이팅, 렌더링, 최적화, QA, 일반·Unity 내보내기 중 필요한 스킬부터 읽는다. 원본의 기술 자료를 재사용하며 제작 단계와 판정 기준은 프로젝트의 run과 기존 계약에서 확인한다. [원본 커밋](https://github.com/bbie-6772/blender-skills/tree/904f095d8f36a6e72adaebb08d07f884a074743d) · [MIT 라이선스](../../.agents/skills/LICENSE.blender-skills)

| 작업 | 연결된 도구 |
|---|---|
| 애드온 연결·Blender 버전·켜진 라이브러리와 생성기 확인 | get_addon_status. 세션 시작과 에셋 도구 실패 시 먼저 호출한다. |
| 장면·오브젝트 확인과 시각 검토 | get_scene_info, look |
| 요청 범위 안의 새 탐색용 프록시 제작 및 UV·재질·카메라 등 편집 | execute_blender_code로 bpy 호출 후 장면 조회·렌더로 검증 |
| 부품과 재질 탐색·가져오기 | search_assets, import_asset. Blender 사이드바에서 사용할 라이브러리를 켠다. 예를 들어 Poly Haven은 Use Poly Haven을 선택한다. 결과의 출처·라이선스를 기록한다. |
| 텍스트·이미지에서 새 후보 프록시 만들기 | generate_3d. 선택한 외부 제공자의 연결·과금 조건을 확인하고, 실제 호출과 자료 전송은 사용자 요청 범위에서 한다. |

라이브 MCP가 연결된 Blender의 정확한 파일과 대상 오브젝트를 먼저 확인한다. 범용 bpy 호출과 외부 에셋 도구는 요청에 포함된 새 프록시나 별도 탐색 작업에 사용한다. 기존 생산 자산의 형상 편집은 [실행 계약](../contracts/game-asset-v1.md)과 [Surface Gate](../contracts/surface-gate.md)의 승인 범위·실행 경로를 따른다. Gate가 필요한 단계는 실행 직전 정확한 번들의 허용 플래그를 확인한다. 연결 설정의 도구 목록은 Codex에 노출할 기능을 정한다. 프로젝트 설정은 BLENDER_MCP_SAFE_MODE=1로 execute_blender_code의 스크립트를 검사해 bpy·bmesh·mathutils와 순수 표준 라이브러리만 허용하고 os·subprocess·eval·open·네트워크·외부 .blend 로드를 거부한다. 렌더·저장·import/export 연산자는 허용되므로 저장 경로와 대상 파일은 호출 전에 확인한다. 이 검사는 서버 쪽 정적 검사이며 OS 격리가 아니다. 안전 모드를 끄는 것은 사용자만 결정한다.

## 검토 순서

1. 작업 기록에서 비교할 원본과 정확한 파츠를 확인한다. 원본의 카메라·화각·프레이밍을 먼저 검토하고 관측되지 않는 깊이는 불확실성으로 남긴다.
2. MCP가 연결된 경우 get_scene_info의 query로 대상 오브젝트와 위치·크기를 찾는다. look은 mode=angles, shading=solid로 호출한다. 조립 맥락은 기본 네 방향을 쓰고, 국소 차이는 target에 정확한 오브젝트 이름을 주어 확인한다. 필요할 때만 wireframe이나 xray로 본다.
3. 큰 덩어리와 실루엣을 먼저 보고 깊이·접합·모서리 차이를 파츠별로 기록한다. 수정할 항목은 해당 면, 근거 뷰, 다음 검토에서 확인할 변화로 적고 [기존 수정 절차](modeling.md#6-수정승인채택)를 따른다.

look의 각도 모드는 모델을 자동으로 화면에 맞춘다. 승인에 사용할 전후 비교는 저장된 모델을 같은 카메라·해상도로 렌더하고 증거를 등록한다. 정면·측면·평면은 기존 [정투영 명령](drawings.md)에 같은 중심과 축척을 사용한다. 필요한 사선·확대·원본 overlay는 기존 [검토 자료 절차](modeling.md#5-기본-검토-자료-3장)를 따른다. MCP를 사용할 수 없는 경우에도 저장 모델의 도면과 Gate를 이용할 수 있다.

## 연결

신뢰된 프로젝트에서 Codex를 시작하고 uvx가 PATH에 있어야 한다. Blender에서는 아래 고정 버전의 addon.py를 설치하고, 뷰포트 사이드바의 MCP for Blender에서 포트를 **9877**로 설정한 뒤 연결한다. 애드온이 다른 포트에서 자동 연결했다면 연결을 중지하면 포트를 입력할 수 있다. 포트 값은 .blend 파일마다 저장되고 기본값 9876으로 자동 시작하므로, 빈 장면에서 9877로 설정한 뒤 File > Defaults > Save Startup File로 새 파일의 기본값을 저장한다. 기존 .blend를 열 때는 사이드바 포트가 9877인지 확인하고, 다르면 연결을 중지한 뒤 바꾼다. 9876은 전역 Blender Lab 서버가 사용하므로 이 애드온을 그 포트에 두지 않는다. Codex에서는 blender_preview 이름으로 연결되며, 사용자 전역의 Blender Lab 서버와 별도다. 확인 명령은 codex mcp get blender_preview다. 이는 설정 등록을 확인하며, 실제 장면 연결은 get_scene_info로 확인한다.

프로젝트 설정은 버전을 맞춘 서버와 애드온을 사용한다. 버전을 올릴 때는 두 파일의 출처를 함께 갱신하고 장면 조회·다각도 캡처를 다시 확인한다. [고정 서버 소스](https://github.com/bbie-6772/mcp-for-blender/tree/feea38cb4fee394eba955ecec6c7d0bb559012a0) · [같은 버전의 Blender 애드온](https://github.com/bbie-6772/mcp-for-blender/blob/feea38cb4fee394eba955ecec6c7d0bb559012a0/addon.py)

현재 도구명이 적용된 [레퍼런스 매칭 절차](../../.agents/skills/references/reference-image-match.md)는 원본의 프레이밍·형상·재질·조명·반복 비교를 유지한다. 프로젝트의 Surface Gate가 승인 기준을 관리한다. 도구 및 스킬 목록이 바뀐 뒤에는 이 레포에서 새 Codex 세션을 열어 검색 목록을 갱신한다.
