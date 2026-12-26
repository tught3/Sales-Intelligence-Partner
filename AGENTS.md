<!-- [WIKI:START] Personal Wiki Reference - 직접 수정 금지 -->
<!-- 작업 경로: E:\Project\Sales-Intelligence-Partner -->
<!-- 생성: 2026-05-24 09:51 -->

## 참조 문서 (원본 위치 — 필요 시 직접 Read)
- Codex Common Rules: `00_Constitution/agents-common.md`
- Resource Optimization Rules: `00_Constitution/resource-optimization.md`
- AI Behavior Rules: `00_Constitution/ai-behavior-rules.md`
- Anti-Patterns: `00_Constitution/anti-patterns.md`
- 프로젝트 노트 (Sales Intelligence Partner): `03_Projects/PHARMA/sales-intelligence-partner.md`

<!-- [AI_WIKI_COMMON_RULES:START] -->
## AI_WIKI 공통 규칙
- 공통 규칙 전문은 각 도구의 전역 지침에 이미 로드된다(중복 주입 금지). 전역 지침이 없는 환경에서는 아래 정본을 읽는다.
- **최소 구조·기존 정상 경로 우선 (Ponytail, 모든 프로젝트·AI·전 단계)**: 기존 기능·공용 컴포넌트·공식 경로부터 재사용하고 단순·직관적인 최소 변경을 한다. 불필요한 추상화·중복 코드/검사·과잉 문맥을 제거해 디버깅·유지보수·토큰 효율을 높인다. 가독성·정확성·보안·품질 유지. 상세: E:/AI_WIKI/00_Constitution/coding-standards.md.
- Orca 세션은 Claude·Antigravity가 계획·검토하고 Codex가 구현한다. 독립 검토는 GLM이 맡고, 소진 시 MiniMax가 대신한다. 단독 세션은 모든 역할을 수행할 수 있다.
- 유료 API 사용과 추가 결제는 사용자 승인 후 진행한다.
- 다른 세션의 미커밋 변경과 스테이징을 보존하고 본인 변경 경로만 지정해 커밋한다.
- 게시·결제·프로덕션 데이터 변경은 사용자 승인 후 진행한다.
- 완료 보고는 결과·검증 증거·변경 파일·남은 위험을 Markdown 코드 펜스 하나에 담는다.
- AI_WIKI common rules: E:/AI_WIKI/00_Constitution/global-common-rules.md
<!-- [AI_WIKI_COMMON_RULES:END] -->

<!-- [WIKI:END] -->

## 과거 기록 보관
비관리 영역에 있던 과거 기록(원인 로그 등)은 `AGENTS_ARCHIVE.md`로 이전했다. 필요 시 열람.

<!-- TOKEN-STRUCTURE-GUARD:START -->
## 토큰 구조 장치 사용 규칙 (필수)
장치: `E:\FluxStudio\.tools\direct-takeover\token_structure_guard.py` (예약 작업 DirectTakeover-TokenStructure 매일 09:25 operate, 장부 `.runtime\direct-takeover\token-structure-ledger.jsonl`)
- 검토·리뷰 전: 대상 파일을 통째로 다시 읽지 말고 `python E:\FluxStudio\.tools\direct-takeover\token_structure_guard.py review-context <파일...>` 를 실행해 그 출력(변경 파일 전문 + 미변경 파일 캐시 요약)을 검토 문맥으로 쓴다.
- 계획·지시 발행 전: `python E:\FluxStudio\.tools\direct-takeover\token_structure_guard.py plan-check "<계획 요지>"` 를 실행하고 `accepted:false`(duplicate/surge)면 같은 계획을 다시 발행하지 않는다.
- 구현 출력·긴 로그를 문맥에 넣기 전: 표준입력으로 `python E:\FluxStudio\.tools\direct-takeover\token_structure_guard.py cap-output` 에 통과시켜 상한(8,000자) 적용본만 쓴다. 예: `명령 | python E:\FluxStudio\.tools\direct-takeover\token_structure_guard.py cap-output`
- 이 블록을 지우거나 명령을 바꾸지 않는다. 전역 적용 감시(global_apply_guard.py)가 누락을 검출해 깨끗한 파일에 자동 적용한다.
<!-- TOKEN-STRUCTURE-GUARD:END -->

<!-- FINISH-RULE:START -->
## Default finish rule (mandatory, user rule 2026-12-23)
The user hates accumulated artifacts, branches and worktrees. Finishing any
work means ALL of: commit uncommitted changes -> clean/delete dirty files and
artifacts -> merge into main -> push -> remove the worktree -> delete the
branch. Leave main only. Do not leave branches/worktrees/dirty files behind
"for later". If something truly cannot be merged (conflict, unfinished,
active), say so explicitly with the reason instead of silently leaving it.
<!-- FINISH-RULE:END -->

<!-- FINISH-RULE-BASELINE --> The integration baseline is origin/main.
Never commit directly to a local main that is behind origin/main; start new
work from origin/main and close it by pushing, so local and remote main
cannot silently diverge.


<!-- IMPL-ROUTING-GUARD:START -->
## Implementation routing by Codex quota (all projects)
- Before starting implementation, check the route:
  python E:\FluxStudio\.tools\direct-takeover\impl_routing.py check --task "<task summary>" [--difficulty low|normal|high]
- Codex weekly remaining >= 10%: Codex implements (as before).
- Codex remaining < 10%: low/normal difficulty implementation goes to
  MiniMax; high difficulty (structure/security/payment/concurrency/
  global scope) stays with Codex. Decide at task start only; never
  switch in-progress work. When quota recovers, routing returns.
- Lane fallback (OR): MiniMax remaining also < 10% sends low/normal to
  GLM (GLM-5.3-Flash); Codex exhausted (0%) sends high to GLM (GLM-5.3
  high, then GLM-5.4 high on failure). GLM implementation never
  breaches the review reserve: known GLM remaining <= 30% waits with
  the reason recorded. GLM-authored work is reviewed by MiniMax/main,
  never by GLM itself.
- Route minimax/glm: automatic. Define the Task with its difficulty
  and submit start-task; the gateway reads live quota + difficulty and
  starts the MiniMax/GLM implementation worker itself. Do not delegate
  manually and do not start Codex. (run-minimax in impl_routing.py is
  only for work outside the Orca Task flow.)
  Route wait: only at/below the GLM 30% review reserve floor; do not
  start implementation until quota recovers.
- A dispatch message carrying an [구현 담당] line already decided the
  route; follow it instead of re-deciding.
<!-- IMPL-ROUTING-GUARD:END -->

<!-- FINISH-RULE-V2:START -->
## Finish rule v2 + global apply (mandatory, user rule 2026-12-25)
Always do everything that can be done. Commit uncommitted changes; when
mixed with other work, commit your own share separately. When work ends,
always delete dirty files, worktrees and artifacts, merge into main and
push when possible, delete the branch: all automatic, always, in every
project. A completion report must not go out before that closure; run
the finish gate first (OrcaLab/orca_finish_gate.py check_closure) and
close or directly take over anything it flags instead of reporting done.
<!-- GLOBAL-APPLY-RULE:START -->
Every user instruction and every Muse fix or structure change applies
immediately to ALL projects, including projects created later, always.
Never count a single-project fix as done: roll it out through the
common instruction body, the auto-discovery scope (global_scope) and
the guards, and measure applied/total with zero missing as the goal.
<!-- GLOBAL-APPLY-RULE:END -->
<!-- FINISH-RULE-V2:END -->
