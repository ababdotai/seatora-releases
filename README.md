# Seatora — Code-native Visual Storytelling

Seatora is a **Creative Intelligence** workbench. Bring an idea, a report or an unresolved discussion into a **Shared Creative Workspace**. Decide with your AI companions who you want to reach and what they need to understand, then turn the idea into a page your reader can explore.

![The AI Companions gallery in Seatora, with illustrated characters, their voices and invitations to join a room](docs/screenshots/ai-companions.png)

*The companion gallery in the development build. Choose a partner by how she thinks or invite a fresh reader to try your work.* [Character artist ZipZipPipe](https://www.pixiv.net/users/18604994) · [DeepSeek character and illustration credits](https://www.bilibili.com/video/BV1tE9XBbErS/)

[Download the desktop app](https://github.com/ababdotai/seatora-releases/releases/latest) · [User guide](#user-guide) · [Developer guide](#developer-guide) · [中文](README.zh-CN.md) · [Feedback](https://github.com/ababdotai/seatora-releases/issues)

## User guide

### Start with a question

1. Open **连接设置** and connect a model API, or use a locally signed-in Codex (GPT) or Claude Code (Claude). Test the connection and save it. The test sends a short question and may incur a small charge.
2. Start a discussion and pick a **Creator** to host. You can leave the title blank. Paste your material or attach a file and tell your companion who will read it and what you want them to understand.
3. Ask for a page, or select **用讨论创作网页** from the room menu. The Creator can clarify the audience with an interactive card. Open the result beside the conversation. **作品** holds the room’s works and versions. A link in a message opens the version it introduced, which you can revise.

![A discussion beside a working queue simulation, showing why the fourth job finishes at eight seconds](docs/screenshots/queue-workspace.png)

*Ask a new engineer to predict when their job will finish, then change the number of jobs ahead. The acknowledgment stays immediate while the completion time changes.*

**Interactive webpages are available today.** Video and live presentations are future creative formats. In a film, the camera could follow the job after its acknowledgment. In a live presentation, the speaker could pause there and ask the audience to predict what happens next.

### Work with your companions

| What you want to do | How it works |
| --- | --- |
| Pick a reader | The gallery has 12 companions. Invite up to six seats per room. A shared seat sees the public room history. An independent reader gets the current question and only the notes you chose. |
| Let the group talk | Send to the room or use **@** for a specific reply. In the development build, **工具 → 群聊接话** uses OpenRouter and Perplexity Decider v1.3 to choose who answers, what they quote and when to stop. Expand **发言记录** to see the decisions. |
| Assign work | Turn on **团队分工** for a proposed team. Reassign the creator, verifier or reader as needed. YOLO runs the agreed steps automatically. |
| Ask a side question | Select text and choose **引用** to quote it in the main chat, **回复** to open a separate topic, or **摘记** to save a passage. |
| Try an interactive answer | Ask for a ten-minute talk with adjustable timings. Edit steps, operate sliders and see local calculations. Submit your choices to the companion for another version. Each reply retains its own snapshot. |
| Check evidence | Enable web search in Tools. Open a citation to read the source beside the discussion. Creator illustrations can use a configured OpenAI connection and are billed separately. |
| Attach material | Paste screenshots or attach files, up to 32 MB per message. The delivery indicator shows whether the companion received the original, extracted text or only file information. |
| Return to a thought | Click a tick beside the chat to jump to an earlier question. Search, sort, branch, export or delete rooms. Press Tab to accept a gray input suggestion. |

### Where your work lives

Discussions, notes, works and attachments are stored locally. Browser and desktop workspaces have separate databases. Your chosen model receives only the material allowed for that seat. A suggestion request includes the current draft and relevant excerpts. Group turn-taking sends OpenRouter the current question excerpt, seat roles and relevant replies. Web search sends keywords or the selected URL to DeepSeek. Keys entered in the UI stay in the local service’s memory. Use environment variables for persistent credentials.

### Install and update

Download an installer from the assets on the [latest release](https://github.com/ababdotai/seatora-releases/releases/latest).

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

Open the workbench on port 5178. Vite proxies the local API on port 4318. Run `npm run desktop` for Electron or stop development services and run `npm run build` followed by `npm start` for the production web build. With the local API running, create the example pictured above and open its work card from the recent rooms list. The example runs offline.

```sh
curl -X POST http://127.0.0.1:4318/api/rooms \
  -H 'Content-Type: application/json' -H 'X-Seatora: local' \
  -d '{"example":"queue"}'
```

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
