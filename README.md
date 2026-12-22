# ClippingPro on your device

Free programs that cut, edit and render ClippingPro clips on your own computer, and an MCP server so an AI app (Claude Code, Claude Desktop) can do it for you.

This repository holds **release builds only**. The source is not published here.

> **Unsigned test build.** These programs are not signed or notarized by Apple yet, so macOS blocks them until you allow them (step 3). Download them only from this repository's [Releases](https://github.com/sidsrbh/clippingpro-device/releases) page, and check the SHA-256 against the one listed with the release.

| Platform | File |
|---|---|
| macOS, Apple silicon (M1 or later) | `clippingpro-device-macos-arm64.zip` |

The zip holds three programs and a `fonts` folder. Keep them all in one folder:

| In the zip | What it is |
|---|---|
| `clippingpro` | The command line |
| `clippingpro-mcp` | The MCP server your AI app talks to (stdio) |
| `nandi-device` | The worker that runs the engine; started for you |
| `fonts/` | The faces captions and titles are drawn in (114 open-licence fonts; see `fonts/FONTS.md`). Without it, text is drawn in your Mac's own fonts and `clippingpro doctor` says `fonts_missing` |

## Set up on a Mac

1. Download `clippingpro-device-macos-arm64.zip` from the [latest release](https://github.com/sidsrbh/clippingpro-device/releases/latest).
2. Unzip it and check its hash:

   ```sh
   mkdir -p ~/ClippingPro/bin && unzip -o ~/Downloads/clippingpro-device-macos-arm64.zip -d ~/ClippingPro/bin
   shasum -a 256 ~/Downloads/clippingpro-device-macos-arm64.zip   # must match the release's SHA-256
   ```

3. Let macOS open the programs (only for the file from this page):

   ```sh
   xattr -dr com.apple.quarantine ~/ClippingPro/bin
   ```

4. Install FFmpeg, if you don't have it: `brew install ffmpeg`.
5. Add it to Claude Code:

   ```sh
   claude mcp add clippingpro-device --scope user \
     -e FFMPEG_PATH=$(brew --prefix)/bin/ffmpeg \
     -e FFPROBE_PATH=$(brew --prefix)/bin/ffprobe \
     -- ~/ClippingPro/bin/clippingpro-mcp
   ```

   For Claude Desktop, put the same command and variables in its MCP settings under `mcpServers`, with full paths instead of `~` and `$(brew --prefix)`.
6. Allow one folder. It asks you to type the folder's name; the AI app can't do this for you:

   ```sh
   mkdir -p ~/ClippingPro/work
   ~/ClippingPro/bin/clippingpro workspace grant ~/ClippingPro/work --allow read,edit,render,export,cloud
   ```

7. Optional: link your ClippingPro account, to send videos to the server and finished films to the website. Paste an API key from **Settings → API keys** when asked; it is kept in the Mac's keychain.

   ```sh
   ~/ClippingPro/bin/clippingpro cloud link --server https://clipgen-gateway-wghlj5gfqq-el.a.run.app/mcp
   ```

8. Check: `~/ClippingPro/bin/clippingpro doctor`.

Then ask your AI app, for example: *find the best short in ~/ClippingPro/work/talk.mp4*.

## Good to know

- Work on your Mac is free. Credits are used only when the program asks the server for something (finding moments, a server prepare), at the same prices and approvals as the website. Every paid step shows its price first and waits for your yes.
- Sources: files on your Mac, or videos in your Google Drive.
- 4K videos, true upscale and depth effects still need the server.
- Full connection guide: https://clippingpro.in/connect-ai
