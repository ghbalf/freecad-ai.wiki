# FAQ & Troubleshooting

Common questions and solutions for FreeCAD AI, organized by category.

---

## General

### The workbench does not appear in FreeCAD

1. **Check the Mod directory.** The workbench must be in one of FreeCAD's module paths:
   - Linux: `~/.local/share/FreeCAD/Mod/freecad-ai/`
   - macOS: `~/Library/Preferences/FreeCAD/Mod/freecad-ai/`
   - Windows: `%APPDATA%/FreeCAD/Mod/freecad-ai/`

2. **Check for symlink issues.** If you symlinked, verify the link target exists:
   ```bash
   ls -la ~/.local/share/FreeCAD/Mod/freecad-ai
   ```

3. **Check the FreeCAD console.** Open View > Panels > Python Console and look for import errors on startup. Common causes:
   - Missing `__init__.py` or `InitGui.py`
   - Syntax errors in workbench code
   - Missing dependencies

4. **Restart FreeCAD.** Workbenches are discovered at startup, not dynamically.

### The chat panel does not show up

- Switch to the FreeCAD AI workbench first (dropdown in toolbar)
- Then check View > Panels > "FreeCAD AI"
- If the panel is listed but invisible, it may be docked in a collapsed area. Try dragging the dock splitter.

### Chat panel paints dark even though FreeCAD is in light mode

Fixed in **v0.14.2-alpha**. Update if you see this on an older release.

The cause: the chat widget detects light vs. dark by the FreeCAD `Theme` preference (e.g. "FreeCAD Light", "FreeCAD Dark", "OpenLight", "OpenDark"). On older versions, it instead probed `QTreeView.palette().color(Base)` first. FreeCAD 1.1+ applies themes via QSS stylesheets, which override the visual appearance but do **not** update Qt's `QPalette` on Linux when the host Qt theme is dark — so the workbench painted light overall but the chat input, MCP status banner, and message view came out dark.

If you are on a custom theme whose name does not contain "light", "dark", "classic", or "default", the detector falls back to the palette probe, and the same Linux-Qt-host quirk can still misclassify. Workaround: pick one of the named FreeCAD preference packs (Tools > Customize > Style).

### "No active document" errors

FreeCAD AI requires an open document to operate. Create one with **File > New** before chatting.

If you have a document open but still see this error, click on the document window to make sure it is the active document. With multiple documents open, FreeCAD tracks which one is "active" based on focus.

### How do I switch between Chat and Act mode?

Open settings (gear icon in the chat panel footer). The **Mode** dropdown has two options:

- **Chat** -- the AI discusses your design but does not make changes. Good for planning.
- **Act** -- the AI calls tools to create and modify geometry. Required for all tutorials.

---

## Provider Issues

### Connection refused (Ollama)

Ollama must be running as a background service:

```bash
ollama serve
```

Then verify it is responding:

```bash
curl http://localhost:11434/api/tags
```

If you changed the Ollama host/port, update it in FreeCAD AI settings to match.

### 401 Unauthorized (API key error)

Your API key is wrong, expired, or missing. Fix it in settings:

1. Open settings (gear icon)
2. Pick the profile you chat with in the **Profile** dropdown -- the key
   belongs to that profile, so fixing it in another one changes nothing
3. Re-enter or paste your API key
4. Click Save

For Anthropic: keys start with `sk-ant-`. For OpenAI: keys start with `sk-`.

### Timeout errors

**Ollama timeouts (common on first request):**

The first request after launching Ollama or switching models can take several minutes while the model loads into GPU memory. The HTTP timeout is set to 300 seconds to accommodate this. If you still get timeouts:

- Check that the model fits in your GPU VRAM. Run `ollama ps` to see loaded models and their memory usage.
- Do not override `num_ctx` in Ollama settings. Let the model use its default context window.

**API provider timeouts:**

For Anthropic/OpenAI, timeouts are rare but can occur during high load. Simply retry the request.

### Custom LLM provider reverts to Anthropic after FreeCAD restart

Fixed in **v0.14.3-alpha**. Update if you see this on an older release.

Symptom: after configuring the **Custom** provider with a working gateway URL and model, restarting FreeCAD shows the provider selector set to "Anthropic" — but the Base URL and Model fields still hold the custom values. Switching the dropdown back to "Custom" then wipes those fields.

The cause: the workbench mirrors a subset of LLM settings into FreeCAD's `ParamGet` store so that **Edit → Preferences** stays in sync with the main Settings dialog. The Preferences dropdown only lists 11 providers (`anthropic`, `openai`, `ollama`, `gemini`, `openrouter`, `moonshot`, `deepseek`, `qwen`, `groq`, `mistral`, `together`), so providers like **Custom**, **GitHub**, **HuggingFace**, and **Zhipu** have no representable index. Two stacked bugs interacted:

1. **Stale ProviderIndex.** Saving a non-Preferences provider left the previous `ProviderIndex` value in the param store. On next load, that stale index shadowed the JSON's correct `provider.name` — flipping the selector back to whatever was last set via the Preferences page (typically Anthropic, the first entry).
2. **Switch-to-Custom wiped fields.** The "Custom" preset ships with empty `base_url` and `default_model` strings, and the Settings dialog applied them unconditionally on every provider switch. Switching the dropdown *to* Custom called `setText("")` on the URL and Model fields, erasing whatever you'd typed.

After upgrading: your configuration is restored from the JSON on next load (no manual re-entry needed unless the bug already corrupted the JSON via a Save). Reported by [@xtc0r in issue #12](https://github.com/ghbalf/freecad-ai/issues/12).

The `ParamGet` mirror itself was retired in #99: Edit → Preferences now edits the same profiles as the Settings dialog directly, through `config.json` alone, so there is no separate parameter-store index left to go stale.

### Model not found (404)

The model name in your settings does not match what the provider offers.

**For Ollama**, check available models:

```bash
ollama list
```

Model names are case-sensitive and include the tag, e.g. `qwen3:32b` not `Qwen3`.

**For Anthropic**, current model names include: `claude-sonnet-4-6`, `claude-opus-4-8`.

**For OpenAI**, check model names at [platform.openai.com/docs/models](https://platform.openai.com/docs/models).

---

## Tool Calling Issues

### Pocket cuts in the wrong direction

This is fixed in the latest version. The pocket tool now auto-detects direction by comparing the volume before and after the cut, and reverses if needed.

**If you still see this:** make sure your pocket sketch is placed at the correct offset. For an enclosure with height H and wall thickness T:

![Pocket offset diagram: z=0 vs z=H](https://raw.githubusercontent.com/wiki/ghbalf/freecad-ai/images/pocket-offset.svg)

- Sketch at `offset=H` (top face) -- pocket cuts downward (correct, leaves floor at bottom)
- Sketch at `offset=0` (bottom face) -- pocket cuts upward (wrong, no floor)

The rule of thumb: **place pocket sketches on the face you want to cut from, not the face you want to keep.**

### The model says what it will do, then stops

In Act mode, some models answer "Let me start by creating …" and end the turn without calling a single tool. In a test (December 2026), Mistral's `mistral-medium-3-5` did this every time with reasoning off; the API itself ended the answer, so the workbench had no tool call to run. Two things helped:

- **Turn reasoning on** for the profile (Settings → LLM Provider → **Thinking**, for example `high`). With reasoning, the same model called tools right away.
- **Reply "Go ahead."** The model then starts working.

### Revolution crashes FreeCAD

Revolving a full circle profile (360 degrees) around an axis that passes through the circle can crash FreeCAD. This is a known FreeCAD kernel issue.

**Workaround:** The AI's code validator blocks dangerous revolution patterns. If you encounter this, the AI will use a semicircular arc (`Part.ArcOfCircle`) with a closing line instead of a full `Part.Circle`. This produces the same solid of revolution without the crash.

### "Object not found" errors

FreeCAD may silently rename objects when names conflict. For example, if you request `create_body(label="Body")` and a Body already exists, FreeCAD may name the new one `Body001`.

The AI tools handle this by searching:
1. First by FreeCAD internal Name (e.g. `Body`)
2. Then by Label (e.g. `EnclosureBase`)

**Best practice:** When you have multiple bodies, always use explicit names in your requests: "Pad the sketch in EnclosureBase" rather than just "Pad the sketch".

### Fillet or chamfer fails

Common causes:

- **Edge does not exist.** The edge names changed after a previous operation (e.g. pocketing created new edges). Ask the AI to `measure edges` again.
- **Radius too large.** The fillet radius cannot exceed half the shortest adjacent edge. Reduce the radius.
- **Open geometry.** Fillets require solid geometry. If your shape has gaps, fix them first.

### Symmetric pad does not work

FreeCAD 1.0 uses the property name `Midplane`, not `Symmetric`. This is fixed in the latest version of FreeCAD AI tools. If you see errors about `Symmetric`, update to the latest version.

### Boolean operations fail

`Part::Fuse`, `Part::Cut`, and `Part::Common` require two overlapping or touching solids. If they produce an empty result:

- Check that the objects actually intersect (toggle visibility to see both)
- Check that both objects are valid solids (`Part.CheckShape()`)
- Try increasing the overlap slightly

---

## MCP Issues

### MCP server will not connect

1. **Check the command.** In settings, verify the MCP server command and arguments are correct. The command must be executable.

2. **Check PYTHONHOME.** The FreeCAD AppImage sets `PYTHONHOME` to its bundled Python. This leaks into subprocesses and causes `ModuleNotFoundError: encodings`. The MCP transport strips these automatically, but custom server setups may need manual intervention.

3. **Check the fd 3 wrapper.** When running FreeCAD as an MCP server, use the bash wrapper:
   ```bash
   exec 3>&1 1>&2 && FreeCAD.AppImage -c mcp_server_entry.py
   ```
   FreeCAD prints a banner to stdout before Python starts, which corrupts the JSON-RPC stream. The wrapper redirects stdout to stderr and uses fd 3 for clean protocol communication.

4. **Check the log.** Look for connection errors in the FreeCAD Python console.

5. **`401` or `403` when dialling FreeCAD over HTTP.** These come from the
   workbench's own server, not from your client. `401` (with a
   `WWW-Authenticate: Bearer` header) means a bearer token is configured and
   the client is not presenting it -- add
   `-H "Authorization: Bearer <token>"`. `403` means the `Host` header the
   client dialled is not in **Allowed Host headers**. Both settings are read
   when the server starts, so restart it after changing them. See
   [MCP Integration](MCP-Integration#httpsse-mode-watch-freecad-update-live).

### MCP tools do not appear

MCP tools are loaded lazily on the first Act-mode message. They will not appear in the tool list until you send at least one message in Act mode.

If tools still do not appear, check that the MCP server is listed and enabled in settings, and that it exposes tools via the MCP protocol.

---

## Performance

### Responses are slow

Several factors affect response time:

- **Model size.** Larger models (70B+) are slower. Try a smaller model for iterative design work and switch to a larger model for complex tasks.
- **Ollama cold start.** The first request after loading a model takes extra time. Subsequent requests are faster.
- **Context length.** As the conversation grows, each request processes more tokens. Context compacting triggers automatically at approximately 20,000 tokens when the conversation has more than 6 messages. This is normal.
- **Tool execution.** Some tools (especially `execute_code` with complex scripts) take time in FreeCAD itself, not just the LLM.

### My API bill is higher than I expect

Every turn re-sends the whole conversation *plus* the tool list (~12,500
tokens), so a long Act session is dominated by the repeated part, not by what
you type. Most providers discount a prompt whose opening they have already
seen, but they match it as a prefix — from the first token, stopping at the
first byte that differs — so anything volatile near the front cancels the
discount for everything behind it.

Two settings under **Settings → Behavior** deal with this, both off by default:

1. **Log token usage to the Report view** — measure first. Each reply then
   prints its prompt and completion token counts and the share of the prompt
   that was served from cache.
2. **Optimize prompt for caching** — moves the volatile document state to the
   end of the request so the opening stays identical between turns. Note that
   this may change the assistant's replies, since the model sees the same
   information in a different position.

See [Prompt Caching](Configuration#prompt-caching) in [[Configuration]] for the
full explanation, the caveats, and which providers it helps.

Other things that move the needle: a smaller `context_window` compacts sooner,
[[Tool Reranking]] shrinks the tool list (but varies it per message, which
itself limits caching), and turning off tools entirely in Plan mode removes the
tool list from the request.

### Chat messages disappear

This was a known bug where the chat display wiped on a final-turn LLM error. It is fixed in the latest version. If you see this:

1. Update to the latest version of FreeCAD AI
2. Your conversation is still saved -- use the Load button to recover it
3. If the problem persists, check the FreeCAD Python console for errors

---

## Recovering Work

### The AI changed my model and I want it back

Before every code execution on a **saved** document, FreeCAD AI writes a
recovery snapshot of it. Use **FreeCAD AI -> Restore from Backup...** to list
them and open one.

A restore never writes to your current document. The snapshot is copied to a
path you choose and that copy is opened, labelled `<document> (recovered)`, so
you can compare it against what you have now and keep whichever you want.
Restoring on top of the document the snapshot came from is refused.

Two limits worth knowing before you rely on it:

- **One snapshot per document, overwritten each run.** It is the state
  immediately before the *last* execution, not a history. If the AI has run
  code twice since the change you want back, the snapshot no longer has it.
- **Unsaved documents are not snapshotted.** There is no file to copy. Save
  once before letting the AI work on something you care about.

### Where are the snapshots kept?

In `<FreeCADAI dir>/backups/`, not beside your documents — see
[[Configuration]] for what `<FreeCADAI dir>` resolves to on your platform. The
**Open Backups Folder** button in the restore dialog opens it directly. They
are capped by **Document backups to keep** and **Delete files older than**
in Settings → Behavior → *Saved Files* (`max_backups` and
`max_retention_age_days`), both unlimited by default.

---

## Thinking Mode

### Thinking mode has no effect

Not all models support thinking/reasoning mode. Supported configurations:

| Provider | Models | How it works |
|----------|--------|--------------|
| Anthropic | Claude 3.5+, Claude 4 | `thinking` block with `budget_tokens` |
| Ollama | qwen3 | `/think` and `/no_think` tags in system prompt |
| OpenAI | o1, o3 series | `reasoning_effort` parameter |

**Does NOT work with:**
- Ollama qwen3-coder-next (thinking not supported at all)
- Older models without reasoning capability
- Any model where thinking is not explicitly implemented in the provider adapter

### Extended thinking takes too long

Switch from "extended" to "on" in settings. Extended thinking gives the model a larger token budget for reasoning, which improves quality but increases latency.

---

## Session Management

### How do I resume a previous conversation?

Click the **Load** button in the chat panel footer. A list of your last 20 sessions appears. Click one to restore it.

The conversation loads with the full message history, including tool calls and results. The FreeCAD document state is NOT restored -- you need to have the corresponding document open.

### Where are conversations saved?

```
<FreeCADAI dir>/conversations/
```

Each conversation is a JSON file with timestamps. The latest session is also available at:

```
<FreeCADAI dir>/logs/latest_session.json
```

### Can I export a conversation?

Not directly from the UI, but the JSON files in the conversations directory are human-readable and can be processed with standard tools.

### How do I clear the conversation?

Click the **Clear** button in the chat panel footer. This starts a fresh conversation. The previous conversation is still saved and can be loaded later.

---

## Skills

### Where are skills stored?

```
<FreeCADAI dir>/skills/<skill-name>/SKILL.md
```

Each skill is a Markdown file that describes a multi-step pattern for the AI to follow. See [[Creating Skills]] for how to write your own.

### A skill produces wrong results

Skills are templates, not programs. The AI interprets the skill and may deviate from the exact steps described. If results are wrong:

1. Check that you provided all required parameters
2. Try being more specific in your request
3. Check that the skill file is up to date
4. Report the issue with the full chat log

### How do I create a custom skill?

See [[Creating Skills]] for a complete guide. In short: create a `SKILL.md` file in the skills directory with a structured description of the steps, parameters, and expected tool calls.
