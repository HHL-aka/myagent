# autoscope - Development Guide

**源代码链接**：https://github.com/HHL-aka/autoagent.git 



## Build, Lint & Test Commands

### Installation
```bash
pip install -e .           # Editable install
uv pip install -e .        # Faster with uv
pip install -e ".[full]"   # With all dependencies
pip install -e ".[dev]"    # Development dependencies
```

### Pre-commit Hooks (Required)
```bash
pip install pre-commit && pre-commit install
pre-commit run --all-files  # Run all checks
```
Includes: `black` (line-length=79), `flake8`, `pylint`, `mypy`

### Running Tests
```bash
pytest tests/                              # All tests
pytest tests/test_model.py                 # Single file
pytest tests/test_model.py::test_func -v   # Single test function
pytest -k "model" -v                       # Pattern match
pytest --cov=src/autoagent tests/          # With coverage
```

### Code Quality Tools
```bash
mypy src/autoagent --disallow-untyped-defs --disallow-incomplete-defs
flake8 src/autoagent --extend-ignore=E203
black --line-length=79 src/autoagent
pylint src/autoagent --disable=W0511,W0718,W0122,C0103,R0913,E0401,E1101
```

### Running the App
```bash
# Backend
cd backend && pip install -r requirements.txt && uvicorn app:app --host 0.0.0.0 --port 9600 --reload

# Frontend
cd frontend && npm install && npm run dev
```

---



**效果展示**

![image-20260309151546982]($%7Bimg%7D/image-20260309151546982.png)





![image-20260309153032511]($%7Bimg%7D/image-20260309153032511.png)

## Code Style Guidelines

### Priority Labels
- **[MUST]** - Required, PR will be rejected if not satisfied
- **[SHOULD]** - Strongly recommended
- **[MAY]** - Optional suggestion

### [MUST] Lazy Loading
Third-party dependencies must be imported at point of use, avoid centralized imports:
```python
def get_custom_agent_cls() -> "MyAgent":
    from autoagent.agent import AgentBase
    class MyAgent(AgentBase): ...
    return MyAgent
```

### [MUST] File Naming & Encapsulation
- Internal files: prefix with `_` (e.g., `_utils.py`)
- Internal classes/functions: prefix with `_`

### [MUST] Docstring Standards (English Required)
Use reStructuredText format for all classes/methods:
```python
def func(a: str, b: int | None = None) -> str:
    """{description}

    Args:
        a (`str`):
            The argument a
        b (`int | None`, optional):
            The argument b

    Returns:
        `str`:
            The return str
    """
```
Use RST syntax for special content: `.. note::`, `.. tip::`, `.. important::`, `.. code-block::`

### [MUST] Type Hints
- Use type hints for all signatures
- Use `|` syntax for unions (Python 3.10+): `str | None`
- Use `TYPE_CHECKING` for conditional imports

### [MUST] Error Handling
- Use specific exception types with meaningful messages
- Use `raise ... from` for exception chaining

### [MUST] Security
- NEVER hardcode API keys/tokens/passwords
- Use environment variables or config files
- Validate/sanitize user inputs

### [SHOULD] Code Conciseness
- Avoid unnecessary temporary variables
- Merge duplicate code blocks
- Prioritize reusing existing utility functions

### [MUST] Pre-commit Checks
- **Strict review**: Code should be modified rather than skipping checks
- **File-level check skipping is prohibited**
- Only allowed skip: agent class system prompt parameters

### Naming Conventions
| Type | Convention | Example |
|------|------------|---------|
| Modules | snake_case | `_model_base.py` |
| Classes | PascalCase | `ChatModelBase` |
| Functions | snake_case | `get_response()` |
| Constants | UPPER_SNAKE_CASE | `MAX_RETRIES` |

### Git Standards
- **[MUST]** PR Title: Follow Conventional Commits
- Must use prefixes: `feat/fix/docs/ci/refactor/test`
- Format: `feat(scope): description`

---

## Project Architecture

### Directory Structure
```
autoagent/                  # Core library
├── _config.py              # Configuration
├── _logging.py             # Logging
├── _version.py             # Version
├── autoagent/              # Main package
│   ├── model/              # LLM models (OpenAI, Anthropic, Gemini, DashScope, Ollama)
│   ├── rag/                # RAG components
│   │   ├── _reader/        # File readers (PDF, Word, Text, Image)
│   │   ├── _store/         # Vector stores (Qdrant, Milvus, MySQL)
│   │   ├── _simple_knowledge.py
│   │   └── _knowledge_base.py
│   ├── memory/             # Memory management
│   ├── message/            # Message handling
│   ├── session/            # Session management
│   ├── tool/               # Tool system
│   ├── tts/                # TTS models
│   ├── token/              # Token counting
│   ├── tracing/            # Distributed tracing
│   ├── plan/               # Planning
│   ├── pipeline/           # Pipeline
│   ├── evaluate/           # Evaluation
│   └── _mcp/               # MCP protocol

backend/                    # FastAPI backend
├── app.py                  # Main entry
├── routers/                # API routes (30+)
│   ├── chat.py             # Chat API
│   ├── upload.py           # File upload & parsing
│   ├── sandbox.py          # Sandbox API
│   ├── auth.py             # Authentication
│   ├── rag.py              # RAG API
│   ├── multimodal.py       # Multimodal AI
│   ├── tts.py              # Text-to-speech
│   ├── agent.py            # Agent management
│   ├── ecommerce.py        # E-commerce
│   ├── deployment.py       # Deployment
│   └── ...
├── services/               # Business services (20+)
│   ├── agent.py
│   ├── document.py         # Document processing
│   ├── multimodal.py
│   ├── ecommerce_agent.py
│   ├── knowledge_graph.py
│   ├── memory.py
│   ├── rag.py
│   └── ...
└── middleware/            # Middleware

frontend/                   # React + Vite
├── src/
│   ├── App.jsx            # Main React component
│   └── index.css          # Styles

sandbox/                    # Sandbox management
├── jina_sandbox.py        # Jina Cloud Sandbox (5 modes)
└── local_sandbox.py       # Local fallback

tests/                      # Unit tests
```

### System Architecture Diagram
```
┌─────────────────────────────────────────────────────────────────────────┐
│                              Client (Frontend)                          │
│                    React + Vite (Port 3002)                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  3-Column Layout: Sidebar (260px) │ Chat │ Right Panel (500px) │   │
│  │  - Fixed input at bottom                                   │   │
│  │  - Message queue for rapid sends                            │   │
│  │  - File upload with parsing (PDF/Word/Excel)               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                           Backend (FastAPI)                             │
│                          Port: 9600                                      │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                        API Routes (30+)                          │    │
│  │  /api/chat  /api/upload/*  /api/sandbox/*  /api/auth/*        │    │
│  │  /api/rag   /api/multimodal  /api/tts  /api/agent            │    │
│  └─────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
          ┌─────────────────────────┼─────────────────────────┐
          ▼                         ▼                         ▼
┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐
│   LLM Services  │   │  Sandbox Manager │   │   RAG Services  │
│   (OpenAI/      │   │  (5 Modes)       │   │   (Qdrant/      │
│    Anthropic/   │   │                  │   │    Milvus)      │
│    Gemini/      │   │  - Singleton     │   │                 │
│    DashScope/   │   │  - Pool          │   │  - File Readers │
│    Ollama)      │   │  - Session       │   │  - Vector Store │
│                 │   │  - Smart         │   │  - Knowledge    │
└─────────────────┘   │  - Cost-Opt      │   └─────────────────┘
                       └─────────────────┘
                                    │
          ┌─────────────────────────┼─────────────────────────┐
          ▼                         ▼                         ▼
┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐
│   TTS Services  │   │  File Analyzer  │   │   Agent/Memory  │
│   (OpenAI/      │   │  (PDF/Word/     │   │                 │
│    Gemini/      │   │   Excel OCR)   │   │                 │
│    DashScope)   │   └─────────────────┘   └─────────────────┘
└─────────────────┘

### Sandbox Manager Architecture (5 Modes)
```
┌─────────────────────────────────────────────────────────────────────────┐
│                      Sandbox Manager (jina_sandbox.py)                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌──────────────────┐                                                  │
│  │  SandboxManager │  (单例模式)                                       │
│  │  Singleton      │  - 适合开发调试                                    │
│  └──────────────────┘  - 适合多轮对话                                    │
│                                                                         │
│  ┌──────────────────┐                                                  │
│  │  SandboxPool     │  (连接池模式)                                     │
│  │  Connection Pool │  - 适合高并发生产环境                              │
│  └──────────────────┘  - 预创建多个实例                                  │
│                                                                         │
│  ┌──────────────────┐                                                  │
│  │  SessionManager │  (会话模式)                                       │
│  │  Per-Session    │  - 适合多用户多会话场景                            │
│  └──────────────────┘  - 每个会话独立 Sandbox                           │
│                                                                         │
│  ┌──────────────────┐                                                  │
│  │ SmartSandboxMgr  │  (智能复用模式)                                   │
│  │  Smart Reuse    │  - 按 user_id:session_id 复用                      │
│  └──────────────────┘  - 按需重建，防止状态累积                          │
│                                                                         │
│  ┌──────────────────┐                                                  │
│  │ CostOptimizedMgr │  (成本优化模式)                                   │
│  │  On-Demand       │  - 懒加载，按需创建                               │
│  └──────────────────┘  - 闲置自动销毁                                   │
│                                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│  Support Features:                                                     │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │
│  │  Templates  │  │  Retry     │  │  Logging    │  │  Metrics    │    │
│  │  - dev     │  │  - tenacity│  │  - struct   │  │  - cost    │    │
│  │  - prod    │  │  - 3x      │  │  - per op   │  │  - stats   │    │
│  │  - long    │  │  - exp back│  │  - file+con │  │  - export  │    │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘    │
└─────────────────────────────────────────────────────────────────────────┘
```

### Sandbox API Endpoints
```
/api/sandbox
├── GET    /templates              # 获取可用模板
├── POST   /create                 # 创建沙箱
├── POST   /execute                # 执行代码
├── DELETE /singleton              # 销毁单例
│
├── /pool
│   ├── GET  /status               # 连接池状态
│
├── /session
│   ├── POST   /{id}/create        # 创建会话
│   ├── POST   /{id}/execute       # 会话执行
│   ├── DELETE /{id}               # 销毁会话
│   ├── GET    /{id}/info          # 会话信息
│   ├── POST   /cleanup            # 清理过期
│   └── GET    /list               # 会话列表
│
├── /smart
│   ├── GET  /stats                # 智能复用统计
│   ├── DELETE /{user}/{session}  # 销毁
│   └── POST  /cleanup             # 清理空闲
│
├── /cost
│   ├── POST  /{key}/get           # 懒加载获取
│   ├── DELETE /{key}              # 销毁
│   ├── POST  /cleanup             # 清理闲置
│   └── GET   /stats               # 成本统计
│
├── /batch
│   └── POST /                     # 批量处理
│
└── /metrics
    ├── GET  /                     # 所有指标
    ├── GET  /{id}                 # 指定指标
    ├── POST /export                # 导出
    └── POST /reset                # 重置
```

### Key External Services
- Redis (caching, rate limiting)
- Celery (async tasks)
- Neo4j (knowledge graph)
- Qdrant/Milvus (vector database)
- LLM Providers (OpenAI, Anthropic, DashScope, Gemini, Ollama)
- Jina Cloud Sandbox (code execution)

---

## Dependencies

### Development
```bash
pip install -e ".[dev]"
```

### Core
```bash
pip install fastapi uvicorn pydantic
pip install openai anthropic dashscope google-generativeai
pip install langgraph langchain langchain-core
pip install redis celery fakeredis
```

### Sandbox (Optional)
```bash
pip install jina>=3.0       # Jina Cloud Sandbox
pip install tenacity>=8.0  # Retry mechanism
```

---

## Configuration

### Environment Variables
```env
# LLM
LLM_API_KEY=your_api_key
LLM_PROVIDER=openai
DEFAULT_MODEL=gpt-4

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379

# Sandbox
JINA_SANDBOX_TEMPLATE=dev-template  # dev/prod/long-task
JINA_API_KEY=your_jina_api_key

# Metrics
COST_PER_SECOND=0.0001
```

### Sandbox Templates
| Template | Timeout | Use Case |
|----------|---------|----------|
| `dev-template` | 2 hours | Development/Debugging |
| `prod-template` | 5 minutes | Production |
| `long-task-template` | 3 hours | Long-running tasks |

---

## Development Notes

- Backend runs on port **9600**
- Frontend runs on port **3002**
- Chat API: `POST http://localhost:9600/api/chat`
- Sandbox API: `POST http://localhost:9600/api/sandbox/execute`
- Health check: `GET http://localhost:9600/health`

### Frontend Features

- Input textarea with fixed height (rows=2)
- Message queue system for rapid message sending (messages merge when LLM is busy)
- 3-column layout: sidebar (260px) + chat area + right panel (500px)
- Input box fixed at bottom using Flexbox
- User messages display with `white-space: pre-wrap` to preserve line breaks
- Copy button positioned below message bubbles
- New chat: only appears in sidebar after sending a message (not just clicking "新聊天")
- File upload with parsing: PDF/Word/Excel/TXT are parsed on backend before sending
- Image upload: analyze image via LLM when sending (not on upload)

### Image Upload Flow
```
1. Upload image → Preview in input box
2. Click send → Backend analyzes image with LLM (qwen-vl-plus)
3. Display image + analysis content in message bubble
4. Send to LLM for response
```

### File Upload Parsing
```
Upload → Backend parses file:
- PDF → Extract text
- Word → Parse paragraphs
- Excel → Parse tables
- TXT/MD → Read text
```

### Sandbox Usage Examples

```python
# 1. Single instance (development)
from sandbox.jina_sandbox import get_sandbox_manager
manager = get_sandbox_manager(template_name="dev-template")
sandbox = manager.get_or_create()
result = sandbox.exec("print('hello')")

# 2. Connection pool (production)
from sandbox.jina_sandbox import get_sandbox_pool
pool = get_sandbox_pool(pool_size=5)
sandbox = pool.acquire()
try:
    result = sandbox.exec(code)
finally:
    pool.release(sandbox)

# 3. Per-session (multi-user)
from sandbox.jina_sandbox import get_session_manager
session_mgr = get_session_manager()
sandbox = session_mgr.get_session(session_id)
if not sandbox:
    sandbox = session_mgr.create_session(session_id)

# 4. Smart reuse (user+session)
from sandbox.jina_sandbox import get_smart_manager
smart = get_smart_manager(max_reuse=50)
sandbox = smart.get_sandbox(user_id, session_id)

# 5. Cost optimized (on-demand)
from sandbox.jina_sandbox import get_cost_optimized_manager
cost_mgr = get_cost_optimized_manager(idle_threshold=300)
sandbox = cost_mgr.get_sandbox("task-key")
cost_mgr.cleanup_idle()  # Clean idle instances

# 6. Batch processing
from sandbox.jina_sandbox import batch_process_tasks
results = await batch_process_tasks(tasks, pool_size=5)
```
