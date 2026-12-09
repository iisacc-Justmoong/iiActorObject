# iiActorObject contributor instructions

- Implement independent C++23 code using the standard library or permissive open source dependencies. Do not introduce Qt or link editor application SDKs into the runtime.
- Common 3D code is grouped by responsibility under `src/` as described in [the source layout](docs/SourceLayout.md). `src/NSCharacter/` contains human rules and borrowed core references only. Do not move common 3D ownership or algorithms into NSCharacter. Reuse the existing skeleton, pose, skinning and actor runtime.
- Keep asset creation, geometry operations, rig binding, editing and interchange replaceable. Host applications own their UI and rendering.
- Every source change requires tests and Korean documentation in `docs/`. README.md is English.
- Use only `build/` for build outputs and generated test fixtures. Put separately supplied or prepared resources in `resources/` and use them from there. Run the relevant build and tests and verify installed public headers when changing the API.
- Preserve unrelated changes. Distinguish native numerical tests, independent format validation, actual application import, and visual quality evidence.
- Do not describe a procedural test character, compatible joint names or an FBX/glTF file as a complete MetaHuman implementation. Completion requires the gates in `docs/NSCharacter.md`.
- The user excluded actual application validation on 2026-10-27. Do not run CC5, Blender or Unreal checks, resume the cancelled Unreal host build, or treat historical application gates as current blockers. Keep native C++ builds/tests, independent format checks and installed-consumer checks.
- Unless the user explicitly requests application execution validation, keep `IIACTOROBJECT_VALIDATE_APPLICATION_EXECUTION=OFF` and do not execute user-facing applications or agent tools for validation. Continue the required automated unit and integration tests. Keep experiment inputs in `resources/` and remove only the experiment's own temporary execution resources after a requested run.
- The older example-application validation cases predate the resource-link and cleanup contract. Before enabling those cases for an explicit request, migrate their inputs and cleanup; the rig-sampling validation helpers already implement that contract.
- Keep human Markdown and agent JSON synchronized in both directions. If agent JSON is changed, update the corresponding human document in the same change and regenerate/verify the projection.

- Verify the common 3D engine with `IIACTOROBJECT_WITH_NSCHARACTER=OFF`, including a separately installed core-only consumer. Engine destruction must invalidate NSCharacter references; no hidden global engine or owning feature-layer buffer is allowed.
- Rig drivers, DNA source/program data and per-instance execution buffers belong to the core engine. NSCharacter may only hold rig reference handles. Keep pinned third-party source files unchanged, compile them as C++23, and preserve their provenance/license manifests.
- Distinguish retained source DNA bytes from a serialization of edited geometry. Verify numerical rig output and neutral/morph/skin roundtrips; do not claim production MetaHuman application behavior from a small synthetic DNA fixture.
- When a mesh has authoring topology, its source points/attributes are canonical and render geometry is a derived cache. Preserve unused source IDs and UV/normal seams. Route edits through source control-point operations or the render reconciliation boundary; never compact source IDs during template editing.
- Bone arrays keep stable source IDs. Parent-first traversal uses `Skeleton::evaluationOrder()`, not numerical ID comparisons. Reparenting must preserve IDs, reject cycles and either preserve complete object transforms exactly or explicitly reject unrepresentable local shear.
- After joint renaming, keep semantic IDs and historical rig-sample provenance intact. Rebind a compatible live rig with its explicit prior `jointMapping()`; matching the old names can silently target different IDs after a swap.
- Edited DNA serialization must preserve original connectivity and behavior tables, reject incompatible bindings, and distinguish supplied edited LODs from preserved original meshes. Verify outputs with the standalone native reader, not only the SDK importer.

## 책임 분리 작업 인수인계

- 사용자가 이 작업의 구현 재개를 명시한 경우에는 [종료 기록](docs/ResponsibilitySeparationCloseout-20261029.md), [상세 보고서](docs/ResponsibilitySeparation-20261029.md), [에이전트 인수인계 지침](docs/ResponsibilitySeparationHandoff-20261029.md)을 현재 코드와 함께 확인한다.
- 이 문서와 미완료 목록은 자동 재개 지시가 아니다. 현재 사용자 요구와 기존 변경·참조 수명·실제 앱 검증 제외 범위를 우선한다.

## 라이선스

이 저장소의 iiActorObject 모듈은 Apache License 2.0이다. 자사 코드, 문서, 도구, 테스트가 포함된다. 저작권 표시는 `Copyright (c) 2026 iisacc`이고 고지는 루트 `NOTICE`에 있다. 사람용 한국어 설명은 [docs/License.md](docs/License.md)이다.

제3자와 벤더 코드는 원래 라이선스를 유지한다. 문서 재편 중에도 그 라이선스와 외부 원본은 보존한다.

<!-- workspace-docs:agent:start -->
## 문서 구조와 에이전트 탐색

- 프로젝트 루트의 `README.md`는 사람용 영문 진입 문서이며 `AGENT.md`는 에이전트 진입점이다.
- 하위 인간용 Markdown과 구조화된 agent JSON을 함께 유지한다. Markdown이 원본이며 JSON은 원문 해시와 줄 범위를 가진 파생 문서이다.
- 먼저 [docs/agent-index.json](docs/agent-index.json)에서 관련 문서와 JSON 투영을 찾는다. 원문 SHA-256이 다르면 현재 Markdown을 읽고 투영을 갱신한다.
- JSON의 규칙 후보는 검색용 어휘 일치 결과이다. 과거 기록·예제·실패 상태를 현재 지시나 검증 완료로 자동 해석하지 않는다.
- 기존 프로젝트별 규칙, 동결된 증거, 라이선스, 외부 원본, 사용자 데이터와 다른 작업의 변경을 보존한다.
- 이 문서 재편 지침은 과거 작업의 기능 구현·배포를 자동 재개하라는 요청이 아니다. 현재 사용자의 작업 범위를 우선한다.
- 문서를 수정하면 JSON 쌍·색인을 함께 갱신하고 검증한다. 기존 소스 변경에 대한 빌드·테스트 규칙은 계속 따른다.

Workspace에서 이 프로젝트의 문서를 갱신하는 명령은 다음과 같다.

```sh
python3 ../../Engineering/WorkspaceDocumentation/App/workspace_docs.py --workspace ../.. sync --project SDK/iiActorObject
```
<!-- workspace-docs:agent:end -->

---
수정: Codex (GPT-6) · 2026-12-09 23:54 KST · 라이선스 충돌 및 문서·공통 기반 의존성 동기화

## 작성·변경 기록

- 변경: Codex | 2026-12-09T23:54:29+09:00 | 라이선스 충돌 및 문서·공통 기반 의존성 동기화.
