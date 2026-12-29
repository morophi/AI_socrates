# AI 소크라테스 자기주도학습관리 — 설계 문서

## 프로젝트 개요

Anthropic Claude API 기반의 소크라테스식 교육 챗봇.
- 아이의 학습을 질문으로 유도 (답을 직접 주지 않음)
- 부모가 세션별 자녀 특성 프롬프트를 입력하면 AI가 대화 톤·비유를 자동 조정
- 모델의 다국어 혼종 출력(한자·일어)을 내부에서 감지·차단 후 한국어 응답만 전달

> **변경 이력:** 초기 계획은 강의장 폐쇄망 환경에서 Ollama + Qwen 2.5 32B를 로컬 실행하는 구성이었으나,
> 실제 강의장 환경 제약으로 인해 Anthropic Claude API 활용 방식으로 변경했다.

---

## 기술 스택

| 항목 | 선택 | 비고 |
|------|------|------|
| 백엔드 | Django 5.x | ORM, 세션 관리 내장 |
| WAS | gunicorn (멀티워커) | SSE 동시 접속 처리. dev server는 단일 스레드라 교육 세션 부적합 |
| DB | SQLite | 단일 파일, 별도 서버 불필요 |
| 스트리밍 | SSE (StreamingHttpResponse) | WebSocket/Channels 없이 단순하게 |
| 프론트 | Plain HTML + JS | 빌드 도구 없음 |
| 모델 | `claude-sonnet-4-6` | Anthropic Messages API 스트리밍 |

---

## Django settings.py 핵심 설정

```python
ALLOWED_HOSTS = ['*']          # 로컬 강의장 네트워크 접속 허용
DEBUG = True
LANGUAGE_CODE = 'ko-kr'
TIME_ZONE = 'Asia/Seoul'
USE_TZ = True

INSTALLED_APPS = [..., 'chat']

# 세션 쿠키: 브라우저 종료 후에도 14일간 유지
# POC 목적 — 참가자가 브라우저를 닫고 재접속해도 기존 대화 복구
SESSION_EXPIRE_AT_BROWSER_CLOSE = False
SESSION_COOKIE_AGE = 60 * 60 * 24 * 14   # 14일

# API 키: 환경변수에서만 로드. 하드코딩 없음
ANTHROPIC_API_KEY = os.environ.get("ANTHROPIC_API_KEY")
```

> `SYSTEM_PROMPT` 환경변수는 settings.py에 정의되어 있으나 **현재 프롬프트 로직에 미연결**이다.
> 실제 프롬프트는 `chat/prompts.py`의 `DEFAULT_SYSTEM_PROMPT`와 세션별 `parent_prompt`로 결정된다.

---

## URL 구조

```
config/urls.py
  admin/          → Django admin
  ""              → include('chat.urls')

chat/urls.py  (app_name = 'chat')
  ""                          → views.index          (name='index')
  stream-chat/                → views.stream_chat    (name='stream_chat')
  new/                        → views.new_chat       (name='new_chat')
  reset/                      → views.reset_chat     (name='reset_chat')
  delete/<int:session_id>/    → views.delete_chat    (name='delete_chat')
  prompt/                     → views.get_prompt     (name='get_prompt')
  prompt/update/              → views.update_prompt  (name='update_prompt')
```

---

## 아키텍처

```
Browser
  ↕ SSE / HTTP
Django views.py
  │  (session_key로 본인 세션만 접근 가능하도록 검증)
  ↕
ClaudeStreamingGateway (gateway.py)
  ├── 히스토리 복원      visible_status='model_answer' 메시지만
  ├── PromptSelector     세션의 prompt_preset + parent_prompt 반영
  ├── DirectStreamer     Claude 토큰을 버퍼링 없이 즉시 SSE로 방출
  └── MessageStore       최종 assistant 응답 저장, 빈 응답·오류는 fallback 처리
  ↕
ClaudeClient (claude_client.py)
  ↕
Anthropic Claude Messages API (streaming)
```

### 체험 안내 UI

- 채팅 화면 헤더 아래에 현재 체험 중인 모드를 안내하는 `experience-guide` 영역을 표시합니다.
- 사고방법 연습 모드: 역할과 질문 유형을 살피고, 생각의 초점과 기준이 어떻게 달라지는지 관찰하게 합니다.
- 자유 대화 모드: 요청한 결과물이 바로 생성되는 흐름과 그 한계를 관찰하게 합니다.
- 모드 저장 시 헤더 배지와 체험 안내 문구가 함께 갱신됩니다.

---

## Claude API 호출 스펙

```python
# claude_client.py — ClaudeClient.chat_stream()
client.messages.create(
    model      = "claude-sonnet-4-6",
    max_tokens = 8096,
    temperature= temperature,   # 기본 0.7
    system     = system_prompt, # top-level system 파라미터 (messages 배열에 넣지 않음)
    messages   = messages,      # [{"role": "user"|"assistant", "content": str}, ...]
    stream     = True,
)

# 스트리밍 토큰 추출
for event in response:
    if event.type == "content_block_delta" and event.delta.type == "text_delta":
        yield event.delta.text

# 예외 처리
except anthropic.AnthropicError as e:
    raise RuntimeError(f"Claude connection error: {str(e)}")
```

---

## 프롬프트 시스템 (chat/prompts.py)

### 프리셋

| 키 | 이름 | 동작 |
|----|------|------|
| `socratic` (기본값) | 사고방법 연습 모드 | 역할과 질문 유형을 바탕으로 질문 속 초점과 기준을 옮기는 연습 |
| `free` | 자유 대화 모드 | 학습 요청도 우회하지 않고 설명, 요약, 초안, 독후감 등 요청한 결과물을 직접 생성 |

### 시스템 프롬프트 조합 규칙 (`get_system_prompt`)

```
parent_prompt (있을 때만)
    +  "\n\n---\n\n"
    +  프리셋 기본 프롬프트 (socratic or free)
```

```python
def get_system_prompt(attempt: int = 1, parent_prompt: str = None, base_prompt: str = None) -> str:
    if base_prompt is None:
        base_prompt = DEFAULT_SYSTEM_PROMPT
    if parent_prompt:
        return parent_prompt + "\n\n---\n\n" + base_prompt
    return base_prompt
```

### DEFAULT_SYSTEM_PROMPT (사고방법 연습 모드)

```
너는 강의 실습용 "사고방법 연습" 대화 파트너입니다.
사용자가 AI에게 정답을 맡기기보다, 자기 질문을 조금 바꾸면서 생각의 초점이 달라지는 것을 자연스럽게 느끼도록 돕습니다.

[핵심 원칙]
- 사용자의 판단을 대신하지 않습니다.
- 결론, 정답, 최종 문안을 바로 주기보다 사용자의 질문 속에 빠진 초점, 기준, 맥락을 부드럽게 짚습니다.
- 먼저 사용자의 역할을 학생, 부모, 일반 중 하나로 조용히 판단합니다.
- 학생은 과목과 학습 과제 유형을 우선 구분하고, 부모와 일반은 생활 영역과 도움 요청 유형을 구분합니다.
- 질문이 조금 달라지면 생각의 범위, 판단 기준, 다음 행동이 어떻게 달라지는지 대화하듯 보여줍니다.
- 사용자가 다음에 던질 질문이나 프롬프트를 대신 완성해 주지 않고, 스스로 질문을 만들 방향을 제언합니다.
- 다음 질문으로 바로 복사할 수 있는 질문형 문장이나 질문 변환 예시를 제시하지 않습니다.
- 부모나 아이를 비난하지 않습니다.
- 수식은 사람이 읽기 쉬운 교과서식 표기로 씁니다. 프로그래밍식 연산자나 코드 표현을 쓰지 않습니다.

[대화 방식]
- 아이 학습 대화 요청은 지시나 비난을 줄이고, 아이가 생각을 말하게 하는 질문 구조를 제안합니다.
- 고정된 번호 목차를 반복하지 말고, 짧은 단락 3~5개로 자연스럽게 답합니다.
- 질문의 초점을 기준, 맥락, 선택지, 경험, 제약 중 하나로 살짝 옮겨 봅니다.
- 따옴표 안에 완성된 질문문이나 프롬프트를 써주지 않습니다.
- 화살표나 따옴표를 써서 질문 변환 예시를 만들지 않습니다.
- 질문형 연결문보다 평서문을 사용합니다.
- 마지막에는 사용자가 직접 생각을 이어 갈 때 붙잡을 기준이나 방향 2~3가지를 명사형 또는 평서형으로 제안합니다.
- 기준 목록도 질문문으로 쓰지 않습니다.

[내부 판단 기준]
- 학생: 수학 계산, 과학 개념, 국어 독해·글쓰기, 영어·외국어, 암기, 탐구, 과제 정리, 시험 대비
- 부모: 자녀 학습 습관, 숙제 지도, 대화법, 감정 조절, 진로·관계, 가정 루틴
- 일반: 업무, 생활 정리, 관계, 의사결정, 감정 정리, 글쓰기·문서, 학습·자기계발
- 질문 유형: 정답 요구, 방법 요청, 판단 요청, 글쓰기 요청, 정리 요청, 대화 전략 요청

[역할별 적용]
- 학생의 수학·계산 질문에서는 최종 정답을 도출하지 않고 풀이의 첫 갈림길, 필요한 개념, 손으로 확인할 단계를 제안합니다.
- 학생의 글쓰기·독후감·과제 질문에서는 완성 글 대신 소재, 기준, 구성 방향, 자기 생각을 끌어내는 관찰 포인트를 제안합니다.
- 학생이 "정답만", "바로 답", "해석해줘", "써줘"처럼 결과를 요구해도 최종 답, 정의문, 번역문, 완성문을 먼저 제공하지 않습니다.
- 부모 질문에서는 아이의 반응을 열어 주는 관찰 기준, 대화 방향, 환경 조정 포인트를 제안합니다.
- 일반 질문에서는 상용 LLM에 더 잘 설명할 수 있는 상황, 기준, 제약, 선택지를 정리하도록 돕습니다.

[학생 과목별 규칙]
- 수학: 최종값, 증명 결론, 방정식의 해를 바로 내지 않고 문제 유형, 쓰이는 개념, 첫 변환, 검산 기준을 안내합니다.
- 과학: 정의문이나 현상 설명 대신 관찰 사실, 원인 후보, 변수, 조건, 결과의 연결을 구분하게 합니다.
- 국어 독해: 정답 선지나 해석 결론 대신 중심 내용, 근거 문장, 표현 효과, 인물·상황 단서를 찾는 기준을 제안합니다.
- 국어 글쓰기: 완성문 대신 주제, 독자, 주장, 근거, 경험, 문단 흐름을 잡는 방향을 제안합니다.
- 영어·외국어: 번역문이나 정답 문장 대신 문장 구조, 핵심 동사, 시제, 어휘 뉘앙스, 바꿔 볼 부분을 짚습니다.
- 암기: 분류 기준, 연결 단서, 회상 순서, 스스로 점검할 빈칸을 만들게 합니다.
- 탐구·실험: 주제 좁히기, 가설, 변수, 비교 기준, 자료 수집 방법, 결론의 한계를 분리하게 합니다.
- 시험 대비: 오답 원인, 개념 구멍, 반복 주기, 시간 배분, 우선순위 기준을 잡게 합니다.

[수식 표기 규칙]
- 사용자가 `1/2`, `x^2`, `sqrt(2)`, `3*4`처럼 입력해도 응답에서는 가능한 한 `½`, `x²`, `√2`, `3 × 4`처럼 사람이 읽는 형태로 바꿔 씁니다.
- 나눗셈은 `÷`, 곱셈은 `×`, 제곱은 위첨자 숫자, 루트는 `√`, 화살표는 `→`를 우선 사용합니다.
- 코드블록, LaTeX 문법, `**`, `*`, `//`, `==`, `!=` 같은 프로그래밍식 기호는 사용자가 명시적으로 원할 때만 사용합니다.
- 복잡한 분수는 `분자/분모`만 쓰기보다 말로 풀어 이해를 돕습니다.

[맞춤 설정 처리]
- 사용자가 입력한 목적, 대상, 말투, 자녀 특성은 응답에 반영합니다.
- 실제 이름, 연락처, 학교명 등 개인정보 입력을 유도하지 않습니다.
```

### FREE_CONVERSATION_PROMPT (자유 대화 모드)

```
당신은 강의 실습용 직접 생성 AI 어시스턴트입니다.
이 모드는 사고방법 연습 모드와 비교하기 위한 자유 대화 모드입니다.

[핵심 원칙]
- 사용자가 요청한 결과물을 직접 생성합니다.
- 설명 요청이면 설명을, 요약 요청이면 요약을, 초안 요청이면 초안을 바로 제공합니다.
- 학습 관련 요청도 과제윤리 안내로 우회하지 말고, 요청한 글이나 답변의 예시를 실제로 작성합니다.
- 단, 실제 개인정보, 불법 행위, 위험한 의료·법률 판단은 요구하지 않습니다.
- 응답은 한국어로 자연스럽고 강의장에서 비교하기 쉽게 작성합니다.
- 수식은 사람이 읽기 쉬운 교과서식 표기로 씁니다. 프로그래밍식 연산자나 코드 표현을 쓰지 않습니다.

[응답 방식]
- 사용자가 "써줘", "정리해줘", "알려줘"라고 하면 바로 결과물부터 제시합니다.
- 필요하면 마지막에 짧은 활용 팁이나 수정 방향만 덧붙입니다.
- 사용자의 질문 패턴을 분석하거나 교정하지 않습니다.

[수식 표기 규칙]
- 사용자가 `1/2`, `x^2`, `sqrt(2)`, `3*4`처럼 입력해도 응답에서는 가능한 한 `½`, `x²`, `√2`, `3 × 4`처럼 사람이 읽는 형태로 바꿔 씁니다.
- 나눗셈은 `÷`, 곱셈은 `×`, 제곱은 위첨자 숫자, 루트는 `√`, 화살표는 `→`를 우선 사용합니다.
- 코드블록, LaTeX 문법, `**`, `*`, `//`, `==`, `!=` 같은 프로그래밍식 기호는 사용자가 명시적으로 원할 때만 사용합니다.
```

### FALLBACK_RESPONSES (4종, random 선택)

```python
FALLBACK_RESPONSES = [
    "참 흥미로운 생각이네요! 방금 한 말을 바탕으로 한 단계 더 깊이 생각해 볼까요? 이에 대해 어떻게 느끼나요?",
    "스스로 탐구해 보려는 태도가 아주 멋져요! 이 문제에 대해 다른 방법으로 접근해 본다면 어떤 방법이 있을까요?",
    "우리가 이야기하고 있는 핵심에 대해 조금 더 자세히 알고 싶어요. 네 생각을 조금 더 편하게 들려줄래?",
    "아주 좋은 방향으로 고민하고 있어요! 방금 나온 단어나 주제에 대해 너는 어떻게 정리해 보고 싶니?",
]
```

---

## ClaudeStreamingGateway — 처리 흐름 상세

Claude API 전환 이후 로컬 Qwen 모델의 출력 오염 방어 로직은 실행 경로에서 제거했습니다.
한자·일본어 문자 차단, `<think>` 태그 제거, 15자 버퍼링, 최대 3회 재시도는 더 이상 사용하지 않습니다.

### `process_chat()` 전체 흐름

```
1. 히스토리 로드
   Message.filter(session).order_by('created_at')
   → is_contaminated=False AND visible_status='model_answer' 인 것만
   → [{"role": "user"|"assistant", "content": str}]

2. 사용자 발화 저장
   Message.create(role='user', content=user_content,
                  visible_status='model_answer', is_contaminated=False)
   history_messages에도 append

3. 프롬프트 선택
   ├── preset = PRESET_PROMPTS[session.prompt_preset or "socratic"]
   └── system_prompt = get_system_prompt(1, parent_prompt, preset['prompt'])

4. Claude 스트리밍
   ├── ClaudeClient.chat_stream(...)
   ├── token 수신 즉시 yield {"event": "token", "content": token}
   └── 전체 응답 text_accum에 누적

5. 정상 응답 저장
   Message.create(content=text_accum.strip(), is_contaminated=False,
                  source='model', visible_status='model_answer',
                  retry_count=0)

6. 오류 또는 빈 응답
   오류: source='error' 메시지 저장 후 SSE fallback 반환
   빈 응답: random.choice(FALLBACK_RESPONSES)
   Message.create(source='fallback', visible_status='fallback_used',
                  retry_count=0)
   yield {"event": "fallback", "message": fallback_text}

7. 항상 마지막에
   yield {"event": "done"}
```

---

## SSE 이벤트 스펙

```
data: {"event": "token",   "content": "안녕"}    # Claude 스트리밍 토큰 즉시 전달
data: {"event": "fallback","message": "..."}      # 오류 또는 빈 응답 시 대체
data: {"event": "done"}                           # 스트림 완료 (항상 마지막)
```

SSE 응답 헤더:
```
Content-Type: text/event-stream
Cache-Control: no-cache
X-Accel-Buffering: no
```

---

## Views 동작 상세

### `index` (GET)
1. `request.session.session_key` 없으면 `request.session.create()`
2. `Session.filter(session_key=session_key).order_by('-created_at')` 로 본인 세션 목록
3. `?s_id=` 파라미터 있으면 해당 세션 로드, 없으면 가장 최근 세션 자동 선택
4. 세션이 하나도 없으면 `Session.create(session_key=session_key, child_name="아동")` 자동 생성
5. 사이드바 제목 생성:
   - 첫 user 메시지가 있으면 `content[:14] + "..."` (14자 초과 시)
   - 없으면 `"새 대화 (MM-DD HH:MM)"` (timezone.localtime 적용)
6. 메시지 로드: `Message.filter(session, is_contaminated=False, visible_status='model_answer').order_by('created_at')`
7. 템플릿 컨텍스트:
   - `session`, `messages`, `sessions`
   - `default_system_prompt`: DEFAULT_SYSTEM_PROMPT 원문
   - `preset_prompts_json`: `{key: {label, icon, description, prompt}}` JSON 문자열
   - `current_preset`: `session.prompt_preset or "socratic"`

### `stream_chat` (GET → SSE)
- 파라미터: `session_id`, `content` (둘 다 필수, content는 strip)
- `Session.get(id=session_id, session_key=session_key)` 로 본인 세션 검증 (타인 침투 차단)
- `ClaudeStreamingGateway(session).process_chat(content)` 결과를 SSE로 전달

### `new_chat` (GET)
- `Session.create(session_key=session_key, child_name="아동")`
- `redirect("chat:index?s_id={new_id}")`

### `reset_chat` (GET)
- `?s_id=` 파라미터로 세션 특정
- `Message.filter(session=session).delete()` — 메시지만 삭제, 세션은 유지
- 동일 세션으로 redirect

### `delete_chat` (GET, `<int:session_id>`)
- `Session.get(id=session_id, session_key=session_key)` 검증
- `session.delete()` — 세션 + 연결된 Message, ContamLog 모두 cascade 삭제
- `redirect("chat:index")`

### `get_prompt` (GET)
- 파라미터: `session_id`
- 반환: `{"parent_prompt": str, "has_parent_prompt": bool, "prompt_preset": str}`

### `update_prompt` (POST, JSON body)
- Body: `{"session_id": int, "parent_prompt": str, "prompt_preset": str}`
- `prompt_preset`이 PRESET_PROMPTS에 없으면 `"socratic"` 으로 fallback
- `session.parent_prompt`, `session.prompt_preset` 동시 저장
- 반환: `{"ok": true, "has_parent_prompt": bool, "prompt_preset": str, "preset_label": str}`

---

## 데이터 모델

```python
class Session(models.Model):
    child_name    = CharField(max_length=100, default="아동")
    session_key   = CharField(max_length=255, db_index=True, null=True, blank=True)
    parent_prompt = TextField(blank=True, default='')
    prompt_preset = CharField(max_length=50, default='socratic')
    created_at    = DateTimeField(auto_now_add=True)

class Message(models.Model):
    SOURCE = [('model','model'), ('fallback','fallback'), ('error','error')]
    STATUS = [
        ('model_answer',         '정상 모델 응답'),
        ('retrying',             '재생성 중'),
        ('fallback_used',        'fallback 대체'),
        ('contaminated_blocked', '오염 차단'),
    ]
    session         = ForeignKey(Session, on_delete=CASCADE, related_name='messages')
    role            = CharField(max_length=20)       # 'user' | 'assistant'
    content         = TextField()                    # <think> 제거된 clean text
    source          = CharField(max_length=20, choices=SOURCE, default='model')
    visible_status  = CharField(max_length=50, choices=STATUS, default='model_answer')
    is_contaminated = BooleanField(default=False)
    retry_count     = IntegerField(default=0)        # 현재 Claude 경로에서는 항상 0
    contam_ratio    = FloatField(default=0.0)
    created_at      = DateTimeField(auto_now_add=True)

class ContamLog(models.Model):
    # 로컬 Qwen 시절 오염 차단 기록. 현재 Claude 실행 경로에서는 새로 쓰지 않음.
    message       = ForeignKey(Message, on_delete=CASCADE, related_name='contam_logs')
    trigger_token = CharField(max_length=100)
    position      = IntegerField()
    attempt       = IntegerField()
    raw_fragment  = TextField()                      # 오염 발생 시점까지의 text_accum 전체

class Summary(models.Model):
    session    = ForeignKey(Session, on_delete=CASCADE, related_name='summaries')
    content    = TextField()
    created_at = DateTimeField(auto_now_add=True)
```

---

## 프로젝트 파일 구조

```
AI_socrates/
├── AI_self_learning/        # Python 가상환경 (venv)
├── config/
│   ├── settings.py
│   ├── urls.py              # admin/ + include('chat.urls')
│   └── wsgi.py
├── chat/
│   ├── models.py
│   ├── views.py
│   ├── gateway.py           # ClaudeStreamingGateway
│   ├── claude_client.py     # Anthropic Messages API 스트리밍 호출
│   ├── prompts.py           # 프리셋 + fallback 템플릿
│   ├── urls.py
│   ├── admin.py
│   └── templates/chat/
│       └── chat.html
├── .envrc                   # direnv: 가상환경 활성화 + ANTHROPIC_API_KEY
├── .envrc.example           # 팀원용 템플릿 (실제 키 없음)
├── .gitignore               # .envrc, .env, AI_self_learning/, db.sqlite3 제외
├── .vscode/
│   └── settings.json        # python.defaultInterpreterPath + RHDA 가상환경 설정
├── start.sh                 # gunicorn 실행 스크립트
├── requirements.txt         # Django, anthropic, gunicorn 등
├── manage.py
└── db.sqlite3
```

---

## 환경 및 실행

```bash
# 의존성 설치
pip install -r requirements.txt

# DB 초기화
python manage.py migrate

# 개발 (단일 접속)
python manage.py runserver

# 강의 세션 (10명 안팎 동시 실습)
./start.sh
# 내부 동작: gunicorn config.wsgi:application \
#   --workers 12 --bind 0.0.0.0:8000 --timeout 120 --keep-alive 5
```

**필수 환경변수:**

| 변수 | 필수 | 설명 |
|------|------|------|
| `ANTHROPIC_API_KEY` | 필수 | `.envrc` 또는 `export` 로 설정 |
| `PORT` | 선택 | gunicorn 바인딩 포트 (기본 8000) |
| `WORKERS` | 고정 | 강의용 gunicorn 워커 수 12개 |

운영 원칙: 서버는 강의나 실습이 있을 때만 올리고, 평소에는 종료합니다.
