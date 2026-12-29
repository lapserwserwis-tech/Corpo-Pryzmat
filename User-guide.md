# Corpo Pryzmat 1.0.0 beta (r13) — User guide

[First steps](#first-steps) · [Models](#models-and-accounts) · [Chat](#chat) · [Files](#files) · [Backups](#projects-and-backups) · [Voice](#voice) · [Sharing](#sharing) · [Recovery](#i-skipped-everything-what-now) · [Settings](#settings) · [Troubleshooting](#troubleshooting) · [Tests](#test-results) · [Contact](#contact)

## First steps

> **Before downloading** — [Windows SmartScreen](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation) may flag an unfamiliar app. That alone does not establish damage or malware. Verify the source, compare the file’s SHA-256 with the trusted release list and check the signature and publisher. This beta installer is not digitally signed yet. If a promised signature is missing, details conflict, Windows blocks installation or detects a threat, stop and [contact us](#contact). Keep protection on and follow security policies. Signing is planned but cannot guarantee fewer warnings.

For your first conversation you need the Windows app, a writable data folder, enough space for history and backups, one project and one working model. The browser view blocks saving keys and sending jobs. A microphone, Codex, Claude and project sharing are optional.

### Fresh installation only

**Corpo Pryzmat 1.0.0 beta (r13) is the first public beta for Windows. Fresh installations only. Do not install over an existing copy. If you already have Pryzmat, stop and leave the installation and its data intact.**

1. Verify the source and compare the installer with the trusted [SHA-256 list](SHA256SUMS.txt). The Windows installer is 829,609,154 bytes. Size alone cannot verify the file.
2. Start only on a clean Windows system with no existing copy of Pryzmat. Choose empty locations for the program and its data. If setup detects an existing installation or the location is unclear, cancel. Do not remove existing data to proceed.
3. Review any Windows elevation request, language and destination. After setup, check your storage locations before creating a project.
4. Look beside the logo for **Metrics** and **PRYZMAT session data**. Expand either panel to inspect timing or session details. **Support development** is in the center.

### Installation and language

Check the installer language before continuing. The intended default follows the Windows display language, including regional variants such as English (UK) or French (Canada). The fallback for an unsupported language is English. Choose English, Polish, German, French, Italian or Spanish manually if needed. On first launch check that the app uses your selection. To change it later, use **Settings → General → Interface language**. Reopen the app to verify that it kept your choice. You do not need to change Windows preferences.

Keep the program, data and engine storage separate. Check model storage in the installer. On first launch check **Locations and disk** and the write status in **Diagnostics**. If the app cannot verify ownership of a data store, stop making changes and preserve the original.

In **Settings**, look for General, Voice, Ollama, Files and memory, Team models, Sessions, MCP setup, Diagnostics and API. General shows the version. API manages provider connections and keys. If you declined every optional step, see [I skipped everything](#i-skipped-everything-what-now).

### Send a first message

1. [Set up a model](#models-and-accounts). Online use requires internet access, a provider account and your own API key. A chat subscription may not include API access. Local use requires the app-managed Ollama engine and a downloaded model.
2. In **Projects**, choose **New project**, enter a name and create it locally. A project can hold material even before you choose a model.
3. In **Project settings**, choose the provider and exact model. Save the model. Reload saved settings and compare the name if unsure.
4. Select a conversation or create a new one. Check its title. Ask a short question without personal information or attachments.
5. Check the cost prompt and response limit. Click **Send** once. Look for one completed job in the queue and its answer in the same conversation.

> **Local Ollama · Cold start** — On a cold start, Ollama may take time to load the model before showing any text. A request can also end without a reply. Check the queue and wait while the job is active. Check the engine, available memory and exact model. Never send a duplicate or retry automatically. After an error, check the original job status first.

“Done” marks completion. Check the answer for accuracy and whether it followed your instructions. A normal chat reply does not verify the MCP bridge. Confirm a fresh read from the connected client separately.

**You pay the provider directly.** Check your plan, balance, remaining quota, renewals and automatic top-ups. The app cannot verify a zero price from a successful response. It does not top up your account or automatically switch to a paid variant.

## Models and accounts

### Explore the catalog

Open **Models and providers**. Switch between the provider catalog, model catalog and free offers without a key. Search by name and read the terms on the card. Star favorites. In project settings refresh available models and choose from the catalog or favorites.

| Filter | Options and interpretation |
|---|---|
| Provider and location | A service, public Ollama library, local execution or API |
| Use | Code, chat, reasoning, tools, images, audio, specialist tasks or embeddings |
| Cost | Free under stated conditions, free allowance, trial, paid or unknown |
| Availability | Installed or favorites. Clear both filters if nothing appears. |
| Recorded tests, where available | All models, full answer, no completed trial or trials without a full answer |

Refreshing public lists downloads information on request. It does not install a model or verify your account. Some listings cannot receive messages through this app. An image or audio category does not enable those attachments. See [Provider tests](Provider-tests.md).

In Settings, under **Favorite models**, export favorites as JSON without keys or approvals. On another computer import the file and check the catalog. Import adds to the existing list without restarting.

### Report a model result

1. In **Project settings**, select an exact provider and model from the built-in catalog. Custom and unknown models are excluded. Choose **Report result** next to the selected model.
2. Select **Works**, **Does not work** or **I have a problem**. Leave the optional note blank or use up to 120 characters of plain text. The filter can miss sensitive details. Omit private names, server URLs, conversations, accounts, keys and personal identifiers.
3. Choose **Preview**. Check the provider, model, variant (the part after the last colon or DEFAULT), app version, language, result and note. This is a user report. The random number identifies the report for duplicate detection. Choose **Close** to cancel.
4. Select **I approve this user report as shown**. Use **Open draft** to request a draft in your own mail app. Check the recipient under [Contact](#contact) and send it yourself. The recipient sees your sender address. Opening a draft confirms neither sending nor delivery.
5. Without a mail app, use **Copy** or **Save file** and share the reviewed text or JSON yourself. Each approval covers one attempt. For another action or a retry, including after a failed draft, preview and approve again. A new preview gets a new report number. Avoid submitting the same result twice.

### Connect an online provider

1. Open the provider card or connection settings. Enter your own key only in the key field or use API key import. The protected Windows store must be available. Saving a key does not call a model.
2. Check terms and access for the exact model. Confirm only a key and model combination you have verified. Review approvals again after replacing a key.
3. Save the model in the project. Check provider, model and approval status before sending. For a one-time approval, review the text, files and possible charge. You may decline.
4. To stop using a service, end sharing, revoke declarations and remove the saved key. Invalidate the key separately in your provider account.

| Service | Manual chat setup and limits |
|---|---|
| NVIDIA Build | Save your key in **NVIDIA / API**. Check eligibility for text mode. For one-time cost approval, read the confirmation including any selected files. Set 1–4,096 response tokens. |
| Groq API | Save a separate key. Check Free Plan and model eligibility, select the model and save the declaration. You can revoke all declarations. They survive restarts until revoked or the key changes. Up to 256 tokens. |
| OpenRouter | Import its own key. Enter the exact provider/model name ending in `:free` and save the declaration. A generic route is insufficient. Current text only, without history, memory or files. Up to 8,000 input bytes and 256 output tokens. |
| Other text connections | Import the matching key and check access and approval for a listed pair. Up to 256 tokens. No attachments or proposed file changes. |

### Supported text model IDs

These names describe app support. Availability can change. NVIDIA entries cover the declared text route. Separate cost approval can cover other offerings.

| Provider | Model IDs |
|---|---|
| Groq | `openai/gpt-oss-20b`, `openai/gpt-oss-120b`, `llama-3.1-8b-instant`, `llama-3.3-70b-versatile` |
| NVIDIA | `nvidia/nemotron-3.5-lightning-30b-a3b`, `nvidia/nemotron-3-ultra-550b-a55b`, `nvidia/nemotron-3.5-bolt-e4b`, `z-ai/glm-5.3-flash` |
| Cerebras | `gpt-oss-120b` |
| Google Gemini | `gemini-3.1-flash-lite` |
| Hugging Face | `meta-llama/Llama-3.3-70B-Instruct` |
| Mistral | `mistral-small-2506` |
| Together | `Qwen/Qwen3.5-9B` |
| Fireworks | `fireworks/gpt-oss-120b` |

### Team models

Open **Settings → Team models**. Cards depend on available keys. If empty, check the API key store and reopen the tab. Read the card, edit the example and copy the prompt into a conversation. Copying neither sends it nor grants project access.

Groq cards cover GPT OSS 20B and 120B. NVIDIA includes a Nemotron 3 Ultra suggestion. The Hugging Face FLUX.1 Schnell card prepares a description for an external tool.

Check free OpenRouter variants. Suggestions may include `z-ai/glm-5.3:free`, `nvidia/nemotron-3-ultra-550b-a55b:free` and `google/gemma-4-31b-it:free`. Inserting an ID fills the declaration field. Verify availability and save the declaration yourself.

### Generate a Gemini PNG

1. Save your Google Gemini key and check image pricing. This is separate from text chat and may incur charges.
2. On the Gemini image card enter up to 1,800 characters. Choose **Generate PNG**. Check the description and model `gemini-nano-banana-3` in the approval window. Cancel to keep the prompt local.
3. After approval select a new PNG file. Existing files are protected. Cancelling the destination dialog stops the operation before contacting the service.
4. Inspect the saved image. A missing image or a read or write failure after submission can still cost money. There is no automatic retry. Check provider usage before trying again.

### Back up and transfer keys

- **Export.** Choose providers or select all. Enter and repeat a password of at least 12 characters. Save the encrypted `.pryzmat-keys` file. Keep its password separately.
- **Import.** Choose a backup and enter the password, or select a plain UTF-8 TXT file. Inspect detected providers and select only the changes you want. Save selected changes or cancel. Blank fields delete nothing. Import grants no cost approvals.
- **TXT format.** Use one identifier, an equals sign and a value per line. Blank entries and comments starting with `#` are ignored. Identifiers are `nvidia`, `ollama`, `openrouter`, `google-gemini`, `groq`, `cerebras`, `huggingface`, `mistral`, `together` and `fireworks`. The Ollama key is for cloud use. The local engine does not require it. The original TXT stays readable. Never attach it to a project or report.

### Local Ollama

**Cold start example.** On one computer running r12 (an internal pre-release test build), the first text appeared after 84.12 s and the reply finished after 92.76 s. Two different follow-up questions each showed text after 2.12 s and finished after 4.46 s and 8.21 s respectively. All three returned text. These are individual observations, with no confirmed r13 timings or performance guarantee. See [Provider tests](Provider-tests.md) for answer quality.

1. Under **Local / Ollama** check memory and storage. Downloads require internet access and may take several GB. RAM, GPU memory and disk requirements vary by model. No single minimum applies to every setup. Choose engine and model folders, prepare installation, review the plan and confirm the download.
2. Start the managed engine and check installed models. If needed, choose an exact tag, check size and license and confirm the download. You can interrupt it. Refresh the list afterwards.
3. Save the model and assign that same variant to your project. Confirm local operation with cloud disabled and accept the load on your computer. Manual replies allow up to 4,096 tokens. The local timeout is 300 seconds.
4. When finished unload the model and stop the idle managed engine. A stopped process alone does not establish a graceful shutdown. Check which components and models are affected before reinstalling or uninstalling.

Leave the RAM field blank for automatic selection. Compare GPU recommendations with the full list. VRAM fit is an estimate. Refresh measurements after loading and check for confirmation that the entire model is on the GPU.

Advanced mode can read metadata from an existing HTTP server on IPv4 loopback, using port 11434 by default. It leaves that process under its existing owner. Metadata alone cannot confirm cloud isolation or chat readiness.

## Chat

Use the left panel for projects and conversations, the center for messages and the right panel for files and jobs. Collapse and restore panels with the arrows. In a narrow window switch between **Projects**, **Chat** and **Files and jobs**.

- Use **Send** or **Ctrl+Enter**. With **Enter sends** enabled, Enter also sends. Use **Shift+Enter** for a new line.
- Switching conversations in the same window retains drafts. Once accepted, sent text clears unless you edited it in the meantime. Save important unsent text separately before closing.
- Enter project notes one per line and save memory. These notes can accompany messages across conversations in that project. Remove obsolete entries and save again.
- Clearing context for future messages excludes earlier messages while retaining visible history. Check memory and selected files separately.
- The queue shows approval pending, queued, receiving, completed, cancelled or failed jobs. Open details for the result, truncation, materials and reported usage. An empty cost or limit is unknown.

### Manual message limits

| Item | Limit |
|---|---|
| Question | 8,000 characters as counted by the app. OpenRouter also checks bytes. |
| Memory | 12 entries of 1,000 characters each. A compact preview may show only 4. |
| History | Up to 80 recent eligible messages and 12,000 bytes. Older content drops out as space runs out. |
| Attachments | Up to 8 selected, 32,000 bytes combined. Up to 200,000 bytes per file when adding to a project. |
| Total context | 48,000 bytes including memory, question, history, file descriptions and file instructions. |
| Answer | In advanced response length choose 1–256 tokens for short routes, 1–4,096 for NVIDIA and local Ollama. |

UTF-8 bytes and tokens measure different things. A character can take several bytes. Providers may impose lower limits. Selected files are not silently shortened. Reduce the selection or question if rejected.

### Stop or check an uncertain result

Cancel before sending while the job is queued. During a response, **Stop** interrupts local receipt. It cannot retract submitted content or charges. A partial reply may remain marked incomplete.

If confirmation is lost, check the same conversation and queue. A retry may first look up the earlier job. A missing result does not prove that the provider received nothing. Check account usage. Sending a new message creates a separate request and can incur another charge. You can cancel. There is no automatic resend.

## Files

### Read an attachment

1. Add a file to the project, select it in conversation materials and check its name and contents. Adding it alone does not transmit it.
2. Supported UTF-8 text types are TXT, MD, JSON, JS, MJS, CSS, HTML, PY and CSV. JSON must be valid. PDFs, images, archives and office documents do not become text by renaming the extension.
3. Choose a file-capable NVIDIA route with separate approval, Groq or local Ollama. Deselect files on text-only routes. Remove anything you do not want to send.
4. Describe the task. Selecting a file without a question may ask the model for a short description. Review the reply and the conversation's files.

### Create, change and undo

Start with a clear action and one unambiguous project filename. For a new file, try:

```text
Create a file called plan.md with a three-item meeting agenda.
```

For a change to an existing file, try:

```text
Edit plan.md to add an item about scheduling the next meeting.
```

1. Use **Replace** only to change the entire existing file. A patch requires an existing base version. A read-only attachment and a project working file have different roles.
2. Open the proposal beside the answer or load a file proposal. Verify the filename and base validation. Compare the diff, full file and fragment. Proposals can create or replace a file, substitute a fragment or specify line changes.
3. Apply only after comparing before and after. If the base changed, prepare a fresh proposal against the current file. Incomplete or malformed output may remain plain text.
4. In the file history, select a saved version, verify that the current version matches and confirm undo. Download a separate copy if needed. Inspect generated files before opening or running them.

## Projects and backups

A workspace holds up to 100 projects and 10,000 jobs. A project can contain 80 named conversations. Project and conversation names can each be up to 100 characters.

| Goal | Procedure |
|---|---|
| Rename or switch models | Rename in the project menu and confirm. Change provider and model in project settings. |
| Set aside | Archive the project. Restore it from the archive when needed. |
| Remove | Move to Trash to preserve history and files. Restore from Trash or verify your backup before confirming permanent removal. If prompted to finish deletion, identify the operation first. |
| Move one project | Choose another workspace, verify the destination and confirm. Check the new copy. A recoverable copy remains in the source Trash. |
| Move all history | In Locations and disk select Move data and an empty folder. Close the app. After copying, restart and verify the folder and projects. Return to the previous folder if needed. Keys stay in the Windows profile. |

### Export and restore

Choose **Project ZIP** or **Export ZIP**. An archive can include messages, notes, jobs, attachments, files, earlier versions and the selected model. It excludes the protected key store. A secret typed into a conversation or file may still be included. Keep exports private.

Choose **Import project → Load project ZIP** and select an unmodified app export. Export is limited to 16 MiB of contents and import to a 20 MiB archive. Generic, repacked or encrypted ZIPs may be rejected. Import creates a separate project. Check conversations and files before removing any original. Running jobs are marked unconfirmed. Import does not restore access grants, running tasks or the app installation.

## Voice

1. In **Voice and microphone**, check the local voice package, Windows permission, microphone and audio output. The microphone check records up to 4 seconds and shows a local transcript. Play the test signal to check speakers.
2. Choose a Whisper language from English, Polish, German, Spanish, French, Italian and Ukrainian. Record, speak, stop and correct the text. A recording lasts up to 45 seconds. Add the transcript to your draft to review it before sending.
3. For local Piper playback enter up to 2,000 characters and choose read aloud. Spoken replies read completed manual responses in this window. Playback alone does not activate the microphone. Stop the reader to interrupt.
4. Voice conversation (beta) requires separate activation. Choose 0.7, 1, 1.4 or 1.8 seconds of silence to end a turn. Check project, conversation and model. A zero online limit prevents automatic cloud submission. A positive limit up to 20 turns requires an eligible model and separate permission to transmit transcripts. Keep zero for local Ollama. End the conversation before changing projects.

### Piper voices

Under **Voice → Piper voice**, follow the app language or choose Polish MC Speech, English LJSpeech, German Thorsten, Italian Paola, French Gilles or Spanish DaveFX. Select and download the voice. Wait for Ready, check the name and play a short sentence. If the package is missing, connect to the internet and check again. Ukrainian transcription does not imply a Ukrainian reading voice.

### Event sounds

Set volume from 0 to 100. Choose Codex and Claude connection, Codex disconnection, job completion, job failure or window resizing. Preview a sample, save and check confirmation. Set volume to zero or clear all events and save to mute them. Disable the reader and voice conversation separately.

## Sharing

Model Context Protocol (MCP) connects a compatible local client to Pryzmat. Skip this section for standalone chat. A saved entry, a running bridge, an active permission and a verified read are four separate things.

### I skipped everything. What now?

Open **Settings → MCP setup** even if you skipped the wizard, declined every permission or have no active bridge. Use **Configure Codex** or **Configure Claude** independently. You do not need to enable both. You can review or copy instructions without approving a write. If clipboard access fails, select the displayed text and copy it manually.

These instructions cover local Codex and Claude Code, including the Code tab in the Claude app, with local MCP over standard input and output (STDIO). An ordinary web chat does not provide this local connection. A client name is self-reported and does not prove identity.

**Before changing anything**, check that the client, user profile and project are the ones you intend to use. Back up the current configuration privately. Keep other servers and unrelated settings intact. If a matching Pryzmat entry exists, test it first. If it differs, is disabled, or cannot be read safely, stop and compare it with the proposed entry. Do not duplicate it or replace the entire file.

### Configure Codex

1. Open a local Codex project. In Pryzmat choose **Configure Codex**. Use **Check and configure bridge** to review the detected client, entry and proposed repair. If a verified entry is missing, approve adding only that entry if you want the change. Cancelling leaves manual setup available.
2. Alternatively use **Copy prompt** and paste it into a fresh local Codex conversation. Review the proposed changes before allowing a write. **Copy configuration** provides the client-specific settings for manual review. Use the local Codex `config.toml` file. Add only the `[mcp_servers.pryzmat]` section if missing. The installed `Pryzmat.exe` path stays one quoted value even if it contains spaces. The separate argument is `--bridge-stdio`. The generated configuration contains a local path. Keep it private.
3. Refresh MCP or save your work and restart Codex completely. Open a fresh local conversation. Check the MCP server list and perform the read test below.

If offered after a successful connection, **Install Pryzmatron** adds an optional Codex helper. Saving a helper file does not establish that Codex loaded it. Check existing, pinned and archived conversations in the correct project before creating one with your approval. Pin the conversation from its menu and verify after refreshing. Following activity only displays it. Local delegation separately requires a project, verified model, limits and personal approval.

#### Codex setup codes

**Code 21 means the installer could not confirm the configuration.** It does not show that an entry already exists or that you refused access. Do not delete the file or repeat writes. Open **Settings → MCP setup → Configure Codex** and inspect the result first.

| Code | What to do |
|---|---|
| 0 | The entry was confirmed. Restart Codex and verify a fresh read before sharing anything. |
| 10 | No entry was found. Only this result offers a separate installer prompt to add one. The default is to decline. |
| 11 | The entry is disabled. Review it before deciding whether to enable it. |
| 21 | Confirmation is missing. Inspect the configuration as described above. |
| 22 | A conflicting entry exists. Preserve it and compare it with the local template. |
| 35 | File access was denied. Check ownership and access with the administrator. Keep security controls in place. |
| 36 | The configuration did not match. Stop and compare the command, path and arguments with the template. |

Skipping setup is a separate choice. You can return later. A saved entry alone does not confirm communication. Use **Check connection** and confirm that the client can read the expected scope.

**Manual entry marked FOREIGN.** A manually configured Codex entry can work while marked FOREIGN. Automatic repair leaves it untouched. Compare its command and arguments with the local template. If they match, test a fresh read instead of adding a duplicate. Stop if the entry is unfamiliar or differs from the intended configuration.

**Undo an automatic Codex change.** End access and close Codex. Protect the journal and any `before.toml` backup in the `.pryzmat-enrollment-…` folder next to `config.toml`. Compare the current file with the backup and journal. Remove only the verified, unchanged Pryzmat block, including both marker lines from `# BEGIN` through `# END`. Stop if either marker is missing, anything else changed or you cannot verify the earlier state. Do not replace the entire file. Restart and check the other servers.

### Configure Claude

1. In Claude, open **Code** and the intended project folder. In Pryzmat select **Configure Claude → Copy prompt**. Paste it into a fresh conversation in that project. You can use the app even if the optional terminal command is unavailable.
2. For manual setup use **Copy configuration**. Review the project's `.mcp.json` in its root folder. Use a new file only if none exists. In an existing file merge only the `pryzmat` entry under `mcpServers`. Preserve the other entries and do not change global settings.
3. Check that `command` contains the actual installed `Pryzmat.exe` path and `args` contains the single argument `--bridge-stdio`. Preserve JSON escaping for backslashes. Do not split paths at spaces, add shell commands or include API keys. Avoid committing a machine-specific file to a shared repository.
4. Save only after reviewing the change. Restart the client, reopen the same project and start a fresh conversation. Review any separate client approval. Declining it leaves the server unavailable until you approve it.

### How to recognize success

Start with **Sessions → Diagnostics only**. Grant a short session without projects. In a fresh conversation ask the selected client to run `diagnostics_get` once without project access. Wait for the result, then choose **Check connection** on its card. The button checks current status and does not send the request for you. If the check is still pending, allow a few seconds for the client to confirm its presence and check again. A separate Codex verification challenge, where offered, requires the same connection and expires after at most 30 seconds.

Check the fresh result in that client and the matching recent read in Pryzmat. Look for **Connected after a read** on the correct card. Only then treat the connection as verified. An entry, an open process, a copied prompt or a previous session is insufficient. Verify the second client separately. End temporary access with **STOP**.

### Recovery FAQ

| Problem | Next step |
|---|---|
| No installed client or no permission to write | Skip setup or copy the instructions for later. Install or open the intended client yourself. Do not force a write or change another profile. |
| Clipboard unavailable | Select the prompt or configuration text, copy manually and check the complete text at the destination. Copying is not approval. |
| Client cannot find the executable | Check the installation folder under Files and memory. If unavailable, use Copy prompt. Reopen the configuration card in the installed copy. Compare its generated path with the actual executable. Keep the path and argument separate. Never use another computer's path. |
| Entry already exists, is disabled or changed while editing | Stop. Compare with your backup and identify who owns the entry. Review conflicts manually. Do not overwrite another server. Retry only after resolving the mismatch. |
| No bridge, expired session or missing read | Start a new diagnostic session. Check client approval, restart the client, reopen the correct project and request a fresh read. If verification expired, start a new check. Do not repeat a paid job to test connectivity. |
| Only one client works | Leave its configuration alone. Check the other card, project and permissions separately. For Claude Code, a missing terminal command alone is not evidence that the app is absent. |
| Undo a change | End access and close the affected client. Compare the current file with your backup. For automatic Codex changes follow the marker instructions above. For manual edits remove only your own unchanged entry. Stop on any conflict. Restart and check the other servers. |

Codex repair can back up an existing configuration and add a missing entry after approval. Claude setup supplies a prompt and a local template. You review and approve the project edit separately. Installing clients, resolving foreign entries, approving client permissions, reviewing project files, restarting and verifying a new read remain user actions.

### Choose a scope

| Scope | Review before approval |
|---|---|
| Diagnostics only | Connection status without project access |
| Isolated test session | Fixed sample data and in-memory archive checks without personal projects or models |
| Diagnostics and one project | One project, exact model, selected attachments and text output, file creation, replacement or patch. Check the project-relative filename. |
| Shared work session | Selected projects, conversations, materials, models and operations. Empty project creation and appearance access are separate choices. |
| Entire current profile | Wider project list visibility and empty project creation. Opening a work conversation, local jobs and theme changes require further confirmation. |

End previous access before changing scope. In **Sessions** choose Codex, Claude or both where offered. Keep one Pryzmat STDIO entry per client. Read available models, select projects, readable attachments and allowed models, and review the summary. Remembering a selection saves it locally without starting another session. Forget the selection to clear it.

Verify the active scope with another client read. Newly created private projects are not automatically added to a selected list. Watch the queue and pending requests. Check the model, materials and cost before approving a job. Cancel before sending if needed. Review proposed models for the next session. Approve themes and file changes separately.

### Limits and approvals

- For one selected project choose 15 minutes or one hour. Availability of access until closing depends on scope. Local delegation needs the verified managed engine. Set 1–10 jobs, 1–4,096 tokens and 1–300 seconds including loading, one job at a time. Viewing a conversation does not authorize work.
- Shared work cycles allow 10, 50, 100, 500 or unlimited jobs. Groq and OpenRouter text routes offer 256, 512, 1,024, 2,048 or 4,096 tokens. Choose one job at a time or two in different projects on supported Groq and OpenRouter routes. Local delegation in this view is limited to three jobs.
- Review time renewal and job renewal separately. Manual refresh starts a new cycle and resets the counter. Each cycle consumes resources. Job counts do not cap charges.
- Enable automatic submission only for the intended clients and eligible models. It covers new text, excluding older jobs and files. In manual approval mode approve each message separately. Review persistent permissions for closing unconfirmed jobs in shared conversations. Closing retains history without sending again.
- **STOP**, **Revoke access** or **End access** ends sharing and renewal. Check status and the queue. Verify that protected reads are denied. Content already read or transmitted cannot be recalled.

## Settings

- **Appearance and accessibility.** Choose dark metal, graphite, cool light, warm light or high contrast. Scale text and buttons from 80% to 150% in 10-point steps. Reduce motion or use the system preference.
- **Interface language.** Choose one of the six languages under General. If you load a language pack, check the save result. Transcription language is independent.
- **Metrics.** Select CPU, GPU, RAM, VRAM, network, disk and local volumes. Sample every 1, 2, 5, 10, 15, 30 or 60 seconds. Missing readings are unknown. Session counters include NVIDIA and Groq streams and project writes. Use the provider's records for billing.
- **Diagnostics.** Check write status and the event log. Export locally to a new JSON file outside the app folders.
- **Closing.** Save work, end sessions and stop the engine. If work is active, stay in the app or explicitly choose to stop and close. Check interrupted jobs on reopening.

In Settings, under **Appearance and keyboard settings**, export your preferences. To restore them, import the saved JSON file of up to 8,192 bytes and verify theme and Enter behavior.

**About** shows the edition. **Support development** opens an optional contribution dialog. Choose EUR or USD and an amount of 1, 2, 5, 10, 15, 20, 25 or 50. This only selects an amount. **Open 4fund** leads to the [fundraiser](https://4fund.com/bnex5v). Review terms there before contributing. No contribution is required to use any feature. Contributions are not service payments and do not cover API charges.

## Troubleshooting

| Symptom | Action |
|---|---|
| Ollama cold start or no text | Wait while the queue shows an active job. Check the engine, free memory and model tag. If an error appears, check the original status before deciding whether to retry. Avoid duplicates and automatic retries. |
| Send disabled | Open an active project and conversation, save a model, enter a question and check limits, declarations and queue. |
| Project changed | Preserve your draft. Refresh conversation, memory, model, permissions and files. Check the queue before deciding whether to send. |
| Cost declined or key changed | Check the account and select the exact model again. Decline unfamiliar pricing. |
| No reply or truncated output | Check job state, length limit, connection and provider history. Do not apply a partial patch. |
| Local model missing | Start the managed engine, refresh the list and check the exact tag. Verify memory and storage before downloading. |
| Client cannot read | Follow the [recovery FAQ](#recovery-faq). Check the MCP list in the client and start a new local conversation if needed. |
| Save or import failed | Check space, permissions and archive compatibility. Preserve the original. Never delete data to bypass a refusal. |

## Test results

The native Windows installation check reached 2,169/2,169. In one separate MCP test over stdio, a client created a project and read it back without using a model. This test did not cover model responses, provider access or other client configurations.

See [Provider tests](Provider-tests.md) for separate model observations. The cold-start measurements come from an internal pre-release test build.

The following are historical offline checks at different stages. They do not establish installation success, email delivery, billing, model quality or device compatibility. See [Provider tests](Provider-tests.md) for separate observations.

- An earlier issue could invalidate a pending manual message when another project was saved. It was not established as the cause of every refusal.
- A public regression run passed 22 of 22 checks with simulated storage, interface and provider. An unrelated project write allowed one mock call, including during cost approval. Changes to conversation, files, model, settings or permission blocked submission as expected. Tests included drafts, uncertain outcomes and stopping before or during a response.
- An early contact test used a simulated email client to check preview, cancellation, missing approval and single-use draft creation. It showed that a typed note could carry sensitive data.
- In a separate later email-note filter test, all 15 artificial sensitive examples were blocked. Missing approval and a changed recipient were rejected. A corrected German sentence produced one simulated draft matching the preview plus note. Reuse was denied. Warnings were checked in six languages. These checks do not cover all possible sensitive information.

## Contact

For reports and correspondence use **corpopryzmat@gmail.com** from your own email account. The recipient will see your sender address. Never include secrets. Check your note, message and attachments for keys, passwords, private paths, personal data and conversations. Automated checks may miss them.

- **Local report.** In Help and contact or Save bug report choose Bug, Feature suggestion or Question. An optional description allows up to 400 characters with restrictions on words and symbols. Review the diagnostics checkbox, app version, language and JSON preview. Confirm any description before copying or saving. Copy the text, select a location and save, or cancel.
- **Email draft.** Choose the report-to-author option and review the version, language, status and event code. The optional draft note allows up to 120 characters. Saving locally in this dialog saves the preview without the email note. Remove sensitive content if warned. Open the draft only after reviewing it. Verify sender, recipient, message and attachments again in your mail app. Send or discard it there.
- **No email app.** Write from your own mailbox. Give the app version, steps, expected result and observed problem. Attach only material you reviewed.

Previewing, saving and preparing a draft do not automatically send a report.
