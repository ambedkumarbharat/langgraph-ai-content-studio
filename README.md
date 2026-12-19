# AI Content Studio — Dual-loop LangGraph workflow

A notebook-based project by Ambed Kumar Bharat that generates LinkedIn and X posts from a shared topic, tone and target audience. Independent generator/reviewer loops revise each platform's post until approval or three generation attempts, then synchronize at a single final result node.

## Architecture

```mermaid
flowchart TD
  S([Start]) --> LG[LinkedIn generator]
  S --> TG[X generator]
  LG --> LR[LinkedIn reviewer]
  TG --> TR[X reviewer]
  LR -->|Rejected and attempts left| LG
  TR -->|Rejected and attempts left| TG
  LR -->|Approved or limit reached| LD[LinkedIn done]
  TR -->|Approved or limit reached| TD[X done]
  LD --> F[Final result: wait for both]
  TD --> F
  F --> E([End])
```

- Pydantic validates review verdicts, scores and feedback.
- Separate branch state and counters avoid concurrent updates to the same key.
- Each generator uses the preceding review feedback.
- Python enforces the 280-character project limit for X posts.
- The final result preserves rejected verdicts when attempts are exhausted.

## Setup

Use Python 3.11+ and install dependencies:

```bash
pip install -r requirements.txt
```

Copy `.env.example` to `.env`, set your provider credentials, and open `content_studio.ipynb` in Jupyter or VS Code. Run cells in order. The provider must support structured outputs for the reviewer model.

## Testing

In the original notebook's forced-rejection test, LinkedIn completed after two attempts (approved, 92/100), while X stopped after three (rejected, 72/100). The stream log showed both completion nodes before a single final aggregation. These are LLM evaluation scores, not validated quality metrics. The published notebook makes forced rejection optional via `test_mode`; turn it on to exercise retries. The normal execution mode does not force rejection.

## Limitations

This is a learning prototype, not a production publishing service. It does not post to either platform, fact-check external claims, or guarantee LLM accuracy. Python's `len()` is a simplified character counter, not X's weighted counter. API failure recovery and independent concurrent timing benchmarks remain future work.
