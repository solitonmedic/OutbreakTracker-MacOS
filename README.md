# Outbreak Status Tracker (MacOS port)

<img width="412" height="880" alt="Screenshot 2026-08-03 at 10 09 08 PM" src="https://github.com/user-attachments/assets/22bce7a2-377c-4c73-8beb-60878e719c52" />


Outbreak Status Tracker ported for macOS built for Apple Silicon and Intel machines.

## Requirements

You will need:

- A Mac running macOS 11 or newer.
- PCSX2 with the Japanese version of Resident Evil Outbreak File 1 or File 2.
- **PINE enabled in PCSX2 on TCP port `28011`.**

PINE is the connection that lets the tracker read information from the game. Leave PCSX2 open, with the game running, while using the tracker.

## How to Use

1. Download the **Outbreak Status Tracker** app from the project’s build page.
2. Move `Outbreak Status Tracker.app` to your Applications folder.
3. Start PCSX2 and open the Japanese game.
4. Confirm that PINE is enabled and listening on port `28011`. Check through `Preferences -> Advanced -> PINE Settings`. Enable the menu tab through `Tools -> Show Advanced Settings` if its not there.
5. Open the tracker app.

### If macOS blocks the app

Because this community build is not signed and notarized by Apple, macOS may show a warning the first time you open it. The usual solution is to Control-click the app in Finder, choose **Open**, and then choose **Open** again.

If macOS still refuses to open it, you can remove the quarantine flag in Terminal. Only do this for a copy of the tracker you trust:

```sh
xattr -dr com.apple.quarantine "$HOME/Downloads/Outbreak Status Tracker.app"
```

Afterward, open the app normally. If you moved it somewhere else, replace the path in the command with the app's actual location.

## Building the app yourself

This is mainly for testing or for people who want to build the latest version from the source code.

You will need:

- Apple’s Command Line Tools. macOS can offer to install these when needed.
- Homebrew with CMake and LuaJIT installed. In Terminal, run:

  ```sh
  brew install cmake luajit
  ```

- LÖVE 11.5 installed as `/Applications/love.app`.

Then:

1. Download or clone this project.
2. Open Terminal.
3. Move into the project folder. For example:

   ```sh
   cd ~/Projects/OutbreakTracker
   ```

4. Build the app:

   ```sh
   ./macos/build-app.sh
   ```

When it's done, `Outbreak Status Tracker.app` will be in the project folder. The app build includes the LÖVE runtime, tracker code, artwork, fonts, native reader, and app icon. It creates a universal app for Apple Silicon and Intel Macs.

## Testing from Terminal

From the project folder, build the Terminal reader with:

```sh
cmake -S macos -B macos/terminal-build-arm64 -DCMAKE_BUILD_TYPE=Release -DCMAKE_OSX_ARCHITECTURES=arm64
cmake --build macos/terminal-build-arm64 --config Release
```

Then run the tracker:

```sh
./macos/run.sh
```

You still need LÖVE installed and PCSX2 connected through PINE on port `28011`.

## Troubleshooting

If the tracker is empty or shows that it cannot connect:

- Make sure PCSX2 is open and the game is running.
- Make sure the game is the Japanese version supported by the tracker.
- Check that PINE is enabled.
- Check that PINE is using TCP port `28011`.
- Start the tracker after PCSX2 is ready.

If the tracker displays old information briefly while moving between rooms, give it a moment to receive the next batch of data from PINE.
