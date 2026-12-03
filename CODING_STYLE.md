# Coding Style Guide

How I write code. This is a working instruction for coding agents, not an aspiration. When you write or change code for me, follow it exactly. If an existing codebase disagrees with this guide, match the codebase for formatting, and follow this guide for structure, naming, comments, and tests.

The examples are in Python because that is where most of my code lives. The principles apply in any language. The domains in the examples (a trading system, a language-learning app, an analytics pipeline) are illustrations only.

---

## 1. Core principles

These four ideas come first. Every rule below is one of them in practice.

| Principle | What it means for me |
|---|---|
| **KISS** | Write the simplest code that solves today's problem clearly. A short function beats a clever one. |
| **YAGNI** | Do not build for requirements nobody has asked for. No speculative parameters, plugin systems, or config knobs. |
| **DRY** | One fact lives in one place: a constant, an enum, a lookup table, or a helper. Do not copy logic. Do not copy magic values. |
| **SOLID** | Small classes with one job. Depend on abstract interfaces, not vendors. Wire concrete classes in one place. |

When these principles pull against each other, apply them in this order:

1. **KISS and YAGNI beat SOLID.** Do not add an interface until there is a real second implementation, a test fake that needs it, or a vendor boundary.
2. **Do not stretch DRY.** Two pieces of code that look alike but change for different reasons stay separate. Remove duplication only when it is the same fact.

---

## 2. Architecture and layering

### 2.1 Layers

Split code by responsibility. Each layer only imports from the layers listed below it.

| Layer | Contains | Must not contain |
|---|---|---|
| **Entry points** (HTTP routers, CLI `main`, notebooks) | Request parsing. Calling one service. Turning exceptions into status codes or exit codes. | Business rules or SQL. |
| **Application / services** | Orchestration. One service per use case or area, e.g. `CreditService` or `ExecutedVolumeProcessor`. | Vendor SDK calls or HTTP types. |
| **Domain** | Entities, value objects, enums, pure rules, and abstract ports (interfaces). | Imports from infrastructure or frameworks. Keep this strict for new code. |
| **Infrastructure** | Adapters for databases, vendor APIs, storage, mail, and language models. Each one implements a domain port. | Business decisions. |

For small projects, use flat modules with the same separation: `model.py`, `repository.py`, `services.py`, `schemas.py`, `constants.py`, `exceptions.py`, `enums.py`. Do not create the full folder tree for a 300-line project.

### 2.2 Ports and adapters

- Name an abstract interface `Abstract<Role>`, e.g. `AbstractOrderRepository` or `AbstractSignedUrlIssuer`. Use `abc.ABC` plus `@abstractmethod`. Use a `Protocol` when you only need structural typing for a third-party object you don't own, e.g. "anything with `.cursor()`".
- Name the concrete class after its technology and its role: `SqlOrderRepository`, `S3SignedUrlIssuer`, `SmtpMailSender`, `HttpWeatherClient`.
- Abstract methods have no body beyond `raise NotImplementedError` or `...`. Give one a docstring only when the contract isn't obvious from its name.

```python
class AbstractSignedUrlIssuer(ABC):
    """Domain port for turning a storage object key into a fetchable URL."""

    @abstractmethod
    def signed_url_for_object_key(self, object_key: str, *, expiration_seconds: int) -> str:
        raise NotImplementedError
```

### 2.3 Dependency injection

- Pass collaborators in through the constructor. Store them on `self`. Never build a collaborator inside a method.
- Inject side effects too: clocks, `sleep`, HTTP clients, connections. Then tests can swap them without patching.
- Wire everything in one composition root. In a web app, that is a `dependencies.py` module of small factory functions. In a script, it is `main()`.

```python
class ExecutedVolumeProcessor:
    def __init__(self, parser: AbstractMessageParser, volume_log: VolumeLog, order_book: OrderBook) -> None:
        self.parser = parser
        self.volume_log = volume_log
        self.order_book = order_book


def main() -> None:
    processor = ExecutedVolumeProcessor(
        parser=MessageParser(MESSAGE_TYPES), volume_log=VolumeLog(), order_book=OrderBook()
    )
    top_symbols = processor.process_stream(sys.stdin).top_k(k=10)
    print_volumes(top_symbols)
```

```python
class BaseHttpClient(ABC):
    def __init__(
        self,
        *,
        base_url: str,
        max_attempts: int = DEFAULT_MAX_ATTEMPTS,
        sleep: Callable[[float], None] = time.sleep,
    ) -> None:
        ...
```

### 2.4 Template method for provider families

When several vendors do the same job, put the shared mechanics in a base class. Rate limiting, retries, logging, and usage accounting all go there. Subclasses fill in only the provider-specific hooks. Declare per-provider facts as `ClassVar`s.

```python
class BaseTranslator(ABC):
    """Provider-agnostic translation call: rate limiting, retries, logging. Subclasses implement the hooks."""

    provider_name: ClassVar[str]
    retryable_exceptions: ClassVar[tuple[type[Exception], ...]]

    @abstractmethod
    def _send(self, *, text: str, target_language: str) -> Any: ...

    @abstractmethod
    def _parse_response(self, raw: Any) -> TranslationResult: ...

    def _is_retryable(self, exc: Exception) -> bool:
        """Subclasses may veto retries for specific errors (e.g. quota-exhausted 429s)."""
        return isinstance(exc, self.retryable_exceptions)
```

### 2.5 Dispatch with tables, not branches

When behaviour depends on a type code, map the code to a class or function in a dict. Put the details on the class itself, e.g. field offsets in dataclass metadata. Avoid long `if/elif` chains that have to change every time a new type arrives.

```python
MESSAGE_TYPES: dict[str, type[FeedMessage]] = {
    MessageType.ORDER_ADD.value: OrderAddMessage,
    MessageType.ORDER_CANCEL.value: OrderCancelMessage,
    MessageType.TRADE.value: TradeMessage,
}
```

A short `isinstance` chain is fine when each branch does something truly different. An example is an order book that handles add, cancel, and execute. Always end the chain with a logged default branch.

---

## 3. Functions and classes

- **One job per function.** If you need "and" to describe it, split it. Pull repeated steps into a private helper. Example: `cancel_order` and `execute_order` both call `_reduce_order(order_id, shares, OrderModification.CANCEL)`.
- **Public methods read like the domain:** `add_order`, `get_order_by_id`, `top_k`, `fetch_all_countries`, `deduct_credit`. Prefix private helpers with `_`, at both module and class level.
- **Verb conventions:** `get_` for lookups, `fetch_` for remote calls, `build_` for factories that validate config, `parse_` for turning raw input into typed values, `process_` for stream handlers.
- **Keyword-only arguments** (`*`) for constructors and functions with several parameters of the same type, or any flag-like parameter.
- **Use value objects for data.** Use `@dataclass(frozen=True)` for results and descriptors. Use plain `@dataclass` for mutable entities. Use Pydantic models only at I/O boundaries.
- **Return early.** Put guard clauses at the top. Avoid deep nesting.
- **Comprehensions** for simple transforms. Use a loop once the logic needs a branch or a side effect.
- **No hidden I/O in constructors**, except creating an injected-default client.

---

## 4. Constants, enums, and configuration

- **No magic numbers or strings.** Every literal with a meaning gets a named constant at the top of the module, in `UPPER_SNAKE_CASE`: `LEN_PRICE = 10`, `JWT_PART_COUNT = 3`, `REQUEST_DELAY_SECONDS = 0.05`, `DEFAULT_MAX_ATTEMPTS = 4`.
- **Units go in the name:** `_SECONDS`, `_MS`, `_BYTES`, `_DAYS`.
- **Enums for closed vocabularies:** message types, sides, event types, modification kinds. Use a `str` enum when the value is used as text, such as a filename or wire code.

```python
class Query(str, Enum):
    """Maps logical query names to SQL filenames in queries/.

    Decouples callers from raw filename strings. Rename a file by updating
    the value here without touching every call site.
    """

    DAILY_ACTIVE_USERS = "daily_active_users.sql"
    LESSON_COMPLETION_RATE = "lesson_completion_rate.sql"
```

- **Closed sets of allowed values** go in a private `frozenset`, e.g. `_VALID_LEVELS = frozenset({"beginner", "advanced"})`.
- **Paths** come from one place, a `constants.py` with `PROJECT_ROOT = Path(__file__).resolve().parent.parent`. Do not build paths from strings in many places.
- **Environment variables** are read once, at module top or in a config module, with a sensible default. The rest of the code receives plain values.
- **Secrets** come from the environment only. Never inline credentials. Never log them.

---

## 5. Errors and validation

- **Fail fast at the edges.** Validate config in factories and constructors. Validate raw input in parsers. Do it before any work starts.
- **Error messages say what was expected and what arrived.** Use `!r` on the bad value.

```python
if type_dir not in _VALID_TYPE_DIRS:
    raise ValueError(f"type_dir must be one of {sorted(_VALID_TYPE_DIRS)!r}, got {type_dir!r}")
```

- **"Missing" and "broken" are different things:**
  - Missing: return `None` (or an empty list) when something legitimately isn't there.
  - Broken: raise when something failed.
  - The caller maps them differently, e.g. 404 versus 503.
- **Custom exceptions** go in `exceptions.py`, or next to the code that raises them. Name them for what went wrong: `OrderNotFoundError`, `InvalidOrderModificationError`, `LessonLookupError`. Give them a docstring if the meaning is subtle.
- **Chain exceptions** with `raise ... from exc` when translating a lower-level error.
- **Validate external data with a schema at the ingestion boundary.** A vendor schema change should fail loudly at ingestion. It should not leak bad data downstream.
- **Batch jobs isolate per-item failures:** log the bad item, record it as missing, and continue. Return `(successes, failures)` so the caller can see what was lost.
- **Never use bare `except:`.** Catch the narrowest exception you can handle. Broad `except Exception` is allowed only at a boundary that re-raises a domain error.
- **Unreachable code paths raise** `AssertionError("... ended unexpectedly")`. Never return silently.

---

## 6. Comments and docstrings: explain *why*, not *what*

This is the most important stylistic rule. Code shows *what* happens. Docstrings and comments exist to record what the code cannot show:

- the reason behind a choice
- an outside constraint
- a tradeoff
- the failure behaviour
- what would change in production

### 6.1 Docstrings

- **Module docstring:** one line saying what the module is responsible for.
  `"""Provider-agnostic call layer: rate limiting, retries, logging, truncation."""`
- **Class docstring:** what role it plays, then why it exists or is shaped this way.
- **Function docstring:**
  - One summary line in the imperative mood.
  - Then, only if needed, a short paragraph of *why*: the design reason, the outside constraint, the alternative you rejected.
  - Then the contract in plain sentences, e.g. "Returns X. Returns None on 404. Raises ValueError on malformed input."
- Do not write `Args:` / `Returns:` blocks that repeat the type hints. Use them only for public interfaces whose parameter meaning isn't obvious from names and types.
- Trivial functions get no docstring. `close()`, a two-line getter, or `add_volume` don't need one.

**Good:** these explain reasons the reader could not get from the code.

```python
def write_parquet(rows: list[dict], path: Path) -> Path:
    """Write rows to Parquet via an in-memory query engine.

    Parquet is the right staging format for a columnar warehouse. The rows go
    through a temp JSON file because the engine's register() only accepts a
    DataFrame or Arrow table, and pulling in a DataFrame library for one call isn't worth it.
    """
```

```python
def get_quote(self, symbol: str) -> dict | None:
    """Fetch the latest quote for one symbol. Returns None on 404 or transient errors.

    The response is validated against QuoteResponse, so a vendor schema change
    raises at ingestion instead of corrupting downstream tables. Network errors
    are logged and treated as missing so one failure doesn't abort the batch.
    """
```

```python
def _cdn_base_url(cdn_domain: str) -> str:
    """Normalise the CDN base URL to https.

    Signed URLs must use the exact scheme and host the client requests, and
    mobile clients block cleartext http. Config often says http:// by mistake.
    """
```

**Bad:** these only restate the code.

```python
def add_order(self, order: Order) -> None:
    """Adds an order to the order book."""   # the name already says this

# Loop over the lessons
for lesson in lessons:
    ...

# Re-fetch the newly created credit
credit = repo.get_credit(user_id)
```

### 6.2 Inline comments

Use inline comments only for:

- **Outside constraints and gotchas:** `# Exchange timestamps are ms past midnight, not epoch.`
- **Non-obvious choices:** `# heapq.nlargest is O(n log k); sorting the whole dict is O(n log n).`
- **Data meaning on dataclass fields:** `finish_reason: Any  # raw provider value, used only for logging`
- **Why each test case is there,** on parametrize rows: `{"a": 1},  # 7 bytes -> base64 length mod 4 == 2`
- **Deliberate scope limits (YAGNI notes):** `# Returning ms is enough for now; switch to datetime.time if humans read these.`

Never leave these in code:

- commented-out code
- chat transcripts ("Answer from GPT: ...")
- personal musings ("This is a bit weird...")
- changelog notes ("Phase 2 removed X", "fixed bug")
- comments addressed to a reviewer

Version history belongs in git. Design history belongs in `docs/`.

### 6.3 Section markers

In a long router or module, a single `# --- Signed URLs ---` divider is acceptable. Do not use banners or ASCII art.

---

## 7. Naming

- Use full, descriptive names: `connection`, not `conn`. `iso_code`, not `c`. `executed_shares`, not `n`. `retry_backoff_seconds`, not `backoff`.
- Short names are fine only in tiny scopes: comprehension variables, or `exc` / `e` in an `except` clause.
- Booleans read as predicates: `is_default`, `raise_on_truncation`, `sample_data`.
- Classes are nouns for their role: `OrderBook`, `VolumeLog`, `VendorClient`, `LessonLibrary`.
- Collections are plural: `orders`, `missing_codes`, `signed_chunks`.
- Keep names consistent across layers. If the domain calls it `order_id`, so do the repository, the service, and the API.

---

## 8. Types

- Type-hint every function signature, including `-> None`.
- Use modern syntax: `X | None`, `list[dict]`, `dict[str, int]`, `tuple[list[dict], list[str]]`. Add `from __future__ import annotations` where forward references are needed. Do not mix in `Optional` or `List` in new code.
- Use `ClassVar` for per-subclass constants.
- Use `Any` only for raw vendor payloads at the adapter edge. Turn them into typed objects immediately.

---

## 9. Logging

- One `logger = logging.getLogger(__name__)` per module. Configure logging only in the entry point.
- Log events that matter for running and debugging the system. That means state changes, skipped input, retries, external calls, and their duration.
- Use `%s` formatting with `key=value` pairs so logs can be searched:

```python
logger.warning(
    "%s call=%s attempt=%s/%s retrying code=%s",
    self.provider_name, call_name, attempt, self.max_attempts, getattr(exc, "code", None),
)
```

- Levels:
  - `info` for normal flow.
  - `warning` for skipped or degraded input that the system recovers from.
  - `exception` inside an `except` block when you translate the error.
- Logging is not a substitute for raising.

---

## 10. Testing

- Use **pytest** with plain functions. Name them `test_<unit>_<behaviour>`, e.g. `test_execute_returns_empty_list_for_no_rows` or `test_decode_raises_on_too_many_parts`.
- **Each test checks one behaviour.** Use `@pytest.mark.parametrize` for input variants, with a comment on each row explaining why it's there.
- **Prefer fakes to mocks.** Subclass the abstract port with a small scripted fake that records calls. Use `unittest.mock` only for things you can't inject, like `asyncio.sleep`.

```python
class _FakeTranslator(BaseTranslator):
    provider_name = "fake"
    retryable_exceptions = (_Retryable,)

    def __init__(self, script=(), **kwargs):
        super().__init__(**kwargs)
        self.script = list(script)
        self.sent: list[dict] = []

    def _send(self, *, text, target_language):
        self.sent.append({"text": text, "target_language": target_language})
        item = self.script.pop(0) if self.script else "translated"
        if isinstance(item, BaseException):
            raise item
        return item


def test_retry_then_success():
    sleeps: list[float] = []
    translator = _FakeTranslator([_Retryable(), "hola"], sleep=sleeps.append)
    assert translator.translate("hello", "es").text == "hola"
    assert sleeps == [DEFAULT_RETRY_BACKOFF_SECONDS]
```

- **Small private builders** for test inputs: `_make_token(payload)`, `_translator(script)`.
- **Fixtures use small, hand-picked data** so every assertion is predictable. The fixture docstring says why the values were chosen, e.g. "Spanish has 2 lessons and French has 1. Lesson 2 is archived but has the most reviews, to check archived rows are not filtered out."
- Use in-memory backends (an in-memory DB, temp dirs) instead of real services in unit tests.
- Test the contract: return shapes, the error raised on bad input, edge cases (empty input, boundary lengths, padding variants). Do not test private helpers directly.
- Name real-world reference values: `EMAIL_DATE_EPOCH = 1616716800  # date the bug report was sent`.

---

## 11. Formatting and project hygiene

- Use **ruff** for linting and formatting. Line length is about 120. Use double quotes.
- Imports come in three groups, separated by blank lines: standard library, third-party, then local. Use absolute imports. Keep all imports at the top of the file, except a `TYPE_CHECKING` block for cycles.
- Use `pyproject.toml` with a `dev` extra for pytest and ruff. Prefer `uv` for environments.
- Use `pathlib.Path` instead of `os.path`. Use `with` blocks for files, connections, and clients. Close clients explicitly when they aren't context-managed.
- Pass SQL parameters to the driver. **Never interpolate values into SQL.** Interpolating a trusted, escaped *path* is the only exception, and needs a comment.
- Keep SQL in `.sql` files, referenced through an enum. Do not embed long queries in Python strings.
- Entry-point scripts have a `main()` and an `if __name__ == "__main__":` guard.

---

## 12. YAGNI in practice

- Build the thinnest layer that works. For example, a `Repository` with one `execute(sql, params)` method and a thin `Library` of named query methods on top. Do not build a query builder.
- When you deliberately stop short, say so in one line. Example: "Returning ms is enough for now." The next reader then knows the gap is a choice, not an oversight.
- Keep backward-compatible aliases only while callers still exist. Mark them: `"""Backward-compatible alias; prefer signed_url_for_object_key in new code."""`
- Delete dead code. Don't comment it out.
- Do not add parameters, flags, or abstract layers for imagined future callers.

---

## 13. Checklist before you finish

- [ ] Each function and class has one job. No business logic in entry points.
- [ ] Dependencies are injected. Concrete classes are wired only in the composition root.
- [ ] No magic numbers or strings. Constants carry units in their names.
- [ ] Errors fail fast, include expected versus actual values, and keep "missing" (`None`) apart from "broken" (raise).
- [ ] External data is validated at the boundary.
- [ ] Docstrings and comments explain *why*. None of them restate the code.
- [ ] No commented-out code, chat notes, or changelog comments.
- [ ] Full type hints in modern syntax.
- [ ] Tests: one behaviour each, fakes over mocks, predictable fixture data with a docstring.
- [ ] Nothing added "just in case".
