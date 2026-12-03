<p align="center"><img src="assets/seatora-mark.png" width="48" height="48" alt=""></p>

<h1 align="center">Seatora</h1>

<p align="center">
  <strong>Pull up a chair and create with AI.</strong><br>
  One companion sketches a first draft. Another plays devil’s advocate. Together you decide which ideas make the next version.
</p>

<p align="center">
  <a href="#work-with-your-companions"><img src="docs/badges/multi-agent-en.svg" alt="Multi-Agent"></a>
  <a href="#work-with-your-companions"><img src="docs/badges/generative-ui-en.svg" alt="Generative UI"></a>
  <a href="#where-your-work-lives"><img src="docs/badges/local-first-en.svg" alt="Local-first"></a>
  <a href="#creative-directions"><img src="docs/badges/rsi-en.svg" alt="RSI"></a>
  <a href="#creative-directions"><img src="docs/badges/code2video-en.svg" alt="Code2Video"></a>
</p>

<p align="center"><a href="https://github.com/ababdotai/seatora-releases/releases/latest"><strong>Get started!</strong></a> · <a href="#user-guide">User guide</a> · <a href="README.zh-CN.md">Chinese edition</a></p>

![A branched discussion with a revision draft and a CSV attachment beside an interactive phone preview](docs/screenshots/queue-workspace.png)

## User guide

### Start with a question

1. Open connection settings and connect a model, or choose a locally signed-in Codex or Claude Code client. Test the connection and save it. The test sends a short prompt and may incur a small charge.
2. Start a discussion. Share your idea, paste some notes or attach a file. Tell the host who will read the page and what they should be able to explain afterward. You can leave the room title blank.
3. Ask the host to make an interactive page, or choose the page creation option from the room menu. In the development build, the preview opens beside the conversation as the page takes shape. A page card takes you back to the version from that reply. Use the pencil in the preview toolbar to revise it.

### Share a version

In the development build, use the share button in the preview toolbar. Confirm with an author publishing key and copy the link. Readers can try that version in their browser. Sharing uploads the finished page, its images and public citations. Revoking the link disables access through that address.

### Work with your companions

DeepSeek likes to pick apart assumptions. Claude reads like an editor with a pencil. Invite the companion whose questions you want to hear.

![The companion gallery with illustrated character cards and invitations](docs/screenshots/ai-companions.png)

[Character artist ZipZipPipe](https://www.pixiv.net/users/18604994) · [DeepSeek character and illustration credits](https://www.bilibili.com/video/BV1tE9XBbErS/)

| What you want to do | How it works |
| --- | --- |
| Pick a reader | The gallery has 12 companions. Invite up to six seats per room. A shared seat sees the public room history. An independent reader gets the current question and only the notes you chose. |
| Let the group talk | Send to the room or use **@** for a specific reply. In the development build, the group turn-taking tool uses OpenRouter and Perplexity Decider v1.3 to choose who answers, what they quote and when to stop. Open the turn log below your message to see why a companion spoke. |
| Assign work | Enable team assignments to see the host’s proposed team. Reassign the creator, verifier or reader as needed. YOLO runs the agreed steps automatically. |
| Ask a side question | Select a passage to quote it in the main chat, reply in a side thread or save it as a note. |
| Try an interactive answer | Adjust steps and sliders in the reply to see the results change. Submit your choices to the companion for another version. Each reply retains its own snapshot. |
| Check evidence | Enable web search in Tools. Open a citation to read the source beside the discussion. Creator illustrations can use a configured OpenAI connection and are billed separately. |
| Attach material | Paste screenshots or attach files, up to 32 MB per message. The delivery indicator shows whether the companion received the original, extracted text or only file information. |
| Return to a thought | Click a tick beside the chat to jump to an earlier question. In the development build, use the branch button beneath a message to take that conversation in a new direction. You can search, sort, export or delete rooms. Press Tab to accept a gray input suggestion. |

### Creative directions

- **Recursive Self-Improvement (RSI)** asks whether a team can learn from each round of feedback and bring what it learns to the next piece.
- **Code2Video** would give a work another form. Timing, motion and camera cues expressed in code could turn an interactive piece into a short film.

### Where your work lives

Discussions, notes, works and attachments are stored locally. Browser and desktop workspaces have separate databases. Your chosen model receives only the material allowed for that seat. A suggestion request includes the current draft and relevant excerpts. Group turn-taking sends OpenRouter the current question excerpt, seat roles and relevant replies. Web search sends keywords or the selected URL to DeepSeek. Keys entered in the UI stay in the local service’s memory. Use environment variables for persistent credentials.

### Install and update

Download an installer from the [latest release](https://github.com/ababdotai/seatora-releases/releases/latest). You can report installation problems in the [issue tracker](https://github.com/ababdotai/seatora-releases/issues).

| Computer | Installation |
| --- | --- |
| Apple silicon Mac | Open the file ending in `macOS-arm64.dmg` and drag Seatora into Applications. |
| Windows x64 | Run the installer ending in `Windows-x64-Setup.exe`. |

The Mac application is ad-hoc signed and has not been notarized by Apple. The Windows installer is unsigned.

<img src="assets/update-download.svg" alt="White download symbol on a green circle" width="34" align="left">

Seatora checks on each launch and every 24 hours while running. Click the circular arrow above Settings to check at any time. When an update is available, the arrow becomes a green download icon. Click it to see the version, then choose Download and a save location. Starting with v0.1.3, once the file size and SHA-256 match, Seatora automatically opens the disk image on macOS or starts the setup wizard on Windows. Finish installing in that window. If the installer cannot open, you can still reveal the file.

<br clear="all">

## Developer guide

### Run from source

Run these commands in a Seatora source checkout with Node.js 22.13 or later. This distribution repository hosts the desktop installers.

```sh
npm ci
npm run dev
```

Open the workbench on port 5178. Vite proxies the local API on port 4318. Run `npm run desktop` for Electron or stop development services and run `npm run build` followed by `npm start` for the production web build.

### Roles, artifacts and chat

The Creator receives the author’s intent, source material and audience. Seatora validates the resulting page description and renders HTML, CSS and JavaScript. The bundled UI/UX Pro Max design library uses Python 3. Each version records the design and illustration choices actually used.

A Fresh Eyes Audience works only from reader-visible material and an audience profile. A Verifier checks specific claims against authorized evidence. A Reviser takes feedback and the permitted scope of change. One Creator can finish a work alone. Reader-led explanations, block-level collaborative annotation and an activity feed are design directions.

Seatora streams A2UI component updates into the current reply and sends standard actions to the originating seat. Each revision appears in a new reply. In a shared chat the development build runs a turn-taking decision after each actual answer, ordinarily allowing up to three companion turns per user message. If the user asks everyone to respond, each may answer once. Without the decision service, seats respond in order. With a configured key, `node scripts/check-discussion-floor.mjs` runs eight conversations against the real decider.

### Models, tools and local data

OpenAI-compatible and Anthropic Messages connections support streamed replies. Use HTTPS for remote endpoints. Copy `.env.example` to `.env` in a source checkout or export credentials before launch. Existing process variables take precedence. The macOS app reads exported settings from the interactive login shell. Restart after changing variables, then test and save the selected model.

<details>
<summary>Provider key names in lookup order</summary>

| Service | Preferred variable | Aliases |
| --- | --- | --- |
| GPT | `OPENAI_API_KEY` | `GPT_API_KEY`, `CHATGPT_API_KEY`, `OPENAI_KEY`, `OPENAI_APIKEY`, `GPT_KEY` |
| Claude | `ANTHROPIC_API_KEY` | `ANTHROPIC_AUTH_TOKEN`, `CLAUDE_API_KEY`, `ANTHROPIC_KEY`, `ANTHROPIC_APIKEY`, `CLAUDE_KEY` |
| Gemini | `GOOGLE_API_KEY` | `GEMINI_API_KEY`, `GOOGLE_GENERATIVE_AI_API_KEY`, `GEMINI_KEY`, `GEMINI_APIKEY` |
| DeepSeek | `DEEPSEEK_API_KEY` | `DEEP_SEEK_API_KEY`, `DEEPSEEK_KEY`, `DEEPSEEK_APIKEY` |
| Qwen | `DASHSCOPE_API_KEY` | `ALIBABA_API_KEY`, `QWEN_API_KEY`, `DASHSCOPE_KEY`, `DASHSCOPE_APIKEY`, `QWEN_KEY` |
| Zhipu China | `ZAI_API_KEY` | `ZHIPUAI_API_KEY`, `ZHIPU_API_KEY`, `BIGMODEL_API_KEY`, `GLM_API_KEY`, `GLM_KEY`, `GLM_APIKEY` |
| Kimi · Moonshot | `MOONSHOT_API_KEY` | `MOONSHOTAI_API_KEY`, `MOONSHOT_KEY`, `MOONSHOT_APIKEY` |
| Seed | `ARK_API_KEY` | `VOLCANO_ENGINE_API_KEY`, `VOLCENGINE_API_KEY`, `DOUBAO_API_KEY`, `ARK_APIKEY`, `DOUBAO_KEY` |
| MiniMax | `MINIMAX_API_KEY` | `MINI_MAX_API_KEY`, `MINIMAX_KEY`, `MINIMAX_APIKEY` |
| Grok | `XAI_API_KEY` | `GROK_API_KEY`, `XAI_KEY`, `XAI_APIKEY`, `GROK_KEY` |
| Meta | `MODEL_API_KEY` | `META_MODEL_API_KEY`, `MUSE_SPARK_API_KEY` |
| Mistral | `MISTRAL_API_KEY` | `MISTRALAI_API_KEY`, `MISTRAL_KEY`, `MISTRAL_APIKEY` |
| Kimi Coding | `KIMI_API_KEY` | `KIMI_CODE_API_KEY`, `KIMI_CODING_API_KEY` |
| OpenRouter | `OPENROUTER_API_KEY` | `OPENROUTER_KEY`, `OPENROUTER_APIKEY`, `OPEN_ROUTER_API_KEY` |
| ZenMux | `ZENMUX_API_KEY` | `ZENMUX_KEY`, `ZENMUX_APIKEY`, `ZEN_MUX_API_KEY` |
| SiliconFlow | `SILICONFLOW_API_KEY` | `SILICONFLOW_KEY`, `SILICONFLOW_APIKEY`, `SILICON_FLOW_API_KEY` |

</details>

Web search uses the dedicated search key or a matching official DeepSeek connection. Group turn-taking uses an OpenRouter connection or `OPENROUTER_API_KEY`. Illustrations use an official OpenAI connection or `OPENAI_API_KEY`. You can also sign into `claude` or `codex` locally and pick that client in connection settings. Each CLI call uses an isolated working directory and the seat’s permitted context.

The web database lives in `.data/seatora.sqlite`. Set `SEATORA_DATA_DIR` to override it. The desktop app uses Electron’s `userData/workspace`. Stop the service before backing up the full directory. Search and model requests support HTTP/HTTPS proxy variables, `NO_PROXY` and macOS system proxies. The local API checks Host, Origin and a mutation header and is intended for a single local user.

### Test and distribute

```sh
npm test
npm run build
npm run test:e2e
npm run test:desktop
```

API and browser tests use local fixtures. Desktop updates use a tagged GitHub release, installer size and SHA-256. Generate `seatora-update.json` with `scripts/release-manifest.mjs` from the final installers and include it in the same release.
