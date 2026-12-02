<div align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/seatora.png">
    <img src="assets/seatora-studio.gif" width="144" height="144" alt="Three AI makers drawing a mountain, sun and hillside together">
  </picture>
  <h1>Seatora</h1>
  <p><strong>Turn a discussion into a webpage your reader can actually try.</strong></p>
  <p>macOS · Windows &nbsp;｜&nbsp; Local-first &nbsp;｜&nbsp; Bring your own AI</p>
  <p><a href="https://github.com/ababdotai/seatora-releases/releases/latest">Download</a> · <a href="#getting-started">Getting started</a> · <a href="https://github.com/ababdotai/seatora-releases/issues">Feedback</a> · <a href="README.zh-CN.md">中文</a></p>
</div>

## What you can do in v0.1.8

- **Follow a point through a group discussion.** Invite two companions and ask one to explain a claim and the other to test it with an example. A reply can quote a specific phrase. Click the quote to jump to the original. A companion with nothing to add can leave a quiet acknowledgment beneath it.
- **Choose where a follow-up belongs.** Select a passage and choose **引用** to bring it into the main chat, **回复** to ask about it in a side thread, or **摘记** to save it. Use the tick marks along the left edge to jump back to an earlier question. Press **Tab** to accept a gray input suggestion when it says what you had in mind.
- **Check a source while reading.** Search results appear above the reply in the order they were found. Open a citation or a link from the conversation to read it in the built-in browser on the right.
- **Organize recent discussions.** Sort by activity, creation date or title. Filter the list, select the matching rooms, and export them as Markdown or review their titles before deleting them.

These features are available in the [v0.1.8 desktop release](https://github.com/ababdotai/seatora-releases/releases/tag/v0.1.8).

## What can a page explain?

Imagine explaining a job queue to a new teammate. “The server immediately acknowledges the request” sounds reassuring. How long until the work is actually done? Give Seatora your notes and ask a companion to make a page where readers can predict the answer, then change the queue length to test it.

| Jobs ahead | Acknowledged | My job starts | My job finishes |
| --- | --- | --- | --- |
| 0 | Around 0 s | 0 s | 2 s |
| 3 | Around 0 s | 6 s | 8 s |

Assume one worker, two seconds per job, and negligible transport and enqueue times. Three extra jobs barely change the acknowledgment time, yet completion moves six seconds later.

![The Seatora desktop app showing the original discussion, a DeepSeek creation and its interactive quiz side by side. The interface shown is in Chinese.](assets/workspace.webp)

## Getting started

1. **Connect a companion.** Open connection settings (连接设置) and configure a model API or a locally installed, signed-in Codex or Claude Code CLI. Start a discussion and pick a companion.
2. **Bring your material.** Paste an idea, a Markdown passage or a technical brief. To build on an existing conversation, open its title menu and select 用讨论创作网页. Say who will read the page and what question they should be able to answer.
3. **Try the page and revise it.** Open the work from a reply and test it beside the conversation. Select 修订此版本 on the version you want to change. The room’s shelf (作品) opens the latest version. The original message opens the version it introduced.

Try this as your first message:

> Make a page for an engineer learning about queues. One worker takes two seconds per job. Ask the reader when their job will finish with three jobs ahead. Then let them change the queue length and compare acknowledgment time with completion time.

## What stays in a room?

| In the room | What you can do |
| --- | --- |
| **Companions** | Invite a second opinion with shared context, or ask someone to read independently. Turn on team mode to arrange roles for a particular turn. |
| **Topics and notes** | Branch into a topic from a message. Save a reply as a note and find it again at the top of the room. |
| **Works and versions** | Keep several pages in the same room. Each has its own revision history on the shelf. |
| **Markdown export** | Use 导出讨论 in the title menu to take the written discussion with you. |

## Development preview · Who speaks next?

The development build uses Perplexity Decider v1.3 through OpenRouter to coordinate a shared conversation. It chooses the first speaker, reads the reply, then decides whether another companion has a specific reason to speak. Each companion writes its own reply. The desktop installers linked above are still on v0.1.8.

In one test, GPT drafted a sign telling people to take only food with a sharing label. DeepSeek asked who would supply the labels and where to find them. GPT revised the sign so owners could simply write “Take me” on the packaging. In the same room, a request for a single bread-themed cat name ended after one answer, *Pineapple Bun* (菠萝包).

The preview requires an OpenRouter key. With **工具 → 群聊接话** enabled, send a message to at least two shared-context companions. Expand **发言记录** under your message to see who spoke, which words prompted a follow-up, and why the exchange ended. An ordinary discussion allows up to three AI turns per message. You can also ask each companion to answer once or use **@** to choose a recipient yourself.

## Install and update

Download an installer from the assets on the [latest release](https://github.com/ababdotai/seatora-releases/releases/latest).

| Computer | Installation |
| --- | --- |
| Apple silicon Mac | Open the file ending in `macOS-arm64.dmg` and drag Seatora into Applications. |
| Windows x64 | Run the installer ending in `Windows-x64-Setup.exe`. |

The Mac application is ad-hoc signed and has not been notarized by Apple. The Windows installer is unsigned.

<img src="assets/update-download.svg" alt="White download symbol on a green circle" width="34" align="left">

Seatora checks on each launch and every 24 hours while running. Click the circular arrow above Settings to check at any time. When an update is available, the arrow becomes a green download icon. Click it to see the version, then choose Download and a save location. Starting with v0.1.3, once the file size and SHA-256 match, Seatora automatically opens the disk image on macOS or starts the setup wizard on Windows. Finish installing in that window. If the installer cannot open, you can still reveal the file.

<br clear="all">

## Where does my work go?

Discussions, notes and generated pages live in a local database on your computer. When you ask for a reply or a page, relevant context goes to your selected model service or local CLI. If you enable web search or image generation, those services receive the search query or illustration prompt. Downloading Seatora requires no account. Your model provider determines its own account requirements and charges.

When input suggestions are enabled, the prediction model receives your draft and relevant excerpts from the current chat or thread. In the development preview, group turn-taking also sends OpenRouter an excerpt of the current question, the candidate speakers’ roles and relevant AI reply excerpts. You can turn group turn-taking off in Tools.
