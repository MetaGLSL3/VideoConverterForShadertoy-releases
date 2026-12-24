<div align="center">

<img src="assets/ui/svg/logo.svg" width="96" alt="Video converter for Shaders logo">

# Video converter for Shaders

### Turn Shadertoy shaders into flawless MP4 videos.

Load a shader. Press play. Export in up to 8K-class dimensions with sound, motion blur and browser-accurate rendering.

![Windows 10 / 11](https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-1f2937?style=for-the-badge&logo=windows&logoColor=white)
![H.264 MP4](https://img.shields.io/badge/Output-H.264%20MP4%20%2B%20AAC-364c85?style=for-the-badge)
![Version](https://img.shields.io/badge/Version-3.1.0-7e8a96?style=for-the-badge)

<br>

<img src="assets/screenshots/02-shader-preview.png" width="780" alt="Video converter for Shaders previewing a shader">

</div>

<br>

---

## Why you will love it

**Everything between a shader and a finished video, in one polished window.**
Bring in a shader from Shadertoy or from a file, watch it live, choose your size, frame rate and sound, and receive a smooth, share-ready MP4. No capture software, no screen recording, no dropped frames: every frame is rendered exactly, one after the other.

| | |
|---|---|
| **Frame-perfect** | Exports are rendered frame by frame, so the video is identical every time, whatever the speed of your computer. |
| **Browser-accurate** | The ANGLE renderer behaves like the Shadertoy page in your browser, so the video is close to what you see on the website. It is the default since version 2.0.0. |
| **Up to 2160p and beyond** | From 480p to 4K, or any custom size up to 8192 pixels per side. |
| **Sound included** | Add a music file, use the shader's own generated sound, or mix both with independent volume. |
| **Batch ready** | Export a whole collection of shaders in a single run. |
| **Private by design** | Nothing is uploaded. The only network traffic goes to shadertoy.com, to fetch shaders and their media. |

---

## Screenshots

<table>
<tr>
<td align="center" width="50%">
<img src="assets/screenshots/01-start-screen.png" alt="Start screen, ready to load a shader"><br>
<sub><b>Start screen</b> — everything you need, nothing you do not.</sub>
</td>
<td align="center" width="50%">
<img src="assets/screenshots/02-shader-preview.png" alt="A shader running in the live preview"><br>
<sub><b>Live preview</b> — play, pause, restart and seek through your shader.</sub>
</td>
</tr>
<tr>
<td align="center" width="50%">
<img src="assets/screenshots/03-audio-options.png" alt="An audio file loaded with the export options"><br>
<sub><b>Audio and export options</b> — the video length follows your music.</sub>
</td>
<td align="center" width="50%">
<img src="assets/screenshots/04-export-progress.png" alt="An export in progress"><br>
<sub><b>Export in progress</b> — live progress, frame count and time remaining.</sub>
</td>
</tr>
</table>

<table>
<tr>
<td align="center" width="50%">
<img src="assets/screenshots/05-enlarged-preview.png" alt="The enlarged preview window"><br>
<sub><b>Enlarged preview</b> — a separate 800 × 450 window for a sharper picture.</sub>
</td>
<td align="center" width="50%">
<img src="assets/screenshots/06-hlsl-shader.png" alt="An HLSL shader loaded and recognized"><br>
<sub><b>HLSL</b> — recognized from the code and shown in the shader summary.</sub>
</td>
</tr>
<tr>
<td align="center" width="50%">
<img src="assets/screenshots/07-wgsl-shader.png" alt="A WGSL shader loaded and recognized"><br>
<sub><b>WGSL</b> — translated and rendered like any other shader.</sub>
</td>
<td align="center" width="50%">
<img src="assets/screenshots/08-uniforms-dialog.png" alt="The Uniforms dialog of a native GLSL shader"><br>
<sub><b>Uniforms</b> — set the values a native shader declares.</sub>
</td>
</tr>
<tr>
<td align="center" width="50%">
<img src="assets/screenshots/09-uniforms-applied.png" alt="A native shader drawn with the values set in the Uniforms dialog"><br>
<sub><b>Applied</b> — the preview and every export use the values you set.</sub>
</td>
<td align="center" width="50%">
<img src="assets/screenshots/10-settings-tab.png" alt="The Settings tab of the right panel"><br>
<sub><b>Tabs</b> — settings, inputs, queue and more, inside the window.</sub>
</td>
</tr>
<tr>
<td align="center" colspan="2">
<img src="assets/screenshots/11-screenshot-tab.png" width="450" alt="The Screenshot tab with its formats and destinations"><br>
<sub><b>Screenshot</b> — PNG, JPEG, BMP or TIFF, at the moment you choose, saved or copied to the clipboard.</sub>
</td>
</tr>
<tr>
<td align="center" colspan="2">
<img src="assets/screenshots/12-code-editor.png" width="450" alt="The Edit tab with an error listed under the code"><br>
<sub><b>Code editor</b> — change the shader while you watch it; a wrong code changes nothing and its errors are listed.</sub>
</td>
</tr>
</table>

---

## Features

### Load shaders your way

- **Load shader** — open a Shadertoy export file. A file holding several shaders asks you which one to load.
- **Load from Shadertoy** — type a six-character shader ID or paste a shadertoy.com `/view/` address to import a shader directly.
- **Paste shader code** — paste the code of a shader straight from your clipboard.
- **Shader files** — open `.glsl` and `.frag` files, and choose local pictures for the image inputs the shader refers to.
- **Drag and drop** — drop a `.json`, `.glsl` or `.frag` file onto the window.
- **Pages** — the navigation bar opens pages for the export options, a code editor, a screenshot page, the export queue, the inputs, the settings and the About page, so everything stays in one window.
- **Older exports welcome** — files from earlier Shadertoy versions open without any extra step.
- **Shader details** — see the shader's title, author and the passes it uses.
- **Secure key storage** — your Shadertoy key is stored encrypted for your Windows account, never shown again and never included in messages. Direct import requires the shader to be published with the *Public + API* option; file import is always available.

### Faithful Shadertoy rendering

- **Image, Common and Buffer A to D passes**, including shaders that read their own previous frame.
- **Cubemap pass** — six 1024 × 1024 faces, readable by every other pass.
- **Sound pass** — shaders that generate their own music, up to 180 seconds.
- **All the usual inputs** — pictures, cubemaps, 3D volumes, keyboard, buffers, videos and music, with filtering, wrapping, vertical flip and sRGB handling.
- **Full-precision buffers** — 32-bit floating-point accuracy, with a warning if your graphics card falls back to 16 bits.
- **Smooth texture filtering** — anisotropic filtering up to 16× when your graphics card supports it.
- **Every Shadertoy variable** — resolution, time, frame number, frame rate, mouse, date, channel time and size, and sample rate.
- **Clear error reports** — if a shader does not compile, every failing pass is listed with its line number.
- **Early warnings** — you are told in advance when a shader is very heavy or would probably not run on shadertoy.com.

### Live preview

- **Play, pause and restart** at any moment.
- **Timeline slider** — jump anywhere in your shader; earlier frames are replayed so multi-pass shaders stay correct.
- **Live readout** — shader time, frame number, measured frames per second and the renderer in use.
- **Interactive mouse and keyboard** — try your shader exactly as you would on the website.
- **Freeze iDate at start** — lock the date and time to the moment the export begins.

### Video export

| Option | Choices |
|---|---|
| **Duration** | 30, 60, 90, 120, 180 or 300 seconds · custom from 0.1 second to 24 hours · or follow the length of your audio |
| **Time range** | Export only the part between a start time and an end time |
| **Resolution** | 480p · 720p · 1080p · 1440p · 2160p · custom even dimensions from 2 to 8192 pixels per side |
| **Aspect ratio** | 16:9 · 9:16 · 1:1 · 4:3 · 21:9 |
| **Frame rate** | 24 · 25 · 30 · 50 · 60 · 120 fps · or any custom value from 1 to 120 |
| **Shader resolution** | 25% · 50% · 75% · 100% · **200% anti-aliasing** for exceptionally smooth edges |
| **Motion blur** | 4, 8 or 16 blended sub-frames per frame, for cinematic movement |
| **Video quality** | Low · Standard · High · or a custom bit rate in megabits per second |
| **H.264 profile** | Automatic · Baseline · Main · High |
| **Output** | H.264 MP4 with stereo AAC audio |

- **Frame-perfect sound sync** — the audio track is trimmed or padded to the exact length of the video, so image and sound never drift apart.
- **Safe saving** — the video is built beside its destination and only published once it is complete. If the file already exists, choose **Replace**, **Keep both** or **Cancel**.
- **Cancel at any time** — the unfinished file is discarded.
- **Smart file names** — the suggested name comes from the shader's title, cleaned for Windows.
- **Detailed result** — when the export finishes, see the renderer used, and whether media started at zero or followed the shader time.
- **After the export** — **Open video** plays it in your default player; **Open folder** shows it in File Explorer.
- **Fast** — each frame is encoded while the next is being rendered; a 1080p export reached about 65 frames per second in our tests.
- **Less exposed to GPU timeouts** — large frames are rendered in tiles, which makes heavy shaders less likely to hit the Windows graphics timeout.
- **Clear diagnostics** — if something goes wrong, you are told at which frame and why, including when the graphics card runs out of memory.

### Audio

- **Supported music files** — MP3, WAV, FLAC, M4A, AAC, Ogg Vorbis and Opus.
- **Sound from video files** — use the audio of a MOV, MP4, Matroska or WebM file.
- **Three audio modes** — the **Sound shader**, your **Loaded audio**, or a **Mix** of both with independent volume for each source.
- **Loop file** — repeat your music, or let it fall silent when it ends.
- **Start in the right place** — with a time range, the audio begins at the matching moment of the source file.
- **Multichannel input** — surround files are automatically mixed down to stereo.
- **One-click removal** — remove the loaded audio at any time.

### Screenshot

- **Single image** — save the frame shown in the preview, or the frame at a time that you choose.
- **Formats** — PNG (lossless), JPEG with a quality from 1 to 100, BMP or TIFF. The choice is remembered.
- **Clipboard** — copy the image to the clipboard instead of saving a file.
- **Image sequence** — save every frame of the chosen duration or time range into a new folder, in the chosen format.
- **Clean cancellation** — a cancelled sequence removes the images it had already written.


### Animated outputs

- **Format list** — MP4 video, GIF animation or animated PNG, in the Export tab.
- **GIF** — one palette per image or for the whole file, 256 to 16 colors, optional dithering, up to 50 frames per second, and a warning before a very large file.
- **Animated PNG** — lossless, in one file.
- **Loop without a seam** — the end of the clip is blended into its start so that it repeats without a visible jump. Detect finds after how many seconds the shader repeats and uses it as the duration. Check the loop plays the end of the clip followed by its start.

### Timeline, effects, montage and output

- **Timeline** — a ruler under the preview with the playhead, the zone between the start and the end of the export (draggable, linked to the time range), thumbnails of the clip, the waveform of the sound and named markers that become the chapters of the MP4.
- **View tools** — histogram, luma waveform and vectorscope, safe zones, thirds, color picker, zoom and pan of the preview, and a comparison A and B, including the exported video against the preview.
- **Result player** — plays the exported file with its sound and a volume, frame by frame, at 0.25x to 2x, and copies a position into the start or the end of the export.
- **Effects** — color grading, tone curves, 3D LUT (.cube), vignette, film grain, sharpen, blur, chromatic aberration and scan lines, in a list that can be reordered, in the Studio tab.
- **Overlays** — up to four logos (corner, margin, size, opacity, fades, interval), text, subtitles from an .srt file, a progress bar, a time counter and a title.
- **Montage** — several shaders one after the other with transitions (cut, cross fade, dips, slide, zoom and the Flow and Liquid morphs), speed, reverse, back and forth, freeze, loop and speed ramps for each clip.
- **Output** — destination profiles, framing (fill, fit, fit with blur), constant quality or variable bit rate, MP4, MOV or MKV, AAC or FLAC, metadata and a cover picture.
- **Project** — a `.vcfsproj` file keeps the shader, the audio, the clips, the effects, the overlays, the markers and the settings.
- **Before and after** — a check lists the risks and fixes them with one tick, Pause and Resume of the export, and a report with the render time.

<p align="center">
<img src="assets/screenshots/13-timeline-and-view-tools.png" alt="The timeline under the preview and the view tools"><br>
<em>The timeline under the preview, with the view tools open.</em>
</p>

<p align="center">
<img src="assets/screenshots/14-studio-effects.png" alt="The Studio tab with a color grading effect"><br>
<em>The Studio tab: a color grading effect that turns the preview gray.</em>
</p>

<p align="center">
<img src="assets/screenshots/16-presets-and-gif.png" alt="The Export tab with a preset and the GIF animation format"><br>
<em>The Export tab with the Draft 480p preset and the GIF animation format.</em>
</p>

<p align="center">
<img src="assets/screenshots/17-performance.png" alt="The Performance window listing the time of each pass"><br>
<em>The Performance window: the time of the graphics card for each pass.</em>
</p>

### Presets

- **Preset list** — at the top of the Export tab: size, aspect ratio, shader resolution, frame rate, duration, quality, H.264 profile, motion blur and screenshot format in one choice.
- **Six presets included** — Draft 480p, Standard 720p 30 fps, High 1080p 60 fps, 4K, Square social 1080 and Portrait 1080 x 1920.
- **Your own presets** — Save as..., Rename and Delete. Each preset is a readable text file in the settings folder, and a damaged file is ignored with a warning.

### Code editor

- **Edit tab** — the code of the shader in a monospace editor with line numbers, with one entry per pass when there are several.
- **Apply** — Apply or `Ctrl+Enter` checks that the code compiles and restarts the preview on the new code at the same time of the shader. The export uses the edited code.
- **Safe errors** — code that does not compile changes nothing: the preview keeps the previous code, and the errors are listed with their pass and line. Choosing an error puts the cursor on its line.
- **Apply while I type, Revert, Save as** — automatic apply after a short pause, a way back to the code that runs, and the code saved as a `.glsl`, `.hlsl` or `.wgsl` file.
- **Language and JSON** — the language is recognized again at each Apply and a change is announced. Save JSON... writes the edited shader to a new Shadertoy JSON file.
- **No lost work** — a question appears before another shader is loaded or the application is closed while the edited code is not saved.

### Export queue

- **Many shaders, one click** — export every shader of a file, one after the other, as MP4 videos or PNG sequences.
- **Same settings as the window** — resolution, frame rate, quality and every other option apply to the whole queue.
- **Never overwrites** — a second *Name.mp4* is saved as *Name (2).mp4*.
- **Your choice on failure** — skip the shader and continue, or stop the queue. Two graphics failures in a row always stop it, to protect your system.
- **Full report** — each shader is listed as Done, Failed, Cancelled or Skipped, with the cause, the frame reached, the renderer used and the file created. Save the report as a text file.

### Media inputs

- **Video and music inputs** — fully supported, synchronized with the shader's time and looping like on shadertoy.com.
- **Replacement for live inputs** — shaders that need a webcam, a microphone or a SoundCloud stream can still be used: choose a local video or audio file for each of them. Until then the preview shows a neutral picture or silence, and the export button explains what is missing.
- **Loaded audio as music** — feed your own audio file to a shader's music input.
- **Shader music as soundtrack** — use the music of the shader as the audio track of the video.
- **Start media at 0** — choose whether media begin at zero or follow the shader time at your chosen start.
- **Input recording** — record your mouse and keyboard actions in the preview, then save them. Every export replays them identically, frame by frame.
- **Custom input scenarios** — choose a saved recording in Settings to replay it in every export.

### Renderers

- **ANGLE (Browser-accurate)** — renders like the Shadertoy page in a browser. It is the default renderer since version 2.0.0; a renderer chosen in Settings is always kept.
- **Native OpenGL** — fast and light.
- **Automatic fallback** — if the chosen renderer cannot start, the next best one takes over and a notice tells you which one is in use and why. Preview and export always use the same renderer.
- **Your choice is always kept** — a renderer picked in Settings is never changed behind your back.

### Settings

- **Shadertoy key** — save, replace or remove it.
- **Renderer** — Native OpenGL or ANGLE (Browser-accurate).
- **Video quality, H.264 profile and motion blur.**
- **Media cache** — textures, videos and music downloaded from shadertoy.com are stored once and verified for integrity. See its size, clear it, or **export it as an offline pack**.
- **Offline media folder** — pick a folder whose media are used before any download, so you can export with no network connection.
- **Download size limit** — adjustable from 1 to 1024 MB per file.
- **Input scenario** — choose the recording replayed by exports.

### A pastel glass interface

- **One bright look** — translucent glass panels over a soft pastel background, with colored icons, whatever your Windows theme.
- **Everything in its place** — a navigation bar on the left, a large preview in the center, the options in cards on the right, and the export progress at the bottom.
- **A start screen that guides you** — open a file, paste code, search Shadertoy or drop a file straight on the preview.
- **High contrast support** — uses your Windows system colors and hides textures and ornaments.
- **Respects your animation preference** — hover transitions become instant when Windows animations are off.
- **Resizable window** — enlarge or maximize it for a bigger preview; its size is remembered.
- **About** — version, copyright and license notices.

---

## Compatibility at a glance

| Shadertoy feature | Support |
|---|---|
| Image, Common and Buffer A to D passes | ✅ Supported |
| Cubemap pass | ✅ Supported |
| Sound pass | ✅ Supported, up to 180 seconds |
| Pictures, cubemaps, volumes, keyboard, buffers | ✅ Supported |
| Video and music inputs | ✅ Supported |
| Webcam, microphone, SoundCloud | 🔁 Replaced by a local video or audio file of your choice |
| Mouse and keyboard | ✅ Live in the preview, recorded and replayed in exports |
| VR shaders | ⚪ Rendered as a standard image |

---

## System requirements

- Windows 10 (version 1809) or newer, or Windows 11 — 64-bit
- A graphics card with OpenGL 3.3, or a Direct3D 11 graphics card (a slower software mode is available as a last resort)
- Windows Media Foundation, included with Windows. On Windows N editions, install the Media Feature Pack.

---

## Installation

1. Run **Vcfs.exe** and follow the installer.
2. Choose whether to add a desktop shortcut.
3. Start **Video converter for Shaders** from the Start menu.

To uninstall, use *Apps and features* in Windows or the uninstall shortcut in the Start menu. You can choose whether to keep your settings and media cache; your offline media folder is never removed.

---

## Quick start

1. Select **Load shader** or **Load from Shadertoy**.
2. Optionally select **Load audio**.
3. Choose the duration, resolution, frame rate and shader resolution.
4. Select **Export video as MP4** and pick a destination.
5. Wait for the progress bar to finish, then select **Open video**.

---

## Troubleshooting

| Problem | Solution |
|---|---|
| The H.264 encoder is unavailable | On Windows N editions, install the Media Feature Pack, then restart Windows. |
| A notice says another renderer is in use | The renderer chosen in Settings could not start. The notice names the renderer in use and the reason. |
| An error list appears for a shader | Each failing pass is named with its line number. |
| No MP4 is created | Check that you can write to the destination folder and that there is enough free disk space. |
| The application does not start | Reinstall it with **Vcfs.exe**. |

---

## Licenses and notices

Video converter for Shaders — Copyright © 2026 MetaGLSL.

Video encoding and audio decoding use FFmpeg libraries under the GNU Lesser General Public License 2.1 or later. Browser-accurate rendering uses ANGLE under the BSD 3-Clause License. Full texts are installed in the `licenses` folder next to the application. FFmpeg is a trademark of Fabrice Bellard, originator of the FFmpeg project.

<div align="center">

<sub>Video converter for Shaders · Copyright © 2026 MetaGLSL</sub>

</div>
