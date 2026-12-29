# Corpo Pryzmat 1.0.0 beta (r13) — Release notes

> **Before downloading** — [Windows SmartScreen](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation) may flag an unfamiliar app. That alone does not establish damage or malware. Verify the source, compare the file’s SHA-256 with the trusted release list and check the signature and publisher. This beta installer is not digitally signed yet. If a promised signature is missing, details conflict, Windows blocks installation or detects a threat, stop and [contact us](User-guide.md#contact). Keep protection on and follow security policies. Signing is planned but cannot guarantee fewer warnings.

[Overview](README.md) · [User guide](User-guide.md) · [PDF](User-guide.pdf) · [Provider tests](Provider-tests.md)

## First public beta

**Corpo Pryzmat 1.0.0 beta (r13) is the first public beta for Windows. Fresh installations only. Do not install over an existing copy. If you already have Pryzmat, stop and leave the installation and its data intact.**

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

## Installation and MCP checks

The native Windows installation check reached 2,169/2,169. In one separate MCP test over stdio, a client created a project and read it back without using a model. This test did not cover model responses, provider access or other client configurations.

A separate offline inspection matched the installer contents to all 2,169 manifest entries. Review the Windows elevation request and language selector during setup.

Code 35 indicates denied file access. Skipping setup is separate. Only code 10 offers to add a missing entry, with consent off by default. Code 0 confirms an entry, 11 a disabled entry, 22 a conflict and 36 a mismatch. Review the [recommended action for each code](User-guide.md#codex-setup-codes) before making changes.


In Project settings, select a catalog model and choose [Report result](User-guide.md#report-a-model-result). Pick **Works**, **Does not work** or **I have a problem**. Preview and approve one attempt to open a draft, copy or save. Preview and approve again to retry. You send the message yourself.

## Other features to check

- **Chat and drafts.** A change in another project should no longer invalidate an otherwise unchanged manual message. Review the current conversation again if its model, files, memory or approvals change. After an uncertain response, check the existing job before sending a new message.
- **Reports.** Review the local preview before saving or preparing an email. The email-note filter checks for sensitive patterns. It can miss personal data or flag harmless text. Saving the contact preview locally excludes the email note. Sending remains a separate action in your email app.
- **Language.** The installer language is intended to follow the Windows display language, with English as fallback. Verify the selected language on first launch. Change it in General settings and check it again after restarting.
- **Optional connections.** [Set up or recover MCP](User-guide.md#i-skipped-everything-what-now) separately for Codex and Claude Code. Start with diagnostic access. Confirm a fresh read before sharing projects.
- **Costs.** Check the API guide and verify pricing with the provider. A free listing or a successful call does not confirm the balance on your account.

## Limits of the evidence

Some [historical checks](User-guide.md#test-results) used simulated components. The provider table distinguishes live, local and simulated tests. Those records do not establish that a specific Windows installation, language selection, clipboard, client connection or mail delivery works on your machine. Check each separately. For a problem, follow the [report instructions](User-guide.md#contact).
