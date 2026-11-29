<div align="center">

# السلام عليكم ورحمة الله وبركاته

**Assalamu Alaikum wa Rahmatullahi wa Barakatuh** 🌙
*Bismillah, let's begin.*

<img src="favicon.svg" width="84" alt="AudioResponder logo">

# AudioResponder

**Reply in any video call with one click.**
A free soundboard that runs in your browser and plays your pre-recorded replies into Google Meet, Zoom, Teams, Webex, Discord, Jitsi and more.

[![Live demo](https://img.shields.io/badge/live%20demo-open%20app-5b5bf0?style=for-the-badge)](https://rijwanul.github.io/AudioResponder/)

[![Stars](https://img.shields.io/github/stars/rijwanul/AudioResponder?style=flat-square&logo=github)](https://github.com/rijwanul/AudioResponder/stargazers)
[![License: ISC](https://img.shields.io/github/license/rijwanul/AudioResponder?style=flat-square)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/rijwanul/AudioResponder?style=flat-square)](https://github.com/rijwanul/AudioResponder/commits/main)
[![Repo size](https://img.shields.io/github/repo-size/rijwanul/AudioResponder?style=flat-square)](https://github.com/rijwanul/AudioResponder)
[![Top language](https://img.shields.io/github/languages/top/rijwanul/AudioResponder?style=flat-square)](https://github.com/rijwanul/AudioResponder)
![Visitors](https://visitor-badge.laobi.icu/badge?page_id=rijwanul.AudioResponder)

<img src="social-preview.png" alt="AudioResponder preview" width="760">

</div>

---

## What is it?

AudioResponder is a single-page web app (plain HTML, CSS and JavaScript, no build step, no account, no server). You record short clips, or import audio files, and play them by clicking a pad or pressing a number key. The sound goes into a **virtual audio cable**, and your meeting app listens to that cable as if it were a microphone.

- **Only the clips are sent.** Your real microphone is not mixed in.
- **Per-tab routing.** The output device is chosen for the AudioResponder tab only (`setSinkId`), so your meeting tab keeps playing other people through your normal speakers.
- **Private.** Clips are stored in your browser (IndexedDB). Nothing is uploaded.
- **Guided setup.** A 9-step wizard (including choosing the cable as the microphone inside your meeting app) with clickable steps, a built-in beep test, and an inline fix kit so you never have to walk back through earlier steps.
- **Backup.** Export all clips as a ZIP and import them again anywhere.

## Screenshots

| Choose your app | Get the cable | Allow access |
|---|---|---|
| ![](docs/screenshots/01-choose-app.png) | ![](docs/screenshots/02-get-cable.png) | ![](docs/screenshots/03-allow-access.png) |

| Select the output | Test beep | Record |
|---|---|---|
| ![](docs/screenshots/04-select-output.png) | ![](docs/screenshots/05-test-beep.png) | ![](docs/screenshots/06-record.png) |

| Try it | In your app | Dashboard |
|---|---|---|
| ![](docs/screenshots/07-try-it.png) | ![](docs/screenshots/11-in-your-app.png) | ![](docs/screenshots/08-dashboard.png) |

| Dark mode |
|---|
| ![](docs/screenshots/09-dashboard-dark.png) |

### Choosing the cable inside your meeting app

Example in Google Meet: click the arrow next to the microphone button and pick **CABLE Output**. Zoom, Teams, Webex, Discord and Jitsi have a similar microphone menu.

<p align="center"><img src="docs/screenshots/12-meet-change-mic.png" width="560" alt="Selecting CABLE Output as the microphone in Google Meet"></p>

<p align="center"><img src="docs/screenshots/10-dashboard-mobile.png" width="260" alt="Mobile layout"></p>

## How it works

```mermaid
flowchart LR
    A[Your clips<br/>in the browser] -->|plays to| B[Virtual cable<br/>CABLE Input]
    B --> C[Virtual microphone<br/>CABLE Output]
    C -->|selected as mic in| D[Meet / Zoom / Teams<br/>Webex / Discord]
    D --> E[Everyone on the call]
    M[Your real mic] -. not connected .-> D
```

## Works with

| App | Where to pick the microphone |
|---|---|
| Google Meet | ⋮ More options → Settings → Audio → Microphone |
| Zoom | Settings → Audio → Microphone |
| Microsoft Teams | Settings → Devices → Microphone |
| Webex | ^ next to Mute, or Settings → Audio |
| Discord | User Settings → Voice & Video → Input Device |
| Jitsi Meet | ^ next to the mic button, or Settings → Audio → Microphone |
| Anything else | Any app that lets you choose a microphone |

**Platforms:** Windows (VB-CABLE), macOS (VB-CABLE or BlackHole), Linux (PulseAudio / PipeWire null sink; the app shows the two commands).
**Browsers:** Chrome and Edge (they support per-tab output selection). Firefox and Safari do not support it yet.

## Quick start

1. Open **https://rijwanul.github.io/AudioResponder/**.
2. Follow the wizard: pick your app, install a virtual cable, allow microphone access (needed by browsers to list devices and to record), choose the cable as output, test the beep, record a clip, try it.
3. **Step 9 is essential:** in your meeting app, choose the cable's microphone side (for example **CABLE Output**) as the microphone and stay unmuted. Until you do, nobody on the call hears your clips.
4. Click a pad or press **1–9 / 0**. **Esc** stops everything.

Finished setup once? The wizard is not shown again in the same browser. Click the **?** button any time to reopen it.

## Funny but relatable examples 😄

Please use these kindly and honestly. Here is where a one-click voice helps:

- **The "Can everyone hear me?" ritual.** Every call starts with it. Record "Yes, loud and clear" once and answer in one click.
- **"Any questions?" followed by 6 seconds of silence.** Everyone is waiting for someone else. "No questions, thank you!" saves the day.
- **The endless "You're on mute" loop.** Keep a "Sorry, I'm back" clip ready for when you un-mute at the wrong moment.
- **The goodbye chain.** "Bye!" "Bye!" "Take care!" "Okay bye!" Queue up three clips and press 1, 2, 3.
- **Greeting the wrong time of day.** "Good morning" at 4 PM is awkward. Record morning, afternoon and evening versions.
- **Salam replies.** When the teacher says "Assalamu alaikum", a ready "Wa alaikum assalam" is a lovely, instant answer.
- **Roll call.** "Present, sir" or "Present, ma'am" in one tap.
- **Accessibility.** Tired voice, sore throat, noisy house or a shaky connection? Pre-recorded replies in your own voice make participating easier.

## Troubleshooting

| Problem | Try this |
|---|---|
| Cable not in the output list | Fully restart the browser; on Windows reboot after installing. Press **Rescan**. |
| "Nothing came through" | Open **Not working?** in the same step, choose the cable again, rescan, tick the checklist. |
| Clip is silent / "recorded with the wrong microphone" | Record again and pick your **real** microphone, not CABLE. |
| I can't hear my own clip | Turn on **Also play on my speakers** and make sure your real speakers (not the cable) are the Windows default playback device. |
| Browser shows a mic icon when I click a clip | That is the page listening on the cable's microphone side during tests, to confirm sound arrived. Your voice is not used. |
| Others can't hear my clips | Check step 9: the meeting app's microphone must be the cable (**CABLE Output**), and the app must be unmuted. |
| Clip sounds cut off | Lower noise suppression in the meeting app, or turn it off. |

## Privacy

Everything runs locally. Clips live in your browser's storage and never leave your device. There is no analytics, no server, no account. The only network requests are loading the Lucide icon library and, in the README, the badges.

## Run locally

```bash
git clone https://github.com/rijwanul/AudioResponder.git
cd AudioResponder
python -m http.server 8080
# open http://localhost:8080
```

Browsers expose device selection only on `https://` or `http://localhost`, so use a local server rather than double-clicking the file.

## Deploy on GitHub Pages

1. Put these files at the root of the repository.
2. **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)`**.
3. Your site appears at `https://<username>.github.io/AudioResponder/`.
4. Social preview: **Settings → General → Social preview → Upload** `docs/github-social-preview.png`.

## Contributing

Issues and pull requests are welcome. The whole app is `index.html`; please keep it dependency-free apart from Lucide icons, and test the wizard in Chrome and Edge.

## Future ideas (in shaa Allah)

- **Silence-triggered auto-reply.** Watch the meeting audio and, when nobody has spoken for a chosen time (for example 5 to 6 seconds), automatically play a chosen, random or sequential clip. Sketch: capture the meeting tab with `getDisplayMedia` (or system audio on Windows), measure the level with an analyser, run a silence timer against a threshold, add a cooldown, and ignore the app's own clips. Caveats: needs screen-share permission, can misfire on pauses, and must never be used to deceive.
- Sample-sounds folder that shows files from the repo as ready-made pads.
- Hotkeys that work when the tab is in the background (browser extension).
- Folders / categories and drag-to-reorder pads.
- Per-clip volume and trim.
- Queue / sequence mode for the "goodbye chain".

## Responsible use

Follow your school's or workplace's rules, and be honest with the people you talk to. AudioResponder is for convenience and accessibility, not for pretending to be present when you are not.

## Credits

Built by **[rijwanul](https://rijwanul.com)** · [GitHub](https://github.com/rijwanul/AudioResponder) · Icons by [Lucide](https://lucide.dev) · Virtual cables by [VB-Audio](https://vb-audio.com/Cable/) and [BlackHole](https://existential.audio/blackhole/).

Licensed under the [ISC License](LICENSE).

<div align="center">

*Jazakumullahu khayran for using AudioResponder.* 🤲

</div>
