# Testing Present

Present is one static page with no build step, so there is no test suite to run. This file is the list of things
to check before trusting a change, and what the right result looks like.

There are two kinds of check:

- **On a phone, by hand.** The only way to prove the microphone, full screen, keeping the screen on, installing and
  offline use. Items marked **(phone only)** cannot be checked any other way.
- **In a desktop browser.** Everything else behaves the same in Chrome on a computer with the window narrowed, or
  in Chrome's device toolbar. These are also the checks that can be scripted (see the end of this file).

## Setting up

- Test from an **https** address (the published site). Recording and offline use do not work from a downloaded
  copy of the page, so a downloaded copy is only good for checking layout and navigation.
- Use Chrome on Android. For a clean start, clear the site's data: Chrome menu, Settings, Site settings, All sites,
  pick the site, Clear & reset. This deletes notes and recordings held for the site.
- Press **Example** on the start page to load sample notes. For long-note checks, add one line of 150 words or more.
- After a change is published, reload twice. The first reload fetches the new version in the background; the
  second one shows it.

## 1. Start page

| Check | Expected |
| --- | --- |
| Open the page for the first time | Notice about use at your own risk, privacy and recording is visible; **How to use** opens and closes |
| Press **Example** | Notes appear; the Notes heading shows the number of steps, and the plan lists each section with its time |
| Type, **Paste**, **Open file** (a .txt or .md file) | Each puts text in the notes box; the plan updates |
| Change the target with −, + and the preset buttons | Planned time per section changes and adds up to the target |
| Change **Fine to finish early by** and **Fine to run over by** with −, + and by typing | They move in half minutes; the line underneath gives the finishing times that count as fine, such as "between 18:00 and 21:00" |
| Reload the page | Both leeways are still there |
| Add a pin such as `[2m]` to a heading | That section is planned at 2:00; the others share what is left |
| Pin more time than the target allows | A note says the pins were scaled to fit |
| Move the **Focus text size** and **Other text size** sliders | The two sample lines change size separately; the other text cannot be made larger than the focus text |
| Reload the page | Notes, target and both text sizes are still there |
| Ticks at the bottom of the page **(phone only)** | Recording, screen stays on, full screen and offline are all ticked when opened from https |

## 2. Getting ready and starting

| Check | Expected |
| --- | --- |
| Press **Present** | Full screen; first step is showing; card reads "Have you enabled Do Not Disturb or Airplane mode?" above "Tap anywhere to start" |
| First time **(phone only)** | Chrome asks for the microphone once; after allowing, the mic bar at the top right moves when you speak |
| Wait on the start card | Timer stays at 0:00 and nothing is recorded |
| Tap anywhere, including the top third | Timer starts, **REC** shows, and the first step stays in focus |

## 3. Moving through the talk

| Check | Expected |
| --- | --- |
| Tap anywhere on the notes, on a step with no reminder or on empty space | Nothing moves: tapping does not go to the next or previous step |
| Tap the top third of the screen | Nothing moves |
| Tap the top bar (times, pace label, progress bar) away from its two buttons | Nothing happens, before starting, during the talk and while paused |
| Look at the bottom edge of the screen | The notes run to the bottom of the screen and there is no bottom bar |
| Start dragging slowly | The step in focus starts to shrink and dim, and the next one to grow, as soon as the list moves; there is no stretch where nothing changes |
| Drag slowly less than half a step and let go | Springs back to the same step |
| Drag more than half a step and let go | Settles on the next step |
| Flick up, then down | Travels several steps and settles with exactly one step in focus |
| Drag, hold still for a moment, then lift | Stops where it is (settles to the nearest step); it does not fly on |
| Watch the text while dragging slowly | Steps only grow and shrink. **No line changes its line breaks**, and nothing below jumps a line |
| Look at the steps below the one in focus | Smaller and slightly dimmed but easy to read, at the same brightness right to the bottom edge of the screen; steps already done are much fainter |
| A note longer than the screen: Page Down on a keyboard or clicker | Moves down one screenful at a time, and only moves on once its end is showing |
| A note longer than the screen: drag slowly and stop | Stays where you left it, without springing back |
| Go back onto a long note from the step after it | Lands at its top |
| Arrow down on the last step (keyboard or clicker) | Message: "End of notes — open the menu to finish" |
| Bluetooth clicker or keyboard | Arrows, Page Up/Down and Space move one step |

### Reminders

Use notes with lines such as `- [Hook] The full point [30s]`; **Example** has three.

| Check | Expected |
| --- | --- |
| Look at a line written with a reminder | Only the reminder shows, with a chevron pointing right after it, in the lilac accent colour, about as heavy as a letter and easy to see at arm's length. The reminder's text is a paler lilac, so it can be told from a plain line and from an opened one at a glance |
| Look at an opened line | Its text is the normal white, and its chevron points down and is smaller and fainter |
| A heading with a reminder, while you are on one of its sub-points | It is in the usual lavender of the section you are in, not the paler lilac |
| Move onto a sub-point whose parent or heading has a reminder | The section title at the top uses the short version, with no chevron, whether or not that line is open |
| Tap a reminder further down the screen | That one line opens at once, where it is, to its full text (without the reminder or the time) at the in-focus size, with the bar beside it, and the chevron points down. Nothing on the screen below your finger jumps. Every other reminder stays folded |
| Keep your hands off after opening it | It stays put while you read: about 2 seconds for a few words, about 4 for ten words, about 7 for twenty-five, never more than 9. Then the list glides gently up, taking about a second, until the line is at the usual focus position |
| Open a long reminder near the bottom, so that it runs off the screen | It still waits where it is (a shorter wait, for the part you can see) before gliding up |
| During the wait, swipe up slowly part of the way and let go | The opened line follows your finger at full size, waits again where you left it, then glides the rest of the way |
| During the wait, flick up | It glides to the focus position straight away |
| During the wait, swipe up a long way | Once the line reaches the focus position the notes scroll on as usual |
| During the wait, tap another reminder | That one opens where it is and becomes the line in focus; the list waits for it and then glides to it |
| During the wait, tap the opened line again | It folds where it is, and after a couple of seconds glides up to the focus position |
| During the wait, press a clicker or arrow key | The list moves on to the next step at once |
| Tap the reminder that is in focus | It opens in place |
| Tap an opened line | It folds back to the reminder and stays where it is |
| Fold or open a line just above the one in focus | The line in focus does not jump |
| A reminder long enough to wrap | The chevron stays on the same line as the last word |
| Reload mid-talk and resume | The lines that were open are still open |
| A line of only `[text]`, or with brackets in the middle | Shown as written, with no chevron |
| `- [2m] Something` | Read as a 2-minute time, as before, not as a reminder |
| The plan on the start page | Time is shared out by the full text, not the reminder |

## 4. Pace bar

| Check | Expected |
| --- | --- |
| Look at the bar at arm's length | The solid white block with the pointer above it is the step in focus; the fainter line is the clock, and is still easy to see |
| Stay on a step past its planned time | Label goes from on track to **behind** in amber, then red once you are behind by more than the leeway allowed at that point |
| With "fine to run over by" set to 3, get behind in a 20-minute talk | Amber up to 1:00 behind at the start, 2:00 halfway through and 3:00 at the end; red beyond that |
| With "fine to finish early by" set to 3, get ahead halfway through | Blue up to 2:00 ahead; red beyond that, still labelled "ahead" |
| Set a leeway of 1 minute or less | It applies as it is from start to finish |
| Set both leeways to 0 | Anything outside the on-track tolerance is red |
| Scroll ahead quickly | Label shows **ahead** with a blue gap between the clock line and your block |
| Scroll ahead and back again | Pace follows whichever step is in focus |
| Top row, beside the two buttons | Time elapsed, with time left in brackets; they add up to the target |
| Run past the target | The brackets show how far over, such as (+1:30). Both times are amber while that is within "fine to run over by", and red beyond it; on the last step the label reads "1:30 over" in the same colour |

## 5. Recording

| Check | Expected |
| --- | --- |
| Talk for a minute, then **Finish talk** (tap twice) | Results page has a player; the audio plays back and is as long as the talk |
| **Save to device** **(phone only)** | A `.webm` file appears in Downloads and plays in another app |
| **Share…** **(phone only)** | Android's share sheet opens with the audio file |
| Before starting | The pause button (top left, second button) is greyed out |
| Press the pause button, wait, press it again | It turns lilac with a play arrow while paused; the clock holds, the recording badge beside the progress bar reads **PAUSED**, and the "Paused — tap to resume" card appears. Pressing again restarts both; the pause is not in the audio |
| Pause, then tap anywhere on the notes, including on a reminder | Resumes without moving to another step and without opening the reminder |
| **Pause** from the menu | Same as the pause button |
| Take a phone call or let another app use the microphone **(phone only)** | **MIC MUTED** shows while the microphone is taken, and **REC** returns afterwards |
| Deny the microphone, then press **Present** | A message says there is no microphone and it is not recording; the talk still runs and is listed afterwards as "no audio" |

## 6. Interruptions and resuming

| Check | Expected |
| --- | --- |
| Reload the page mid-talk | Start page offers **Resume talk**; resuming returns to the same step and the clock has kept counting |
| Finish after a resume | One recording, with the parts joined; only the time the page was closed is missing |
| **Discard** instead of resuming | The offer goes away; what was recorded is still listed under recordings as "not finished", and View says it has no timing results |
| Swipe out of full screen by accident | The next tap on the notes puts full screen back |
| Turn full screen off from the menu | It stays off |
| Press the menu button (top left) | The menu slides in from the left and shows "Step N of M" |
| Tap outside the menu, or **Back to talk** | The menu slides away; the step does not change |
| Phone back gesture | Opens the menu and does not leave the talk |
| Leave the phone untouched for several minutes **(phone only)** | The screen stays on |
| Lock the phone, unlock, come back **(phone only)** | The talk is still there; the clock kept counting. Check whether recording continued |
| Switch to another app and back **(phone only)** | Same as above |

## 7. Results and the recordings list

| Check | Expected |
| --- | --- |
| Finish a talk | Total time against target, a row per section with planned and actual time, and the recording |
| Finish inside the range, then outside it | "0:40 over target, inside your range" in green; "2:10 over target, outside your range" in red. The target line shows the range |
| Press **Done** | Back to the start page; the talk is listed under **Recordings kept on this device** with one **View** button |
| Press **View** | The same results page reopens, including the per-section times and the player |
| **Delete this talk** (tap twice) on that page | The talk leaves the list, and stays gone after a reload |
| A talk made without the microphone | Listed as "no audio"; View shows the times with no player |

## 8. Display

| Check | Expected |
| --- | --- |
| **Focus text A−** and **A+** from the menu | Only the step in focus changes size; the same step stays in focus at the focus line |
| **Other text A−** and **A+** from the menu | Every step except the one in focus changes size; line breaks do not change; it stops at the focus text's size |
| **Upcoming** − and + buttons in the menu, and the **Upcoming text brightness** slider on the start page | Steps still to come get dimmer or brighter, from 30% to 100%; the step in focus and the faint steps already done do not change; the setting survives a reload |
| Make the focus text smaller than the other text | The other text shrinks with it, so it is never the larger of the two |
| Hold the phone sideways before pressing **Present** | Landscape layout; the step in focus is still readable |
| Turn the phone during a talk **(phone only)** | The screen does not rotate |
| Narrow phone (360 px wide, such as a Galaxy S22) with long times, such as 12:34 elapsed and "11:23 behind" | Buttons, times and pace label all fit on the top row. If there is ever too little room, the bracketed time left is the one thing that disappears; nothing else is cut off |
| Deeply indented notes (four levels) | Each level is indented; long words wrap and nothing runs off the right edge |
| Notes with `**bold**`, `*italic*`, `_italic_` and `` `code` `` | Shown as highlighted, italic, italic and monospaced text. A name such as `snake_case_name` is left alone. A heading with italics shows no asterisks or underscores in the section title at the top |

## 9. Installing and offline (phone only)

| Check | Expected |
| --- | --- |
| Chrome menu, **Add to Home screen** or **Install** | A Present icon appears on the home screen |
| Open from the icon | No address bar; notes and recordings from the browser are still there |
| Switch on Airplane mode and open from the icon | The page opens and a whole talk, including recording and Save, works |

## 10. Safety checks after any change

| Check | Expected |
| --- | --- |
| Open Chrome's developer console on a computer and run through a talk | No errors and no Content Security Policy warnings |
| Network tab during a talk | No requests to any address other than the site itself |
| `sw.js` | The cache name has been bumped, or phones will keep showing the old version |

## Scripted checks

Most of sections 1 to 8 and 10 have been run as scripts during development: Playwright driving headless Chromium
as an emulated Pixel 7 with a simulated microphone, including real touch drags and flicks, reloading mid-talk,
and checking the joined recording's length and timestamps with ffmpeg. Those scripts are not in this repository.

The items marked **(phone only)** have never been covered by a script, and need a real phone each time.
