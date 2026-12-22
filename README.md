# claude-setup

Claude Code 개인 설정 모음. 스킬·에이전트·플러그인·MCP를 `install.sh` 한 번으로 설치한다.

> 사용법과 프롬프트(처음 세팅·개선): [디자인](GUIDE.md) · [개발](GUIDE-dev.md) · [업무(마케팅·영업·법무·재무)](GUIDE-work.md) · [기타 도구](GUIDE-tools.md)

## 설치

- **로컬 PC:** `bash install.sh` (여러 번 실행해도 안전)
- **SSH 서버:** 아래 한 줄을 실행한다. 처음이면 받아서 설치하고, 이미 있으면 최신으로 받아 다시 설치한다. 레포를 고친 뒤에도 같은 줄을 다시 돌리면 된다.

  ```bash
  git clone https://github.com/kmk2649-byte/claude-setup ~/claude-setup 2>/dev/null || git -C ~/claude-setup pull; bash ~/claude-setup/install.sh
  ```
  미리 필요한 것: `claude` 설치·로그인, Node.js, Python 3. 브라우저는 `install.sh`가 agent-browser CLI와 Chrome for Testing을 받아 둔다(화면 없는 Linux는 `--with-deps`로 시스템 라이브러리까지). 클라우드는 내장 Chromium을 쓴다.
- **클라우드 세션:** 환경의 setup script가 이 레포 `main`의 `install.sh`를 실행한다. 클라우드는 그 결과를 저장해 두고 다음 세션부터 복원만 하므로, 세션 시작 훅(`settings/sync.sh`)이 `main`이 바뀌었는지 보고 바뀌었으면 `install.sh`를 다시 돌린다(바뀐 게 없으면 1초 안에 끝남). 로컬 PC도 같은 훅으로 자동 업데이트된다. 저장된 결과를 새로 만들려면 setup script에 아무 줄이나 바꾸면 된다.

> 설치 줄마다 `|| true`가 붙어 있어 실패해도 조용히 넘어간다. 새로 넣은 게 안 보이면 해당 명령을 직접 실행해 오류를 확인할 것.

## 전역 규칙 (`CLAUDE.md`)

모든 프로젝트에 적용할 규칙. `install.sh`가 `~/.claude/CLAUDE.md`의 `<!-- claude-setup:start -->`~`end` 구간에 넣는다. 다시 실행하면 그 구간만 바꾸고 구간 밖에 직접 적은 내용은 남긴다. 규칙을 고칠 때는 이 레포의 `CLAUDE.md`만 고치면 된다.

## 스킬 (`skills/`)

| 스킬 | 설명 |
|---|---|
| impeccable | UI 디자인 종합 도구(v4.8.2). 디자인, 리디자인, 검토, 다듬기, 색·타이포·레이아웃·애니메이션, 접근성, 반응형. 디자인 검출 훅은 기본으로 끔(필요한 프로젝트에서만 `/impeccable hooks on`). 검출기 실행 파일(22MB)은 처음 쓸 때 내려받는다 (pbakaus/impeccable) |
| unslop | AI 티 나는 기존 화면을 고친다. 제품에서 방향을 찾은 뒤 간격→색→아이콘→문구→글꼴→레이아웃→세부→이미지→애니메이션 순서로 손보고, 히어로 이미지 생성·고치기 전후 영상(ffmpeg 필요)도 만든다 (heydamir/unslop, CC BY 4.0) |
| design-taste-frontend | 템플릿 같지 않은 랜딩 페이지·포트폴리오 제작. 리디자인은 현재 상태 점검부터 (Leonxlnx/taste-skill) |
| emil-design-eng | Emil Kowalski의 UI 철학으로 컴포넌트·애니메이션·디테일 다듬기 (emilkowalski/skill) |
| web-design-guidelines | Vercel 웹 인터페이스 가이드라인으로 UI 코드 검토 (`파일:줄` 형식) (vercel-labs/agent-skills) |
| stack-diagram | 기술 스택 한 문장으로 공식 로고가 들어간 아키텍처 다이어그램을 HTML·PNG(라이트·다크)·TSX로 만든다. AWS·GCP·Azure·k8s는 공식 아이콘. 로고 받기에 네트워크 필요, PNG는 Playwright, 한글 라벨은 `fonts-noto-cjk`가 있어야 제대로 나온다. 공개 갤러리 공유는 묻고 나서만. 로컬 수정: SKILL.md의 클라우드 업체별 규칙·공유 절차를 `references/vendors.md`·`share.md`로 빼서 절반으로 줄임(원본 업데이트 때 다시 나눌 것) (caru-ini/stack-diagram, MIT) |
| anatomy | 개념을 실제 기계로 바꿔 움직이는 아이소메트릭 SVG 설명도(HTML·React, WebGL·A4 PDF 선택)로 그린다. 한 장에 약 21만 토큰이라 직접 부를 때만(`/anatomy 개념`). Node 20.10+, 검사에 Chromium. 갤러리 공유는 요청할 때만. 로컬 수정: `disable-model-invocation: true` 추가(설명이 넓어 stack-diagram 요청을 가로채지 않게), 예제 PDF·`.github`·`tests` 삭제(원본 업데이트 때 다시 적용) (wheresryan22/anatomy, MIT) |
| hallmark | 구조까지 다양하게 만드는 anti-AI-slop 디자인. 테마 21종, `audit`·`redesign`·`study`(URL·스크린샷에서 디자인 DNA 추출) (Nutlope/hallmark) |
| design-flow | 디자인 요청의 기본 진입점. 스킬 이름을 안 불러도 "디자인 검토해 줘·세련되게·AI 티 안 나게"면 이걸 탄다. ①방향(새 화면 impeccable, 기존 화면 unslop) ②재료(ui-ux-pro-max 팔레트·폰트 검색) ③디테일(emil-design-eng) ④다른 눈 비판(hallmark audit, 방향 요약 없이) ⑤최종 점검(web-design-guidelines + impeccable 최종 검토). 작은 수정은 ①⑤만, "전체 검토"면 전부. ③~⑤는 하위 에이전트라 무거운 설명서가 메인에 안 쌓인다 (자체 작성) |
| scope | 글을 사람이 쓴 것처럼 쓴다. StoryScope 연구(AI 소설 6만여 편 분석)를 바탕으로 이야기 구성(교훈 정리하는 결말, 한 줄 전개, 깨달음 마무리)부터 고치고 그다음 AI 말버릇을 지운다. 이미 쓴 글은 AI 티 나는 곳 5개 이내 + 고친 글 전체. `/scope 요청`. 소설·에세이·블로그·SNS·자기소개서·편지에 자동으로 켜지고, 업무 문서(법무·재무 메모·보고서·명세)는 `/scope`로 부를 때만(로컬 수정: 원본 설명에서 "레포트"를 빼고 이 줄을 넣음). 한국어·짧은 글엔 연구가 검증되지 않았다고 스킬이 스스로 밝힘 (릴스몬 배포 zip, 라이선스 표기 없음) |
| session-wrap | 작업을 마칠 때 `세션 정리해 줘`(또는 `/session-wrap`). 바꾼 것·정한 것과 이유·다음 할 일을 정해진 양식으로 레포 `NOTES.md` 맨 위에 쌓고, 함께 고쳐야 할 문서(명세·README 표·install.sh)가 빠졌는지 점검하고, 다음 세션에 붙여 넣을 프롬프트를 준다. 전역 규칙 「세션」 항목이 큰 기능이 끝날 때 이걸 쓴다 (요즘IT 「AI 코딩 세션 10개를 동시에 관리하는 개발 워크플로우」의 종료 스킬 참고, 자체 작성) |
| graphify | 코드·문서·이미지를 지식 그래프로 만들어 구조와 관계를 질문 (safishamsi/graphify) |
| find-skills | "이런 걸 하는 스킬 있어?"라고 물으면 skills.sh에서 찾아 설치 횟수·출처를 확인하고 추천·설치 (vercel-labs/skills) |
| mcp-builder | Python(FastMCP)·TypeScript로 MCP 서버 만들기 안내와 평가 스크립트 (anthropics/skills) |
| arena | 답이 마음에 안 들 때 `/arena --quick 과제`. 서브에이전트들이 같은 과제를 서로 다른 전략으로 풀고, 공격·방어·심판 채점 토너먼트로 하나만 남긴다. 기본은 100명(서브에이전트 595회 호출)이라 평소엔 `--quick`(16명, 91회). 파일을 현재 폴더 `.arena/`에 쓰므로 수정 자동 승인 모드 권장. Python 3 필요 (Jakeschincariol/arena-skill, MIT) |
| court | 아이디어·계획이 괜찮은지 물을 때 `/court 아이디어`. 검사·변호 Claude가 논쟁하고, 서로 다른 관점의 배심원 12명이 따로 투표한 뒤 판사가 판결과 "무죄가 되려면 바꿀 것"을 정리한다(서브에이전트 17회, `--quick`은 6명·11회). 파일을 현재 폴더 `.court/`에 쓴다. Python 3 필요 (alexyc9381/court-skill, MIT) |
| model-ladder | `/model-ladder 할 일` 로 큰 작업을 조각으로 나눠 모델 사다리(하이쿠→소넷→오퍼스→페이블)대로 맡긴다. 시작 전에 "누가 무엇을" 표를 보여 주고, 결과를 확인해 실패한 조각은 한 단계 위로 올린다. 평소 규칙은 전역 규칙과 `ladder-hook`이 항상 지키게 하고, 이 스킬은 큰 작업 때 확실히 나눠 하라고 부르는 용도 |
| agent-browser | 브라우저 자동화 CLI(페이지 열기·클릭·입력·스크린샷·데이터 추출). 화면 요소를 `@e1` 같은 짧은 번호로 보여 줘 토큰이 적게 든다. 사용법은 `agent-browser skills get core`로 설치된 버전에 맞게 불러온다 (vercel-labs/agent-browser) |
| service-spec | `/service-spec 문제 한 줄`(이미 있는 프로젝트면 코드를 읽어 거꾸로)로 서로 ID로 연결된 기획 문서(개요·요구사항·기능명세·유저플로우·정책·화면설계·DB 스키마·QA 시트)를 레포 `docs/spec/`에 만든다. 수정은 제안→승인→반영→`CHANGELOG.md`, 구현은 코드에 `spec: FN-003` 주석으로 연결하고 테스트 결과를 QA 시트에 채운다. 명세↔코드 어긋남 점검 포함. 전역 규칙으로 모든 프로젝트에 자동 적용(기능 작업 끝에 명세 동기화, 새 프로젝트는 명세부터) (Babel AI 방식 참고, 자체 작성) |
| modernize | 오래된 PR을 최신 기본 브랜치에 맞춰 rebase하고 충돌을 정리한다. "이 PR modernize해" (t3dotgg/tstack) |
| takeover | 다른 사람·에이전트가 하던 PR·브랜치·작업을 넘겨받아 끝낸다. 원래 기여자 표기는 유지 (t3dotgg/tstack) |

## 에이전트 (`agents/`)

| 에이전트 | 설명 |
|---|---|
| fable-expert | 가장 상위 모델(Fable)로 도는 해결사. 두 번 고쳐도 안 잡히는 버그, 설계 결정, 보안·돈·데이터 이전 코드 검토, 큰 변경의 최종 검토에만 부른다. 비싸니 일상 작업엔 쓰지 않는다 |
| sonnet-worker | 소넷·effort low로 도는 실행 담당. 여러 파일 정리, 작고 명확한 수정·글 초안. 모델 사다리 ② |
| opus-worker | 오퍼스·effort medium. 보통 기능·버그 수정, 원인 분석, 계산 로직. 모델 사다리 ③ |
| opus-deep | 오퍼스·effort xhigh. 설계, 여러 파일 수정, 요구가 불명확한 일. 모델 사다리 ④ (Model Routing Playbook 참고: 단계마다 effort 고정) |
| haiku-helper | 하이쿠로 도는 잡일 담당. 파일 찾기·여러 파일 훑어 요약·로그 요약·이름 바꾸기·기계적 수정·명령 하나 실행. 판단이 필요하면 "상위 모델로 넘길 일"이라 보고하고 멈춘다(그다음은 소넷→오퍼스→페이블 순서). 지우기·덮어쓰기 명령 안 씀. 메인 모델 토큰을 아끼려고 넣음 (PICK IT 「클로드 한도 2배 이상 늘리는 법」 참고) |
| Explore | 기본 탐색 도우미를 하이쿠로 바꿈(읽기만). 큰 프로젝트에서 찾는 힘이 아쉬우면 이 파일만 지우면 원래(메인 모델과 같은 모델)로 돌아간다 |
| impeccable-asset-producer | (impeccable 보조) 승인된 시안에서 이미지 에셋 추출 |
| impeccable-documenter | (impeccable 보조) 완성된 결과물에서 `DESIGN.md` 작성 |
| impeccable-finish-reviewer | (impeccable 보조) 완성본이 시안과 품질 기준에 맞는지 검토 |
| impeccable-manual-edit-applier | (impeccable 보조) 브라우저에서 직접 고친 문구를 소스에 반영 |

## 플러그인

| 플러그인 | 마켓플레이스 | 설명 |
|---|---|---|
| ponytail | DietrichGebert/ponytail | 가장 단순한 해결책 모드. 과한 설계 리뷰(`ponytail-review`)와 레포 점검(`ponytail-audit`) 포함 |
| superpowers | claude-plugins-official | 기획 → 계획 → TDD → 디버깅 → 검증 → 리뷰 순으로 진행하는 개발 규칙 모음 |
| claude-code-setup | claude-plugins-official | 코드베이스를 분석해 훅·스킬·MCP·서브에이전트 추천 |
| ui-ux-pro-max | nextlevelbuilder/ui-ux-pro-max-skill | 스타일·팔레트·폰트 조합·차트·스택별 가이드를 로컬 DB로 검색해 디자인 시스템 생성 (Python 3 필요). 배너·브랜드·슬라이드·shadcn/ui 스킬 포함 |
| legal (marketing·sales는 전역에서 끔) | anthropics/knowledge-work-plugins | 법무(계약 검토·NDA·컴플라이언스 등 9) 스킬. marketing(8)·sales(38)는 매 턴 토큰을 먹어 전역에서 끄고, 쓰는 프로젝트의 `.claude/settings.json` `enabledPlugins`에 `"sales@knowledge-work-plugins": true`처럼 넣어 그 프로젝트에서만 켠다(새 세션부터 적용). 함께 등록되는 원격 MCP(HubSpot·Salesforce·DocuSign 등)는 각각 로그인해야 쓰이고, 클라우드에서는 '인증 필요'로만 보인다 |
| accounting | hany202507/finance-ai-skills | 한국 회계 실무 9: 현금흐름표·리스(K-IFRS 1116)·월 결산(더존 업로드)·자금일보·매입매출장 검토·증권거래전표·회계기준 검토 등. 매 세션 약 4천 토큰 |
| tax | hany202507/finance-ai-skills | 한국 세무 실무 10: 부가세 신고서 검토·급여대장과 원천세 전자신고 파일·양도소득세·법인세 검토와 세액감면·세법 자문. 매 세션 약 5천 토큰. 결과는 초안이라 신고 전 사람이 확인한다 |
| finance (끔) | anthropics/knowledge-work-plugins | 미국 기준(US GAAP·SOX)이라 끄고 accounting·tax로 대신한다. `korea/finance.local.md`는 회계·세무 작업의 기준으로 계속 쓴다 |

## MCP

| MCP | 설명 |
|---|---|
| uplika | Uplika(`https://api.uplika.com/mcp`): 네이버 블로그·인스타 등 글 발행, 임시저장, 키워드 조사·리포트, 노출 점검, 성과. 터미널 Claude Code(먼더 디플린 직원 포함)에서 쓰려고 넣음. 설치 후 `claude` 실행 → `/mcp` → uplika → Authenticate로 한 번 로그인해야 한다. 로그인한 계정 권한 그대로라 **발행까지 가능**하니, 에이전트에게 발행 전 확인을 받으라고 정해 둘 것. Claude 앱·클라우드 세션은 claude.ai 커넥터로 따로 연결돼 있다 |
| taxdoctor | 택스닥터(`https://mcp.taxdoctorai.com/mcp`, 주식회사 커널스페이스): 한국 세법 조문(과거 시점 포함)·판례·예규·심판례·조세조약 조회, 인용 번호 확인. 로그인 없음. 조문 검색어가 외부 AI(TypeSafe AI)로도 가므로 회사명·거래처·실제 금액은 넣지 않는다 |
| accountingwiki | 회계위키(`https://accountingwiki.co.kr/api/mcp`, 민간): K-IFRS·일반기업회계기준·감사기준·내부회계 문단, 질의회신, 감리지적사례를 문장으로 검색, 인용 대조. 로그인 없음. 찾기는 회계위키, 원문 확인은 MyKIFRS(claude.ai 커넥터) |

`install.sh`에 넣지 않고 claude.ai 커넥터로 쓰는 MCP (로그인이 브라우저에서 필요해서, 한 번 연결하면 클라우드·데스크톱·웹 모두에서 쓸 수 있다):

| MCP | 설치 |
|---|---|
| QuantConnect | https://claude.ai/customize/connectors 에서 커스텀 커넥터 추가 → URL `https://www.quantconnect.com/api/v2/mcp` → Connect 후 조직 선택·Authorize → 새 세션. 조직에 유료 agent node(A1-1 이상)가 필요하다. PC·SSH 터미널에서만 쓸 때는 `claude mcp add --transport http --scope user quantconnect https://www.quantconnect.com/api/v2/mcp` 후 `/mcp`로 로그인 |

## 겹치는 것

- **코드 리뷰:** 그냥 "코드 리뷰해"면 전역 규칙대로 `code-review`(버그)·`ponytail-review`(과한 설계)를 함께 돌려 합친다. 하나만 원하면 그 이름으로 부를 것. `superpowers:requesting-code-review`는 따로.
- **여러 에이전트 대결:** `arena`는 같은 과제의 여러 답 중 가장 좋은 답을 고르고, `court`는 아이디어 하나가 좋은지 나쁜지 판정한다.
- **다른 관점 받기:** `/arena`는 같은 과제의 *답*을 여러 개 만들어 겨루게 하고, `/court`는 이미 정한 *아이디어*를 찬반으로 심사한다.
- **디자인:** impeccable이 가장 넓고, design-taste-frontend는 새 페이지 제작, web-design-guidelines는 규칙 점검, ui-ux-pro-max는 스타일·팔레트·폰트 데이터 검색, hallmark는 기존 사이트 디자인 분석(`study`)이 강점. 함께 쓸 때는 새로 만들기·방향 잡기는 hallmark, 기존 화면에서 AI 티 지우기는 unslop으로 나눈다(hallmark로 만든 뒤 unslop으로 마무리). ui-ux-pro-max의 `design`·`ui-ux-pro-max` 스킬과 hallmark, design-taste-frontend는 impeccable과 범위가 겹친다.

## 넣었다가 뺀 것

| 항목 | 뺀 이유 |
|---|---|
| example-skills (anthropics/skills) | 디자인은 impeccable·design-taste-frontend로 충분하고, 나머지는 기본 스킬과 겹침 |
| productivity (knowledge-work-plugins) | memory-management 스킬이 CLAUDE.md·memory/에 기억을 써서 second-brain 규칙과 겹침 |
| claude-mem, OmniRoute, Headroom, task-observer | 클라우드 컨테이너는 세션이 끝나면 지워지거나 로컬 프록시가 필요해 맞지 않음. 로컬 PC 전용으로는 고려 가능 |

## 설정 훅 (`settings/`)

`install.sh`가 `~/.claude/settings.json`의 `hooks`에 합친다. 다시 실행해도 하나만 남고, 다른 설정·훅은 그대로 둔다.

| 파일 | 설명 |
|---|---|
| agent-board-hooks.json | 에이전트 현황판(`Personal_Dashboard`). 세션 시작·질문·대기·완료·오류·종료 때 상태를 Supabase `report_status()`에 보낸다. 이 레포가 공개라 anon 키는 넣지 않고 환경변수 `AGENT_BOARD_ANON_KEY`로 받는다. 클라우드는 환경 설정의 환경변수에 넣는다. 변수가 없는 환경의 세션은 현황판에 안 나올 뿐 작업은 그대로 된다. 훅 전용 쓰기 키 `AGENT_BOARD_HOOK_KEY`도 헤더 `x-hook-key`로 보낸다(대시보드 DB `hook_key`에 해시가 들어가면 이 키 없는 보고는 거절. 만드는 법은 `Personal_Dashboard` README) |
| office-hooks.json, office-hook.py | Claude 오피스(`Personal_Dashboard`의 `office.html`). 도구 사용 전후·실패·하위 에이전트 끝마다 `office-hook.py`(→ `~/.claude/`)를 백그라운드로 띄워 작업을 기다리게 하지 않는다. 스크립트는 훅 입력에서 설명·파일 이름 같은 짧은 값만 남기고, 층 이름은 세션을 시작한 저장소로 정하며(다른 저장소로 cd 해도 층이 안 바뀜), 도구를 쓰기 직전이면 세션 기록 끝에서 Claude의 생각·말 앞부분 100자를 꺼내 생각 구름으로 보낸다(2026-10-20 사용자 승인). Supabase `report_office()`에 보내며 같은 `AGENT_BOARD_ANON_KEY`와 `AGENT_BOARD_HOOK_KEY`(헤더 `x-hook-key`)를 쓴다. 질문·대기·완료·세션 시작·끝은 현황판 훅(`report_status`)이 보내면 DB 트리거가 오피스 기록으로도 남긴다(설정 스크립트를 다시 안 돌리는 기존 세션도 보이게). `install.sh`가 실제로 도는 파이썬(`python3`→`python`→`py`, 윈도우는 `python3`가 없거나 스토어 안내용일 때가 많음)을 골라 훅 명령에 넣고, 파이썬이 없으면 경고만 하고 훅을 안 넣는다 |

## 한국 기준 플레이북 (`korea/`)

legal 플러그인은 원래 미국 기준(미국 주법)이고, 회계·세무 작업은 K-IFRS·일반기업회계기준을 기본으로 한다. `install.sh`가 `korea/legal.local.md`·`korea/finance.local.md`를 `~/.claude/`에 넣고, 전역 규칙(CLAUDE.md)이 이 파일을 기본 플레이북으로 읽게 한다. 프로젝트 `.claude/`에 같은 이름의 파일이 있으면 그쪽이 우선이다.

## 추가·삭제할 때

1. 스킬은 `skills/<이름>/`, 에이전트는 `agents/`에 넣고, 플러그인·MCP는 `install.sh`에 한 줄 추가.
2. `npx skills add ...`는 `.claude/skills/`와 `skills-lock.json`을 만든다. 스킬 폴더만 `skills/`로 옮기고 나머지는 지운다.
3. 이 README의 표도 같은 PR에서 고친다.
