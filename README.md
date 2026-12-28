# AETHERION · Four-layer cinematic synthesizer

Build a patch from up to four layers. Choose an engine for each one, from analog and wavetable synthesis to granular sound and recorded instruments. Give each layer its own filter, envelope and keyboard range.

[Explore AETHERION on Truevined](https://www.truevined.com/plugins/aetherion)

![AETHERION sound page with layer controls, modulation controls and keyboard.](https://pub-6083e6c138814c7ab54752ad53b632a6.r2.dev/aetherion/main-35bb5c819afa.png)

## Listen and browse sound packs

[Listen to AETHERION on Truevined](https://www.truevined.com/plugins/aetherion#plugin-demos) · [Browse sound packs](https://www.truevined.com/plugins/aetherion#plugin-packs)

Audio previews are public. Downloading full WAV and SFZ archives requires a qualifying plugin purchase.

[Download the Windows x64 setup · 1.2.6](https://github.com/canadianeagle/aetherion-updates/releases/download/installer-v1.2.6/AETHERION-1.2.6-Windows-Setup.exe) for free. An activation code unlocks processing. New licenses are currently unavailable. Check [license availability on Truevined](https://www.truevined.com/plugins/aetherion) before installing. The setup is unsigned and Windows may display an unknown publisher warning.

**Setup SHA-256** `2d4879f975830b691f277241561244e481dd93b310e469d65c3beef416e90f72`

## Build a pad that keeps moving

1. Use **Sounds** to preview a recording on a note or a chord. Load it into layer A and check which keys have recorded samples.
2. Choose **Wavetable** for layer B. Give it a slower amp attack so the recording speaks first.
3. In the modulation matrix, route Macro 1 to **Layer B Cutoff**. Turn it while holding a chord to bring the brighter layer forward.

![AETHERION browser showing recorded sound packs in the sound library.](https://pub-6083e6c138814c7ab54752ad53b632a6.r2.dev/aetherion/library-a9c07a9e894c.png)

Some presets depend on separate sound packs. In **Library**, choose **Install pack files** for the matching `.aepack`. Open **Credits** for its sources, license and modifications.

## Installation and activation

AETHERION runs as a VST3 plug-in or desktop app on Windows 10 and 11 x64 with Microsoft Edge WebView2. Sign in with the account used for purchase to access owner downloads and activation. When prompted, enter the activation code in the plug-in’s **About** panel.

## Signed updates

[GitHub Releases](https://github.com/canadianeagle/aetherion-updates/releases) carries the Ed25519-signed `update-windows-x64.json` manifest. It identifies the version, installer size and SHA-256 checksum. The installer for version 1.2.5 is unsigned. Its manifest records a null publisher certificate fingerprint, so Windows may show an unknown publisher warning. The signed update channel and the public setup use separate release tags. Compare the downloaded setup with the checksum above.

Choose **Watch → Custom → Releases** on GitHub to follow new versions.
