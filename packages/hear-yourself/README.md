# Hear Yourself

Hear your microphone in your headphones in real time, from the macOS menu bar. A [Raycast](https://www.raycast.com) extension with a small Rust audio engine.

## Install

```sh
brew install raycast bun rust
```

```sh
git clone https://github.com/trenaryja/extensions.git
cd extensions
bun install
bunx turbo run dev --filter=hear-yourself
```

Once it shows up in Raycast, quit the last command. The extension stays installed.

## Using it

Two Raycast commands:

- **Hear Yourself** puts the microphone in your menu bar
- **Toggle Monitoring** starts or stops it; give it a hotkey in Raycast's settings

From the menu bar:

- **Input** and **Output**: any connected device, or the system default. The list is current every time you open the menu.
- **Latency**: 16 to 128 frames, 32 by default. Lower is faster; raise it if you hear crackling.
- **Gain**: 50% to 150%

The icon shows what's happening:

| Icon        | Meaning                                                    |
| ----------- | ---------------------------------------------------------- |
| Crossed out | off                                                        |
| Plain       | you're hearing yourself                                    |
| Orange      | paused until an unplugged device comes back                |
| Blue        | your system default changed; open the menu to switch to it |

It never switches devices on its own, so unplugging your headphones can't send your mic to your speakers.
