# Tool Token Benchmark

Measures how tool design affects token consumption in a Claude agent loop. Compares three configurations of a GitHub API integration — raw vs. filtered functions, minimal vs. rich schemas — running identical tasks.

## Results

|                    | A: Baseline fn + Baseline tools | B: Optimized fn + Baseline tools | C: Optimized fn + Optimized tools |
| ------------------ | ------------------------------- | -------------------------------- | --------------------------------- |
| Grand total tokens | 212,245                         | 14,516                           | 12,080                            |
| Cache write        | 136,460                         | 4,738                            | 5,071                             |
| Cache read         | 73,768                          | 0                                | 4,762                             |
| Output             | 895                             | 698                              | 784                               |

**A → C (full optimization): 94.3% fewer tokens (17.6× reduction)** on the same task, same model, same prompt.

**B → C (schema design only): 16.8% fewer tokens** — function filtering already done, schema changes alone.

## What is measured

Each run executes a 4-step audit task against `anthropics/claude-cookbooks`:

1. List open issues
2. Fetch details of the first issue
3. Search for code matching a query
4. Read a file

Token counts — input, cache write, cache read, output — are accumulated across all turns and reported at the end.

## Why such a large difference

The baseline functions return raw GitHub API JSON. A single `list_issues` call dumps 30 issues × 40+ fields each. `search_code` returns full item objects with SHA, URLs, and repository metadata for every result. `get_file_contents` returns base64-encoded content wrapped in GitHub metadata.

The optimized functions address this at two levels:

**Response filtering** — only return the fields an agent actually needs:

- `list_issues`: 40+ fields → 5 per issue
- `search_code`: full objects → `{name, path}` per item, default limit of 10
- `get_file_contents`: base64 + metadata → decoded plain text

**Tool schema design** — schemas guide the model toward token-efficient behavior:

- `response_format` enum (`concise` | `full`) — model defaults to concise
- `limit` and `cursor` parameters — model can paginate instead of receiving everything
- Field descriptions tell the model what it will receive before it calls the tool

Configuration B (optimized functions + baseline schemas) shows which lever matters more: filtering alone accounts for 98.8% of total savings; schema design contributes the remaining 1.2% — primarily by enabling call batching and cache reuse, not by shrinking responses further.

## Structure

```
agent-loop.ipynb          Basic agent loop with token tracking (reference implementation)
tools_optimization.ipynb  Side-by-side benchmark: A / B / C configurations
optimized_tools.py        Optimized function implementations and tool schemas
requirements.txt          Dependencies
```

## Setup

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file:

```
ANTHROPIC_API_KEY=sk-ant-...
GITHUB_TOKEN=ghp_...
```

Open `tools_optimization.ipynb` and run all cells. Baseline runs first, then the intermediate config B, then the fully optimized run, with a summary table at the end.

## Key insight

Token costs in an agent loop are dominated by tool _responses_, not tool _schemas_. Filtering what you return to the model has a larger impact than optimizing the system prompt or task description. The baseline `list_issues` + `search_code` + `get_file_contents` responses alone wrote 136k cache tokens in one turn; the optimized equivalents wrote under 5k total across all turns.
