<p align="center">
  <img src="docs/demo.gif" width="820"
       alt="A clownfish and a crab move through an underwater scene drawn in characters">
</p>

# ASCII Reef for Linux

An animated ASCII aquarium and screensaver for Linux, adapted from [a0s/ascii-reef](https://github.com/a0s/ascii-reef), originally built for macOS. A clownfish swims among anemone arms while a crab explores the seabed. A second scene puts the crab in an aquarium with sea grass, stones, a clam and bubbles.

The scenes are simulated on every frame, not played from a video. This port reuses the original Swift simulation and renders the character grid with SDL2, Cairo and OpenGL ES. It can show a different scene on each display and play the original ambient loop.

<p align="center">
  <img src="docs/screenshot.png" width="820"
       alt="A clownfish and a crab in an ASCII reef">
</p>

## Build and run

You need a Linux Swift toolchain with Foundation, GNU Make 4.3+, a C compiler, `pkg-config`, SDL2, Cairo and OpenGL ES 3.0. libmpv is optional and enables audio.

```sh
git clone https://github.com/crisdias/ascii-reef.git
cd ascii-reef
make -C linux -j2
build/linux/ascii-reef --scene reef
```

Press **Esc** or **Q** to close the window. For toolchain setup, dependencies and build options, see the [Linux guide](linux/README.md).

## Screensaver

```sh
build/linux/ascii-reef --screensaver --scene random --mute
```

The screensaver opens on every active display and exits with **Enter** or **Esc**. The `--mute` option disables the ambient track; omit it to enable audio when libmpv was available during the build.

For automatic activation and lock-screen integration on Omarchy, follow the [Omarchy guide](linux/omarchy/README.md). That integration is optional and currently targets Omarchy 4.6.0-1.

## Preferences

Create `~/.config/ascii-reef/config.json` to set persistent preferences:

```json
{
  "mouse_dismiss": false,
  "show_hud": false
}
```

Set `mouse_dismiss` to `true` to close the screensaver when using the mouse. Set `show_hud` to `false` to hide the status line, including FPS. Without a configuration file, mouse dismissal is off and the status line is shown. The file is read when the program starts.

Run `build/linux/ascii-reef --help` for options including scenes, fish count, character size and volume. The [Linux guide](linux/README.md) also covers deterministic captures, tests and known limitations.

## Credits and license

ASCII Reef was created by the author and contributors of [a0s/ascii-reef](https://github.com/a0s/ascii-reef). This fork adapts their macOS project for Linux. The Linux port was developed with OpenAI GPT-6.2 Astra in Codex; GPT-6.2 Sol assisted with the Omarchy integration and review.

Released under the original [MIT license](LICENSE).
