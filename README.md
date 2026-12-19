# Present

A talk prompter for your phone, in a single web page.

- Large-text speaker notes from an outline you paste or open from a file. One line is one step; swipe to move through them.
- Optional short reminders: write `- [Hook] The full point` and only the hook shows until you tap it.
- A pace bar that compares the clock with how much of the talk you have delivered, and says whether you are on track, ahead or behind.
- Audio recording from the phone's microphone, saved to the device.
- Full screen, works offline once loaded, nothing leaves the phone.

## Use

Open the page in Chrome on the phone, then choose "Add to Home screen". The "How to use" card on the start page explains presenter mode.

Recording needs the page to be served over HTTPS, which GitHub Pages does.

## Use at your own risk

This repository and pages are provided **as is**, without warranty of any kind, and you use it **entirely at your
own risk**.

**Check the code yourself before you use it.** The source is all here so that you can read it.

As far as the law allows, the author accepts no liability for any loss or damage arising from using it. The binding terms are the "No Liability" section of
[`LICENSE`](LICENSE).

## Privacy and recording

Your notes, settings and recordings stay in the browser on your device. The page sends nothing anywhere and has no analytics; a content security policy in the page stops it loading or sending anything outside its own files. It is hosted on GitHub Pages, and GitHub may log visitors' IP addresses.

You are responsible for having permission to record anyone else who can be heard.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app |
| `sw.js` | Offline cache |
| `manifest.webmanifest`, `icon*` | Home-screen install |

Notes, settings, progress and recordings are stored in the browser on the phone, not in this repository.
