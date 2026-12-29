# Corpo Pryzmat 1.0.0 beta (r13)

[Windows release v1.0.0-beta](https://github.com/lapserwserwis-tech/Corpo-Pryzmat/releases/tag/v1.0.0-beta)

**Corpo Pryzmat 1.0.0 beta (r13) is the first public beta for Windows. Fresh installations only. Do not install over an existing copy. If you already have Pryzmat, stop and leave the installation and its data intact.**

> **Before downloading** — [Windows SmartScreen](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation) may flag an unfamiliar app. That alone does not establish damage or malware. Verify the source, compare the file’s SHA-256 with the trusted release list and check the signature and publisher. This beta installer is not digitally signed yet. If a promised signature is missing, details conflict, Windows blocks installation or detects a threat, stop and [contact us](#contact). Keep protection on and follow security policies. Signing is planned but cannot guarantee fewer warnings.

[User guide](User-guide.md) · [PDF](User-guide.pdf) · [Interactive tutorial](PRYZMAT.html) · [Provider tests](Provider-tests.md) · [Release notes](Release-notes.md)

Corpo Pryzmat is a Windows desktop app for working with AI models in projects. Keep conversations, notes and files together, choose a model for each project and follow requests in the task queue. Use a local model through Ollama or connect to an online provider with your own API account.

In Project settings, select a catalog model and choose [Report result](User-guide.md#report-a-model-result). Pick **Works**, **Does not work** or **I have a problem**. Preview and approve one attempt to open a draft, copy or save. Preview and approve again to retry. You send the message yourself.

## Getting started

Download the [interactive tutorial](PRYZMAT.html) and open it locally in a browser to explore fictional examples without installing the app.

The main installer offers six languages and shows progress. Look for **Metrics** and **PRYZMAT session data** beside the logo, with **Support development** in the center.

**Codex code 21** means setup could not confirm the configuration. Leave existing entries intact. Inspect **Settings → MCP setup → Configure Codex** and follow the [setup code guide](User-guide.md#codex-setup-codes). A fresh read confirms communication.

[Fresh installation instructions](User-guide.md#fresh-installation-only). If setup finds an existing copy, cancel and preserve its data.

> **Local Ollama · Cold start** — On a cold start, Ollama may take time to load the model before showing any text. A request can also end without a reply. Check the queue and wait while the job is active. Check the engine, available memory and exact model. Never send a duplicate or retry automatically. After an error, check the original job status first.

On one computer running r12 (an internal pre-release test build), the first text appeared after 84.12 s and the reply finished after 92.76 s. Two different follow-up questions each showed text after 2.12 s and finished after 4.46 s and 8.21 s respectively. All three returned text. These are individual observations, with no confirmed r13 timings or performance guarantee. See [Provider tests](Provider-tests.md).

“Done” marks completion. Check the answer for accuracy and whether it followed your instructions. A normal chat reply does not verify the MCP bridge. Confirm a fresh read from the connected client separately.

## Identify the r13 installer

- Windows file — `Corpo-Pryzmat-1.0.0-beta-Setup.exe` (829,609,154 bytes)
- SHA-256 — `0F6B2B896816FE055D05149E80CA5C7E0282549C6E80D5D2F92A891B2899A61A`
- Signature — unsigned

From the download folder, run this read-only PowerShell command and compare the complete hash with the trusted [checksum list](SHA256SUMS.txt). If you cannot verify the source or the hash, do not run the file.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Corpo-Pryzmat-1.0.0-beta-Setup.exe'
```

## What you can do

- Keep separate conversations for different questions about the same project. Save shared notes and choose which text files accompany a message.
- Compare a proposed edit with the current file before applying it. Review earlier versions and export a project ZIP for your own backups.
- Dictate a draft, check the transcript and listen to a reply with optional local voice tools.
- Connect a compatible local Codex or Claude Code client for a limited session. You can skip every connection and continue using the app on its own.

For example, collect a timetable and a list of places for a weekend trip. Ask for a walking route, then start a second conversation about rainy-day alternatives. Check opening hours and travel times independently before relying on the result.

## First steps

Use the Windows desktop application with a writable data folder. Review the installer language and the selected storage locations. The interface supports English, Polish, German, French, Italian and Spanish. Check your selection after the first launch. You can change it later under General settings.

### Try one conversation

1. Check that the app can write to your data folder. For local use, choose a downloaded model in the app-managed Ollama engine. The initial download requires internet access and enough disk space. Memory requirements vary by model.
2. For online use, configure your own API key. Check the exact model, price, balance and limits with the provider. A chat subscription may not include API access. Charges go to your account.
3. Create a project, save your model selection and open a conversation. Send a short question without personal data or attachments. Check the queue and the answer in that conversation.

A catalog listing does not guarantee access. If a request times out, check its status and any charges before retrying. Stopping a request cannot recall information already sent.

## Projects and privacy

Project ZIP exports can contain messages, files and previous revisions. Keep them private. They do not include the protected key store. Review any material before sharing it with a model or another app. Voice input and sessions with other apps are optional.

The [provider test notes](Provider-tests.md) separate live responses, local runs and simulations. Historical results cannot establish current pricing or availability.

## Optional MCP connections

If you skipped setup, you can still use the app on its own. For a local Codex or Claude client that supports MCP over standard input and output (STDIO), start in Settings. Configure one client at a time. Review the proposed entry, keep a backup and preserve other servers. You can decline changes. After changing the entry, restart that client and request a new diagnostic read. Check the client name and recent read in Sessions. A saved entry alone does not establish a connection.

1. In **Settings → MCP setup**, choose **Configure Codex** or **Configure Claude**. Use **Copy prompt** for the selected client or review **Copy configuration** before making any change. If copying fails, select the displayed text manually.
2. For Codex use the intended local profile. For Claude open the project in the Code tab. Keep the server entry in that project. A terminal command is optional. Do not replace an existing configuration file.
3. Start a short diagnostic session, request a fresh `diagnostics_get` read from that client, then choose **Check connection**. Check the result on both sides. Use STOP to end access.

[Codex setup](User-guide.md#configure-codex) · [Claude setup](User-guide.md#configure-claude) · [I skipped everything](User-guide.md#i-skipped-everything-what-now) · [Recovery FAQ](User-guide.md#recovery-faq)

## What was checked

The native Windows installation check reached 2,169/2,169. In one separate MCP test over stdio, a client created a project and read it back without using a model. This test did not cover model responses, provider access or other client configurations. See [release notes](Release-notes.md) for the scope of testing.

## Offline examples

These views use fictional data. They illustrate the controls without demonstrating a live connection, model performance or report delivery.

![MCP setup for optional clients](images/mcp.png)

![Local Ollama controls](images/ollama.png)

![Reporting a model result](images/report-result.png)

## Support development

[Support Corpo Pryzmat on 4fund](https://4fund.com/bnex5v). Contributions are voluntary. They are not payments for services, do not unlock features and do not cover your API charges.

## Contact

For reports and correspondence, use **corpopryzmat@gmail.com**. Review the report preview and any note you add. Remove credentials, private paths and conversation content. Preparing a draft does not send it. Check the recipient, message and attachments in your own email app before sending.
