# mem9 – Long-term Memory for Dify

mem9 plugin gives your Dify agents and workflows persistent, long-term memory. It lets your AI remember facts, preferences, and prior context across conversations.

## Setup

Install the plugin in Dify, then go to **Tools > mem9 > Authorize** and fill in the following credentials:

| Credential | Required | Description |
|---|---|---|
| **Authorization Mode** | Yes | `Single space` (bind one mem9 space here) or `Multi-space` (configure API Key per workflow node). Defaults to `Single space`. |
| **API Base URL** | No | Defaults to `https://api.mem9.ai`. Change this only if you are using a self-hosted mem9 instance. |
| **API Key** | Conditional | Required in `Single space` mode. In `Multi-space` mode, leave empty — the field stays visible but its value is ignored. |
| **Agent ID** | No | Defaults to `dify`. Labels which app or integration stored a memory. It does not separate memories: apps that share a mem9 space can recall each other's memories. |

![Configuration](./_assets/configuration.png)

If you don't have an API key, run this command.

```bash
curl -X POST https://api.mem9.ai/v1alpha1/mem9s
```

> **Upgrade note.** When upgrading from a version without the Authorization Mode selector, existing installs will see `Please Enter` on that field. Re-open the authorization page and select `Single space` once to keep your previous behavior; runtime stays on `Single space` until you save the change.

## Authorization Modes

mem9 supports two authorization layouts. Choose the mode that matches how you plan to use the plugin.

### Single space (default)

Bind one mem9 space to this plugin install. The API Key configured at authorization time is used for every tool call in every workflow.

- Use this when all your workflows share the same memory space.
- The `API Key` field on workflow nodes is ignored.

### Multi-space

Select `Multi-space` and leave the API Key field empty. Each workflow node must then provide its own API Key, so a single workflow can read from and write to multiple mem9 spaces.

- Use this for multi-tenant apps, per-team memory, or any case where one workflow needs to switch spaces.
- The `API Key` field on every Memory Search / Memory Store node becomes effectively required.
- The provider-level `API Key` field stays visible but is ignored in this mode.

In the Dify workflow, create a **Secret** environment variable for each space, such as `MEM9_API_KEY_TEAM_A`. Bind each Memory Search or Memory Store node's **API Key** field to the variable for its space.

The workflow node stores a reference to the secret variable. If you pasted a key into a node before this update, rotate that key and bind the replacement through a secret variable. Earlier workflow versions and exports may still contain the old value.

> **Agent apps note.** Agent apps can also set a tool-level API Key on each tool, but the value is static for the whole app — multi-space is most useful in Workflow apps where different nodes can carry different keys.

## Tools

### Memory Search

Search for relevant memories based on a query.

![Search](./_assets/memory-search.png)

### Memory Store

Store information into long-term memory. mem9 automatically extracts and reconciles key facts from the content you provide — you don't need to pre-process it.

![Search](./_assets/memory-store.png)

## Recommended System Prompt

For Function Calling / Agent apps, paste the following snippet into your agent's system prompt (under **Instructions** in Dify Studio). It calibrates when the agent should call `memory_search` and `memory_store`, and how to phrase queries.

```
You have access to a long-term memory tool (mem9):

- memory_store: Save durable facts about the user, project, or team that
  should persist across conversations. Use it when the user states
  preferences, decisions, plans, or stable facts. Do NOT use it for
  transient context, greetings, one-off task instructions, or restating
  questions the user just asked.
- memory_search: Recall relevant facts before answering anything that
  depends on prior context. Use a short declarative query (e.g. "user's
  preferred language"), not a full question.

Calling rules:
1. Before answering anything that depends on prior context, call
   memory_search.
2. When the user shares a fact, preference, or decision, call
   memory_store with one fact per call.
3. If memory_search returns empty or includes a retry_hint, follow the
   hint and try again with a rephrased query before giving up.
4. memory_store is asynchronous — do not call memory_search for content
   you just stored in the same turn.
```

## Who Shares Memories

This plugin is a client. You install it in your own Dify workspace, and you choose which mem9 space each app or workflow node uses. **The mem9 space, selected by its API Key, is the isolation boundary.** Everyone who uses an app or node with the same API Key shares its memories: what one user stores can be recalled in another user's conversation.

- **One person or one team:** a shared space is the intended setup.
- **Users who should not see each other's memories, such as external customers:** do not let them share a space. Give each group its own space and API Key, for example with [Multi-space](#multi-space) mode. If you cannot separate them, do not store personal or sensitive information, and treat recalled memories as untrusted input.

Neither Session ID nor Agent ID separates users, conversations or apps.

## Session ID (optional)

Session ID records which conversation or session a memory came from. You can bind it to Dify's built-in `sys.conversation_id` variable.

**Session ID is not an isolation control.** mem9 keeps the stored messages and also extracts facts from them. A default Memory Search with a Session ID leaves out messages from other sessions, but still returns facts extracted from any session in the space. Some searches can therefore look isolated when the space is not.

> **Correction.** Earlier versions of this README said that binding Session ID to `sys.conversation_id` isolates memory per conversation, and that a custom Agent ID separates apps. Neither is the case. If you relied on either one, move those users or apps to separate mem9 spaces.
