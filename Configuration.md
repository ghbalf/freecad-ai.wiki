# Configuration

FreeCAD AI stores all settings in a single JSON file and provides a GUI dialog for editing them. No environment variables or `.env` files are needed.

---

## Settings Dialog

Open the settings dialog in any of these ways:

- **Menu**: FreeCAD AI > AI Settings
- **Toolbar**: click the "AI Settings" button in the FreeCAD AI toolbar
- **Chat panel footer**: click the gear icon at the bottom of the chat dock widget

The dialog has sections for: LLM Provider, Utility models, Fallback profiles, Model Parameters, Test Connection, Limits, Behavior, Saved Files, System Prompt, Tool Reranking, User Tools, Skills, Hooks, Editor, MCP Servers, Built-in MCP Server, and Connect an external agent. The form is taller than the dialog and scrolls; the screenshots below tile it top to bottom. The dialog reopens at the size you last left it, whether you closed it with Save or Cancel (stored as `settings_dialog_size`). This is the same content, in the same four groupings (Provider, Behavior, Tools, MCP), that **Edit → Preferences → FreeCAD AI** shows — see [FreeCAD Preferences Page](#freecad-preferences-page) below.

![Settings dialog — LLM Provider, Utility models, Fallback, Model Parameters, Test Connection, Limits](images/settings-dialog.png)

![Settings dialog — Limits, Behavior, Saved Files, System Prompt, Tool Reranking (top)](images/settings-dialog-2.png)

![Settings dialog — Tool Reranking, User Tools, Skills, Hooks, Editor, MCP Servers](images/settings-dialog-3.png)

![Settings dialog — MCP Servers, Built-in MCP Server, Connect an external agent](images/settings-dialog-4.png)

### LLM Provider Section

Connection settings are stored as named **profiles**, not as one flat set of
fields. A profile is a vendor, an endpoint, a credential, a model and its
sampling parameters, under a name you choose. Define as many as you like —
`ollama-local` and `ollama-remote` can coexist with different URLs, and a
cheap model can sit beside an expensive one.

| Field | Description |
|-------|-------------|
| **Profile** | Dropdown listing your profiles. The one chat runs on is marked `(active)`. Selecting a profile here only opens it for editing — browsing what your profiles hold never re-points chat. |
| **New** / **Rename** / **Delete** | Manage the profile list. The last remaining profile cannot be deleted. |
| **Use this profile for chat** | Makes the profile you are editing the active one. It is checked and disabled while you are already looking at the active profile. |
| **Provider** | The vendor this profile talks to. Changing it loads that vendor's preset Base URL and Model — an explicit "point this profile elsewhere". |
| **API Key** | This profile's key. Can also be `file:/path/to/token` (re-read each call) or `cmd:command` (run command, use stdout). Leave empty for Ollama, or to fall back to a vendor-wide default key (see below). See [Dynamic API Keys](#dynamic-api-keys). |
| **Base URL** | The API endpoint. Auto-filled from the provider preset and freely overridable. Leaving it empty is not usable — every request URL is built from it — so saving asks for confirmation and names the profiles concerned. |
| **Model** | The model name to use. Auto-filled with the provider's recommended default. |
| **Vision** | Whether *this profile's* model can process images natively. Auto-detected by **Test Connection**, or ticked by hand. A **Reset** button appears once you override it, returning to the detected value. See [Vision Routing](#vision-routing). |
| **Compact above** | Compaction threshold for *this profile's* model: older messages are summarised once a conversation on it is estimated above this many tokens. **Use global** (the default) takes the value from Behavior → Limits. Values typed below 4,000 are raised to 4,000. The threshold always comes from the chat profile, even when compaction runs on a utility profile. |
| **Thinking** | This profile's thinking value, sent to the vendor as typed. **Use global** (the default) follows the Behavior page; **Model default** sends no thinking field; the list offers the vendor's usual levels, and any other value can be typed. See [Setting up thinking for a model](#setting-up-thinking-for-a-model). |
| **Reasoning in history** | How the model's earlier reasoning is sent back with the conversation. **Auto** (the default) sends it as a thinking chunk inside the message content for Mistral (the Mistral preset, or any profile whose Base URL contains `api.mistral.ai`) and as a `reasoning_content` field for every other provider. **reasoning_content field** and **Thinking chunk in content** force one form for this profile. Change it only if a vendor rejects one form. See [Reasoning in history](#reasoning-in-history). |

Nothing you edit here reaches `config.json` until you press **Save**. Adding,
renaming, deleting and editing profiles all happen on a working copy, so
**Cancel** discards the lot.

**Switching profiles is lossless.** Each profile keeps its own base URL, key,
model and parameters, so browsing to another profile and back leaves your
edits intact and no profile can overwrite another's settings (issue
[#75](https://github.com/ghbalf/freecad-ai/issues/75)).

**Vendor-wide default keys.** A profile that leaves **API Key** blank falls
back to a per-vendor default read from `provider_keys` in `config.json`, so
one Anthropic key can serve several Anthropic profiles. That map is only ever
hand-written — the dialog edits a profile's own key, and clearing that field
clears it for real.

### Utility models Section

Chat is not the only thing that talks to an LLM. Four background jobs each
pick a profile of their own, or inherit whichever profile is active:

| Utility | What it does |
|---------|--------------|
| **Context compaction** | Summarises older messages when the conversation outgrows the context window. |
| **Skill evaluation** | Scores a skill's output in the [Skill Optimizer](#skill-optimizer). |
| **Tool optimisation** | Rewrites tool descriptions in the optimizer loop. |
| **Tool reranking** | Picks the top-N relevant tools per turn when reranking is set to LLM. See [[Tool Reranking]]. |

Each is a dropdown listing your profiles plus **(same as active profile)**,
which is the default and is stored by omission — `config.json` carries only
real overrides. This is what lets you run chat on a large cloud model and the
throwaway work on a cheap or local one.

Deleting a profile that a utility points at silently returns that utility to
inherit, so no dropdown can be left aimed at something that no longer exists.

### Fallback profiles Section

**Fallback when the chat model can't be reached** is an ordered list of
profiles. When a request fails before its first token, the next profile
in the list is tried; the list is walked **once** per turn, starting at
the chat profile. Pick a profile and press **Add**; **Remove**, **Up**
and **Down** edit the order. An empty list means the feature is off.

- **What counts as a failure.** No connection, DNS failure, timeout,
  HTTP 5xx and HTTP 429 mean "couldn't be reached". HTTP 400/401/403/404
  mean "refused" — usually a wrong key or model name — and are shown as a
  warning before the next profile is tried. A failure after the reply has
  started ends the turn as before.
- **Forward only.** Once a profile has answered, the rest of the turn
  (every tool round) stays on it. A profile that failed is not retried in
  the same turn; the next turn starts at the chat profile again.
- **Capabilities.** A profile without tool calling is skipped in Act
  mode; a profile without vision is skipped when the turn sends images.
  The skip is logged.
- **Rate limits.** Only the last profile that can be tried waits and
  retries on HTTP 429; the others hand over at once.
- **Cost.** A paid profile in this list is used without asking. Putting
  it on the list is the consent.
- **Where to see it.** The Report view logs every attempt
  (`FreeCAD AI: local-qwen failed — connection refused; trying
  claude-work`), the chat shows a short note above the reply, and the
  session log records `fallback_attempts`.
- **Stop** works during the walk. If a request hangs in connect or read,
  the input comes back after 2 s and the stuck request finishes unheard.
- **Known limit.** Compaction still uses the chat profile's threshold. A
  fallback with a smaller context window answers "context too long" with
  a 400, which is treated as refused, and the next profile is tried.

### Model Parameters Section

This section is a freeform parameter table for arbitrary sampling
parameters (temperature, top_p, top_k, etc.) that are sent with each API
request. Parameters belong to **the profile you are editing**, so two
profiles never share them even when they name the same model, and
switching profiles loads that profile's table.

| Button | Description |
|--------|-------------|
| **Add** | Add a new parameter row |
| **Remove** | Remove the selected parameter |
| **Load Defaults** | Reset to the provider's recommended values |

Common parameters: `temperature`, `top_p`, `top_k`, `n`, `presence_penalty`, `frequency_penalty`, `repetition_penalty`.

**Why per-profile parameters?** Different models have different optimal settings. Gemma 4 recommends `temperature=1.0, top_p=0.95, top_k=64`; most other models work well with `temperature=0.3`; Moonshot/Kimi locks `temperature=1`. Tying the table to the profile rather than to a model name means the same model can be tuned two ways in two profiles, and that **Remove** removes a parameter instead of having it reappear from a shared per-model dict.

**Sending no temperature at all:** the plugin always sends a `temperature`, either your row or the default. Set a `temperature` row to `none` (or leave its value empty) to leave the parameter out of the request. Some models refuse every temperature but one: Mistral's reasoning models, such as `mistral-5-0-nano`, answer anything other than `1.0` with an HTTP 400. Either set the row to `1.0` or to `none` (since v0.37.0-alpha, issue [#199](https://github.com/ghbalf/freecad-ai/issues/199)).

Removing *every* row is a distinct case: a profile with no parameters of its own falls back to the provider's recommended defaults, which is what you will see the next time you open Settings.

Providers can ship recommended defaults (e.g., Moonshot ships with `temperature=0.6, top_p=0.95`). Click **Load Defaults** to reset to these values.

> **Upgrading from before profiles:** earlier versions kept a per-model dict
> at `model_params` in `config.json`, shared by every provider. It is left in
> place but is no longer read; on first launch the entry for your current
> model is copied into your profile once.

### Limits Section

| Field | Description | Default |
|-------|-------------|---------|
| **Max Output Tokens** | Default maximum number of tokens the LLM can generate per response. Range: 256--262,144. This controls output length only, not the context window. A profile's `max_tokens` params row overrides it for that profile. | 4096 |
| **Compact above** | Older messages are compacted once the conversation is estimated above this many tokens. Default for profiles that don't set their own on the Provider page. Config key `context_window` (labelled "Context Window" before #103). Range: 4,000--1,000,000. About 16,500 tokens of every request are fixed overhead (tool schemas + system prompt), so keep this well above that and below the model's real context window. | 64,000 (20,000 before #123; existing configs keep their saved value) |
| **Max tool-loop turns (0 = endless)** | Upper bound on how many tool-call iterations the agent may run per user message. `0` disables the bound entirely -- the only brake is then the **Stop** button. Use a small number to cap token spend, `0` to let agentic test loops run until they're done. | 30 |
| **Code execution timeout** | Wall-clock budget (seconds) for running a single generated code block, applied to both the headless sandbox pre-check and the live execution. Raise it for heavy operations on large or detailed models -- e.g. scaling an imported solid via `Shape.transformGeometry`, whose cost grows with the model's face count -- which can otherwise exceed the limit and be cancelled. Range: 5--600. Added in v0.16.1-alpha; default returned to 30 in v0.16.2-alpha once the underlying sandbox hang was fixed (issue [#14](https://github.com/ghbalf/freecad-ai/issues/14)). | 30 |

### Behavior Section

| Field | Description | Default |
|-------|-------------|---------|
| **Use tool calling** | When checked, the assistant uses structured tool calls in Act mode. When unchecked, falls back to generating Python code directly. Uncheck this for models that don't support OpenAI-style function calling. | On |
| **Auto-execute code in Act mode** | When checked, the assistant executes tool calls immediately without asking for confirmation. When unchecked, each tool call shows a confirmation dialog. | Off |
| **Thinking (default for profiles)** | Controls LLM reasoning chains for every profile whose own **Thinking** is left on *Use global*. See the Thinking Mode section below. | Off |
| **Strip thinking from conversation history** | Tristate checkbox that controls whether thinking/reasoning content is removed from previous turns before sending to the API. See Strip Thinking History below. | Auto-detect |
| **Keep model reasoning in conversation history** | Stores each turn's reasoning and re-sends it with that turn. See Keeping Model Reasoning below. | On |
| **Viewport capture** | Automatically attach viewport screenshots to chat messages. `Off` = disabled, `Every Message` = always, `After Changes` = only when tools modify the document. | Off |
| **Capture resolution** | Resolution preset for viewport screenshots: `Low` (400x300), `Medium` (800x600), `High` (1600x1200). | Medium |
| **Optimize prompt for caching (may change replies)** | Rearranges the prompt so providers can serve most of it from their cache, which costs less. **Changes where the model sees your document state, so it may change the assistant's replies.** See [Prompt Caching](#prompt-caching) below before enabling. Added by issue [#47](https://github.com/ghbalf/freecad-ai/issues/47). | Off |
| **Log token usage to the Report view** | Prints one line per reply with the prompt and completion token counts and the share of the prompt that was served from cache. Turn this on first to measure what you pay now. See [Prompt Caching](#prompt-caching). | Off |

### Saved Files Section

How many saved conversations, session logs and recovery backups to keep.
Every box defaults to **keep all** (`0`), so nothing is deleted unless you
set a limit.

| Field | Description | Config field |
|-------|-------------|--------------|
| **Conversations to keep** | Keep only the newest this many saved chats (the ones **Load** lists). | `max_saved_conversations` |
| **Session logs to keep** | Keep only the newest this many logs written by **Save Log**. | `max_session_logs` |
| **Document backups to keep** | Keep only the newest this many recovery snapshots (**FreeCAD AI → Restore from Backup...**). Each document reuses one snapshot file, so these grow slowly. | `max_backups` |
| **Delete files older than** | An age limit in days, shared by all three kinds. | `max_retention_age_days` |

Pruning is lazy: older files go the next time a file of that kind is saved,
not when you press Save here. A file survives only if it passes **both**
limits: it is among the newest N, and it is younger than the age limit.

### System Prompt Section

The static instructions for Act mode with tools are shown in an editable text field. You can customize them — for example, by adding domain-specific rules.

- **Text field** — shows your custom prompt, or the default if you have none.
- **Reset to Default** — regenerates the default prompt from code. Use this if your edits cause problems.

Dynamic sections (document state, available skills, AGENTS.md) are always appended automatically and are not shown in this field.

**How a custom prompt is used in each mode** (since v0.36.0-alpha):

- **Act mode with tools:** your text is sent unchanged.
- **Plan mode, and Act mode without tools:** your `## Mode: …` section is replaced by the one for the current mode, and the API reference, code conventions and response format are added if their headings are missing. Sections you removed therefore come back here, and a short prompt gets about 10,000 characters longer.
- **Your own rules** should go before the Act section or under another `##` heading. Rules inside the Act section don't apply in the other modes.
- A `## Mode: Plan` section you wrote yourself is kept in Plan mode, but is also sent in Act mode with tools.

Up to v0.35.0-alpha, a custom prompt replaced the instructions of every mode, so Plan mode was told to call tools it doesn't have.

**Note:** The system prompt override is stored in `config.json` as `system_prompt_override`. An empty value means "use the default."

### MCP Servers Section

This one section covers both directions: the servers FreeCAD AI *connects to*,
and the server it *runs*. See [[MCP Integration]] for the protocol detail.

**Servers you connect to** — the list at the top:

- **Add...** -- opens a dialog to add a new MCP server (name, command, args, deferred, enabled), or a URL for an HTTP/SSE server.
- **Edit...** -- change the selected entry.
- **Remove** -- removes the selected server from the list.

Each server in the list shows its status tags (e.g., `(deferred)`, `(disabled)`).

**The server FreeCAD AI runs** — the fields below the list. All four are read
when the server starts, so changing them does not reconfigure a server that is
already running; stop and restart it from the toolbar toggle.

| Field | Description | Default |
|-------|-------------|---------|
| **Server host** | Address to bind. Deliberately unrestricted, non-loopback addresses included — the field warns about the exposure rather than pretending a restricted input made it safe. `MCP_HOST` overrides. | `127.0.0.1` |
| **Server port** | Port to listen on. `MCP_PORT` overrides. | `3000` |
| **Allowed Host headers** | Comma-separated `Host` headers the server answers to, **in addition to** the loopback names and the Server host, which are always accepted (up to v0.36.0-alpha the list replaced them). List the addresses and names of this FreeCAD machine as agents on other machines dial it, not the agents' own addresses; with Server host `0.0.0.0` this list is required. A red line under the field names entries that can never match, and a refused request logs its `Host` in the Report view. `*` is **rejected**, not honoured. `MCP_ALLOWED_HOSTS` overrides. | empty |
| **Bearer token** | When set, every request must carry `Authorization: Bearer <token>`; a missing or wrong token gets `401` with a `WWW-Authenticate: Bearer` challenge (`403` means the `Host` or `Origin` header was rejected, which no token fixes). Empty leaves the server unauthenticated, as it was before this field existed. Must be ASCII — a non-ASCII token stops the server from starting. **Generate** fills in a fresh random token, **Clear** empties it. `MCP_AUTH_TOKEN` overrides. | empty |

**`MCP_HOST`, `MCP_PORT`, `MCP_ALLOWED_HOSTS` and `MCP_AUTH_TOKEN` win over
these fields: when one is set (and not empty) in the environment FreeCAD
starts from, the server uses it and ignores the field. The dialog does not
show this. It keeps displaying the field values, and the Connect an external
agent box builds its URL and commands from them.**

> **The MCP server is unauthenticated by default.** Anything that can reach
> the address it is bound to can run FreeCAD tools, including arbitrary
> Python. On the `127.0.0.1` default that means any process on your machine.
> Set a bearer token before binding anywhere else.

Clients pass the token as a header — for example:

```bash
claude mcp add --transport http freecad http://127.0.0.1:3000/mcp \
  -H "Authorization: Bearer <token>"
```

**Allowed Host headers** was added in v0.23.0-alpha (issue
[#60](https://github.com/ghbalf/freecad-ai/issues/60)); the **bearer
token** in v0.24.0-alpha (issue
[#59](https://github.com/ghbalf/freecad-ai/issues/59)).

### Editor Section

Controls which editor opens when you click **Edit...** or **New...** on a hook or user-tool file.

- **Use external editor** -- when checked, files open via the OS file association (xdg-open / Launch Services) so the Settings dialog can stay open. When unchecked (default), files open in FreeCAD's docked Python editor — which requires closing the Settings dialog first since the editor is an MDI sub-window of the FreeCAD main window and can't be reached while a modal dialog is up.

The setting is read **live** from the checkbox at the moment you click Edit/New, so toggling it applies to the current action even if you later cancel the dialog (no Save required for this toggle to take effect for the current edit).

When the FreeCAD-editor path is taken, clicking Edit/New first prompts:

- **Save** -- persists pending Settings changes, closes the dialog, opens the file in the docked editor.
- **Discard** -- discards pending Settings changes, closes the dialog, opens the file.
- **Cancel** -- keeps the dialog open, no file is opened (and for **New**, no file is created — the prompt fires *before* the template is written, so cancelling leaves no debris).

When the external-editor path is taken, no prompt fires — the Settings dialog stays open, the new file shows up in the list immediately, and the file opens in your OS-default `.py` handler.

### User Tools Section

Register your own Python functions as LLM-callable tools. Files in `<FreeCADAI dir>/tools/` are automatically discovered and validated.

- **Tool list** -- shows all discovered tool files with status indicators:
  - `✓` valid (green) -- tool loaded successfully
  - `⚠` warning (yellow) -- loaded with warnings (e.g., missing docstring)
  - `✗` error (red) -- validation failed (e.g., syntax error, no typed functions)
- **New...** -- prompts for a function name, writes a starter template (typed example function with a docstring — passes validation cleanly out of the box), and opens it in the configured editor. The function name is used for both the filename and the function inside it; it must be a valid Python identifier.
- **Add...** -- opens a file picker to copy an existing `.py` or `.FCMacro` file into the tools directory.
- **Edit...** -- opens the selected tool file in the configured editor (FreeCAD's docked Python editor, or your OS-default editor — see [Editor Section](#editor-section)).
- **Remove** -- deletes the selected file from the tools directory.
- **Reload** -- re-scans and re-validates all tool files.
- **Also scan FreeCAD macro directory** -- when checked, also scans `~/.config/FreeCAD/Macro/` for compatible tool functions.

See [[Creating Custom Tools]] for the function convention and examples.

### Skills Section

Shows all installed skills (built-in, user-created and from extra folders) with status indicators:

- `✓` **built-in** -- using the repo's version (or user copy matches built-in)
- `⚠` **modified** -- user copy in `<FreeCADAI dir>/skills/` differs from the built-in version. This can happen when the workbench is updated but the user copy is stale.
- `☆` **user** -- user-created skill with no built-in equivalent
- `↗` **external** -- skill from an extra skill folder (see below)

- **Reset to Built-in** -- deletes the copy in your skills folder (`<FreeCADAI dir>/skills/`) for a skill that also has a built-in version. If the same skill name also exists in an extra skill folder, that external copy takes over, not the built-in one. Only available for skills that have both a user copy and a built-in version.
- **Refresh** -- re-scans the built-in, extra and user skill directories and updates the list.
- **Extra skill folders** -- one path per line (or **Browse...**) for skills installed for other agents, e.g. `~/.claude/skills`. Empty by default. Precedence: built-in < extra folders < user skills folder. Only add folders you trust: their Python scripts run inside FreeCAD. See [[Skills-Reference]].

### Test Connection

Click **Test Connection** to verify your provider settings. The workbench sends a small test request to the configured endpoint and displays the result:

- **Green text** -- connection successful, shows a snippet of the response.
- **Red text** -- connection failed, shows the error message.

After a successful connection test, a **capability probe** runs automatically:

- **Ollama**: capabilities are read directly from `/api/show` (authoritative), reporting `vision`, `tools`, and `thinking` support.
- **All other providers**: a small image containing a random 3-digit number is sent to the LLM. If the LLM reads the number correctly, vision is marked as supported. Tool/thinking support comes from the provider's static capability flag.

Results appear below the connection status:

- **"Vision: supported"** / **"Vision: not supported"** -- whether the model can process images natively. If unsupported and an MCP server provides a `describe_image` tool, images will be auto-described via that tool instead.
- **"Capabilities: tools: yes, thinking: no"** (Ollama only) -- shows whether the specific model supports OpenAI-style tool calling and reasoning chains. The `enable_tools` setting is gated on this — Ollama models that lack tool support (e.g., embedding or reranker models accidentally selected as the main model) will not have tool schemas sent to them.

Detection results belong to **the profile that was probed** — Test Connection tests whichever profile is open in the dialog, which need not be the active one — and are stored under `profiles.<label>` in `config.json` as `vision_detected`, `tools_detected` and `thinking_detected`. Like every other profile field they reach disk when you press **Save**, not the moment the probe returns.

You only need to re-test a profile when you change its provider or model: editing either clears that profile's detection automatically, and leaves every other profile's alone.

The test uses whatever values are currently in the dialog — you do not need to save first — and writes nothing into the live configuration: testing a profile that is not the active one cannot leak its endpoint, key or model into the active profile, and **Cancel** afterwards leaves everything as it was (issue [#76](https://github.com/ghbalf/freecad-ai/issues/76), fixed in v0.26.0-alpha). Max output tokens come from the saved settings, except that a valid `max_tokens` row in the profile's Model Parameters table is used as the cap, as it is in chat. Thinking is the profile's own value as currently shown, or the saved global one when the profile uses the global, so a level the model refuses fails here with the vendor's message rather than mid-chat.

After verifying, click **Save** to persist settings or **Cancel** to discard changes.

---

## FreeCAD Preferences Page

Starting in v0.12.0-alpha, FreeCAD AI also registers a native preferences page at **Edit → Preferences → FreeCAD AI**, following the convention used by every workbench listed in the FreeCAD Addon Manager. This is in addition to (not a replacement for) the AI Settings dialog described above.

### What each page exposes

Since issue #101, Preferences is no longer a subset of the Settings dialog —
it is the same four pages, built from the same widgets, just opened one at a
time in FreeCAD's own multi-page Preferences window instead of stacked in
one scrolling dialog:

- **Provider** — profiles (**New** / **Rename** / **Delete** / **Use this
  profile for chat**), **Provider**, **API Key**, **Base URL**, **Model** and
  **Vision** and **Thinking** for whichever profile you have open, the four utility-model
  dropdowns, the Model Parameters table, and **Test Connection**.
- **Behavior** — the *Limits* group (**Max Output Tokens**, **Compact
  above**, **Max tool-loop turns**, **Code execution timeout**), the
  Behavior checkboxes, **Thinking**, viewport capture, the *Saved Files*
  limits, and **System Prompt**.
- **Tools** — Tool Reranking (with **Test Reranker**), User Tools, Skills,
  Hooks, and the Editor checkbox.
- **MCP** — MCP Servers, the Built-in MCP Server group, and Connect an external agent.

*Default Mode* is gone from Preferences, where it used to live on its own
(the Settings dialog never had it): the chat panel's Plan/Act dropdown is
the only control now, so a value left behind in Preferences could no longer
quietly disagree with it.

> **Saving is still precise.** FreeCAD calls every registered page's save
> method on every OK or Apply, whether you opened that page or not — that is
> how four pages, visited one at a time, still add up to one save. Each page
> writes only the fields it actually changed: an OK on the Tools page never
> touches your Provider profile, and an unedited Model Parameters preview (a
> provider default, or the global temperature, shown for a profile with none
> of its own) is never written back as an override. If a profile's Base URL
> still holds a placeholder like `{ACCOUNT_ID}`, the Provider page saves
> anyway and then warns; it cannot veto FreeCAD's own OK.

### How the two UIs stay in sync

They share the same four page classes — not a bridge, the same widget code
editing the same `config.json`. A save from either place notifies the chat
panel directly, so an update made in Preferences shows up in chat
immediately, the same as a Settings-dialog save always did.

**FreeCAD's parameter store no longer holds FreeCAD AI settings.** Through
v0.30.0-alpha, 8 basic fields were mirrored into
`BaseApp/Preferences/Mod/FreeCADAI` so the `Gui::Pref*` widgets on this page
had something to read. On first start after upgrading, any values still
sitting in that parameter group are applied to `config.json` once; the group
— API key included — is then removed and `user.cfg` is saved immediately, so
the key leaves disk right away. If `config.json` exists but can't be parsed
at that moment, the migration is skipped and retried on a later start rather
than overwriting a broken file. Scripts reading
`ParamGet(".../Mod/FreeCADAI")` stop seeing values after that.

### Why two UIs?

Now that both show everything, the split is purely about discoverability.
The Addon Manager convention has users look for an Edit → Preferences entry
first; the gear-icon dialog stays for anyone already in the chat panel who
would rather not leave it. Nothing in either one is exclusive to it anymore.

---

## Provider Setup

Each walkthrough below configures **the profile currently selected** in the
Settings dialog. To keep more than one connection around, click **New**, name
it, and configure it the same way — profiles are independent, so a second
Ollama profile pointing at a remote box does not disturb the local one.

### Provider Comparison

| Provider | API Key Required | Default Model | Tool Calling | Notes |
|----------|-----------------|---------------|:---:|-------|
| Ollama | No | `llama3` | Yes | Local, free, no data leaves your machine |
| Anthropic | Yes | `claude-sonnet-4-6` | Yes | Best tool calling quality. Native API format. |
| OpenAI | Yes | `gpt-4o` | Yes | Wide model selection |
| Gemini | Yes | `gemini-2.0-flash` | Yes | Google AI, generous free tier |
| OpenRouter | Yes | `anthropic/claude-sonnet-4-6` | Yes | Multi-provider gateway, pay-per-token |
| Cloudflare Workers AI | Yes | `@cf/moonshotai/kimi-k2.7-code` | Yes | Per-account endpoint. You must fill in your account ID -- see below. |
| Moonshot | Yes | `kimi-k2.5` | Yes | Kimi models. Default params pre-configured. |
| DeepSeek | Yes | `deepseek-chat` | Yes | DeepSeek-V3 |
| Qwen | Yes | `qwen-plus` | Yes | Alibaba DashScope (international endpoint) |
| Groq | Yes | `llama-3.3-70b-versatile` | Yes | Ultra-fast inference |
| Mistral | Yes | `mistral-large-latest` | Yes | Parallel tool calling |
| Together | Yes | `meta-llama/Llama-3.3-70B-Instruct-Turbo` | Yes | Open model hosting |
| Fireworks | Yes | `accounts/fireworks/models/llama-v3p3-70b-instruct` | Yes | Fast inference |
| xAI | Yes | `grok-3` | Yes | Grok models |
| Cohere | Yes | `command-a-03-2025` | Yes | OpenAI-compatible endpoint |
| SambaNova | Yes | `Meta-Llama-3.3-70B-Instruct` | Yes | Fast inference |
| MiniMax | Yes | `MiniMax-M1` | Yes | MiniMax models |
| Llama | Yes | `Llama-4-Maverick-17B-128E-Instruct` | Yes | Meta's official Llama API |
| GitHub | Yes (PAT) | `gpt-4o` | Yes | GitHub Models marketplace. Ships a recommended **keyword reranker default** — see below. |
| HuggingFace | Yes (`hf_...`) | `Qwen/Qwen2.5-72B-Instruct` | Yes | Serverless inference API |
| Zhipu | Yes | `glm-5` | Yes | GLM models (international endpoint at z.ai) |
| Perplexity | Yes | `perplexity/kimi-k3` | Yes | Orchestrator API at `api.perplexity.ai/router/v1`. Contributed; not yet tested inside FreeCAD AI. |
| Requesty | Yes | `anthropic/claude-sonnet-4-6` | Yes | Multi-provider gateway at `router.requesty.ai/v1`; EU endpoint `router.eu.requesty.ai/v1`. Contributed. |
| DemonRoute | Yes | `huihui-ai/Huihui-Qwen3.5-27B-abliterated` | Yes | Prepaid open-weight gateway at `api.demonroute.com/v1`. Prompts go to third-party upstream hosts; see [its privacy page](https://demonroute.com/privacy). |
| Runcrate | Yes (`rc_live_...`) | `deepseek-ai/DeepSeek-V4.1-Flash` | Yes | Prepaid open-weight models at `api.runcrate.ai/v1`. Prompts go to third-party model providers; see [its privacy policy](https://www.runcrate.ai/privacy). Contributed. |
| Custom | Varies | (none) | No* | Any OpenAI-compatible endpoint |

\* Custom providers have tool calling disabled by default. The assistant will fall back to code generation.

**Provider-specific defaults:**
- **Moonshot (Kimi-K2.5)**: Ships with recommended defaults (`temperature=0.6, top_p=0.95, n=1`). These are loaded when selecting Moonshot and can be edited in the Model Parameters table.
- **GitHub Models**: Ships with a recommended **keyword reranker default** (`method=keyword, top_n=8`). Applied on provider switch only when the [[Tool Reranking]] UI is still at its factory defaults (off + top_n=15) — an explicit user choice (including "off") is never overwritten. The reason: GitHub Models enforces a small per-request input cap independent of the underlying model's native context window. With ~50 built-in tool schemas attached, a fresh Act-mode turn overshoots that cap before the user types anything; the keyword reranker trims the tool list down to a safe size. See [[Tool Reranking]] for tuning. Added in v0.14.1-alpha (issue [#10](https://github.com/ghbalf/freecad-ai/issues/10)).

### Ollama (Local)

No API key needed. Install Ollama and pull a model (see [[Installation#Ollama Setup (Local Models)]]).

1. Set **Provider** to **Ollama**.
2. Leave **API Key** empty.
3. **Base URL**: `http://localhost:11434/v1` (default) — or `http://<host>:11434/v1` for a remote Ollama.
4. **Model**: enter the model name you pulled, e.g., `qwen3`, `llama3`, `qwen2.5-coder`.
5. Click **Test Connection**, then **Save**.

> **Important: always use the `/v1` path, not `/api/`.**
> Ollama exposes **two** HTTP interfaces on the same port:
> - **`/v1/*`** — OpenAI-compatible endpoints (`/v1/chat/completions`). This is what FreeCAD AI uses.
> - **`/api/*`** — Ollama's native endpoints (`/api/chat`, `/api/generate`). FreeCAD AI does **not** use this.
>
> A Base URL ending in `/api/` will return HTTP 404 because the workbench will try to POST to `/api/chat/completions`, which doesn't exist. Always end the Base URL with `/v1`.

**Recommended models for FreeCAD AI:**
- `qwen3` -- good tool calling, 8B parameters, runs on most hardware
- `qwen2.5-coder` -- strong at code generation, 7B parameters
- `llama3` -- fast general-purpose model, 8B parameters

### Anthropic

1. Go to [console.anthropic.com](https://console.anthropic.com/) and create an account.
2. Navigate to **API Keys** and create a new key.
3. In FreeCAD AI settings:
   - **Provider**: Anthropic
   - **API Key**: paste your key (starts with `sk-ant-`)
   - **Base URL**: `https://api.anthropic.com` (default)
   - **Model**: `claude-sonnet-4-6` (default, recommended)
4. Click **Test Connection**, then **Save**.

Anthropic uses its own native API format (not OpenAI-compatible). The workbench handles this automatically.

**Available models:** `claude-sonnet-4-6`, `claude-opus-4-8`, `claude-haiku-4-5-20251001`

### OpenAI

1. Go to [platform.openai.com](https://platform.openai.com/) and create an account.
2. Navigate to **API Keys** and create a new key.
3. In FreeCAD AI settings:
   - **Provider**: OpenAI
   - **API Key**: paste your key (starts with `sk-`)
   - **Base URL**: `https://api.openai.com/v1` (default)
   - **Model**: `gpt-4o` (default, recommended)
4. Click **Test Connection**, then **Save**.

**Available models:** `gpt-4o`, `gpt-4o-mini`, `gpt-4-turbo`, `o1`, `o1-mini`

### Gemini (Google AI)

1. Go to [aistudio.google.dev](https://aistudio.google.dev/) and sign in with your Google account.
2. Click **Get API Key** and create a new key.
3. In FreeCAD AI settings:
   - **Provider**: Gemini
   - **API Key**: paste your key
   - **Base URL**: `https://generativelanguage.googleapis.com/v1beta/openai` (default)
   - **Model**: `gemini-2.0-flash` (default, recommended)
4. Click **Test Connection**, then **Save**.

Gemini uses an OpenAI-compatible endpoint provided by Google, so no special handling is needed.

**Available models:** `gemini-2.0-flash`, `gemini-2.0-flash-lite`, `gemini-1.5-pro`

### OpenRouter

[OpenRouter](https://openrouter.ai/) is a gateway that routes requests to many providers (Anthropic, OpenAI, Google, Meta, Mistral, and more). You get a single API key and pay per token.

1. Go to [openrouter.ai](https://openrouter.ai/) and create an account.
2. Navigate to **Keys** and create a new key.
3. In FreeCAD AI settings:
   - **Provider**: OpenRouter
   - **API Key**: paste your key
   - **Base URL**: `https://openrouter.ai/api/v1` (default)
   - **Model**: `anthropic/claude-sonnet-4-6` (default) or any model from the OpenRouter catalog
4. Click **Test Connection**, then **Save**.

Model names on OpenRouter use the `provider/model` format. Browse the [model list](https://openrouter.ai/models) to find alternatives.

### Cloudflare Workers AI

[Workers AI](https://developers.cloudflare.com/workers-ai/) runs open models on Cloudflare's edge network. Unlike every other provider here, **its endpoint is per-account**, so the Base URL that ships with the preset is incomplete until you fill in your own account ID.

1. Go to the [Cloudflare dashboard](https://dash.cloudflare.com/) and create an account if you do not have one.
2. Copy your **Account ID** -- it is in the URL of your dashboard (`dash.cloudflare.com/<account-id>`) and on the right-hand sidebar of the Workers & Pages overview.
3. Create an API token with the **Workers AI** permission under **My Profile -> API Tokens**.
4. In FreeCAD AI settings:
   - **Provider**: Cloudflare Workers AI
   - **API Key**: paste your Workers AI token
   - **Base URL**: `https://api.cloudflare.com/client/v4/accounts/{ACCOUNT_ID}/ai/v1` -- **replace `{ACCOUNT_ID}` with the account ID from step 2**, braces included
   - **Model**: `@cf/moonshotai/kimi-k2.7-code` (default) or any model from the [Workers AI catalog](https://developers.cloudflare.com/workers-ai/models/)
5. Click **Test Connection**, then **Save**.

If you leave `{ACCOUNT_ID}` in place, the dialog warns you when you press OK and names the profile. Saving anyway is allowed, but requests from that profile fail with a `404` rather than a useful message, because the literal braces are sent as part of the request path.

Model names on Workers AI are prefixed with `@cf/`. Not every model in the catalog supports tool calling; the default is one that does, which matters because Act mode needs it.

### Custom (Any OpenAI-Compatible Endpoint)

Use this for self-hosted models (vLLM, text-generation-inference, LM Studio, etc.) or any hosted service that implements the OpenAI `/chat/completions` API, including providers that have no preset of their own (see [Providers without a preset](#providers-without-a-preset)).

1. Set **Provider** to **Custom**.
2. Enter the **Base URL** of your endpoint (e.g., `http://localhost:8000/v1`).
3. Enter an **API Key** if your endpoint requires one, or leave it empty.
4. Enter the **Model** name your endpoint expects.
5. Click **Test Connection**, then **Save**.

Tool calling is on for custom providers (since v0.19.0-alpha, issue [#38](https://github.com/ghbalf/freecad-ai/issues/38)); most OpenAI-compatible servers support it. If your endpoint has none, set `"tools_detected": false` in the profile in `config.json`, and the assistant falls back to writing Python code instead of calling tools.

> **On v0.14.2-alpha and earlier**, the Custom provider's selector reverted to Anthropic on FreeCAD restart while the URL/Model fields kept their custom values, and switching the dropdown back to Custom then wiped those fields. Fixed in **v0.14.3-alpha** — see [FAQ entry](FAQ#custom-llm-provider-reverts-to-anthropic-after-freecad-restart) and [issue #12](https://github.com/ghbalf/freecad-ai/issues/12).

### Providers without a preset

The provider list is not a list of every service that works. Any provider with an OpenAI-compatible API works through **Custom**: take the base URL (usually ending in `/v1`), an API key and a model name from the provider's own documentation, enter them as above, and click **Test Connection**. Everything else (tools, Model Parameters, thinking, fallback profiles) works the same as with a preset.

**Why some providers have a preset and others don't.** A preset puts a provider into everyone's dropdown, so it reads as a soft recommendation, and users send their designs and prompts there. Before adding one we ask for:

- public API documentation, and a public privacy policy and terms of service;
- a named operator: the company or person behind the service, and where it is based;
- how prompts and outputs are handled: whether they are logged, kept or used for training, and which sub-processors (upstream model providers, hosting) receive them;
- no referral code, revenue share, credits or other payment to this project in return for the preset;
- if someone proposes their own employer's service, a disclosure that they work there.

Providers that answer these openly get a preset. Proposals that went unanswered, or where the operator or the sub-processors stay unnamed, were closed; that is not a judgment on the service itself, only on what a preset implies. The individual proposals and their discussions are public: see the [closed preset pull requests](https://github.com/ghbalf/freecad-ai/pulls?q=is%3Apr+is%3Aclosed+is%3Aunmerged+preset). If you choose such a provider anyway, use **Custom** and read its privacy policy first.

Want a preset for a provider? Open a pull request (see [CONTRIBUTING.md](https://github.com/ghbalf/freecad-ai/blob/master/CONTRIBUTING.md#new-providers)) and answer the points above in its description.

---

## Config File Reference

Settings are stored at:

```
<FreeCADAI dir>/config.json
```

This file is created automatically on first launch. You can edit it by hand, but using the settings dialog is recommended.

### Configuration paths

`<FreeCADAI dir>` is resolved on workbench load using the order below (highest precedence first):

1. **`$FREECAD_AI_CONFIG_DIR`** environment variable, if set. Used verbatim. Useful for isolated profiles, sync-friendly locations (Syncthing, Dropbox), or pinning a fixed path during migration testing.
2. **`<FreeCAD user config dir>/FreeCADAI/`** when the workbench runs inside FreeCAD. On FreeCAD 1.1+ Linux this is `~/.config/FreeCAD/v1-1/FreeCADAI/` — version-scoped under XDG_CONFIG_HOME, top-level alongside FreeCAD's own `FreeCAD.conf` / `user.cfg` / `system.cfg`. The path is obtained via `FreeCAD.getUserConfigDir()` when available, otherwise derived from `FreeCAD.Version()` plus `$XDG_CONFIG_HOME` (default `~/.config`):
   - **Linux**: `~/.config/FreeCAD/v1-1/FreeCADAI/`
   - **macOS** *(untested by maintainer)*: `~/Library/Preferences/FreeCAD/v1-1/FreeCADAI/`
   - **Windows** *(untested)*: `%APPDATA%\FreeCAD\v1-1\FreeCADAI\`
   On FreeCAD <1.1 the result is the unversioned `~/.config/FreeCAD/FreeCADAI/` (or platform equivalent).
3. **`~/.config/FreeCAD/FreeCADAI/`** legacy fallback when FreeCAD is not importable — pytest, console scripts, plain Python REPL.

> **Why under `.config/FreeCAD/v1-1/`?** FreeCAD 1.1 introduced version-scoped user dirs so different FreeCAD installs don't share settings. The workbench's data is config-shaped (settings, secrets, conversation logs) so it belongs under `XDG_CONFIG_HOME` (default `~/.config/`), not `XDG_DATA_HOME` (`~/.local/share/`, where `Mod/` and `Macro/` live). v0.13.0-alpha aligns with that XDG split. Earlier workbench versions hardcoded `~/.config/FreeCAD/FreeCADAI/` (right XDG namespace, but unversioned), leaving users on FreeCAD 1.1+ with two side-by-side `FreeCADAI/` trees: the live unversioned one, plus a stale snapshot inside `~/.config/FreeCAD/v1-1/` that FreeCAD's own version-bump migration created. See issue [#9](https://github.com/ghbalf/freecad-ai/issues/9).

### One-shot migration on first launch of v0.13.0-alpha+

Existing v0.12.x and earlier installs are auto-migrated on first import of `freecad_ai.config` under v0.13.0-alpha+. Migration is **rename-then-move with a two-stage candidate search and an automatic sweep**.

#### The five steps

| # | Action |
|---|---|
| 1 | If `<target>/.freecad_ai_active_marker` already exists, skip migration entirely (marker is the "done" signal) and jump to step 5 (sweep). |
| 2 | If `<target>` already exists *without* a marker (e.g. FreeCAD 1.1's own first-launch migration created a stale `FreeCADAI/` snapshot at `~/.config/FreeCAD/v1-1/FreeCADAI/`), rename it to `<target>.pre-v0.13-snapshot/` — frees the name without overwriting. |
| 3 | Pick the first **historical candidate** that has user content as migration source. Order: (a) `<FreeCAD user data dir>/FreeCADAI/` — the v0.13.0-alpha pre-release wrote here briefly under XDG_DATA_HOME, only relevant on the maintainer's machine; (b) `~/.config/FreeCAD/FreeCADAI/` — every released build before v0.13.0-alpha. |
| 4 | **Move** the chosen source to `<target>` (`shutil.move` — atomic same-filesystem rename when possible; copy-then-remove fallback for cross-device moves). The source ceases to exist; no copy is left behind. If no candidate has content, create an empty `<target>` (fresh install). |
| 5 | **Sweep**: rename any *remaining* historical candidates that still have content to `<candidate>.duplicate-cleanup/` (timestamped if collision). Catches duplicates left by an aborted/copy-based prior migration. Sweep runs on every launch, not just first migration. |
| 6 | Drop the marker file `<target>/.freecad_ai_active_marker`. |

#### Properties

- **Idempotent** — once the marker exists, subsequent runs skip migration. Removing the marker forces a re-migration. The sweep still runs every launch (cheap if no candidates exist).
- **Best-effort** — if any step raises (permissions, full disk, exotic filesystem) the workbench logs the error to stderr and falls back to a candidate path that still exists, so the workbench still loads. Better degraded than dead.
- **Collision-safe** — pre-existing `FreeCADAI.pre-v0.13-snapshot/` or `FreeCADAI.duplicate-cleanup/` from a previously-aborted migration is preserved by appending a Unix timestamp to the new backup name.

#### What to do with the backup directories

After migration, two kinds of backup may exist:

- **`<target>.pre-v0.13-snapshot/`** (in `<FreeCAD user config dir>/`) — the stale `FreeCADAI/` snapshot FreeCAD's own migration created at the new target path. Pre-existed; never the source of truth.
- **`<candidate>.duplicate-cleanup/`** (typically next to `~/.config/FreeCAD/`) — historical candidate paths that still had content after the chosen source was moved. From a partially-completed prior migration; data already lives at the active location.

Both are untouched by the workbench going forward — safe to delete after verifying the new active location works:

```bash
# Linux. Adjust paths if you're on a different platform.
ls -la ~/.config/FreeCAD/v1-1/FreeCADAI/    # active config dir (FreeCAD 1.1+)
ls -la ~/.config/FreeCAD/v1-1/FreeCADAI.pre-v0.13-snapshot/    # FreeCAD's stale snapshot
ls -la ~/.config/FreeCAD/FreeCADAI.duplicate-cleanup/    # legacy duplicate

rm -rf ~/.config/FreeCAD/v1-1/FreeCADAI.pre-v0.13-snapshot/
rm -rf ~/.config/FreeCAD/FreeCADAI.duplicate-cleanup/
```

Use the workbench for at least one session before deleting — that confirms the new location is working.

### Forcing a custom location

```bash
FREECAD_AI_CONFIG_DIR=~/work/freecad-ai-profile-1 freecad
```

The path is created if it doesn't exist. No migration runs in this mode — you start with an empty profile (or whatever's already in that directory).



### Full Schema

```json
{
  "profiles": {
    "claude-work": {
      "name": "anthropic",
      "api_key": "sk-ant-...",
      "base_url": "https://api.anthropic.com",
      "model": "claude-sonnet-4-6",
      "params": {"temperature": 1, "max_tokens": 8192}
    },
    "ollama-local": {
      "name": "ollama",
      "api_key": "",
      "base_url": "http://localhost:11434/v1",
      "model": "qwen3-coder-next",
      "params": {"temperature": 0.6, "top_p": 0.95},
      "context_window": null,
      "thinking": null,
      "reasoning_history": null,
      "vision_detected": false,
      "vision_override": null,
      "tools_detected": true,
      "thinking_detected": false
    }
  },
  "active_profile": "claude-work",
  "utility_profiles": {"rerank": "ollama-local"},
  "provider_keys": {},
  "mode": "plan",
  "max_tokens": 4096,
  "context_window": 64000,
  "auto_execute": false,
  "max_retries": 3,
  "enable_tools": true,
  "thinking": "off",
  "strip_thinking_history": null,
  "viewport_capture": "off",
  "viewport_resolution": "medium",
  "mcp_servers": [],
  "mcp_server_host": "127.0.0.1",
  "mcp_server_port": 3000,
  "mcp_server_allowed_hosts": [],
  "mcp_server_auth_token": "",
  "mcp_server_autostart": false,
  "mcp_server_tools_ttl_ms": 300000,
  "mcp_server_tools_cache_scope": "private",
  "user_tools_disabled": [],
  "scan_freecad_macros": false,
  "hooks_disabled": [],
  "use_external_editor": false,
  "max_saved_conversations": 0,
  "max_session_logs": 0,
  "max_retention_age_days": 0,
  "max_backups": 0,
  "system_prompt_override": "",
  "merge_agents_md": false,
  "optimize_prompt_caching": false,
  "log_token_usage": false,
  "vision_detected": null,
  "vision_override": null,
  "tools_detected": null,
  "thinking_detected": null,
  "chat_dock_geometry": null,
  "chat_dock_mw_state": null,
  "settings_dialog_size": []
}
```

The `max_tokens` row in `claude-work`'s `params` is that profile's output cap:
it overrides the top-level `max_tokens` whenever `claude-work` runs a job,
though never a job's own fixed cap (the reranker keeps 1024). Before #103 the
row was silently dropped. `"context_window": null` on `ollama-local` means it
compacts at the top-level `context_window`.

### Field Reference

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `profiles` | object | one default | Named connections, keyed by the profile label you chose. Each value is a profile object (below). |
| `profiles.<label>.name` | string | `"anthropic"` | Vendor identifier. One of: `anthropic`, `openai`, `ollama`, `gemini`, `openrouter`, `moonshot`, `deepseek`, `qwen`, `groq`, `mistral`, `together`, `fireworks`, `xai`, `cohere`, `sambanova`, `minimax`, `llama`, `github`, `huggingface`, `zhipu`, `custom`. |
| `profiles.<label>.api_key` | string | `""` | API key for this profile. Supports `file:` and `cmd:` prefixes for dynamic tokens (see [Dynamic API Keys](#dynamic-api-keys)). Leave empty for Ollama, or to fall back to `provider_keys`. |
| `profiles.<label>.base_url` | string | `"https://api.anthropic.com"` | API endpoint URL. Auto-filled from provider presets. Every request URL is built from it, so an empty value cannot work. |
| `profiles.<label>.model` | string | `"claude-sonnet-4-6"` | Model name to use for completions. |
| `profiles.<label>.params` | object | `{}` | Parameters sent with each request for this profile (e.g. `{"temperature": 1.0, "top_p": 0.95}`). Empty means the provider's recommended defaults. A `max_tokens` entry is not sent as-is: it becomes this profile's output cap, overriding the top-level `max_tokens`. A value that is not a positive integer is ignored with a warning in the Report view. |
| `profiles.<label>.vision_detected` | boolean or null | `null` | Result of this profile's vision probe. `null` = not tested. Set by Test Connection, cleared when the profile's provider or model changes. |
| `profiles.<label>.vision_override` | boolean or null | `null` | Manual override for this profile, set by the **Vision** checkbox. Takes precedence over `vision_detected`, and survives a provider or model change. |
| `profiles.<label>.tools_detected` | boolean or null | `null` | Result of this profile's tool-calling probe (Ollama `/api/show` only). When set, it overrides the provider's static capability flag for `supports_tools`. |
| `profiles.<label>.thinking_detected` | boolean or null | `null` | Result of this profile's thinking probe (Ollama only). Informational; thinking mode is configured by the `thinking` field. |
| `profiles.<label>.context_window` | integer or null | `null` | Compaction threshold for this profile; `null` = the global `context_window`. Client-side only, never sent to the provider. Read from the active (chat) profile only. |
| `profiles.<label>.thinking` | string or null | `null` | This profile's thinking value, sent verbatim. `null` = use the global `thinking`. `"default"` = send no thinking field. `"off"`/`"on"`/`"extended"` mean what they mean globally. Surrounding whitespace is stripped; a non-string is ignored with a warning. |
| `profiles.<label>.reasoning_history` | string or null | `null` | How reasoning goes back in the history (**Reasoning in history** in the UI). `null` = auto: `"content"` for Mistral, `"field"` for everyone else. `"field"` = a top-level `reasoning_content` on the assistant message. `"content"` = a `{"type": "thinking", ...}` chunk at the start of the message content. Any other value is ignored with a warning. |
| `active_profile` | string | first profile | Label of the profile chat uses. A label that names no profile falls back to the first one rather than raising. |
| `utility_profiles` | object | `{}` | Maps a utility to a profile label. Keys: `compaction`, `skill_eval`, `tool_optimize`, `rerank`. A missing key means "inherit the active profile", so only real overrides are stored. |
| `provider_keys` | object | `{}` | Vendor-wide default API keys, keyed by vendor name, used when a profile's own `api_key` is empty. Hand-written only — nothing in the GUI writes here. |
| `provider` | object | mirror | **Legacy, write-only.** Still written on save so that downgrading to a pre-profiles version restores your connection instead of a blank dialog. It is ignored on load whenever `profiles` is present, so hand-editing it does nothing. Scheduled for removal one release after profiles ship. |
| `mode` | string | `"plan"` | Operating mode. `"plan"` shows generated code for review before execution. `"act"` executes tool calls directly (with optional confirmation dialog). |
| `max_tokens` | integer | `4096` | Default maximum output tokens per LLM response. Does not affect context window size. A profile's `max_tokens` params row overrides it for that profile. Range: 256--262,144. |
| `context_window` | integer | `64000` | Compaction threshold (**Compact above** in the UI): the conversation is compacted once it is estimated above this many tokens. Default for profiles whose own `context_window` is `null`. Range: 4,000--1,000,000. |
| `temperature` | float | `0.3` | **Legacy.** Default sampling temperature, superseded by a profile's `params`. Range: 0.0--2.0. |
| `model_params` | object | `{}` | **Legacy, unread.** Per-model sampling parameters from before profiles, keyed by model name. Left in place on upgrade but no longer consulted; the entry for your current model is copied into your profile once. Sampling parameters now live in `profiles.<label>.params`. |
| `auto_execute` | boolean | `false` | When `true` and mode is `"act"`, tool calls execute without a confirmation dialog. |
| `max_retries` | integer | `3` | Number of times to retry a failed tool call before giving up. |
| `execution_timeout` | integer | `30` | Wall-clock budget (seconds) for executing a single generated code block, applied to both the sandbox pre-check and live execution. Raise it for heavy geometry operations on large/detailed models (e.g. scaling). Range: 5--600. |
| `enable_tools` | boolean | `true` | When `true`, the assistant uses structured tool calls. When `false`, it falls back to generating raw Python code. |
| `thinking` | string | `"off"` | Default LLM reasoning mode for profiles whose own `thinking` is `null`. `"off"` = no reasoning (fastest). `"on"` = standard thinking. `"extended"` = extended thinking with higher token budget. See Thinking Mode below. |
| `preserve_reasoning_history` | boolean | `true` | Whether each turn's `reasoning_content` is stored and re-sent with that turn. `false` restores pre-v0.27.0-alpha behaviour. Overridden by `strip_thinking_history`, and forced on by `optimize_prompt_caching`. See Keeping Model Reasoning below. |
| `strip_thinking_history` | boolean or null | `null` | Whether to strip thinking/reasoning content from conversation history. `null` = auto-detect by model name (Gemma strips), `true` = always strip, `false` = never strip. See Strip Thinking History below. |
| `viewport_capture` | string | `"off"` | Auto-capture viewport screenshots. `"off"` = disabled. `"every_message"` = attach screenshot with every message. `"after_changes"` = attach after tool calls modify the document. Can be overridden per-session via the Capture button. |
| `viewport_resolution` | string | `"medium"` | Resolution preset for viewport screenshots. `"low"` = 400x300. `"medium"` = 800x600. `"high"` = 1600x1200. |
| `mcp_servers` | array | `[]` | List of MCP servers to connect *to*. See MCP Servers below. |
| `mcp_server_host` | string | `"127.0.0.1"` | Address the built-in MCP server binds to. Non-loopback values are permitted and unguarded — set a bearer token first. `MCP_HOST` overrides. |
| `mcp_server_port` | integer | `3000` | Port the built-in MCP server listens on. `MCP_PORT` overrides. |
| `mcp_server_allowed_hosts` | array of strings | `[]` | `Host` headers the server answers to, on top of loopback and a concrete `mcp_server_host` (up to v0.36.0-alpha the list replaced them). Empty = loopback and the Server host. `"*"` is rejected at start-up, not honoured. `MCP_ALLOWED_HOSTS` overrides. |
| `mcp_server_auth_token` | string | `""` | Bearer token required on every MCP request. Empty leaves the server unauthenticated. Must be ASCII — a non-ASCII token fails at start-up rather than on every request. `MCP_AUTH_TOKEN` overrides. |
| `mcp_server_autostart` | boolean | `false` | Start the built-in MCP server when FreeCAD starts. A failed start is a Report-view warning. |
| `mcp_agent_recipes` | list | the shipped entries | Commands in the "Connect an external agent" dropdown. Added once, never overwritten by a release; edit it while FreeCAD is closed. See [Using FreeCAD AI from an external agent](MCP-Integration#3-fixing-or-adding-an-agent-command). |
| `mcp_server_tools_ttl_ms` | integer | `300000` | Freshness hint (milliseconds) sent as `ttlMs` on a modern (`2026-07-28`) `tools/list`/`server/discover` result, telling clients how long they may cache it. `0` means "do not cache at all." `MCP_TOOLS_TTL_MS` overrides. |
| `mcp_server_tools_cache_scope` | string | `"private"` | Cache scope hint sent as `cacheScope` alongside `ttlMs`. One of `"public"`, `"private"`. `MCP_TOOLS_CACHE_SCOPE` overrides. |
| `user_tools_disabled` | array of strings | `[]` | Filenames of user tool files to skip when loading (e.g., `["broken_tool.py"]`). |
| `scan_freecad_macros` | boolean | `false` | Also scan FreeCAD's macro directory (`~/.config/FreeCAD/Macro/`) for compatible tool functions. |
| `hooks_disabled` | array of strings | `[]` | Hook directory names to skip when loading (e.g., `["log-tool-calls"]`). |
| `use_external_editor` | boolean | `false` | When `true`, the **Edit...** and **New...** buttons in Settings > Hooks and Settings > User Tools open files via the OS file association (xdg-open / Launch Services). When `false` (default), files open in FreeCAD's docked Python editor — which requires closing the Settings dialog first (Save / Discard / Cancel prompt) since the editor is an MDI sub-window of the main window. See [Editor Section](#editor-section). |
| `system_prompt_override` | string | `""` | Custom system prompt text. When non-empty, replaces the default static instructions; outside Act mode with tools it is adapted to the mode, see [System Prompt Section](#system-prompt-section). Dynamic sections (document state, skills, AGENTS.md) are still appended. Empty = use default. |
| `merge_agents_md` | boolean | `false` | `false` = the first `AGENTS.md`/`FREECAD_AI.md` found wins, so a project file replaces your global one. `true` = every file in the search chain is concatenated, least specific first, so a project file adds to your defaults. See [AGENTS.md](AGENTS-md#merging-instead-of-replacing). |
| `optimize_prompt_caching` | boolean | `false` | Arrange the prompt for provider-side prefix caching: the live document state moves out of the system prompt and onto the end of the last user message, on Anthropic an `ephemeral` cache breakpoint is placed so it covers the tool list, and on Moonshot and OpenAI the request carries a `prompt_cache_key` so follow-ups are routed back to the cache they filled. `false` keeps the previous layout. **May change the assistant's replies** — see [Prompt Caching](#prompt-caching). |
| `log_token_usage` | boolean | `false` | Log one token-accounting line per reply to the Report view and the log. On OpenAI-style providers this also adds `stream_options.include_usage` to streaming requests, without which those providers report no counts at all. |
| `max_saved_conversations` | integer | `0` | Count cap on saved conversations in `<FreeCADAI dir>/conversations/`. `0` = keep all. A file survives only if it's within the newest N **and** younger than `max_retention_age_days`. Settings → Behavior → *Saved Files*. |
| `max_session_logs` | integer | `0` | Count cap on session logs in `<FreeCADAI dir>/logs/`. `0` = keep all. Combined with `max_retention_age_days` the same way. Settings → Behavior → *Saved Files*. |
| `max_retention_age_days` | integer | `0` | Age cap (days) shared by saved conversations, session logs, and recovery backups. Files older than this are pruned. `0` = no age limit. Settings → Behavior → *Saved Files*. |
| `max_backups` | integer | `0` | Count cap on the pre-execution recovery snapshots in `<FreeCADAI dir>/backups/` (written by `execute_code`'s auto-save). `0` = keep all; growth is naturally bounded since each document reuses one file. Recommended `50` for a hard cap. Also honours `max_retention_age_days`. Pruning is by file: the `index.json` entry for a pruned snapshot is dropped the next time the restore dialog lists them. Settings → Behavior → *Saved Files*. |
| `vision_detected`, `vision_override`, `tools_detected`, `thinking_detected` | boolean or null | `null` | **Legacy, write-only.** Capabilities now live on the profile they were detected on (above). These four are still written on save, mirroring the active profile, so downgrading to an earlier version finds them where it expects. On upgrade they are adopted by the active profile once — never by another profile, since what a probe found about your chat model says nothing about a reranking one. Scheduled for removal one release after profiles ship. |
| `chat_dock_geometry` | array or null | `null` | Saved chat dock window geometry (FreeCAD main-window byte array, base64-encoded). Restored automatically on workbench activation. Reset by closing/reopening the dock. |
| `chat_dock_mw_state` | string or null | `null` | Saved FreeCAD main-window state (dock area, tab positions, base64-encoded). Used together with `chat_dock_geometry` to restore tabification across sessions. |
| `settings_dialog_size` | array | `[]` | `[width, height]` the Settings dialog was last closed at; empty = the layout's default. Written on every close, Save or Cancel. A width below what the layout needs, or a size larger than the screen, is clamped on open; anything that isn't two positive integers is ignored. |

### MCP Server Entry Format

Each entry in the `mcp_servers` array has this structure:

```json
{
  "name": "filesystem",
  "command": "npx",
  "args": ["-y", "@modelcontextprotocol/server-filesystem", "/tmp"],
  "env": {},
  "enabled": true,
  "deferred": true
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `name` | string | | Display name for the server. |
| `command` | string | | Executable to launch (e.g., `npx`, `python3`, `node`). |
| `args` | array of strings | `[]` | Command-line arguments. |
| `env` | object | `{}` | Additional environment variables to set when spawning the process. |
| `enabled` | boolean | `true` | Whether to connect to this server on startup. |
| `deferred` | boolean | `true` | Load tool schemas lazily on first use. Set to `false` to load all schemas eagerly on connect. |
| `transport` | string | `"stdio"` | `"stdio"` launches a local subprocess (uses `command`/`args`/`env`). `"sse"` / `"http"` connect to a remote server by URL (use `url`/`headers` and optional TLS fields instead). |
| `timeout` | number | `600` | Per-server tool-call timeout, in seconds. |

For remote (URL) servers — the `sse` / `http` transports, `url`/`headers`, and the TLS fields (`ca_bundle`, `client_cert`, `client_key`) — see [Connecting by URL](MCP-Integration#connecting-by-url-httpsse) in [[MCP Integration]]. See [[MCP Integration]] for full documentation on MCP support.

---

## Thinking Mode

Thinking mode enables the LLM to show its reasoning process before producing a final answer. This is useful for complex multi-step modeling tasks.

| Setting | Behavior |
|---------|----------|
| **Off** | No reasoning output. Fastest response time. Recommended for simple tasks. |
| **On** | Standard thinking/reasoning. The LLM produces a reasoning chain before its response. |
| **Extended** | Extended thinking with a higher token budget. Best for complex multi-step tasks but slower and more expensive. |

How thinking is implemented depends on the provider:

- **Anthropic, current models** (Sonnet 5, Opus 5.5 and later): adaptive thinking with `output_config.effort` (On = `medium`, Extended = `high`); no temperature is sent unless the profile's parameters set one.
- **Anthropic, older models** (Claude 4.x and earlier): the `thinking` block with `type: enabled`, `budget_tokens`, temperature 1 and the interleaved-thinking beta header.
- **OpenAI-style providers**: the `reasoning_effort` parameter (On = `medium`, Extended = `high`), sent only when no tools are sent.
- **Ollama**: additionally `/think` and `/no_think` tags in the system prompt.

Not all models support thinking. If your model does not support it, the setting is silently ignored.

This page's setting is the default. Each profile can override it — see the next section.

### Setting up thinking for a model

Each profile can carry its own thinking value (Settings → Provider → **Thinking**). The workbench sends it to the vendor exactly as typed and does not check it — the vendor does, and its error message lists what it accepts.

| Value | Anthropic | OpenAI-style (incl. Ollama) |
|---|---|---|
| *Use global* | the Behavior page's setting | the Behavior page's setting |
| *Model default* | no thinking field | no `reasoning_effort` |
| `off` | same as the global Off | same as the global Off |
| a word (`low`, `xhigh`, `none` …) | adaptive thinking, `effort: <word>` | `reasoning_effort: <word>`, also in Act mode |
| a number (`8000`) | `budget_tokens: 8000` | sent as typed (vendors reject it) |

A good way to tune a model:

1. **Take the profile out of the fallback list** while testing, so a rejected value fails visibly instead of silently falling through to the next profile.
2. Start with **Model default** and press **Test Connection**.
3. Try levels one at a time with Test Connection; it sends the profile's value.
4. **Raise the profile's `max_tokens` row.** Reasoning counts against the output cap; a small cap gives empty answers (qwen3:8b at `low` used all 8000 tokens on reasoning).
5. Put the profile back in the fallback list.

Known quirks (probed September 2026):

- gpt-oss on Ollama still reasons at `none`.
- Claude Haiku 4.5 rejects levels — give it a budget number.
- Claude Sonnet 5 and Opus 5.5 reject budget numbers — give them a level.

---

## Strip Thinking History

Some models require thinking/reasoning content to be preserved in conversation history for multi-turn tool chaining (e.g., Moonshot/Kimi-K2.5), while others explicitly reject it (e.g., Gemma 3/4 — "No Thinking Content in History").

The **"Strip thinking from conversation history"** checkbox in Settings is a tristate control:

| State | Behavior |
|-------|----------|
| **Partially checked** (default) | Auto-detect by model name. Gemma models strip automatically; all others preserve. |
| **Checked** | Always strip thinking content from history. |
| **Unchecked** | Never strip — preserve thinking content in all previous turns. |

**When to change this:**
- If you use a model that crashes or produces errors on multi-turn conversations with thinking enabled, try checking this box.
- If you use a Gemma model but want to keep thinking history (e.g., for debugging), uncheck the box.
- For most models, the default auto-detect works correctly.

**Technical detail:** When stripping is active, the `reasoning_content` field is removed from assistant messages in the conversation history before sending to the API. The thinking content is still displayed in the chat UI — only the API payload is affected.

### Reasoning in history

*Added in v0.37.0-alpha (issue [#202](https://github.com/ghbalf/freecad-ai/issues/202)).*

When reasoning is kept, it has to go back to the vendor in a form the vendor accepts, and vendors disagree. Most OpenAI-compatible APIs (DeepSeek, Moonshot, Ollama, …) take a top-level `reasoning_content` field on the assistant message. Mistral's API refuses that field with an HTTP 422 (`extra_forbidden`) and wants the reasoning as a thinking chunk at the start of the message content:

```json
{"role": "assistant", "content": [
  {"type": "thinking", "thinking": [{"type": "text", "text": "…"}]},
  {"type": "text", "text": "The answer."}
]}
```

Each profile chooses the form with **Reasoning in history** (Settings → LLM Provider):

| Value | Sends |
|-------|-------|
| **Auto** (default) | The thinking chunk for the Mistral preset and any Base URL containing `api.mistral.ai`; the `reasoning_content` field for everyone else |
| **reasoning_content field** | Always the field |
| **Thinking chunk in content** | Always the chunk |

Only the request changes: the saved conversation and the chat pane are the same either way. Stripping (above) still wins: stripped reasoning is not sent in any form.

Answers can arrive in either form too. Mistral's reasoning models send the answer itself as a list of thinking and text chunks; the workbench reads both forms for every provider, with no setting (issue [#201](https://github.com/ghbalf/freecad-ai/issues/201)).

---

## Keeping Model Reasoning

*Added in v0.27.0-alpha.*

**"Keep model reasoning in conversation history"** stores the thinking a model
produced for a turn and sends it back with that turn on later requests. It is
**on by default** — the only Behavior switch that ships ticked — and the reason
is reply quality rather than cost.

Moonshot's engineers
[state](https://forum.moonshot.ai/t/does-thinking-keep-decide-whether-historical-reasoning-content-counts-toward-the-prefix-cache-on-kimi-k2-6-and-later/602)
that their benchmarks show *"a clear, measurable drop in response quality"* on
turns whose `reasoning_content` is absent, and that this applies to ordinary
multi-turn conversation, not only to tool-calling chains. A workbench that
throws the reasoning away is asking every thinking model to continue from a
history it did not write. So the default keeps it, and the checkbox exists as
an escape hatch rather than as an opt-in.

**What changes when it is on:** the reasoning is written to your saved session
and your session log alongside the rest of the turn, and it is re-sent to the
provider with that turn. It also counts against your token quota on providers
that bill for it.

**What it covers:** every assistant turn — Act-mode tool calls, the final
answer that ends an Act run, and Plan-mode replies alike. In v0.27.0-alpha it
reached only turns that called a tool, which left the whole of Plan mode
uncovered; that gap was
[#84](https://github.com/ghbalf/freecad-ai/issues/84), fixed in
**v0.28.0-alpha**. On v0.27.0-alpha the setting does not do what its label
says outside Act mode.

Plan mode also shows the thinking as it streams in, the way Act mode always
has. Before #84 those deltas were parsed and discarded, so a thinking model
appeared to sit idle until its answer started.

**When to turn it off:**

- You are on a metered plan, the extra history costs more than the quality is
  worth to you, and you have compared the two.
- An OpenAI-compatible proxy rejects `reasoning_content` in an incoming
  history. Note the two settings that already cover the known cases: **Strip
  thinking from conversation history** wins over this one, and auto-detects
  the models (Gemma) that reject the field outright.

**Interactions, in precedence order:**

| Setting | Effect |
|---------|--------|
| **Strip thinking from conversation history** | Wins. A model that was never sent the reasoning never stores it, whatever this says. |
| Anthropic providers | Never affected. Anthropic carries thinking as its own signed content block, which this field cannot represent and the workbench never sends. |
| **Optimize prompt for caching** | Forces this on. A byte-for-byte prefix is what that switch promises, and it cannot be kept while dropping bytes the provider has already seen. |
| **Keep model reasoning in conversation history** | Otherwise decides. |

On Moonshot specifically, `thinking.keep` needs no attention: on `kimi-k2.6`
an unset value already means `"all"`, and `kimi-k2.7-code` and `kimi-k3`
always preserve reasoning and cannot be told not to. Keeping the reasoning is
worth doing on those models for quality; see the caching section below for why
it does not necessarily show up in the bill.

---

## Prompt Caching

*Added by issue [#47](https://github.com/ghbalf/freecad-ai/issues/47).*

Most providers charge less for a prompt whose opening they have already seen.
The catch is what "already seen" means: the match is a **prefix**. The provider
compares your request against the cached one from the very first token and
stops at the first byte that differs. Everything from that byte onward is
billed at full price, however identical it is.

Before this change the workbench put the live document state — your object
tree, the active Body, the current selection — inside the system prompt, ahead
of the skill list, your AGENTS.md and the entire conversation history. Every
feature the assistant added changed it, so on the next turn nothing behind it
could be reused. On providers that cache automatically and at no cost (OpenAI,
DeepSeek, Moonshot and most OpenAI-compatible endpoints) this gave away a
discount you already qualified for, and since nothing read the `usage` counters
back, it did so invisibly.

The fingerprint is easy to recognise once you can see the counters. Measured on
moonshot/kimi-k2.6 across a 16-request Act session, the cached portion held at
exactly 12,288 tokens — the tool list, which is sent as a separate field and
cached either way — and never grew, even as the prompt climbed to 15,569. The
~2,000-token system prompt rejoined the cache only on requests where the
document happened not to have changed since the one before. **A cached figure
that stays flat while the prompt grows is the symptom**: it means something
volatile sits ahead of everything that accumulates.

Two checkboxes in **Settings → Behavior** address this. Both are **off by
default**: an existing install behaves after the upgrade exactly as it did
before.

### Log token usage to the Report view

Config key: `log_token_usage`. Prints one line per reply, for example:

```
[FreeCAD AI] tokens: prompt=14204 (cache read 12900 = 91%, written 0), completion=318
```

Use it to measure before you change anything. Turn it on, have a normal
multi-turn conversation, and look at the cache-read share; then enable the
caching option and run a comparable conversation.

Two caveats:

- On OpenAI-style providers a streaming response carries **no** usage counters
  unless the request asks for them, so switching this on adds
  `stream_options: {"include_usage": true}` to streaming requests. A small
  number of unusual proxies reject unknown fields; if yours 400s, turn this
  back off. Anthropic reports usage unasked, so nothing is added there. A
  provider that ignores the field and reports nothing is called out in the
  Report view once per session — an empty log means a bug, not a shrug.
- The two API styles count differently — Anthropic's `input_tokens` *excludes*
  cached tokens while OpenAI's `prompt_tokens` *includes* them. The logged
  percentage accounts for this, so the figure means the same thing on both.

### Optimize prompt for caching

Config key: `optimize_prompt_caching`. Two changes, both aimed at keeping the
front of the request byte-identical between turns:

1. The document state is removed from the system prompt and appended to the
   end of your most recent message instead. The model is shown exactly the same
   text; only its position changes. Nothing is added to the conversation as a
   new message, so the role sequence your provider sees is unchanged.

   Each turn keeps the snapshot it was sent with, permanently. That is what
   makes the prefix match work: a message that has already been sent has to
   render the same bytes every time the conversation is re-sent, and a single
   live block appended to whichever message is currently last would rewrite
   earlier turns on every send — breaking the match at the *first* message,
   which is the worst place it can break. The visible consequence is that a
   long conversation carries one snapshot per turn instead of one live one.
   They are labelled as the state at the time of that message, and the newest
   one always sits closest to the model's answer.
2. The thinking a model produced for a turn is kept when that turn is stored,
   so the next request re-sends what the provider was already shown. This is
   no longer part of this switch — it has its own setting, **Keep model
   reasoning in conversation history**, described below, and it is on by
   default. Turning caching on forces it on regardless, because a byte-for-
   byte prefix is exactly what this switch promises.
3. On Anthropic, a `cache_control: {"type": "ephemeral"}` breakpoint is placed
   on the system prompt. Anthropic caches in a fixed order — tools, then
   system, then messages — and a breakpoint covers everything up to and
   including the block it sits on, so this single mark also covers the tool
   list behind it.
4. On Moonshot and OpenAI the request carries a `prompt_cache_key`, set to the
   conversation's own id. Both vendors document the field and both recommend
   one value per conversation, because a prefix cache lives on whichever
   backend machine served the earlier request: without the hint a follow-up can
   be balanced onto a machine that holds none of it and pay full price despite
   a byte-perfect prefix. The id is the one that names your saved session, so
   resuming a conversation asks for the machine it was using before. Nothing is
   sent to other OpenAI-*compatible* endpoints -- they are proxies of varying
   strictness, and an unfamiliar field is a plausible way to earn a 400 -- and
   a `prompt_cache_key` you set yourself in Model Parameters is left alone.

What this recovers is the system prompt and the conversation history — the
parts that grow as you work. On a provider that caches implicitly the tool list
was already being served from cache, so that is not where the saving comes
from. Use the usage log above to see what it does for your setup: the figure to
watch is whether `cache read` now *grows* with the conversation instead of
sitting flat.

**Expect to need a long session to see anything.** Measured on
moonshot/kimi-k2.6, `cache read` only ever took the values 12,288 and 14,336,
and tracked `floor(previous request's prompt / 2048) x 2048` on 24 of 28
consecutive request pairs. Read that as one session's arithmetic and no more:
Moonshot's engineers say block granularity is configured per cluster and per
model — some of their configurations use 256 tokens — so a stable prefix size
plus whichever cluster served the request explains the same numbers just as
well. Either way, under 15,000 tokens of prompt the conversation history is
small enough that nothing this setting does shows up in the numbers. What it
changes is that the history *becomes* cacheable at all; the benefit arrives
once the conversation is long enough to matter.

On the `kimi-k2.x` series specifically there is a ceiling this setting cannot
lift. Those models run *interleaved thinking*, in which some reasoning from
earlier turns never enters the model at all — and what never enters the model
is never tokenized, so it cannot reach the prefix cache however faithfully the
history is replayed. Cache drops at turn boundaries on k2.x are structural,
not something a client can tidy away. `kimi-k3` is not interleaved and never
prunes earlier reasoning.

> ⚠️ **This may change the assistant's replies.** The model is shown the same
> information, but in a different position, and models are demonstrably
> sensitive to where information sits in a prompt. That is the whole reason it
> is off by default rather than simply switched on for everyone. If your
> answers get worse after enabling it, turn it back off — and please
> [open an issue](https://github.com/ghbalf/freecad-ai/issues), because that
> outcome is worth knowing about.

### Scope and limits

- **The routing key is a hint, not a guarantee.** OpenAI say as much
  explicitly: it raises the chance of landing on the same machine, and
  scheduling is still load-balanced. The workbench keeps one key for the life
  of a conversation, including across a context compaction — where the history
  is summarised and the prefix genuinely changes, so there was an argument for
  starting a new one. Moonshot have
  [since settled it](https://forum.moonshot.ai/t/does-thinking-keep-decide-whether-historical-reasoning-content-counts-toward-the-prefix-cache-on-kimi-k2-6-and-later/602):
  keep the key. It is a routing hint rather than a cache namespace, the
  compacted prefix is a first-time miss whatever key it carries, and a stable
  key keeps the routing stable.
- **The Anthropic breakpoint is only emitted in Act mode**, where tools are
  sent and the same prefix is re-sent on every tool turn, so the write pays for
  itself. An Anthropic cache *write* costs 1.25x a normal read; Plan mode sends
  no tools and is often a single request, so marking it there would have made
  Plan mode more expensive, not less.
- **Compaction resets the cache.** When a long conversation is summarised,
  the history it replaces is gone, so the prefix necessarily changes and the
  next request pays full price once before settling again.
- **Utility models never cache.** The four utility jobs — reranking, context
  compaction, skill evaluation and tool optimization — send a different prompt
  every call, so a cache write there would be paid for and never read back.
  They are excluded regardless of the setting.
- **Providers with an explicit cache-creation API** — Moonshot and Google among
  them — also offer a separate mechanism (create a cache object, then reference
  it by id) that an inline marker cannot reach, so the Anthropic breakpoint has
  no equivalent there. That does *not* mean they are unaffected: Moonshot was
  measured caching implicitly and reporting `cached_tokens`, so the stable
  prefix helps it directly. Having both mechanisms is normal — the implicit one
  needs nothing from you.
- **[Tool reranking](#tool-reranking)**, if you have enabled it, varies the
  tool list from message to message. That is a change near the front of the
  request, and it will limit how much can be cached whatever these settings
  say.

---

## Vision Routing

FreeCAD AI can attach images (viewport screenshots, pasted images, drag-and-drop) to chat messages. How these images are handled depends on whether the LLM supports vision:

### Detection

Vision support is detected automatically when you click **Test Connection** in Settings. The detection path depends on the provider:

- **Ollama**: the workbench calls `/api/show` for the configured model and reads its `capabilities` array (`vision`, `tools`, `thinking`). This is authoritative — no probe image is sent.
- **All other providers**: a small image containing a random 3-digit number (default 128×64, 32pt font) is sent to the LLM. If the LLM reads the number correctly, vision is marked as supported.

> **Probe image size note (v0.11.1+):** the OCR probe was bumped from 64×32 / 16pt to 128×64 / 32pt because some vision-capable Ollama models (notably `qwen3-vl:32b`) had a preprocessing cliff at the smaller size: the image was rejected before inference, producing a false "vision not supported" result. The larger probe gives 4× area headroom and works across the models tested. The Ollama `/api/show` path bypasses this entirely.

You can also set vision support by hand with the **Vision** checkbox in the **LLM Provider** section of Settings, beside the model it describes. A **Reset** button appears once you have overridden it, returning you to the auto-detected value.

Both the detection and the override belong to **one profile**. Test Connection probes whichever profile is open in the dialog, so verifying a new reranking or utility profile cannot change what the workbench believes about your chat model. Changing a profile's provider or model clears that profile's detection — different models have different capabilities — while a manual override is preserved across the change.

### Tool calling and thinking detection (Ollama)

For Ollama models, the same `/api/show` call also reports tool-calling and thinking support, persisted as `tools_detected` and `thinking_detected` in the config. The chat path then gates `enable_tools` on the detected value, so picking an Ollama embedding or reranker model as the main model won't push tool schemas to a model that can't handle them.

For non-Ollama providers, tool support comes from the provider's static capability flag (e.g., Anthropic, OpenAI, OpenRouter all support tools by default; "Custom" defaults to off). `tools_detected` and `thinking_detected` stay `null` for those providers — the static flag is authoritative.

### Image Handling by Scenario

| Scenario | Behavior |
|----------|----------|
| **Vision supported** | Images are sent inline to the LLM as base64 content blocks (native vision). |
| **Vision not supported, MCP fallback available** | Images are automatically described by an MCP tool (e.g., `describe_image` from `llm-vision-mcp`) and the text description is sent to the LLM instead. A note appears in the chat for each described image. |
| **Vision not supported, no MCP fallback** | Image controls (Capture, Attach, drag-drop, paste) are disabled. A tooltip explains how to enable vision. |
| **Vision not tested** | Image controls remain enabled (optimistic). On first image use, a hint suggests running Test Connection to enable auto-detection. |

### MCP Fallback

If your LLM does not support vision, you can configure an MCP server that provides a `describe_image` tool. The workbench automatically searches registered MCP tools for one with `describe_image` in the name. When found, images are routed through that tool transparently — you do not need to invoke it manually.

A compatible MCP vision server is available at [ghbalf/llm-vision-mcp](https://github.com/ghbalf/llm-vision-mcp). It routes images to a vision-capable model (OpenAI, Anthropic, Google, Ollama, or any OpenAI-compatible endpoint) and returns text descriptions.

#### Installing llm-vision-mcp

```bash
git clone https://github.com/ghbalf/llm-vision-mcp.git
cd llm-vision-mcp
npm install
npm run build
```

#### Configuring in FreeCAD AI

Open **Settings > MCP Servers** and click **Add...**. Fill in:

| Field | Value |
|-------|-------|
| **Name** | `llm-vision-mcp` |
| **Command** | `node` |
| **Args** | `dist/index.js --provider openai --openai-api-key sk-...` |
| **Deferred** | checked (recommended) |

Adjust the args for your vision provider. Examples:

```
# OpenAI (default model: gpt-4o)
dist/index.js --provider openai --openai-api-key sk-...

# Anthropic (default model: claude-sonnet-4-6)
dist/index.js --provider anthropic --anthropic-api-key sk-ant-...

# Google Gemini (default model: gemini-2.0-flash)
dist/index.js --provider google --google-api-key AIza...

# Ollama local (default model: llava)
dist/index.js --provider ollama
```

The `--provider` and API key can also be set via environment variables (`VISION_DEFAULT_PROVIDER`, `OPENAI_API_KEY`, etc.) or a `.env` file in the llm-vision-mcp directory.

**Important:** The `dist/index.js` path must be absolute (e.g., `/home/you/llm-vision-mcp/dist/index.js`) or relative to your working directory.

After adding the server, click **Test Connection**. If the vision probe detects that your main LLM does not support vision, the workbench will automatically find the `describe_image` tool from the MCP server and use it to describe images before sending them to the LLM.

See [[MCP Integration]] for general MCP server documentation.

---

## Skill Optimizer

The `/optimize-skill` command automatically improves a skill's SKILL.md instructions by iteratively running test cases, scoring results, and using the LLM to fix errors.

### How to Use

1. Type `/optimize-skill` in the chat (Act mode)
2. Select a skill from the dropdown and add test cases (e.g., `100x60x40mm, 2mm walls, snap-fit lid`)
3. Configure iterations, runs per test, and strategy
4. Click **Start Optimization**

The optimizer runs all iterations automatically inside a single tool call. Each iteration:
- Evaluates the SKILL.md against all test cases
- Scores: completion, error rate, geometric correctness, efficiency
- Asks the LLM to fix errors in the SKILL.md
- Keeps improved versions, discards regressions

### Dialog Settings

| Field | Default | Description |
|-------|---------|-------------|
| **Skill** | -- | Skill to optimize |
| **Test cases** | -- | Arguments to test with (at least one required) |
| **Iterations** | 10 | Number of evaluate-modify cycles |
| **Runs per test** | 2 | Runs per test case (averaged for noise reduction) |
| **Strategy** | Balanced | Conservative (targeted fixes only), Balanced (+ periodic restructuring), Aggressive (frequent restructuring) |

**Advanced settings:**

| Field | Default | Description |
|-------|---------|-------------|
| **Tool call budget** | 30 | Max tool calls per evaluation run |
| **Run timeout** | 300s | Max seconds per evaluation run |
| **Keep tolerance** | 0.05 | Score margin for keeping lateral moves |
| **Network retries** | 2 | Extra retry attempts on network/timeout errors (exponential backoff: 5s, 10s, 20s...) |

### Version History

The optimizer saves all versions under `<FreeCADAI dir>/skills/<name>/.optimize/`:

- `SKILL.md.original` -- backup of the original (never overwritten)
- `v1.md`, `v2.md`, ... -- each iteration's SKILL.md
- `history.json` -- score progression, kept/discarded status, model info

The best version is automatically written to `SKILL.md`. You can always restore the original from `SKILL.md.original`.

---

## Hooks

Hooks are user-defined Python scripts that fire on lifecycle events. They can block dangerous operations, modify user input, or log activity.

### Hook Structure

Each hook is a named directory under `<FreeCADAI dir>/hooks/` containing a `hook.py` file:

```
<FreeCADAI dir>/hooks/
├── safety-guard/
│   └── hook.py
└── my-logger/
    └── hook.py
```

Built-in hooks ship with the workbench (in the repo's `hooks/` directory) and are discovered automatically.

### Writing a Hook

Define functions named `on_<event>` in `hook.py`:

```python
def on_pre_tool_use(context):
    """Block dangerous operations."""
    if context["tool_name"] == "execute_code":
        code = context["arguments"].get("code", "")
        if "removeObject" in code:
            return {"block": True, "reason": "Blocked: removeObject is dangerous"}
    return {}

def on_post_tool_use(context):
    """Log every tool call."""
    with open("/tmp/tool_log.txt", "a") as f:
        f.write(f"{context['tool_name']}: {context['success']}\n")
```

### Events

| Event | When | Can block? | Thread |
|-------|------|-----------|--------|
| **pre_tool_use** | Before a tool executes | Yes | Worker |
| **post_tool_use** | After a tool completes | No | Worker |
| **user_prompt_submit** | Before user message sent to LLM | Yes (block or modify) | Main |
| **post_response** | After LLM response processed | No | Main |
| **file_attach** | When a binary file is attached (not image/text) | Yes (block) or return text | Main |

**Worker thread hooks** (`pre_tool_use`, `post_tool_use`) must NOT call FreeCAD GUI APIs (`App.ActiveDocument`, `FreeCADGui`). They can read/write files, log, or make HTTP requests.

**Main thread hooks** (`user_prompt_submit`, `post_response`, `file_attach`) can safely access the FreeCAD API.

### Return Values

| Return | Effect | Events |
|--------|--------|--------|
| `{"block": True, "reason": "..."}` | Block the action | `pre_tool_use`, `user_prompt_submit`, `file_attach` |
| `{"modify": "new text"}` | Replace the user's message text | `user_prompt_submit` |
| `{"text": "..."}` | Converted file content (included as text in the message) | `file_attach` |
| `{}` or `None` | No effect | All |

Multiple hooks on the same event run in alphabetical order by directory name. If any hook blocks, the action is blocked. Modifications chain (each hook sees the previous hook's output).

### Context Keys

**pre_tool_use:** `tool_name` (str), `arguments` (dict), `turn` (int)

**post_tool_use:** `tool_name`, `arguments`, `success` (bool), `output` (str), `error` (str), `turn`

**user_prompt_submit:** `text` (str), `images` (list), `mode` ("plan"/"act")

**post_response:** `response_text` (str), `tool_calls_count` (int), `mode`

**file_attach:** `path` (str), `filename` (str), `extension` (str), `mime_type` (str)

### Managing Hooks

In **Settings > Hooks**:
- **New...** -- prompts for a hook name, creates a new directory under `<FreeCADAI dir>/hooks/`, writes a starter `hook.py` template containing one stub handler per supported event (registry-sourced from `VALID_EVENTS`), and opens it in the configured editor. Delete the handlers you don't need.
- **Add...** -- copy an existing `hook.py` file into a new hook directory.
- **Edit...** -- open the selected hook's `hook.py` in the configured editor (FreeCAD's docked Python editor, or your OS-default editor — see [Editor Section](#editor-section)).
- **Remove** -- delete the hook directory (built-in hooks can only be disabled).
- **Reload** -- re-scan and reload all hooks without restarting FreeCAD.

Disable a hook by adding its name to `hooks_disabled` in `config.json`, or by unchecking it in Settings.

### Built-in Hooks

| Hook | Event | Description |
|------|-------|-------------|
| `log-tool-calls` | `post_tool_use` | Logs tool calls to the FreeCAD Report View |

### Example: PDF File Attachment Hook

FreeCAD AI has a strict **zero-external-dependencies** policy — it uses only Python stdlib and runs inside FreeCAD's bundled Python. PDF/DOCX parsing requires external C libraries (poppler, libxml2) that cannot be bundled portably across platforms.

Instead, binary file conversion is handled through two extensibility paths:

1. **Hooks** (lightweight) — call CLI tools like `pdftotext` or `pandoc`. Text-only output, but easy to set up.
2. **MCP servers** (full-featured) — servers like [markdownify-mcp](https://github.com/zcaceres/markdownify-mcp) provide rich conversion with embedded images and structure preservation.

A ready-to-use example hook is included in the repository at `docs/hooks/file-attach-example/`. To install:

```bash
# Replace <FreeCADAI dir> with your actual path — see "Configuration paths" above.
# On FreeCAD 1.1+ Linux this is ~/.config/FreeCAD/v1-1/FreeCADAI/.
cp -r docs/hooks/file-attach-example/ "<FreeCADAI dir>/hooks/file-attach/"
```

It supports PDF (via `pdftotext` or `pandoc`), DOCX/ODT/RTF (via `pandoc` or LibreOffice), and XLSX (via `ssconvert` or LibreOffice). Install the tools you need:

```bash
sudo apt install poppler-utils   # pdftotext for PDF
sudo apt install pandoc           # universal document converter
```

A minimal PDF-only hook:

```python
import subprocess

def on_file_attach(context):
    if context["extension"] != "pdf":
        return {}
    result = subprocess.run(
        ["pdftotext", "-layout", context["path"], "-"],
        capture_output=True, text=True, timeout=30,
    )
    if result.returncode == 0 and result.stdout.strip():
        return {"text": result.stdout}
    return {"block": True, "reason": f"pdftotext failed: {result.stderr}"}
```

---

## Other Configuration Directories

FreeCAD AI creates several directories under `<FreeCADAI dir>/` (see [Configuration paths](#configuration-paths) for what `<FreeCADAI dir>` resolves to):

| Directory | Purpose |
|-----------|---------|
| `<FreeCADAI dir>/` | Root config directory. Contains `config.json`. |
| `<FreeCADAI dir>/conversations/` | Auto-saved chat sessions. The last 20 sessions are available for reload via the "Load" button in the chat footer. |
| `<FreeCADAI dir>/skills/` | User-created skills. Each skill is a subdirectory containing a `SKILL.md` file. See [[Skills]]. |
| `<FreeCADAI dir>/tools/` | User extension tools. `.py` and `.FCMacro` files with typed functions. See [[Creating Custom Tools]]. |
| `<FreeCADAI dir>/hooks/` | User-defined hooks. Each hook is a subdirectory containing a `hook.py` file. See Hooks section above. |
| `<FreeCADAI dir>/logs/` | Session logs. `latest_session.json` contains the most recent session's tool call log. |
| `<FreeCADAI dir>/backups/` | Pre-execution recovery snapshots, one per source document, written before each `execute_code` run on a saved document. Restore one via **FreeCAD AI -> Restore from Backup...**. An `index.json` beside them records which document each came from — a snapshot cannot say so itself, since FreeCAD does not persist `Document.FileName` and the tag in the filename is a one-way hash. Capped by `max_backups` and `max_retention_age_days`. |

---

## Dynamic API Keys

Instead of pasting a literal API key, you can use dynamic token resolution. This keeps secrets out of `config.json` and supports OAuth tokens that expire and need periodic refresh.

> **Note on platform coverage:** the workbench is developed and tested on Linux. The macOS and Windows examples below follow the documented behavior of the underlying tools (`security`, `CredentialManager`, `expanduser`/`expandvars`, `subprocess.run(shell=True)`) but have **not** been verified on those OSes by the maintainer. If you run into a platform-specific issue, please [open an issue](https://github.com/ghbalf/freecad-ai/issues) — patches and corrections welcome.

### Formats

| Format | Description | Example |
|--------|-------------|---------|
| `sk-abc123` | Literal key (default behavior) | `sk-ant-api03-...` |
| `file:/path/to/token` | Read token from file on each LLM call | `file:~/.config/gcloud/access_token` |
| `cmd:command` | Run command, use stdout as token | `cmd:gcloud auth print-access-token` |

The token is resolved **on every request**, so refreshed tokens are picked up automatically.

### `file:` — read key from a file

The path supports `~` expansion (`file:~/token`) and OS environment variables (`$HOME` on Unix, `%APPDATA%` on Windows). Both are evaluated on every request.

| OS | Example |
|----|---------|
| Linux/macOS | `file:~/.config/anthropic-key` |
| Windows | `file:%APPDATA%\freecad-ai\anthropic-key.txt` |

Lock the file down with filesystem permissions: `chmod 600` on Unix, file properties → security → restrict to your user account on Windows.

### `cmd:` — run a command, use stdout as the key

Lets you delegate to the OS's native secret store via that store's CLI. The command runs in a shell (`/bin/sh -c` on Unix, `cmd.exe /c` on Windows), so pipes, subcommands, and shell variables work.

| OS | Native store | Example |
|----|----|---------|
| Linux | libsecret (GNOME Keyring, KWallet) via `libsecret-tools` | `cmd:secret-tool lookup service freecad-ai account anthropic` |
| macOS | Keychain | `cmd:security find-generic-password -a anthropic -s freecad-ai -w` |
| Windows | Credential Manager (needs the [`CredentialManager` PowerShell module](https://www.powershellgallery.com/packages/CredentialManager)) | `cmd:powershell -Command "(Get-StoredCredential -Target 'freecad-ai-anthropic').GetNetworkCredential().Password"` |
| Any | GPG | `cmd:gpg --decrypt ~/keys/anthropic.gpg` |

To populate the stores once:

- **Linux:** `secret-tool store --label="freecad-ai anthropic" service freecad-ai account anthropic`
- **macOS:** `security add-generic-password -a anthropic -s freecad-ai -w 'sk-ant-…'`
- **Windows (PowerShell):** `New-StoredCredential -Target 'freecad-ai-anthropic' -UserName anthropic -Password (Read-Host -AsSecureString)`

### OAuth refresh examples

**Google Cloud / Vertex AI** (token refreshed by `gcloud`):

```
cmd:gcloud auth print-access-token
```

**Azure OpenAI** (token refreshed by `az`):

```
cmd:az account get-access-token --query accessToken -o tsv
```

**External refresh script** (cron job writes token to a file):

```
file:~/.config/freecad-ai/oauth_token
```

With a cron job like:

```bash
*/30 * * * * your-refresh-script > ~/.config/freecad-ai/oauth_token
```

(Use any path you control — `~/.config/freecad-ai/` is just a convention. Don't write into `<FreeCADAI dir>/` itself; on FreeCAD 1.1+ that path moves between version-scoped subdirs and the migration would shuffle your token alongside config files.)

### Notes

- `file:` supports `~` expansion (e.g., `file:~/token.txt`) and environment-variable expansion (`$VAR`, `%VAR%`)
- `cmd:` has a 10-second timeout to prevent hanging
- `cmd:` runs in a shell, so pipes and subcommands work (e.g., `cmd:cat ~/.token | tr -d '\n'`)
- If a `file:` path doesn't exist or a `cmd:` command fails, the request proceeds with an empty key (the LLM provider will return a 401 error)

---

## Security Notes

- **API keys are stored in plaintext** in `config.json` — one per profile under `profiles.<label>.api_key`, plus any vendor-wide defaults you hand-wrote into `provider_keys`. When using `file:` or `cmd:` prefixes, only the prefix string is stored — the actual token is resolved at runtime. Protect your config file and token files with appropriate file permissions (`chmod 600`).
- **Rotating a leaked key:** clearing the API Key field and saving clears it. Versions before profiles also copied the key into a second per-vendor slot the dialog could not reach, so a key cleared there stayed on disk and kept being sent. If you cleared a key on an older version, check `provider_keys` in `config.json` by hand.
- **`cmd:` runs shell commands** as your user. Only use commands you trust.
- **Auto-execute mode** lets the LLM run arbitrary Python code in your FreeCAD session without confirmation. Use with caution, especially with cloud providers.
- **MCP servers** are spawned as child processes. Only configure servers you trust.
- **The MCP server FreeCAD AI runs is unauthenticated by default**, and its tools include arbitrary Python execution. Set a bearer token in the MCP Servers section before binding it to anything other than `127.0.0.1`. See [MCP Servers Section](#mcp-servers-section).

---

## Test Connection

To verify your configuration is working:

1. Open **FreeCAD AI > AI Settings**.
2. Fill in your provider details.
3. Click **Test Connection**.
4. If successful, you will see a green "Connected!" message with a snippet of the LLM's response.
5. If it fails, the red error message will indicate the problem:
   - **Connection refused** -- the server is not running (common with Ollama).
   - **401 Unauthorized** -- invalid or missing API key.
   - **404 Not Found** -- wrong base URL or model name.
   - **Timeout** -- the server took too long to respond. For Ollama, this can happen on first request while the model loads into memory; try again.

---

## Tool Reranking

When many tools are registered (built-in + user tools + MCP servers), their schemas consume significant prompt tokens on every turn. **Tool Reranking** is an opt-in feature that sends only the most relevant subset for each user message. See **[[Tool Reranking]]** for the full explanation, configuration reference, and tuning guide.

## Next Steps

After configuring your provider, proceed to [[Getting Started]] to learn how to use the chat interface, switch between Plan and Act modes, and build your first 3D model.
