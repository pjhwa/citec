# Antigravity 스웜을 위한 무료 GitHub 저장소 20선 (Gemini 4 Neon)

## 출처

- 작성자: Shelpid.WI3M ([@Shelpid_WI3M](https://x.com/Shelpid_WI3M))
- 원문: [https://x.com/Shelpid_WI3M/status/2127846232651444286](https://x.com/Shelpid_WI3M/status/2127846232651444286)
- 게시 시각: 2026-12-02 04:24 (Asia/Seoul, KST). 원문 시각은 2026-12-01 19:24 UTC.
- 첨부: 약 25초 세로 영상(저장소 목록을 보여주는 클립). 원문 게시에서 볼 수 있습니다.
- 인용 글: 같은 작성자의 X Article [Stop /swarming Everything: The Gemini 4 Neon Playbook for AI Agent Teams](https://x.com/i/article/2126344767323648002) (인용 게시: [https://x.com/Shelpid_WI3M/status/2126348051878924299](https://x.com/Shelpid_WI3M/status/2126348051878924299), 2026-11-28 01:10 KST)

이 문서는 Antigravity 같은 코딩 에이전트가 읽고 바로 쓰도록, 원문 게시와 인용 글에 나온 저장소, 사용 순서, 복사 가능한 프롬프트만 정리한 것입니다. 수치는 원문에 나온 것만 옮겼습니다.

## 요약

작성자는 Gemini 4 Neon으로 `/swarm`만 돌리기 전에, 이 게시글을 Antigravity에 넣으라고 합니다. 무료 GitHub 저장소 20개(작성자 기준 이 중 12개는 Google)가 스웜에 두뇌, 메모리, 눈(문서와 웹 읽기), 얼굴(상태 UI), 손(배포와 운영), 가드(테스트, 추적, 격리)를 보태 준다는 내용입니다.

한 밤에 20개를 다 붙이지 말고, 아래 세 개부터 시작하라고 합니다.

1. [conductor](https://github.com/gemini-cli-extensions/conductor): 프로젝트 맥락을 저장소에 남겨 에이전트가 매번 처음부터 시작하지 않게 함
2. [markitdown](https://github.com/microsoft/markitdown): PDF, Word, Excel, PowerPoint를 에이전트가 읽을 수 있는 Markdown으로 변환 (Microsoft)
3. [promptfoo](https://github.com/promptfoo/promptfoo): 프롬프트와 에이전트를 사용자가 만나기 전에 테스트하고 레드팀

그다음 Antigravity에 이 글을 붙여 넣고, Neon에게 지금 스웜에 빠진 것이 무엇인지 물어보라고 합니다. 스웜 팀 구성의 자세한 가이드는 아래 인용 글에 있습니다.

## 핵심 내용: 저장소 20개

작성자가 나눈 여섯 그룹입니다. 설명은 원문 표현을 한국어로 옮긴 것이고, 링크는 원문 `t.co`를 펼친 주소입니다.

### Brains: 어떤 스택에서든 Gemini로 만들기

1. **js-genai** — TypeScript와 JavaScript용 공식 Google Gen AI SDK. [googleapis/js-genai](https://github.com/googleapis/js-genai)
2. **genkit** — Google의 오픈소스 AI 앱과 에이전트 프레임워크. Firebase가 만들어 프로덕션에서 쓴다고 소개합니다. [genkit-ai/genkit](https://github.com/genkit-ai/genkit)
3. **genai-processors** — Google의 Python 라이브러리. 비동기, 병렬 Gemini 파이프라인용. [google-gemini/genai-processors](https://github.com/google-gemini/genai-processors)

### Memory: 매번 처음부터 시작하지 않기

4. **conductor** — Antigravity용 스펙 주도 개발. 프로젝트 맥락이 저장소에 남아, 모든 에이전트가 그걸 알고 시작함. [gemini-cli-extensions/conductor](https://github.com/gemini-cli-extensions/conductor)
5. **mem0** — 사용자, 결정, 이전 실행을 기억하는 메모리 계층. [mem0ai/mem0](https://github.com/mem0ai/mem0)
6. **langextract** — Google 라이브러리. 지저분한 텍스트를 구조화 데이터로 바꾸고, 각 필드를 출처 위치에 연결함. [google/langextract](https://github.com/google/langextract)

### Eyes: 무엇이든 읽기

7. **markitdown** — PDF, Word, Excel, PowerPoint를 깨끗한 Markdown으로 변환. Microsoft. [microsoft/markitdown](https://github.com/microsoft/markitdown)
8. **crawl4ai** — 웹사이트를 LLM이 읽기 좋은 Markdown으로 바꾸는 오픈소스 크롤러. [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai)
9. **magika** — Google의 AI 파일 형식 감지기. 파일 이름이 거짓이어도 실제 형식을 본다고 소개합니다. [google/magika](https://github.com/google/magika)

### Faces: 에이전트가 무엇을 하는지 보기

10. **A2UI** — Google의 오픈소스 생성형 UI 프레임워크. 에이전트가 긴 텍스트 대신 실제 위젯으로 답함. [a2ui-project/a2ui](https://github.com/a2ui-project/a2ui)
11. **adk-web** — ADK 개발자 UI. 에이전트, 도구 호출, 이벤트를 실시간으로 봄. [google/adk-web](https://github.com/google/adk-web)
12. **a2a-inspector** — 브라우저에서 A2A 에이전트를 검사, 디버그, 검증. [a2aproject/a2a-inspector](https://github.com/a2aproject/a2a-inspector)

### Hands: 배포하고 운영하기

13. **github-mcp-server** — GitHub 공식 MCP 서버. 코드, 이슈, PR, Actions를 에이전트에 연결. [github/github-mcp-server](https://github.com/github/github-mcp-server)
14. **cloud-run-mcp** — 에이전트가 만든 것을 Cloud Run에 바로 배포. [GoogleCloudPlatform/cloud-run-mcp](https://github.com/GoogleCloudPlatform/cloud-run-mcp)
15. **gcloud-mcp** — 에이전트가 평범한 말로 gcloud CLI를 통해 Google Cloud를 다룸. [googleapis/gcloud-mcp](https://github.com/googleapis/gcloud-mcp)
16. **workspace** — 터미널에서 에이전트가 Gmail, Docs, Sheets, Slides, Chat, Calendar를 씀. [gemini-cli-extensions/workspace](https://github.com/gemini-cli-extensions/workspace)

### Guards: 테스트, 추적, 격리

17. **promptfoo** — 프롬프트와 에이전트를 사용자가 만나기 전에 테스트하고 레드팀. [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo)
18. **langfuse** — 매 실행의 단계, 토큰, 비용을 추적하는 오픈소스 트레이싱. [langfuse/langfuse](https://github.com/langfuse/langfuse)
19. **gVisor** — Google의 애플리케이션 커널. 에이전트가 쓴 코드를 내 기계와 격리해 실행. [gvisor/gvisor](https://github.com/gvisor/gvisor)
20. **gitleaks** — 커밋에 들어가기 전에 API 키와 시크릿을 잡음. [gitleaks/gitleaks](https://github.com/gitleaks/gitleaks)

참고: 원문 링크 `https://t.co/9aBQEj47aF`는 펼치면 [https://github.com/gvisor/gvisor](https://github.com/gvisor/gvisor)입니다. 같은 저장소의 Google 미러는 [https://github.com/google/gvisor](https://github.com/google/gvisor)입니다.

## Antigravity에서 바로 쓸 지시

원문이 제안하는 사용법입니다. 아래를 Antigravity에 붙여 넣을 수 있습니다.

```
이 X 게시(https://x.com/Shelpid_WI3M/status/2127846232651444286)의 무료 GitHub 저장소 20개를 기준으로, 지금 이 프로젝트/스웜에 빠진 것이 무엇인지 알려줘.

우선순위는 원문 권고대로 conductor(프로젝트 맥락), markitdown(문서 읽기), promptfoo(테스트)를 먼저 보고, 나머지는 Brains / Memory / Eyes / Faces / Hands / Guards 그룹으로 나눠 부족한 것만 제안해줘. 한 번에 20개를 다 붙이지 말 것.

저장소 목록:
1. js-genai — https://github.com/googleapis/js-genai
2. genkit — https://github.com/genkit-ai/genkit
3. genai-processors — https://github.com/google-gemini/genai-processors
4. conductor — https://github.com/gemini-cli-extensions/conductor
5. mem0 — https://github.com/mem0ai/mem0
6. langextract — https://github.com/google/langextract
7. markitdown — https://github.com/microsoft/markitdown
8. crawl4ai — https://github.com/unclecode/crawl4ai
9. magika — https://github.com/google/magika
10. A2UI — https://github.com/a2ui-project/a2ui
11. adk-web — https://github.com/google/adk-web
12. a2a-inspector — https://github.com/a2aproject/a2a-inspector
13. github-mcp-server — https://github.com/github/github-mcp-server
14. cloud-run-mcp — https://github.com/GoogleCloudPlatform/cloud-run-mcp
15. gcloud-mcp — https://github.com/googleapis/gcloud-mcp
16. workspace — https://github.com/gemini-cli-extensions/workspace
17. promptfoo — https://github.com/promptfoo/promptfoo
18. langfuse — https://github.com/langfuse/langfuse
19. gVisor — https://github.com/gvisor/gvisor
20. gitleaks — https://github.com/gitleaks/gitleaks
```

원문 문장 그대로는 아래와 같습니다.

```
Paste this post into Antigravity and ask Neon which of these your swarm is missing.
```

## 인용 글 요약: 팀 모드를 고르는 플레이북

원문 게시가 가리키는 장문 글의 요지입니다. 자세한 본문과 수치는 [해당 Article](https://x.com/i/article/2126344767323648002)을 확인하면 됩니다.

작성자에 따르면, 출시 당시 Artificial Analysis 지능 순위는 Neon이 3위였고, Coding Agent Index에서 Antigravity의 Neon은 59점, Claude Code의 Opus 5.5와 Fable 5.2는 각 58점이었습니다. 작업당 비용은 Neon $6.86, 위 두 Claude 구성은 $12.61와 $15.47이라고 합니다. 요지는 "가장 똑똑한 챗봇"이 아니라, 하루 종일 돌리면서 다른 에이전트를 지휘할 수 있는 관리자용 모델이라는 점입니다.

Antigravity의 멀티 에이전트는 만능 업그레이드가 아니라, 일 모양에 맞는 네 가지 중 하나를 고르는 문제라고 합니다. 잘못된 모드를 고르면 쿼터만 여러 배로 쓴 채 서로 말다툼하는 그룹 채팅이 된다고 경고합니다.

- 평범한 하루 업무 → Orchestrator. Neon이 생각하고 Hydrogen이 구현
- 서로 안 겹치는 조각으로 나뉘는 넓은 일 → `/swarm`
- 한곳에 엉킨 어려운 문제 → `/boost`
- 며칠 단위의 긴 프로젝트 → `/teamwork`
- 모든 팀에 예외 없이 → 그 일을 쓰지 않은 회의론자(skeptic, verifier)

역할은 세 가지입니다.

- 두뇌: Gemini 4 Neon. 코드베이스를 읽고 계획을 쓰며 결과를 판단. API 가격은 백만 토큰당 입력 $3, 출력 $15. 캐시 입력은 $0.15(95% 할인)라고 합니다.
- 손: Gemini 4 Hydrogen. 파일 수정, 명령 실행, 빌드와 테스트. Neon의 절반인 입력 $1.50, 출력 $7.50.
- 회의론자: verifier. 깨끗한 컨텍스트로 시작해서, 실제 파일과 테스트 출력으로 주장을 검증. 모델이 아니라 역할입니다.

인용 글이 제시하는 30초 테스트: 위 세 가지(넓음, 어려움, 긴 일) 중 무엇인지 바로 말할 수 없으면, 네 번째(Orchestrator, 팀을 만들지 않음)입니다.

쿼터 관련 주의(인용 글 기준):

- 스웜은 쿼터를 빨리 씁니다. 작업자마다 자신만의 컨텍스트를 채웁니다.
- 쿼터에 걸려 멈춘 작업자는, 쿼터가 살아도 자동으로 재시작하지 않습니다. 보드 글, 직접 메시지, 또는 모델 전환으로 깨워야 합니다.
- xhigh는 가장 깊고 느리고 비싼 설정입니다. 인용 글은 Artificial Analysis GDP.pdf 벤치마크에서 Neon이 xhigh 28.0%, high 33.4%였다고 적습니다. 기본은 high, 틀린 대가가 클 때만 올리라고 합니다.
- Antigravity 안에서는 토큰 과금이 아니라 플랜 쿼터를 쓰고, Pro와 Ultra는 5시간마다 주간 한도 안에서 갱신된다고 합니다. Neon은 AI Pro 또는 Ultra가 필요하고, 무료와 AI Plus는 Hydrogen을 쓴다고 합니다.
- Carbon API 가격은 인용 글 기준으로 프로모션(입력 $2, 출력 $10)이 11월 30일에 끝나고, 이후 입력 $4, 출력 $20이라고 합니다.

### 인용 글의 복사 가능한 프롬프트

아래는 인용 글에 코드 블록으로 실린 문장을 그대로 옮긴 것입니다. Antigravity에 붙여 쓸 수 있습니다.

Orchestrator 시작 프롬프트:

```
Plan first, read-only. Before you touch a file, give me:
1. What changes, and where (files + functions)
2. What could break
3. The one command that proves it works
Then build it. If that command fails twice, stop and re-plan. No patching around it.
```

`/swarm` 테스트 커버리지 예시:

```
/swarm Add missing unit tests for src/billing, src/auth, src/search and src/notify.

One worker per module. Each worker owns only that module's test files and never edits source code.
Found a real bug? Post it on the board. Don't fix it.
Workers on Gemini 4 Hydrogen. Verifier on Gemini 4 Neon.
Done = npm test passes, and the verifier confirms every new test asserts real behavior (no empty or always-green tests).
Finish with one summary: tests added per module, bugs found, anything skipped and why.
```

`/swarm` 조사(읽기 전용) 예시:

```
/swarm Investigate why p95 latency doubled after the last release. Read-only: nobody edits code.

One investigator per suspect: database queries, the cache layer, the new middleware, runtime and GC settings.
Every finding needs a file path + line number, or a command and its real output.
Verifier on Gemini 4 Neon re-checks every claim and bounces anything without a receipt.
Done = one ranked list on the board: suspect, evidence, confidence, the fix you'd try first.
```

CLI에서 쓰는 명령:

```
agy                # start the Antigravity CLI
/swarm <task>      # spin up the crew
/swarm board       # watch the live board (Alt+S reopens it)
/agents            # list the workers and open one
Alt+J, Ctrl+K      # jump to the next pending approval, approve it
```

작업자 브리프 네 줄:

```
OWNS:       the files or questions this worker is responsible for
NEVER:      what it must not touch (other workers' files, prod config, the lockfile)
DONE WHEN:  the exact command or check that proves it
REPORT:     where results go and in what format (paths + line numbers, to the verifier)
```

`/boost` 플레이키 테스트 예시:

```
/boost Find the root cause of the intermittent failure in checkout.test.ts. It fails about 1 run in 20.
Requirements:
- Reproduce it deterministically before changing anything
- Fix the cause, not the symptom: no retries, no longer timeouts
- Prove it: the test passes 200 runs in a row
```

`/boost` 알고리즘(빠르고 정확해야 함) 예시:

```
/boost Make search() in src/search/rank.ts at least 3x faster on bench/queries.json.
Requirements:
- Identical results to today on every query in the benchmark file
- Before and after numbers from the bench script, pasted as real output
- No new dependencies
```

`/teamwork` 인터뷰 치트시트:

```
DONE MEANS:  <one sentence a stranger could check>
CHECKS:
  - <requirement 1>  ->  <test suite | benchmark script | rubric judge>
  - <requirement 2>  ->  <...>
BANNED:      fake mocks, skipped tests, copied core logic
FOLDER:      ~/teamwork_projects/<name>
```

회의론자(verifier) 시스템 프롬프트:

```
You are the skeptic on this team. You did not write any of this work.
For every claim on the board:
1. Open the file and line it cites. No citation = reject.
2. Re-run the command it says passed. Paste the real output.
3. Reply APPROVED or BOUNCED, one line per problem.
Never fix the work yourself. Send it back to the worker who wrote it.
```

Antigravity가 없을 때, 인용 글이 제시한 Gemini API 패턴(Hydrogen이 초안, Neon이 판정, 승인될 때까지 수정). 인용 글은 Neon이 유료 API 티어에서 동작하고, 이 API의 thinking level은 LOW, MEDIUM, HIGH(기본값), XHIGH이며, 예전 `thinking_budget` 파라미터는 Neon에서 오류가 나므로 빼라고 합니다.

```python
from google import genai
from google.genai import types
from pydantic import BaseModel

client = genai.Client()  # reads GEMINI_API_KEY

class Verdict(BaseModel):
    approved: bool
    problems: list[str]

def ask(model, prompt, level, schema=None):
    config = types.GenerateContentConfig(
        thinking_config=types.ThinkingConfig(thinking_level=level),
        response_mime_type="application/json" if schema else None,
        response_schema=schema,
    )
    return client.models.generate_content(model=model, contents=prompt, config=config)

task = "Write a Python function that retries an HTTP call with exponential backoff and jitter."
draft = ask("gemini-4-hydrogen", task, "MEDIUM").text

for attempt in range(3):
    verdict = ask(
        "gemini-4-neon",
        "You are the skeptic. You did not write this code. "
        f"Approve only if it meets every requirement.\n\nTASK:\n{task}\n\nCODE:\n{draft}",
        "HIGH",
        schema=Verdict,
    ).parsed
    if verdict.approved:
        break
    fixes = "\n".join(verdict.problems)
    draft = ask(
        "gemini-4-hydrogen",
        f"{task}\n\nFix these problems:\n{fixes}\n\nYour last draft:\n{draft}",
        "MEDIUM",
    ).text

print(draft)
```

## 원문 링크 목록

### 게시와 인용 글

- [원문 게시 (X)](https://x.com/Shelpid_WI3M/status/2127846232651444286)
- [작성자 @Shelpid_WI3M](https://x.com/Shelpid_WI3M)
- [인용 게시](https://x.com/Shelpid_WI3M/status/2126348051878924299)
- [인용 Article: Stop /swarming Everything: The Gemini 4 Neon Playbook for AI Agent Teams](https://x.com/i/article/2126344767323648002)

### 저장소 20개

- [js-genai (googleapis/js-genai)](https://github.com/googleapis/js-genai)
- [genkit (genkit-ai/genkit)](https://github.com/genkit-ai/genkit)
- [genai-processors (google-gemini/genai-processors)](https://github.com/google-gemini/genai-processors)
- [conductor (gemini-cli-extensions/conductor)](https://github.com/gemini-cli-extensions/conductor)
- [mem0 (mem0ai/mem0)](https://github.com/mem0ai/mem0)
- [langextract (google/langextract)](https://github.com/google/langextract)
- [markitdown (microsoft/markitdown)](https://github.com/microsoft/markitdown)
- [crawl4ai (unclecode/crawl4ai)](https://github.com/unclecode/crawl4ai)
- [magika (google/magika)](https://github.com/google/magika)
- [A2UI (a2ui-project/a2ui)](https://github.com/a2ui-project/a2ui)
- [adk-web (google/adk-web)](https://github.com/google/adk-web)
- [a2a-inspector (a2aproject/a2a-inspector)](https://github.com/a2aproject/a2a-inspector)
- [github-mcp-server (github/github-mcp-server)](https://github.com/github/github-mcp-server)
- [cloud-run-mcp (GoogleCloudPlatform/cloud-run-mcp)](https://github.com/GoogleCloudPlatform/cloud-run-mcp)
- [gcloud-mcp (googleapis/gcloud-mcp)](https://github.com/googleapis/gcloud-mcp)
- [workspace (gemini-cli-extensions/workspace)](https://github.com/gemini-cli-extensions/workspace)
- [promptfoo (promptfoo/promptfoo)](https://github.com/promptfoo/promptfoo)
- [langfuse (langfuse/langfuse)](https://github.com/langfuse/langfuse)
- [gVisor (gvisor/gvisor)](https://github.com/gvisor/gvisor)
- [gitleaks (gitleaks/gitleaks)](https://github.com/gitleaks/gitleaks)

## 정리 메모

- X API의 짧은 `text` 필드는 미리보기만 돌아왔고, 전체 본문(저장소 20개와 맺음말)은 공개 게시 페이지에서 확인했습니다. 같은 작성자의 추가 스레드 답글은 없었습니다.
- 원문 `t.co` 주소는 위에서 펼친 GitHub 또는 X Article 주소로 바꿔 적었습니다.
