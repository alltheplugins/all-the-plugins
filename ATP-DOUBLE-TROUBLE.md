# Double Trouble
---
A four-voice stereo doubler with independent delay, detune, modulation and tone controls.

**Release version:** v2.0.0

![Double Trouble editor](screenshots/ATP-Double-Trouble.png)


# Release notes
---
**2.0.0**

- Updated to version 2.0.0. This release carries forward the current features and fixes.

**1.1.0**

- Added the standard ATP top bar with Undo, Redo, and Check for Updates.

**1.0.2**

- Fixed an issue where the control lock could turn itself back on when you reopened the plug-in window.

**Mac AU 1.0.1**

- Fixed a display issue when a DAW changed the size of the Audio Unit plug-in window.


# Downloads
---
| Platform | Minimum OS | Format | Download |
| --- | --- | --- | --- |
| Windows x64 | Not specified | VST3 | [Windows VST3](https://raw.githubusercontent.com/alltheplugins/all-the-plugins/ca378661de490800b8d3179901299bb63d7bf960/downloads/windows/ATP-Double-Trouble-2.0.0-Windows-VST3.zip) |
| macOS | macOS 11+ | VST3 + AU | [Mac Installer](https://raw.githubusercontent.com/alltheplugins/all-the-plugins/ca378661de490800b8d3179901299bb63d7bf960/downloads/macos/ATP-Double-Trouble-2.0.0-macOS.pkg) |

# Install and use
---
**Windows:** Extract the ZIP and copy the complete `ATP Double Trouble.vst3` folder into `C:\Program Files\Common Files\VST3`. Replace the earlier copy of the same plugin, then restart or rescan your host. Windows x64 VST3; stereo input and output. Four-voice version only.

**Mac:** Open the notarized Mac Installer, choose AU, VST3, or both, then reopen or rescan your host. Requires macOS 11 or later. Universal Apple Silicon and Intel binaries are included.

Mac downloads are universal Apple Silicon / Intel builds for macOS 11 or later, Developer ID signed and Apple notarized. Back up the previous version outside the host scan folders before replacing it.

| Control | Behavior |
| --- | --- |
| DIRECT / DIRECT GAIN / PAN | Enables, levels and positions the original signal. |
| ALIGN / 80 Hz–20 Hz | Aligns the direct signal and selects the pitch-analysis range. The 20 Hz range increases the minimum processing delay. |
| FB HI PASS | Filters low frequencies from the feedback return. |
| LOW / HIGH | Enables each tone shelf; the gain and frequency knobs set its response. |
| VOICE 1–4 / ON | Selects a voice for editing and enables or silences it. |
| GAIN / PAN / DELAY | Sets the selected voice’s level, position and delay. |
| FDBK / −1 OCT / DETUNE | Sets feedback, octave shift and pitch offset. |
| DEPTH / RATE / RESET | Sets pitch modulation and resets its phase. |
| Graphs | Drag markers to adjust pan and gain, delay and detune, or tone frequency and gain. |
| OUTPUT / Meters | Sets final level and displays stereo output. |
| Lock icon | Switches manual knob movement between detented and smooth. |


# License
---
MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
