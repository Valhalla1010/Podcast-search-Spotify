# Podcast Search — Claude Code Implementation Plan

## Project overview

A full-stack search engine over the Spotify Podcast Dataset that lets users find
n-minute clips from podcast episodes matching a free-text query. Results display
ranked clip cards with highlighted transcript excerpts and speaker attribution.

---

## Repository layout

```
podcast-search/
├── docker-compose.yml
├── .env.example
├── ingest/
│   ├── requirements.txt
│   ├── ingest.py               # CLI entry point
│   ├── parser.py               # Transcript JSON parser
│   ├── segmenter.py            # Clip segmenter
│   ├── es_client.py            # Elasticsearch bulk indexer
│   ├── metadata_loader.py      # TSV → Postgres loader
│   └── tests/
│       ├── test_parser.py
│       ├── test_segmenter.py
│       ├── test_es_client.py
│       └── test_metadata_loader.py
├── api/
│   ├── requirements.txt
│   ├── main.py                 # FastAPI app
│   ├── search.py               # Query builder + result assembler
│   ├── models.py               # Pydantic request/response models
│   ├── cache.py                # Redis cache wrapper
│   ├── db.py                   # Postgres connection + queries
│   └── tests/
│       ├── test_search.py
│       ├── test_cache.py
│       └── test_api.py
├── ui/
│   ├── package.json
│   ├── vite.config.ts
│   ├── src/
│   │   ├── main.tsx
│   │   ├── App.tsx
│   │   ├── components/
│   │   │   ├── SearchBar.tsx
│   │   │   ├── ClipCard.tsx
│   │   │   ├── ResultsList.tsx
│   │   │   └── DurationSelector.tsx
│   │   ├── api/
│   │   │   └── client.ts
│   │   └── types.ts
│   └── tests/
│       ├── SearchBar.test.tsx
│       ├── ClipCard.test.tsx
│       └── ResultsList.test.tsx
└── scripts/
    └── sample_data.py          # Generate small fixture dataset for tests
```

---

## Infrastructure

### docker-compose.yml

Define three services:

- **elasticsearch** — `docker.elastic.co/elasticsearch/elasticsearch:8.13.0`
  - Single-node, security disabled for local dev (`xpack.security.enabled=false`)
  - Port 9200 exposed
  - Named volume `esdata`

- **postgres** — `postgres:16`
  - Database `podcasts`, user/password from env
  - Port 5432 exposed
  - Init script creates the schema on first run

- **redis** — `redis:7-alpine`
  - Port 6379 exposed

### .env.example

```
ES_HOST=http://localhost:9200
ES_INDEX_TRANSCRIPTS=podcast_clips
ES_INDEX_METADATA=podcast_metadata
POSTGRES_DSN=postgresql://user:pass@localhost:5432/podcasts
REDIS_URL=redis://localhost:6379/0
CLIP_DURATION_DEFAULT=120      # seconds
CLIP_OVERLAP=60                # seconds
API_PORT=8000
```

---

## Phase 1 — Ingest pipeline

### 1.1 Transcript JSON parser (`ingest/parser.py`)

**Purpose:** Read one transcript `.json` file and return a flat list of word
records, each with `word`, `start_ms` (int), `end_ms` (int), `speaker_tag` (int).

**Input structure to handle:**

The Spotify transcript JSON has a `results` array. Each element except the last
contains a 30-second chunk under `alternatives[0]` with `words[]`, each word
having `startTime` (e.g. `"1.200s"`) and `endTime`. The final element in
`results` is the full-episode word list and also carries `speakerTag` per word.
The parser must use the final element as the canonical source since it has
speaker attribution.

**Key functions:**

```python
def parse_transcript(filepath: str) -> list[WordRecord]:
    """
    Parse a Spotify transcript JSON file.
    Returns a list of WordRecord(word, start_ms, end_ms, speaker_tag).
    Raises TranscriptParseError on malformed input.
    """

def _parse_time(time_str: str) -> int:
    """Convert '1.200s' to 1200 (milliseconds)."""
```

**Edge cases to handle:**
- Missing `speakerTag` field (default to 0)
- Empty `words` array
- `results` array is empty or has only one element (no final full-episode list)
- Malformed time strings

### 1.2 Clip segmenter (`ingest/segmenter.py`)

**Purpose:** Given a flat list of `WordRecord` objects and a clip duration in
seconds, produce a list of `Clip` objects with overlapping windows.

**Algorithm:**

Slide a window of `clip_duration_ms` over the word list, advancing by
`(clip_duration_ms - overlap_ms)` each step. For each window, collect all words
whose `start_ms` falls within `[window_start, window_start + clip_duration_ms)`.
Build the clip text by joining word strings. Store the actual first and last
word timestamps as `clip_start_ms` / `clip_end_ms`.

**Key functions:**

```python
def segment(
    words: list[WordRecord],
    clip_duration_s: int = 120,
    overlap_s: int = 60,
) -> list[Clip]:
    """
    Produce overlapping clips from a word list.
    Returns list of Clip(start_ms, end_ms, text, word_timestamps, speakers).
    """
```

`Clip` fields:
- `start_ms: int`
- `end_ms: int`
- `text: str` — space-joined words
- `word_timestamps: list[dict]` — each `{word, start_ms, end_ms}` for highlight
  reconstruction in the API
- `speakers: list[int]` — unique speaker tags present in this clip

### 1.3 Elasticsearch client (`ingest/es_client.py`)

**Purpose:** Create the index with the correct mapping and bulk-index clip
documents.

**Index mapping for `podcast_clips`:**

```json
{
  "mappings": {
    "properties": {
      "podcast_id":    { "type": "keyword" },
      "episode_id":    { "type": "keyword" },
      "clip_index":    { "type": "integer" },
      "clip_start_ms": { "type": "long" },
      "clip_end_ms":   { "type": "long" },
      "clip_text":     {
        "type": "text",
        "analyzer": "english",
        "fields": {
          "raw": { "type": "keyword" }
        }
      },
      "word_timestamps": { "type": "object", "enabled": false },
      "speakers":      { "type": "integer" }
    }
  },
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 0
  }
}
```

**Key functions:**

```python
def create_index(es: Elasticsearch, index: str) -> None:
    """Create index if it does not exist. Idempotent."""

def bulk_index(es: Elasticsearch, index: str, docs: list[dict]) -> BulkResult:
    """
    Bulk index documents. Returns BulkResult(indexed, failed, errors).
    Uses helpers.bulk with chunk_size=500.
    """
```

### 1.4 Metadata loader (`ingest/metadata_loader.py`)

**Purpose:** Parse `metadata.tsv` and upsert rows into Postgres.

**TSV columns (from dataset spec):**

`show_filename_prefix`, `episode_filename_prefix`, `show_name`,
`show_description`, `episode_name`, `episode_description`, `publisher`,
`language`, `rss_link`, `audio_link`, `duration`

**Postgres schema (created by init script):**

```sql
CREATE TABLE shows (
    show_id     TEXT PRIMARY KEY,
    name        TEXT,
    description TEXT,
    publisher   TEXT,
    rss_link    TEXT
);

CREATE TABLE episodes (
    episode_id   TEXT PRIMARY KEY,
    show_id      TEXT REFERENCES shows(show_id),
    name         TEXT,
    description  TEXT,
    audio_link   TEXT,
    duration_s   INTEGER,
    language     TEXT
);
```

**Key functions:**

```python
def load_metadata(tsv_path: str, conn) -> LoadResult:
    """
    Parse TSV, upsert into shows and episodes tables.
    Returns LoadResult(shows_upserted, episodes_upserted, errors).
    Uses ON CONFLICT DO UPDATE.
    """
```

### 1.5 Ingest CLI (`ingest/ingest.py`)

Entry point wiring everything together.

```
python ingest.py \
  --transcripts-dir /data/transcripts \
  --metadata-tsv    /data/metadata.tsv \
  --clip-duration   120 \
  --overlap         60 \
  --workers         4
```

Walks the transcript directory tree, processes files in parallel using
`concurrent.futures.ProcessPoolExecutor`, batches clips for bulk indexing, and
reports progress with a progress bar (tqdm).

---

## Phase 2 — Search API

### 2.1 Pydantic models (`api/models.py`)

```python
class SearchRequest(BaseModel):
    q: str                          # free-text query
    clip_minutes: float = 2.0       # clip duration filter hint (for display)
    from_: int = Field(0, alias="from")
    size: int = 10

class WordTimestamp(BaseModel):
    word: str
    start_ms: int
    end_ms: int

class ClipResult(BaseModel):
    podcast_id: str
    episode_id: str
    show_name: str
    episode_name: str
    clip_start_ms: int
    clip_end_ms: int
    score: float
    highlight: str                  # HTML with <em> tags around matched terms
    word_timestamps: list[WordTimestamp]
    speakers: list[int]
    audio_link: str | None

class SearchResponse(BaseModel):
    query: str
    total: int
    clips: list[ClipResult]
    took_ms: int
```

### 2.2 Search logic (`api/search.py`)

**Query building:**

Build a `bool` query combining:
- `multi_match` on `clip_text` with `fuzziness: AUTO` and `type: best_fields`
- `highlight` on `clip_text` with `pre_tags: ["<em>"]`, `post_tags: ["</em>"]`,
  `fragment_size: 300`, `number_of_fragments: 1`

**Result assembly:**

For each ES hit, fetch the matching episode record from Postgres (or from an
in-memory LRU cache keyed by `episode_id`) to enrich with `show_name`,
`episode_name`, and `audio_link`.

**Key functions:**

```python
def build_query(q: str, from_: int, size: int) -> dict:
    """Return the ES query dict."""

async def execute_search(
    q: str,
    from_: int,
    size: int,
    es: AsyncElasticsearch,
    db_pool,
    cache: CacheClient,
) -> SearchResponse:
    """Run the full search pipeline and return assembled results."""
```

### 2.3 Cache (`api/cache.py`)

Thin async wrapper around `redis.asyncio`.

```python
class CacheClient:
    def cache_key(self, q: str, from_: int, size: int) -> str:
        """SHA256 of (q, from_, size) truncated to 16 hex chars."""

    async def get(self, key: str) -> SearchResponse | None:
        """Return deserialized SearchResponse or None on miss."""

    async def set(self, key: str, value: SearchResponse, ttl_s: int = 3600) -> None:
        """Serialize and store with TTL."""
```

### 2.4 FastAPI app (`api/main.py`)

```
GET /search?q=...&clip_minutes=2&from=0&size=10
GET /health
```

- Lifespan context manager creates and tears down ES client, Postgres pool,
  and Redis client.
- `/search` checks cache first; on miss, calls `execute_search`, stores result
  in cache, returns JSON.
- `/health` returns `{"status": "ok", "es": bool, "db": bool, "redis": bool}`.

---

## Phase 3 — Frontend

### 3.1 Tech stack

React 18, TypeScript, Vite, Tailwind CSS. No UI component library — keep it
lightweight.

### 3.2 API client (`ui/src/api/client.ts`)

```typescript
export async function search(
  q: string,
  clipMinutes: number,
  from: number,
  size: number,
): Promise<SearchResponse>
```

Calls `GET /search` with query params, returns typed `SearchResponse`. Throws
`SearchError` with a human-readable message on non-2xx responses.

### 3.3 Components

**`SearchBar`**

Props: `onSearch(q: string, clipMinutes: number): void`, `loading: boolean`

Renders a text input and a `DurationSelector` side by side. Submits on Enter
or button click. Disables input while `loading` is true.

**`DurationSelector`**

Props: `value: number`, `onChange(v: number): void`

Dropdown with options: 1, 2, 5, 10 minutes.

**`ClipCard`**

Props: `clip: ClipResult`

Displays: show name, episode name, timestamp range formatted as `mm:ss – mm:ss`,
highlighted transcript excerpt rendered as `dangerouslySetInnerHTML` (safe
because the API only injects `<em>` tags), speaker count badge if > 1 speaker,
and an audio link button if `audio_link` is present.

**`ResultsList`**

Props: `results: SearchResponse | null`, `loading: boolean`, `error: string | null`

Renders loading skeleton, error message, empty state, or a list of `ClipCard`
components. Includes a "Load more" button that increments `from` and appends
results to the existing list.

### 3.4 App state (`App.tsx`)

Single `useState` for `{query, clipMinutes, results, loading, error, from}`.
`useEffect` on `[query, clipMinutes]` resets `from` and clears results before
fetching.

---

## Phase 4 — Tests

### 4.1 Ingest tests

#### `test_parser.py`

All tests use small inline fixture strings, not real dataset files.

| Test | What it checks |
|------|----------------|
| `test_parse_valid_transcript` | Parses a minimal valid JSON; returns correct word count, start/end ms, speaker tags |
| `test_parse_time_conversion` | `"1.200s"` → 1200, `"0s"` → 0, `"61.05s"` → 61050 |
| `test_missing_speaker_tag_defaults_to_zero` | Words without `speakerTag` get `speaker_tag=0` |
| `test_empty_words_returns_empty_list` | Final results entry with no words returns `[]` |
| `test_malformed_time_raises` | `"abc"` raises `TranscriptParseError` |
| `test_missing_results_key_raises` | JSON without `results` key raises `TranscriptParseError` |
| `test_single_results_entry_falls_back_to_alternatives` | When only one element exists (no full-episode list), falls back to first chunk |

#### `test_segmenter.py`

| Test | What it checks |
|------|----------------|
| `test_segment_basic_two_clips` | 300s of words with 120s duration and 60s overlap → 4 clips |
| `test_clip_overlap_contains_shared_words` | Words near the boundary appear in both adjacent clips |
| `test_clip_text_is_space_joined` | `clip.text` equals `" ".join([w.word for w in window])` |
| `test_single_clip_when_audio_shorter_than_duration` | 90s audio with 120s clip duration → 1 clip |
| `test_empty_words_returns_empty_list` | Empty input → `[]` |
| `test_clip_start_end_match_word_boundaries` | `clip.start_ms` equals first word's `start_ms` |
| `test_speakers_deduplicated` | Two speaker tags in a clip window → `speakers` has length 2 |
| `test_custom_duration_and_overlap` | 5-minute clips with 2-minute overlap produce correct count |

#### `test_es_client.py`

Uses `pytest-mock` to mock the `Elasticsearch` client; no real ES needed.

| Test | What it checks |
|------|----------------|
| `test_create_index_calls_indices_create` | `create_index` calls `es.indices.create` with correct mapping |
| `test_create_index_idempotent_on_400` | `RequestError` with `resource_already_exists_exception` is swallowed |
| `test_bulk_index_returns_indexed_count` | Mock `helpers.bulk` returning `(10, [])` → `BulkResult.indexed == 10` |
| `test_bulk_index_captures_errors` | Mock returning failures → `BulkResult.failed > 0` |

#### `test_metadata_loader.py`

Uses `pytest` with a real SQLite connection (via `psycopg2` adapter or direct
sqlite3 for unit speed — the loader should accept any DBAPI-2 connection).

| Test | What it checks |
|------|----------------|
| `test_load_valid_tsv` | 3-row TSV → 3 episode rows and matching show rows in DB |
| `test_upsert_is_idempotent` | Loading the same TSV twice → row count unchanged |
| `test_missing_columns_raises` | TSV missing required column raises `MetadataLoadError` |
| `test_duration_parsed_as_integer` | Duration string `"3600"` stored as integer `3600` |

### 4.2 API tests

#### `test_search.py`

Uses `pytest-asyncio` and mocks for ES and Postgres.

| Test | What it checks |
|------|----------------|
| `test_build_query_contains_multi_match` | `build_query("Higgs Boson", 0, 10)["query"]["bool"]["must"][0]["multi_match"]["query"] == "Higgs Boson"` |
| `test_build_query_has_highlight` | Query dict contains `highlight.fields.clip_text` |
| `test_build_query_fuzziness_auto` | `fuzziness` is `"AUTO"` |
| `test_execute_search_returns_response` | Mocked ES hit assembled into `ClipResult` with correct fields |
| `test_execute_search_enriches_from_db` | `show_name` and `episode_name` populated from mocked DB row |
| `test_execute_search_empty_results` | Zero ES hits → `SearchResponse.total == 0`, `clips == []` |
| `test_execute_search_uses_cache_on_hit` | Cache hit → ES client never called |

#### `test_cache.py`

Uses `fakeredis.aioredis` for an in-process Redis fake.

| Test | What it checks |
|------|----------------|
| `test_cache_key_is_deterministic` | Same args → same key |
| `test_cache_key_differs_for_different_queries` | Different `q` → different key |
| `test_set_and_get_round_trips` | Store a `SearchResponse`, retrieve it, fields match |
| `test_get_returns_none_on_miss` | Key not present → `None` |
| `test_ttl_respected` | After advancing fakeredis clock past TTL, `get` returns `None` |

#### `test_api.py`

Uses `httpx.AsyncClient` with the FastAPI `app` in test mode (no real ES/DB).

| Test | What it checks |
|------|----------------|
| `test_search_endpoint_returns_200` | `GET /search?q=test` → 200 with valid JSON body |
| `test_search_endpoint_validates_empty_query` | `GET /search?q=` → 422 |
| `test_search_endpoint_clip_minutes_default` | Omitting `clip_minutes` uses default from env |
| `test_health_endpoint` | `GET /health` → 200 with `status: ok` |
| `test_search_result_structure` | Response body matches `SearchResponse` schema |
| `test_search_pagination` | `from=10&size=5` passed through to the search layer |

### 4.3 Frontend tests

Uses Vitest + React Testing Library.

#### `SearchBar.test.tsx`

| Test | What it checks |
|------|----------------|
| `renders_input_and_button` | Both present in DOM |
| `calls_onSearch_on_enter` | Pressing Enter fires `onSearch` with input value |
| `calls_onSearch_on_button_click` | Click fires `onSearch` |
| `disables_input_while_loading` | `loading=true` → input has `disabled` attribute |
| `does_not_submit_empty_query` | Enter with blank input → `onSearch` not called |

#### `ClipCard.test.tsx`

| Test | What it checks |
|------|----------------|
| `renders_show_and_episode_name` | Both visible in rendered output |
| `renders_timestamp_range` | `clip_start_ms=60000, clip_end_ms=180000` → `"1:00 – 3:00"` |
| `renders_highlighted_excerpt` | `<em>` tags in `highlight` string are rendered as HTML, not escaped |
| `hides_audio_link_when_null` | No audio button rendered when `audio_link` is null |
| `shows_audio_link_when_present` | Button with correct `href` when `audio_link` is set |
| `shows_speaker_badge_for_multiple_speakers` | `speakers=[1,2]` → badge visible |

#### `ResultsList.test.tsx`

| Test | What it checks |
|------|----------------|
| `shows_loading_skeleton` | `loading=true` → skeleton elements present |
| `shows_error_message` | `error="Network error"` → message visible |
| `shows_empty_state` | `results` with `total=0` → empty state message |
| `renders_clip_cards` | 3 clips → 3 `ClipCard` instances |
| `load_more_button_visible_when_more_results` | `total=20, clips.length=10` → button present |
| `load_more_button_hidden_when_exhausted` | `total=10, clips.length=10` → button absent |

---

## Phase 5 — Integration test

A single integration test script (`scripts/integration_test.py`) that:

1. Generates 5 synthetic transcript fixture files using `scripts/sample_data.py`
2. Runs the ingest pipeline against a live local ES and Postgres
3. Asserts the expected number of clip documents are in ES
4. Calls the API `/search` endpoint with a known term present in the fixtures
5. Asserts at least one result is returned with the correct `episode_id`
6. Asserts highlighted text contains `<em>` tags

Run with: `python scripts/integration_test.py` (requires docker-compose services up).

---

## Implementation order for Claude Code

1. `docker-compose.yml` + `.env.example` + Postgres init SQL
2. `ingest/parser.py` + `ingest/tests/test_parser.py` — make tests pass
3. `ingest/segmenter.py` + `ingest/tests/test_segmenter.py` — make tests pass
4. `ingest/es_client.py` + `ingest/tests/test_es_client.py` — make tests pass
5. `ingest/metadata_loader.py` + `ingest/tests/test_metadata_loader.py` — make tests pass
6. `ingest/ingest.py` (wires 2–5 together)
7. `api/models.py`
8. `api/cache.py` + `api/tests/test_cache.py` — make tests pass
9. `api/search.py` + `api/tests/test_search.py` — make tests pass
10. `api/main.py` + `api/tests/test_api.py` — make tests pass
11. `ui/` components + tests — make tests pass
12. `scripts/integration_test.py`

Each step: write the implementation, run its tests, fix until green, then move on.

---

## Key technical decisions to respect

- **Clip overlap is 50% by default** (overlap = duration / 2) so a relevant
  passage near a boundary is always fully captured in at least one clip.
- **Fuzzy matching (`fuzziness: AUTO`)** on `clip_text` compensates for the
  18% ASR word error rate.
- **The `word_timestamps` field is stored but not indexed** (`"enabled": false`)
  to keep the index lean; it is only used by the frontend for future audio
  seek functionality.
- **Metadata is enriched at query time** (join against Postgres), not at ingest
  time, so that metadata updates do not require re-indexing.
- **Redis TTL is 1 hour** — appropriate for a dataset that does not change
  after ingest.
- **All time values are stored and passed as milliseconds (integers)** throughout
  the stack to avoid floating-point formatting inconsistencies.
