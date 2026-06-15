# Do Better Workspace (공유용 템플릿)

> **이 폴더는 "공유용" 깨끗한 배포본입니다.**
> 특정 개인의 데일리 노트·위키 내용·업무 데이터는 들어 있지 않습니다.
> 폴더 구조 + 스킬/커맨드/에이전트(도구) + 템플릿 + 몇 개의 **샘플 md**만 담겨 있어,
> 받는 사람이 **처음 상태에서 바로 자기 워크스페이스로 시작**할 수 있습니다.

---

## 이게 뭔가요?

Claude Code와 Johnny Decimal 시스템을 결합한 **비개발자용 PKM(개인 지식관리) 워크스페이스**입니다.

- 자연어로 호출하는 **Skills** (키워드 자동 트리거)
- 지식이 쌓일수록 가치가 커지는 **Wiki 복리 시스템**
- 폴더를 열기만 하면 Claude가 규칙을 자동으로 읽는 **CLAUDE.md**

## 시작하기

### 1. 이 폴더를 VS Code로 열기
VS Code에서 이 폴더를 열고, 터미널에서 `claude` 실행. (설치가 처음이면 아래 "환경 세팅" 참고)

### 2. 초기 설정
Claude에게:
```
워크스페이스 세팅해줘
```
`setup-workspace` 스킬이 대화형으로 프로필 작성 → Python 환경 → 첫 Daily Note까지 잡아줍니다.

### 3. 일상 루틴
```
오늘 daily note 만들어줘      # daily-note 스킬
할 일 추가해줘: 이메일 답장   # todo 스킬
이 아이디어 기록해줘          # idea 스킬
```

## 환경 세팅 (처음이라면)

VS Code · Git · Python(Anaconda) · Node.js · Claude Code가 필요합니다. 공식 다운로드:

- Claude Code 설치 안내: https://code.claude.com/docs/en/setup
- VS Code: https://code.visualstudio.com/download
- Node.js(LTS): https://nodejs.org/en/download
- Anaconda(파이썬): https://www.anaconda.com/download
- Git for Windows: https://git-scm.com/downloads/win

## 폴더 구조

```
.claude/          # 스킬·커맨드·에이전트 (도구) — 그대로 사용
00-inbox/         # 빠른 캡처 (20개 미만 유지)
00-system/        # 템플릿·가이드
10-projects/      # 활성 프로젝트 (시한부)   ← 샘플 1개 들어있음
20-operations/    # 지속 운영 업무
30-knowledge/
  00-wiki/        # 지식 위키 (복리 축적)    ← 빈 index/log + 샘플 토픽 1개
  37-claude-code/ # Claude Code 지식
40-personal/
  41-daily/       # Daily Notes              ← 샘플 1개
  42-weekly/      # Weekly Reviews
  43-ideas/       # 아이디어                 ← 샘플 1개
  44-reflections/ # 회고/학습
  46-todos/       # active-todos.md          ← 빈 양식
50-resources/     # 참고 자료·첨부
90-archive/       # 완료/중단 항목
```

## 참고

- 포함된 스킬 일부(`ecount-자동입력` 등)는 특정 업무에 맞춘 예시입니다. 필요 없으면 `.claude/skills/`에서 폴더째 지우면 됩니다.
- `.claude/skills/README.md`에서 전체 스킬 목록을 볼 수 있습니다.
- 위키 운영 규칙은 `30-knowledge/00-wiki/SCHEMA.md` 참고.

## License

MIT — 자유롭게 사용하고 수정하세요.
