# RAG-Powered Internal Knowledge Chatbot

[![validate](https://github.com/Redsf/rag-internal-knowledge-chatbot/actions/workflows/validate.yml/badge.svg)](https://github.com/Redsf/rag-internal-knowledge-chatbot/actions/workflows/validate.yml)

> Standalone reference build, pulled out of my [81-workflow n8n portfolio](https://github.com/Redsf/n8n-workflows). Credential-free — no secrets, API keys, or client data included.
>
> Full write-up (strategy, architecture, results) in the case study: [Redsf/internal-knowledge-chatbot-fintech →](https://github.com/Redsf/Redsf/blob/main/case-studies/internal-knowledge-chatbot-fintech.md)

A Slack-native Q&A bot that answers employee questions from your company's internal documentation. Notion pages and Google Drive files are synced into a Pinecone vector store every night, and mentioning the bot in Slack triggers an AI agent that retrieves the relevant chunks and replies in-thread with a source link attached.

Built for internal ops and knowledge-management teams that want documentation to stay searchable and current without anyone manually re-indexing it.

![The workflow in n8n: a nightly sync from Notion and Google Drive into Pinecone, and a Slack Q&A agent that answers in-thread using the knowledge base as a RAG tool, plus an error trigger that notifies ops](docs/images/canvas.png)

## Production results

From the production deployment of this architecture (fintech, internal ops):

| Metric | Result |
|---|---|
| New-hire onboarding time | **−50%** |
| Answers cited to source doc | **100%** (or honest "not found") |
| Index freshness | Nightly re-sync, zero manual work |

Full breakdown: [case study →](https://github.com/Redsf/Redsf/blob/main/case-studies/internal-knowledge-chatbot-fintech.md)

## What it does

This workflow runs two independent flows off two triggers.

**Nightly index sync:**

1. **Nightly Sync (2am)** fires once a day.
2. **Search Notion Pages** and **Search Drive Files** run in parallel, pulling the full page/file list from each source.
3. **Combine Doc Sources** merges both lists into one stream.
4. **Normalize Doc List** (Code node) reshapes every item into a common `{id, title, url, source}` structure.
5. **Process Each Doc** loops through the documents one at a time (batch size 1).
6. **Is Notion Doc?** branches on the `source` field:
   - Notion path: **Get Notion Page Blocks** fetches the page's blocks, then **Flatten Notion Text** joins the block text into a single content string.
   - Drive path: **Download Drive File** downloads the binary, **Extract Drive Text** pulls plain text out of it, then **Build Drive Doc** assembles the same `{id, title, url, source, content}` shape.
7. **Pinecone: Insert Docs** upserts each document into Pinecone, embedding it via **Insert Embeddings** and chunking/loading it through **Doc Loader**, which attaches title, url, and source as metadata.
8. The loop feeds back into **Process Each Doc** until every document is processed, then falls through to **Sync Done**.

**Slack Q&A:**

1. **Slack Q&A Trigger** fires on an `app_mention` event in the configured channel.
2. **Strip Mention** (Code node) removes the `<@BOTID>` tag from the message text and captures the channel and thread timestamp.
3. **Answer Question (AI Agent)** answers the question using **OpenAI Chat Model (Q&A)** and the **Knowledge Base (RAG Tool)**, a Pinecone retrieval tool (top 4 matches, with document metadata included) backed by **Retrieval Embeddings**. The agent's system prompt requires it to cite the source URL from the retrieved metadata, or say honestly that nothing relevant was found.
4. **Reply in Thread** posts the agent's answer back to Slack as a threaded reply.

**Error handling:** a separate **Error Trigger** catches any failure across the workflow and **Notify Ops** posts the failing error message to a Slack ops-alerts channel.

## Setup (about 25 minutes)

1. **Notion** — connect your account in **Search Notion Pages** and **Get Notion Page Blocks**.
2. **Google Drive** — connect your account in **Search Drive Files** and **Download Drive File**.
3. **OpenAI** — add your key in **Insert Embeddings**, **Retrieval Embeddings**, and **OpenAI Chat Model (Q&A)** (uses `text-embedding-3-small` for embeddings and `gpt-5-mini` for chat).
4. **Pinecone** — connect your account in **Pinecone: Insert Docs** and **Knowledge Base (RAG Tool)**, and set your actual index name in both nodes (replace the `REPLACE_WITH_PINECONE_INDEX` placeholder).
5. **Slack** — connect your account in **Slack Q&A Trigger**, **Reply in Thread**, and **Notify Ops**. Enable the `app_mention` event on your Slack app, set the target channel ID in **Slack Q&A Trigger** (replace `REPLACE_WITH_CHANNEL_ID`), and set the ops-alerts channel in **Notify Ops**.

All credential IDs in this workflow are placeholders (`REPLACE_WITH_CREDENTIAL_ID`) — assign your own n8n credentials to each node before activating.

## Evals

This repo ships with an **automated eval harness** ([evals/](evals/)) — 23 test
cases covering answerable questions, honest-refusal checks, and prompt-injection
resistance, graded by an LLM judge on correctness, groundedness, and citation
rate. Run it against your deployment before and after any prompt, model, or
chunking change:

```bash
python evals/run_eval.py --webhook https://your-n8n-host/webhook/rag-qa
```

CI runs `evals/selfcheck.py` on every push, which byte-compiles the harness and
validates that the test-case file parses with unique IDs — so a broken eval
suite is caught on push rather than discovered mid-eval.

## Error handling

Notion and Drive API calls retry up to twice on failure. A dedicated **Error Trigger** catches any workflow-level failure and **Notify Ops** posts the error message to a Slack channel, so a broken nightly sync or a failed Slack reply doesn't go unnoticed.

---

<!-- ARCHITECTURE:START -->
## Architecture

```mermaid
flowchart TD
    N0["Nightly Sync (2am)<br/><small>scheduleTrigger</small>"]
    N1["Search Notion Pages<br/><small>notion</small>"]
    N2["Search Drive Files<br/><small>googleDrive</small>"]
    N3["Combine Doc Sources<br/><small>merge</small>"]
    N4["Normalize Doc List<br/><small>code</small>"]
    N5["Process Each Doc<br/><small>splitInBatches</small>"]
    N6["Sync Done<br/><small>noOp</small>"]
    N7["Is Notion Doc?<br/><small>if</small>"]
    N8["Get Notion Page Blocks<br/><small>notion</small>"]
    N9["Flatten Notion Text<br/><small>code</small>"]
    N10["Download Drive File<br/><small>googleDrive</small>"]
    N11["Extract Drive Text<br/><small>extractFromFile</small>"]
    N12["Build Drive Doc<br/><small>code</small>"]
    N13["Pinecone: Insert Docs<br/><small>vectorStorePinecone</small>"]
    N14["Insert Embeddings<br/><small>embeddingsOpenAi</small>"]
    N15["Doc Loader<br/><small>documentDefaultDataLoader</small>"]
    N16["Slack Q&A Trigger<br/><small>slackTrigger</small>"]
    N17["Strip Mention<br/><small>code</small>"]
    N18["Answer Question (AI Agent)<br/><small>agent</small>"]
    N19["OpenAI Chat Model (Q&A)<br/><small>lmChatOpenAi</small>"]
    N20["Knowledge Base (RAG Tool)<br/><small>vectorStorePinecone</small>"]
    N21["Retrieval Embeddings<br/><small>embeddingsOpenAi</small>"]
    N22["Reply in Thread<br/><small>slack</small>"]
    N23["Error Trigger<br/><small>errorTrigger</small>"]
    N24["Notify Ops<br/><small>slack</small>"]
    N0 --> N1
    N0 --> N2
    N1 --> N3
    N2 --> N3
    N3 --> N4
    N4 --> N5
    N5 -->|0| N6
    N5 -->|1| N7
    N7 -->|true| N8
    N7 -->|false| N10
    N8 --> N9
    N9 --> N13
    N10 --> N11
    N11 --> N12
    N12 --> N13
    N13 --> N5
    N14 -.embedding.-> N13
    N15 -.document.-> N13
    N16 --> N17
    N17 --> N18
    N19 -.languageModel.-> N18
    N20 -.tool.-> N18
    N21 -.embedding.-> N20
    N18 --> N22
    N23 --> N24
```
<!-- ARCHITECTURE:END -->

---

⭐ If this saved you time, star the repo and follow [@Redsf](https://github.com/Redsf) for new n8n and AI automation tools.
