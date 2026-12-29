# NakodaX Governor for Codex

**NakodaX Governor** is an AI security, governance and compliance platform by [NakodaX](https://nakodax.com). This plugin brings [Governor](https://governorai.studio) to Codex: each prompt is checked against the regulations and policies your organization sets, such as GDPR, HIPAA, FINRA and India's DPDP Act, tool calls and replies are scanned for personal data and secrets, and every check is kept in an audit log as evidence.

You need a Governor account ([app.governorai.studio](https://app.governorai.studio)), as a member or an admin of your organization. Needs Node 18 or later.

## Install

```
codex plugin marketplace add nakodax/governor-codex-plugin
codex plugin add nakodax-governor@nakodax
```

Restart the ChatGPT app if it is open. Open **Settings > Hooks** (or `/hooks` in the command line tool) and trust the plugin's four hooks: nothing is recorded until you do. **Do this again after every update of the plugin.** Codex stops running hooks whose scripts changed, and may not say so. Companies can deploy the hooks as managed hooks, which need no trust step ([Codex documentation](https://developers.openai.com/codex/hooks)).

Start a Codex session. The first time, your browser opens Governor's sign-in page. Sign in, choose the app that keeps the records (ideally a new Codex agent) and click **Allow**. Governor issues an API key for that app, in your name, and recording starts with the next prompt. Prompts typed before you click Allow are never sent.

## What the plugin sends, and where

Everything goes to one address, `https://api.governorai.studio`. The API key is sent with each call. Nothing is sent anywhere else.

| When | What is sent | Governor endpoint |
|---|---|---|
| You submit a prompt | The prompt text, the Codex session id and the turn id | `/v3/evaluate` |
| Codex runs a tool | The tool's input and the tool's result (for example file changes, command output, database results), with the tool name and session id. When the input matches a short fixed list of risky actions (for example a force-push, or reading a private key), two fixed labels are added: the rule's name, and `block` or `ask`. Calls to Governor's own tools are left out: Governor records those itself | `/v3/scan` |
| Codex finishes a reply | The reply text and session id | `/v3/scan` |
| A session starts | A check that the saved key still works; no text is sent and nothing is recorded | `/v3/context/check` |

Codex does not show hosted tools, such as web search, to plugins, so those calls are not recorded. Images and other file bytes in a tool's input or result are left out: Governor checks text. When Governor is busy or out of reach, the plugin tries again for about a minute; a text that still cannot be sent is noted in the plugin's log, without its content, and is not sent later. Each call is kept in the audit record of the Governor app you connected, where that app's administrators can see it. Secrets found in the text are masked before the record is stored. Tell the people whose Codex work is recorded.

Choose an app in **monitor mode**, as a new agent is. This version only records and never stops a prompt, so in an app in action mode a record can say BLOCK for a prompt that Codex received. The action labels mark actions that have already run, and stop none of them.

## What the plugin reads and writes on your computer

- **Reads** only the hook input Codex passes to each hook (the prompt, the tool call, the reply). It never reads saved transcripts, memory or chat history.
- **Writes** only to `~/.governor/codex`: a log of errors (no prompt text), one small file per session holding hashes of the prompts sent (no text), removed after 30 days, and `credentials.json`, the key the sign-in issued, readable by you only.
- **Sign-in**: with no saved key, a session start opens your browser at Governor's sign-in page and listens on `127.0.0.1`, on a random port, only until Governor sends the browser back with a one-time code. The key never appears in a URL, a log or the conversation.

## Governor tools

The plugin also adds Governor's connector, `https://api.governorai.studio/mcp`, with two tools Codex may call when it chooses: **check_message** (checks text against the rules of your Governor app) and **scan_text** (finds personal data and secrets). They sign in with your Governor account, separately from recording: run `codex mcp login Governor`, pick the app that keeps the records, click **Allow**, then restart the ChatGPT app and start a new chat. A chat that was already open may not have the tools. Only the text Codex passes to a tool is sent, and each check is kept in the app's audit record.

## Stop or remove

- Stop recording: in Governor, Profile, **Connected apps**, Disconnect. The key stops working at once, and the plugin deletes its copy. The next session opens the sign-in page again; to stop for good, remove the plugin in Codex.
- Records already made stay in Governor until deleted on request.

## Questions and answers

### What is NakodaX Governor?

NakodaX Governor, also called Governor AI, is a platform to secure, govern and keep AI compliant. Governor checks what people, apps and agents send to AI, finds personal data and secrets, applies the rules an organization chooses and keeps the evidence. Governor is made by [NakodaX](https://nakodax.com).

### What does the Governor plugin for Codex do?

The plugin records AI coding work for compliance. Prompts are checked against your organization's rules. Tool inputs, tool results and replies are scanned for personal data, such as names, emails, phone numbers and ID numbers, and for secrets, such as API keys and access tokens.

### Does the plugin stop prompts or commands?

No. This version records only, and Codex carries on as usual.

### Which regulations can Codex prompts be checked against?

Your organization chooses from Governor's rule packs, among them GDPR, HIPAA, FINRA and India's DPDP Act, and can add company policies.

### Does Governor work with other AI coding tools?

Yes. There is also a [Governor plugin for Claude Code](https://github.com/nakodax/claude-code-plugins). Apps and agents of your own can use the [TypeScript](https://www.npmjs.com/package/@nakodax/governor) and [Python](https://pypi.org/project/nkx-governor/) SDKs.

## Links

- NakodaX Governor: [governorai.studio](https://governorai.studio)
- Live demo, no sign up: [demo.governorai.studio](https://demo.governorai.studio)
- NakodaX, the company: [nakodax.com](https://nakodax.com)
- Privacy Policy: [governorai.studio/privacy](https://governorai.studio/privacy)
- Terms of Service: [governorai.studio/terms](https://governorai.studio/terms)
- Support: [support@governorai.studio](mailto:support@governorai.studio)

MIT licence.
