# Submit once, retrieve by ID: Suno with LangChain

<!-- adc-guide-date=2026-12-21 -->

If your editing app generates an instrumental cue for a demo, reopening the app should resume the original job, not pay to start another. This guide expands the modular LangChain integration from Ace Data Cloud’s October recap: use one service toolkit, keep generation opt-in, and persist the task ID.

## 1. Inspect the toolkit locally

Use Python 3.10+ and a virtual environment. Install the Suno toolkit and its shared dependencies:

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install langchain-suno-acedatacloud==0.1.1
```

Save this as `inspect_tools.py` and run `python inspect_tools.py`. Inspecting tool names makes no API request; the placeholder is only for this snippet.

```python
import os
from langchain_acedatacloud import AceAPIClient
from langchain_suno_acedatacloud import SunoToolkit

os.environ.setdefault("ACEDATACLOUD_API_TOKEN", "offline-placeholder")
kit = SunoToolkit(client=AceAPIClient())
print([tool.name for tool in kit.get_tools()])
```

Expected: `['suno_retrieve_task']`. A status worker can stay in this default query-only mode.

## 2. Submit one job and keep the receipt

This step is optional and can consume Credits. Select **General Application** in [Applications](https://platform.acedata.cloud/console/applications?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=suno_langchain_readme_api_key) and supply an application API key through `ACEDATACLOUD_API_TOKEN` in your shell or secret manager. Use the raw key, without `Bearer `; a platform management token will not work. Confirm service access, allowed endpoints and [current pricing](https://platform.acedata.cloud/models?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=suno_langchain_readme_pricing) before submitting.

Save as `submit.py` and invoke once with `python submit.py`:

```python
from pathlib import Path
from langchain_acedatacloud import AceAPIClient
from langchain_suno_acedatacloud import SunoToolkit

kit = SunoToolkit(client=AceAPIClient(), include_generation=True)
generate = next(t for t in kit.get_tools() if t.name == "suno_generate_audio")
receipt = Path("suno-task-id.txt")
with receipt.open("x", encoding="utf-8") as f:
    result = generate.invoke({"prompt": "A gentle piano cue for a product demo, no vocals."})
    f.write(result["task_id"] + "\n")
print(f"Saved the task ID to {receipt}")
```

The toolkit submits asynchronously to `/suno/audios`. An ID means the task can be queried, not that audio is ready. Exclusive creation of the receipt guards a second run in the same directory; it is not provider-side idempotency. In a multi-worker app use a durable shared record keyed by your logical job ID.

## 3. Retrieve that same job

Save as `check.py` and run `python check.py`. You can also put an existing Suno task ID in `suno-task-id.txt` and skip submission. This snippet makes a live retrieval request.

```python
from pathlib import Path
from langchain_acedatacloud import AceAPIClient
from langchain_suno_acedatacloud import SunoToolkit

job = Path("suno-task-id.txt").read_text(encoding="utf-8").strip()
if not job:
    raise SystemExit("No ID saved; investigate the original request before resubmitting.")
kit = SunoToolkit(client=AceAPIClient())
retrieve = next(t for t in kit.get_tools() if t.name == "suno_retrieve_task")
result = retrieve.invoke({"task_id": job})
print(result["status"], result["terminal"])
if result["terminal"]:
    print("Final media URLs:", result["media_urls"])
```

The tool calls `/suno/tasks` with `action=retrieve` and the original `id`. Expect a status and a terminal flag. Pending is normal: query the same ID later. A failed task can also be terminal, so inspect the status before delivering any media. No paid result is claimed here.

## Common failures

- **401 or 403:** Verify the raw key, application, expiry, endpoint permissions and balance. Do not log the key.
- **429 on retrieval:** Back off and reduce query concurrency; cap the total wait time in automated polling.
- **Submission timed out or receipt is empty:** The provider may have accepted the request. Investigate the original request and usage records before deleting the receipt or submitting again.
- **Preview but no final media:** A preview is not completion. Keep the ID and defer delivery until the task reports final media.

## Sources

- [Ace Data Cloud October Recap 2026](https://platform.acedata.cloud/blog/ace-data-cloud-october-recap-2026?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=suno_langchain_readme_source_blog) — release context and the separation between generation and retrieval.
- [Ace Data Cloud Suno toolkit documentation](https://github.com/AceDataCloud/LangChain/blob/main/packages/suno/README.md) — version, environment variable and tool parameters.
