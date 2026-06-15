---
name: doc-updater
description: Claude Code/Claude 공식 문서 자동 동기화. GitHub CHANGELOG + docs.claude.com 페이지를 hash 증분으로 점검하고, 가이드 자동 갱신·비전공자 요약본 생성·Telegram/GitHub Issue 알림까지 처리. 위험 변경은 자동 적용 보류·승인 요청. "문서 업데이트", "CHANGELOG 확인", "doc update", "공식문서 업데이트", "Claude Code 변경사항", "doc-sync" 등을 언급하면 자동 실행.
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - Bash
  - WebFetch
---

# Claude 공식 문서 자동 동기화

GitHub CHANGELOG와 docs.claude.com 페이지를 정기 점검해, 이 워크스페이스의 가이드 문서·비전공자 요약본·알림을 일관되게 유지한다.

**설계 원칙**: 토큰 절약(증분), 안전(위험 변경 자동 적용 금지), 다중 출력(개발용 + 비전공자용 + 알림).

## 동작 모드

| 모드 | 호출 | 동작 |
|------|------|------|
| `check` | "문서 변경 있나" / 수동 호출 | 페이지 hash만 비교해 변경 여부 리포트. 파일 변경 없음. 빠르고 가벼움. |
| `sync` | "문서 업데이트해줘" / 클라우드 cron | 전 파이프라인 실행. 가이드 갱신 + 요약본 + 알림. 기본 모드. |

명시 안 되면 `sync`.

## 설정

```yaml
config:
  # 소스
  changelog_url: https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md
  docs_base_url: https://docs.claude.com
  docs_pages:
    # Claude Code 핵심 표면 — 가이드 5개와 매핑
    - { path: /en/docs/claude-code/skills, guide: skills-guide.md, category: skills }
    - { path: /en/docs/claude-code/sub-agents, guide: subagents-guide.md, category: subagents }
    - { path: /en/docs/claude-code/memory, guide: claude-md-guide.md, category: memory }
    - { path: /en/docs/claude-code/settings, guide: rules-guide.md, category: rules }
    - { path: /en/docs/claude-code/plugins, guide: plugins-guide.md, category: plugins }
    # 가이드는 없지만 영향 큰 표면 — 변경 시 리포트에만 노출
    - { path: /en/docs/claude-code/hooks, guide: null, category: hooks }
    - { path: /en/docs/claude-code/mcp, guide: null, category: mcp }
    - { path: /en/docs/claude-code/output-styles, guide: null, category: output-styles }
    - { path: /en/docs/claude-code/ide-integrations, guide: null, category: ide }
    - { path: /en/docs/claude-code/cli-reference, guide: null, category: cli }

  # 저장 경로 (모두 워크스페이스 루트 기준 상대경로)
  cache_dir: ./.cache/doc-updater
  cache_changelog: ./.cache/doc-updater/changelog.md
  cache_pages_dir: ./.cache/doc-updater/pages           # 각 페이지 raw 캐시
  hash_file: ./.cache/doc-updater/page-hashes.json      # 페이지별 SHA256
  version_tracker: ./.cache/doc-updater/doc-versions.json
  docs_path: ./30-knowledge/37-claude-code/37.00-official-docs

  # 출력
  digest_dir: ./40-personal/41-daily                    # YYYY-MM/doc-digest-YYYY-MM-DD.md
  inbox_path: ./00-inbox                                # 승인 요청 파일

  # 알림
  github_repo: sean9658/my-workspace                    # Issue 생성 대상
  telegram_env_token: TELEGRAM_BOT_TOKEN                # .env 또는 cloud secrets
  telegram_env_chat: TELEGRAM_CHAT_ID

  # 임계값
  important_when:
    - has_risky_changes: true
    - affects_workspace: true
    - has_breaking_changes: true
```

> 위 페이지 경로는 추정값이다. 첫 실행 때 404/리다이렉트가 나면 캐시에 `page-status.json`으로 기록하고 다음 실행에선 우회한다. 실제 경로 보강은 사용자 승인 후 config 갱신.

## 캐시 구조

```
.cache/doc-updater/
├── changelog.md                        # CHANGELOG raw 캐시
├── pages/
│   ├── skills.md                       # 페이지 raw (markdown 형태로 정규화)
│   ├── sub-agents.md
│   └── ...
├── page-hashes.json                    # { "skills": "sha256...", ... }
├── doc-versions.json                   # 2단계 버전 추적 (기존)
└── page-status.json                    # { "skills": {status: 200, last_fetched: "..."}, ... }
```

**`.cache/`는 `.gitignore`에 이미 등록됨** — 버전 관리 대상 아님.

## 핵심: 3단계 증분 추적

기존 2단계(CHANGELOG 버전 / docs 동기화 버전)에 **페이지 hash**를 추가.

1. `changelog_version` — 캐시된 CHANGELOG의 최신 버전 (GitHub와 비교)
2. `docs_synced_version` — 가이드가 반영한 마지막 CHANGELOG 버전
3. **`page_hashes[page]`** — 각 docs 페이지의 SHA256 (변경 없으면 토큰 0으로 스킵)

**업데이트 필요 판단**:
- `changelog_version < GitHub` OR `docs_synced_version < changelog_version` OR `어떤 페이지의 hash 변경` → 업데이트 진행
- 모두 일치 → "변경 없음" 출력 후 즉시 종료

## 작업 순서

### Step 0: 환경 + 캐시 로드

```bash
test -f CLAUDE.md && test -d 30-knowledge/37-claude-code/37.00-official-docs \
  || { echo "ERROR: 워크스페이스 루트에서 실행하세요"; exit 1; }
mkdir -p ./.cache/doc-updater/pages
```

- `hash_file`, `version_tracker`, `page-status.json` 없으면 초기화 (`{}`)

### Step 1: 소스 페치

#### 1-A. CHANGELOG
```
WebFetch: <changelog_url>
저장: ./.cache/doc-updater/changelog.md
파싱: 최신 버전 = CHANGELOG의 첫 `## X.Y.Z` 항목
```

#### 1-B. docs.claude.com 페이지들 (증분 핵심)

**중요**: WebFetch는 LLM이 후처리한 결과를 돌려주므로 byte-stable 하지 않다. hash 비교에는 부적합. 따라서:

- **raw fetch + hash 비교**: `curl`(Bash 도구). 결정적 바이트, LLM 토큰 0.
- **본문 가공**: WebFetch 또는 그냥 raw 파싱. 변경 감지된 페이지에만 사용.

각 `docs_pages` 항목에 대해:

1. `curl -sSL --max-time 30 "{docs_base_url}{path}"` → HTTP 응답 본문 받기
2. HTTP 상태 비-200이면 `page-status.json`에 기록 후 다음 페이지로
3. 본문 SHA256 계산 → `new_hash`
4. `page_hashes[page]`의 `old_hash`와 비교
5. **같으면**: 스킵. 페이지 raw 다시 저장 안 함. **LLM 토큰 0.**
6. **다르면**:
   - `pages/{page}.html` (또는 `.md`) 로 raw 저장
   - `page_hashes[page] = new_hash`
   - 변경 페이지 목록에 추가 (Step 2 이후에서 LLM이 처리)

> 토큰 절약 핵심: curl로 받은 바이트를 hash만 비교 → 변경 없으면 그 페이지에 대한 **모든 LLM 처리를 건너뜀**. 주간에 거의 변경 없으면 점검 비용은 curl + hash 계산뿐.

404/리다이렉트/타임아웃은 `page-status.json`에 기록하고 다음 단계에서 그 페이지 제외. 3회 연속 실패한 페이지는 리포트에 "경로 변경 가능성, config 확인 필요"로 강조.

### Step 2: 변경 카테고리 분류

변경 감지된 항목별로 라벨:

| 라벨 | 조건 |
|------|------|
| **safe** | 새 기능 추가, 예시 보강, 오타 수정. 기존 API/필드 변경 없음. |
| **risky** | "deprecated", "removed", "renamed", "breaking", "no longer supported" 키워드 포함 또는 기존 필드명/도구명 표기 변경. |

판정은 변경된 페이지의 **diff 또는 새 내용**에서 키워드 grep. 애매하면 risky.

### Step 3: 워크스페이스 영향 스캔

risky 변경 또는 새 deprecation 발견 시:

1. 변경에서 추출한 키워드 set (예: `allowed-tools`, `subagent_type`, `mcp_tool` 같은 필드/도구명)
2. 다음 파일에서 grep:
   - `.claude/skills/*/SKILL.md` (frontmatter + 본문)
   - `.claude/agents/*.md` (frontmatter + 본문)
   - `.claude/commands/*.md`
3. 매칭되는 파일·라인을 모아 `affected_files` 리스트 생성

**`affected_files`가 비어있지 않으면 영향 있음**.

### Step 4: 적용 분기

각 변경에 대해:

| 변경 라벨 | 영향 여부 | 처리 |
|-----------|----------|------|
| safe | 영향 없음 | **자동**: 가이드에 즉시 반영 (있으면) |
| safe | 영향 있음 | 보류 — 호환성 검토 필요 |
| risky | 영향 없음 | 보류 — 자동 적용 금지 (안전 원칙) |
| risky | 영향 있음 | 보류 — **승인 요청 최우선** |

자동 반영은 **가이드 5개에 한정**. 가이드가 없는 페이지(hooks/mcp/output-styles/ide/cli)의 변경은 항상 리포트에만 노출.

### Step 5: 비전공자 요약본 생성

`./40-personal/41-daily/YYYY-MM/doc-digest-YYYY-MM-DD.md` 작성:

```markdown
# 클로드 주간 업데이트 요약 (YYYY-MM-DD)

## 한 줄 요약
(이번 주간에 가장 중요한 1개를 비전공자 표현으로)

## 내가 평소 쓰는 것에 영향?
- (영향 없음 — 그냥 새 기능만 추가됨)
또는
- ⚠ `<영향 받는 내 파일명>` — <한 줄 설명> → <권장 조치>

## 새로 써볼 만한 것 (1~2개)
- **<기능명>**: <한 문장 설명>
  - 시도: `<예시 명령 또는 트리거>`

## 그 외 변경 (3~5줄)
- ...

## 자세히 보려면
- 기술 가이드: `<상대경로>`
- 공식 docs 원문: <URL>

---
중요도: high / normal
```

> 이 파일은 daily-note와 별개 (daily-note는 사용자의 일상 기록). digest는 자동 생성물.

### Step 6: 승인 요청 (Step 4 보류 항목 있을 때만)

#### 6-A. inbox 파일
`./00-inbox/doc-update-pending-YYYY-MM-DD.md`:

```markdown
# 문서 변경 승인 요청 — YYYY-MM-DD

## 보류된 변경
### 1. <변경 제목>
- **출처**: <URL 또는 CHANGELOG 섹션>
- **라벨**: risky
- **요약**: <2~3줄>
- **영향받는 내 파일**:
  - `<file:line>` — <매칭 컨텍스트>
- **권장 조치**: <옵션 A/B 제시>
- **결정**: [ ] 적용 [ ] 무시 [ ] 일부만 적용 (메모: ___)

### 2. ...
```

#### 6-B. GitHub Issue
`gh issue create --repo sean9658/my-workspace --title "문서 업데이트 승인 요청 YYYY-MM-DD" --body "<위 inbox 파일과 동일 본문>" --label "doc-update,approval-needed"`

> Issue 라벨이 없으면 `gh label create doc-update`, `gh label create approval-needed`로 먼저 생성.

### Step 7: Telegram 전송

`.env`에서 `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` 로드. 없으면 알림 스킵하고 리포트에 표시.

**중요도 판단**:
- `important = has_risky_changes OR affects_workspace OR has_breaking_changes` (config의 `important_when`)

**전송 형식**:
- **important = true** → 비전공자 요약본 전체를 메시지로 (Markdown). 길면 분할.
- **important = false** → 10줄 이내 핵심:
  ```
  📄 클로드 문서 업데이트 (YYYY-MM-DD)
  ─────────
  • <변경 1>
  • <변경 2>
  • <변경 3>
  ...
  영향: 없음
  자세히: <my-workspace 경로>
  ```

전송 API:
```bash
curl -s -X POST "https://api.telegram.org/bot${TELEGRAM_BOT_TOKEN}/sendMessage" \
  -d chat_id="${TELEGRAM_CHAT_ID}" \
  -d parse_mode="Markdown" \
  --data-urlencode text@-
```

전송 실패는 리포트에 기록하지만 파이프라인은 중단하지 않음.

### Step 8: 캐시·버전 갱신

- `page-hashes.json`: 변경 페이지의 새 hash 반영
- `doc-versions.json`: `changelog_version`, 자동 반영된 가이드의 `docs_synced_version` 갱신. 보류된 가이드는 갱신 안 함 (다음 실행에서 다시 시도).
- `last_checked`: 오늘 날짜

### Step 9: 결과 리포트

stdout에 최종 리포트:

```markdown
# Doc Updater 실행 결과 (YYYY-MM-DD, mode=sync)

## 페이지 변경 감지
- 총 페이지 N개 점검, M개 변경 감지, K개 토큰 0 스킵

## 자동 반영
- [x] skills-guide.md (변경: <한 줄>)
- [ ] subagents-guide.md (변경 없음)

## 승인 요청 (보류)
- 1건 — 자세히: 00-inbox/doc-update-pending-YYYY-MM-DD.md
- GitHub Issue: #<num>

## 비전공자 요약본
- 40-personal/41-daily/YYYY-MM/doc-digest-YYYY-MM-DD.md (중요도: high)

## Telegram
- 전송 완료 (메시지 길이 N자)
또는
- 스킵 (TELEGRAM_* 환경변수 없음)

## 다음 단계
- 승인 요청을 보고 [ ]에 체크
- 적용할 항목 결정 시 "doc-updater에서 1번 승인" 식으로 지시
```

## 에러 처리

| 상황 | 대응 |
|------|------|
| WebFetch 실패 (네트워크) | 캐시된 페이지로 진행. 리포트에 "원격 페이지 X 확인 실패" 표시. |
| 페이지 404 | `page-status.json`에 기록. 다음 실행부터 해당 페이지 스킵. |
| `.env` 없음 / Telegram 변수 누락 | 알림 스킵, 리포트에 표시. 파일 갱신은 정상 진행. |
| `gh` 인증 안 됨 | Issue 생성 스킵, inbox 파일만 생성. 리포트에 표시. |
| 캐시 폴더 없음 | 자동 생성, 페이지 hash 빈 dict로 초기화. 첫 실행 = 풀 동기화. |
| 다중 버전 점프 (5+) | "큰 변경입니다. 계속할까요?" 확인 후 진행. (자동 모드에선 진행하되 리포트 강조.) |

## 안전 원칙 (변경 금지)

1. **risky 변경은 자동 적용 금지**. 항상 승인 요청.
2. **워크스페이스 스킬/에이전트 깨뜨릴 가능성 = 영향 있음**. 자동 보류.
3. **git commit 자체는 이 스킬이 함** (자동 모드에선) — 하지만 `safe + 영향 없음` 변경만 commit. risky/영향은 commit 안 함.
4. **사용자 수기 작성 부분 보존**. 가이드에 사용자가 추가한 메모/섹션을 덮어쓰지 말고 병합.
5. **Telegram 토큰을 코드/저장소에 넣지 않음**. `.env` 또는 클라우드 시크릿만.
6. **Breaking Changes는 시각적으로 강조**. ⚠ 마커 + 리포트 별도 섹션.

## 헬퍼 스크립트 (`scripts/`)

이 SKILL.md는 오케스트레이션 사양이다. 무거운 로직은 다음 스크립트에 위임:

- `scripts/fetch_pages.py` — 페이지 fetch + hash 비교 + 캐시 저장
- `scripts/classify.py` — 변경 텍스트 → safe/risky 라벨
- `scripts/impact_scan.py` — 워크스페이스 영향 grep
- `scripts/notify.py` — Telegram + GitHub Issue 전송
- `scripts/requirements.txt` — Python 의존성

(스크립트들은 Phase 2에서 작성. 그전까지 `sync` 모드는 SKILL.md 절차대로 Claude가 직접 수행.)
