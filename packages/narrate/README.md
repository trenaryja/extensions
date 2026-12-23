# Narrate

Hear Claude Code's responses, or any selected text, read aloud. A [Raycast](https://www.raycast.com) extension for macOS. Speech is generated on your Mac, for free.

## Install

You also need Xcode's command line tools, which Homebrew sets up for you.

```sh
brew install raycast bun uv
```

```sh
git clone https://github.com/trenaryja/extensions.git
cd extensions
bun install
bunx turbo run dev --filter=narrate
```

Once it shows up in Raycast, quit the last command. The extension stays installed.

The first narration takes a while, because it downloads the default voice engine, Kokoro. To skip that, pick a built-in macOS voice in **Choose Voice**.

## Commands

|                          |                                                      |
| ------------------------ | ---------------------------------------------------- |
| **Recent Messages**      | play, summarize or copy recent Claude Code responses |
| **Read Selection**       | read the selected text in any app                    |
| **Choose Voice**         | hear a voice, then set it                            |
| **Playback Status**      | follow along by sentence; select one to jump to it   |
| **Speed Up / Slow Down** | change the speed by 0.25× while it plays             |
| **Stop**                 | stop reading                                         |

Summaries are off by default because they run Claude Code or OpenCode and spend your tokens. Turn them on in the extension's preferences.

The engine is also a command-line tool: see [`narrate-core`](../narrate-core).
